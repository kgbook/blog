+++
title = "Android TV 腾讯会议音量调到 28 就静音：一次 STREAM_VOICE_CALL 档位换算问题的定位"
date = 2026-11-13

[taxonomies]
categories = ["Android"]
tags = ["Android", "Android TV", "Audio", "AudioService", "AudioPolicy", "Amlogic", "音量", "腾讯会议", "问题定位"]
+++

电视上跑腾讯会议 Rooms，会议中用遥控器把音量减到 28，声音直接没了；加回 29，声音又回来。阈值非常精确，可以稳定复现。

最后查下来，系统的音频链路里没有任何一处静音。问题出在两个音量流的档位不一致：媒体音量是 0~100，通话音量是 AOSP 默认的 1~5，媒体音量 28 换算过去正好落在通话音量的最小档，而应用把“通话音量最小档”显示并处理成了静音。修复只需要一行属性。

本文记录完整的定位过程：怎么分层排除、用了哪些命令、日志和代码怎么对上。

<!-- more -->

## 问题背景

- 平台：Amlogic T963，Android 9（`PPR1.180610.011`），userdebug 版本
- 产品形态：电视，音量条是 0~100
- 应用：腾讯会议 Rooms（`com.tencent.wemeet.rooms`）
- 音频策略：`AudioPolicyManager` 里同时存在两套音量控制，一套是 Amlogic 电视平台自带的（按媒体音量曲线设置扬声器端口增益），一套是整机厂自己加的（通过 TV 中间件按整机音量曲线设置功放音量）

电视平台和手机有一个关键差别：电视是“单一音量”设备（`mIsSingleVolume`），遥控器的音量键永远调的是 `STREAM_MUSIC`，其它流只是跟着它走。这个差别是后面整个问题的基础。

## 现象

1. 入会后正常通话，系统音量 29 及以上，对端声音正常。
2. 按遥控器音量-，音量条显示 28，对端声音消失。
3. 继续往下调，一直没声音。
4. 按音量+ 回到 29，声音恢复。

同一台机器播放本地视频、在线视频，音量 28 都有声音，只有会议通话中有问题。

## 定位思路

“没声音”可能发生在从应用到喇叭的任何一层。先把可能静音的位置列出来，再逐层拿证据排除：

| 层 | 可能的静音方式 | 怎么看 |
| --- | --- | --- |
| 应用 | 自己停止播放、写静音数据、显示静音状态 | 应用界面、应用日志 |
| AudioService（Java） | 流被 mute、流音量为 0 | `dumpsys audio` |
| AudioPolicyManager | muteCount 不为 0、流音量被算成极小 dB | `dumpsys media.audio_policy` |
| AudioFlinger | 流音量 -inf、master mute、track 音量为 0 | `dumpsys media.audio_flinger` |
| Audio HAL | 端口增益为 0、master mute | HAL 日志 |
| 功放 / 中间件 | 功放 mute | 中间件日志 |

阈值如此精确（28 和 29 之间）也是一条线索：音量曲线是连续的，相邻两档的增益只差零点几 dB，不会一档有声一档无声。精确的阈值更像是某个整数换算或者比较条件的边界。

所以策略是：让设备停在 28 和 29 两个状态，分别把上面每一层的状态都导出来做对比，哪一层出现“质变”，问题就在哪一层。

## 定位过程

### 第一步：看 AudioService 的现场

设备还在会议中，先看 Java 层的音量状态：

```bash
adb shell dumpsys audio
```

音量为 29 时，关键的两个流：

```text
- STREAM_VOICE_CALL:
   Muted: false
   Min: 1
   Max: 5
   Current: 2 (default): 2, 4 (headset): 1, 8 (headphone): 1
- STREAM_MUSIC:
   Muted: false
   Min: 0
   Max: 100
   Current: 2 (default): 29, 4 (headset): 10, 8 (headphone): 10
```

音频焦点和播放器列表说明了应用用的是哪一类音频：

```text
Audio Focus stack entries (last is top of stack):
  source:... -- pack: com.tencent.wemeet.rooms -- client: ...com.tencent.xcast.audio.TraeAudioManager$TraeAudioManagerLooper$3@a652f43
  -- gain: GAIN -- attr: AudioAttributes: usage=USAGE_VOICE_COMMUNICATION content=CONTENT_TYPE_SPEECH

  players:
  ID:55 -- type:OpenSL ES AudioPlayer (Buffer Queue) -- u/pid:10021/5771 -- state:started
  -- attr:AudioAttributes: usage=USAGE_VOICE_COMMUNICATION content=CONTENT_TYPE_UNKNOWN
```

这里得到三个事实：

- 没有任何流处于 `Muted: true`。
- 应用用 `USAGE_VOICE_COMMUNICATION` 出声，对应的流是 `STREAM_VOICE_CALL`，不是 `STREAM_MUSIC`。
- `STREAM_VOICE_CALL` 的范围是 1~5，而 `STREAM_MUSIC` 是 0~100。媒体音量 29 时，通话音量是 2。

第三点很可疑：通话音量只有 5 档，最小值是 1，而此刻它是 2，离最小值只差一档。

### 第二步：抓一次完整的按键过程

接下来需要看 28 和 29 两个状态下每一层的差异。不用手按遥控器，用 `input keyevent` 注入按键，前后各导出一次状态，同时后台抓 logcat：

```bash
adb logcat -c
adb logcat -v time > live.log &

adb shell input keyevent 25      # KEYCODE_VOLUME_DOWN，29 -> 28
sleep 3
adb shell 'dumpsys media.audio_policy | grep -A11 "Stream volume refCount"'
adb shell 'dumpsys audio | grep -A4 "STREAM_VOICE_CALL:"'
adb shell 'dumpsys media.audio_flinger | grep -i -B2 -A12 "Stream volumes"'

adb shell input keyevent 24      # KEYCODE_VOLUME_UP，28 -> 29
sleep 3
adb shell 'dumpsys media.audio_policy | grep -A11 "Stream volume refCount"'
```

这样做的好处是时间点可控，日志里可以用 `injectKeyEvent` 精确定位每次按键之后发生了什么。

### 第三步：逐层对比 28 和 29

**AudioService**：音量 28 时，通话流掉到了最小值 1。

```text
- STREAM_VOICE_CALL:
   Muted: false
   Min: 1
   Max: 5
   Current: 2 (default): 1, 4 (headset): 1, 8 (headphone): 1
```

**AudioPolicyManager**：输出上各流的音量和 muteCount。第一列是流编号（0 是 `VOICE_CALL`，3 是 `MUSIC`）。

```text
            音量 28                              音量 29
 Stream volume refCount muteCount    Stream volume refCount muteCount
 00     0.000     01       00        00     0.000     01       00
 03     -34.500   00       00        03     -34.000   00       00
```

通话流（00）的 refCount 为 1，说明应用的 track 是活跃的；音量两边都是 0 dB，muteCount 都是 0。

**AudioFlinger**：混音线程上的流音量和 track 状态。

```text
  Stream volumes in dB: 0:0, 1:0, 2:0, 3:-34, 4:0, 5:0, 6:-inf, 7:0, 8:0, 9:0, 10:0, ...
  2 Tracks of which 1 are active
    T Name Active Client Session S  Flags   Format Chn mask  SRate ST  L dB  R dB  VS dB ...
         1    yes   5771      33 A  0x000 00000001 00000001  48000  0     0     0     0 ...
```

应用的 track（pid 5771，流类型 0）在音量 28 时依然 active，左右声道音量 0 dB，流 0 的音量 0 dB。

**Audio HAL**：扬声器端口增益。

```text
音量 28： - set sink device[0x2](outport[[0x0]SPEAKER]): volume_Mb[-3450], gain[0.018837]
音量 29： - set sink device[0x2](outport[[0x0]SPEAKER]): volume_Mb[-3400], gain[0.019953]
```

两档只差 0.5 dB，`cmd_aed_master_volume_mute` 两次都是 0。

到这里，系统侧四层的对比结论很明确：

| 层 | 音量 28 | 音量 29 | 是否静音 |
| --- | --- | --- | --- |
| AudioService 通话流 index | 1 | 2 | 否，`Muted: false` |
| AudioPolicy 通话流 | 0 dB，muteCount 0 | 0 dB，muteCount 0 | 否 |
| AudioFlinger track | active，0 dB | active，0 dB | 否 |
| HAL 扬声器增益 | -34.5 dB | -34.0 dB | 否 |

系统没有静音。28 和 29 之间唯一发生“质变”的，是 `STREAM_VOICE_CALL` 的 index 从 2 变成了 1，也就是变成了最小值。

### 第四步：看应用自己

系统没静音，那就看应用。先翻应用进程的日志：

```bash
grep -E "\( *5771\)" live.log | grep -i -E "vol|mute|speaker"
```

没有任何输出，应用不在 logcat 里打印音量相关的内容。

换个办法，直接看界面。在 29 和 28 各截一张图：

```bash
adb exec-out screencap -p > s29.png
adb shell input keyevent 25; sleep 4
adb exec-out screencap -p > s28.png
```

对比两张截图，会议界面右下角的喇叭图标不一样：

- 音量 29：喇叭图标显示为最小的一格音量。
- 音量 28：喇叭图标上带一条红色斜杠，即应用自己的“扬声器静音”状态。

这就对上了：静音是应用做的。它用通话流出声，也读取通话流的音量来驱动自己的扬声器状态；当通话流音量等于最小值时，它把扬声器当作静音处理。应用没有源码也没有相关日志，这一条是由“系统侧无静音 + 应用界面显示静音 + 通话流恰好到达最小值”三个证据推出来的。

在手机上这个行为没有问题：手机通话音量最小档也是有声音的，用户很少把通话音量调到最低，而且调的就是通话流本身。电视上则是另一回事。

### 第五步：从代码里找 28 这个数

剩下的问题是：为什么媒体音量 28 对应通话音量 1，29 对应 2。

**流别名**。`AudioService` 里，电视平台使用下面这张别名表，`STREAM_VOICE_CALL` 的音量跟随 `STREAM_MUSIC`：

```java
// frameworks/base/services/core/java/com/android/server/audio/AudioService.java
private final int[] STREAM_VOLUME_ALIAS_TELEVISION = new int[] {
    AudioSystem.STREAM_MUSIC,       // STREAM_VOICE_CALL
    AudioSystem.STREAM_RING,        // STREAM_SYSTEM
    AudioSystem.STREAM_RING,        // STREAM_RING
    AudioSystem.STREAM_MUSIC,       // STREAM_MUSIC
    AudioSystem.STREAM_ALARM,       // STREAM_ALARM
    AudioSystem.STREAM_MUSIC,       // STREAM_NOTIFICATION
    AudioSystem.STREAM_BLUETOOTH_SCO, // STREAM_BLUETOOTH_SCO
    AudioSystem.STREAM_MUSIC,       // STREAM_SYSTEM_ENFORCED
    AudioSystem.STREAM_MUSIC,       // STREAM_DTMF
    AudioSystem.STREAM_MUSIC,       // STREAM_TTS
    AudioSystem.STREAM_MUSIC        // STREAM_ACCESSIBILITY
};
```

日志能直接印证这张表。一次音量键按下后，`STREAM_MUSIC`（3）先被设置，随后所有以它为别名的流（10、9、8、7、5、0）依次被同步：

```text
17:28:52.788 I/AudioService: sendVolumeUpdate oldIndex:290 index:280
17:28:52.789 V/APM_AudioPolicyManager: setStreamVolumeIndex() stream 3, device 00000002, index 28
17:28:52.810 V/APM_AudioPolicyManager: setStreamVolumeIndex() stream 10, device 00000002, index 4
17:28:52.811 V/APM_AudioPolicyManager: setStreamVolumeIndex() stream 9, device 00000002, index 4
17:28:52.817 V/APM_AudioPolicyManager: setStreamVolumeIndex() stream 8, device 00000002, index 4
17:28:52.822 V/APM_AudioPolicyManager: setStreamVolumeIndex() stream 7, device 00000002, index 2
17:28:52.825 V/APM_AudioPolicyManager: setStreamVolumeIndex() stream 5, device 00000002, index 2
17:28:52.827 V/APM_AudioPolicyManager: setStreamVolumeIndex() stream 0, device 00000002, index 1
```

音量加回 29 时，最后一行变成 `stream 0 ... index 2`。

**档位换算**。别名流之间的最大值不同，同步时要按比例换算，用的是 `rescaleIndex()`：

```java
private int rescaleIndex(int index, int srcStream, int dstStream) {
    final int rescaled =
            (index * mStreamStates[dstStream].getMaxIndex()
                    + mStreamStates[srcStream].getMaxIndex() / 2)
            / mStreamStates[srcStream].getMaxIndex();
    if (rescaled < mStreamStates[dstStream].getMinIndex()) {
        return mStreamStates[dstStream].getMinIndex();
    } else {
        return rescaled;
    }
}
```

`AudioService` 内部的 index 是界面值的 10 倍（日志里的 `oldIndex:290 index:280`），对外再用 `(index + 5) / 10` 取整。把数字代进去，源流最大值 1000，目标流最大值 50、最小值 10：

| 媒体音量 | 内部 index | `(index*50 + 500) / 1000` | 钳到最小值 10 后 | 通话音量 `(x+5)/10` |
| --- | --- | --- | --- | --- |
| 0 | 0 | 0 | 10 | 1 |
| 20 | 200 | 10 | 10 | 1 |
| 28 | 280 | 14 | 14 | **1** |
| 29 | 290 | 15 | 15 | **2** |
| 48 | 480 | 24 | 24 | 2 |
| 49 | 490 | 25 | 25 | 3 |

28 和 29 的分界线就是这两次整数除法算出来的：媒体音量 0~28 全部落在通话音量 1，即最小档。

**通话流的档位从哪来**。`AudioService` 构造时读两个属性：

```java
int maxCallVolume = SystemProperties.getInt("ro.config.vc_call_vol_steps", -1);
if (maxCallVolume != -1) {
    MAX_STREAM_VOLUME[AudioSystem.STREAM_VOICE_CALL] = maxCallVolume;
    AudioSystem.DEFAULT_STREAM_VOLUME[AudioSystem.STREAM_VOICE_CALL] =
            (maxCallVolume * 3) / 4;
}

int maxMusicVolume = SystemProperties.getInt("ro.config.media_vol_steps", -1);
if (maxMusicVolume != -1) {
    MAX_STREAM_VOLUME[AudioSystem.STREAM_MUSIC] = maxMusicVolume;
}
```

设备上只配置了媒体音量的档位：

```bash
$ adb shell 'grep -n media_vol_steps /vendor/build.prop'
/vendor/build.prop:36:ro.config.media_vol_steps=100
$ adb shell getprop ro.config.vc_call_vol_steps
（空）
```

所以媒体音量被扩成了 100 档，通话音量还是 AOSP 默认的 5 档。

## 根因

把整条链路串起来：

```mermaid
flowchart TD
    A[遥控器音量-] --> B["AudioService: STREAM_MUSIC 29 → 28"]
    B --> C["别名同步: rescaleIndex(MUSIC → VOICE_CALL)"]
    C --> D["STREAM_VOICE_CALL: 2 → 1（最小值）"]
    D --> E[腾讯会议读到通话音量为最小档]
    E --> F[应用把扬声器置为静音，喇叭图标带红色斜杠]
    D --> G["系统侧: 通话流 0 dB，muteCount 0，未静音"]
```

1. 电视平台上 `STREAM_VOICE_CALL` 是 `STREAM_MUSIC` 的别名，音量跟着媒体音量走。
2. 媒体音量配置成了 100 档（`ro.config.media_vol_steps=100`），通话音量没有配置，仍是默认的 1~5 档。
3. `rescaleIndex()` 把媒体音量 0~28 都换算成通话音量 1，即最小值。
4. 腾讯会议 Rooms 用通话流出声，并把通话流音量最小档当成扬声器静音。

系统和应用各自的行为单独看都说得通，问题出在档位配置只改了一半。

## 解决方案

把通话流也扩成 100 档，和媒体音量一一对应。在产品的属性配置里增加 `ro.config.vc_call_vol_steps`：

```make
# device/konka/KKAML963/device_property.mk
PRODUCT_PROPERTY_OVERRIDES += \
    ro.config.media_vol_steps=100 \
    ro.config.vc_call_vol_steps=100
```

改完之后 `rescaleIndex()` 的源和目标最大值相同，换算变成恒等：媒体音量 28 对应通话音量 28，不再落到最小值。

选择改属性而不是改 framework 代码，有几个原因：

- 这是 AOSP 预留的配置项，不需要动 `AudioService` 的逻辑。
- 电视上通话流的实际响度并不由通话流的 index 决定。Amlogic 的电视路径在 `checkAndSetVolume()` 里明确写着“忽略传入的 index，始终使用 MUSIC 流的 index”，然后把流音量置为 0 dB，响度由扬声器端口增益控制。所以扩大通话流档位不会改变声音大小，只改变应用读到的数值。
- 不依赖应用修改。应用把最小档当静音在手机上是合理的，没有理由要求它为电视单独适配。

有一个遗留的边界：`STREAM_VOICE_CALL` 的最小值仍是 1（`MIN_STREAM_VOLUME` 写死的），所以媒体音量为 0 和 1 时，通话音量都是 1，应用仍会显示静音。音量 0 本来就该没声音，受影响的只有音量 1 这一档，可以接受。

### 验证方法

属性是 `ro.` 开头的，只在 `AudioService` 启动时读取一次，必须重启才生效。不想等整包编译的话，可以在 userdebug 设备上临时验证：

```bash
adb root && adb remount
adb shell "echo ro.config.vc_call_vol_steps=100 >> /vendor/build.prop"
adb reboot
```

重启后入会，检查两件事：

```bash
adb shell 'dumpsys audio | grep -A4 "STREAM_VOICE_CALL:"'
```

- `Max` 应为 100，`Current` 的值应和 `STREAM_MUSIC` 相同。
- 把音量从 30 一档一档调到 2，会议界面的喇叭图标不应出现静音状态，对端声音应连续变小。

## 顺带发现：扬声器增益被写了两次

对比日志时还看到一个和本次问题无关、但值得记录的现象。一次按键里，HAL 的扬声器增益被设置了两次，值差别很大：

```text
17:28:52.789 I/APM_AudioPolicyManager: checkAndSetVolume() stream 3 index 28 device 0x2 delayMS 0 force 0
17:28:52.789 W/APM_AudioPolicyManager: hidptcheckAndSetVolume: ================
17:28:52.790 I/HiMW@hi_mw_convert.cpp: [calculateVolume:470] precision volume. input value: 28 <--> drv value: -13.800000(dB)
17:28:52.814 I/audio_hw_primary:  - set sink device[0x2](outport[[0x0]SPEAKER]): volume_Mb[-1375], gain[0.205353]
17:28:52.814 I/audio_hw_primary: start easing: vol last 0.019953, vol new 0.205353
17:28:52.827 V/APM_AudioPolicyManager: setStreamVolumeIndex() stream 0, device 00000002, index 1
17:28:52.842 I/audio_hw_primary:  - set sink device[0x2](outport[[0x0]SPEAKER]): volume_Mb[-3450], gain[0.018837]
17:28:52.842 I/audio_hw_primary: start easing: vol last 0.205353, vol new 0.018837
17:28:52.847 I/APM_AudioPolicyManager: hidptcheckAndSetVolume stream is 0, can't set speaker volume
```

两次写入来自两条不同的路径：

1. 整机厂的路径 `hidptcheckAndSetVolume()`：只处理 `STREAM_MUSIC`，按整机音量曲线把 28 换算成 -13.75 dB，经 TV 中间件下发。
2. Amlogic 电视路径：`checkAndSetVolume()` 里的 `updateGain()`，按 AOSP 媒体音量曲线把 28 换算成 -34.5 dB，通过 `setAudioPortConfig` 下发。

```cpp
// frameworks/av/services/audiopolicy/managerdefault/AudioPolicyManager.cpp
if (mIsPlatformTelevision) {
    audio_devices_t curDevice = Volume::getDeviceForVolume(getDevicesForStream(AUDIO_STREAM_MUSIC));
    ...
    if ((... || curDevice == AUDIO_DEVICE_OUT_SPEAKER) &&
                    (outputDesc->isStreamActive(stream) || bootVideoRunning)) {
        //ignoring the "index" passed as argument and always use MUSIC stream index
        //for all stream types works on TV because all stream types are aliases of MUSIC.
        int volumeIndex = mVolumeCurves->getVolumeIndex(AUDIO_STREAM_MUSIC, curDevice);
        ...
        speakerGainApplied = outputDesc->updateGain(curDevice,
                                    musicVolumeDb, minMusicVolumeDb, maxMusicVolumeDb);
    }
```

第二条路径有一个条件：`outputDesc->isStreamActive(stream)`。通话中通话流是活跃的，所以当别名同步走到 `stream 0` 时，这条路径生效，把第一条路径刚写入的 -13.75 dB 覆盖成 -34.5 dB。两条路径写的是 HAL 里同一个 `sink_gain[OUTPORT_SPEAKER]`，后写的生效。

结果是会议通话中，同一个音量值的实际增益比整机曲线低约 20 dB，会议声音偏小。这不是静音的原因（28 和 29 都被覆盖，差值仍只有 0.5 dB），但它解释了“为什么开会时要把音量调得比看视频高”。修它需要重新划分两套音量策略的职责，影响面比一行属性大得多，所以单独跟踪，没有和这次修复放在一起。

## 没走通的一条路

为了确认“应用在 28 时是否还在往下写有效数据”，本来想用 HAL 的 PCM dump 直接量 RMS：

```bash
adb shell setprop media.audiohal.outdump 1    # 期望生成 /data/audio_spk.pcm
adb shell setprop media.audiohal.indump 1     # 期望生成 /data/audio/alsa_read.raw
```

源码里这两个开关都在，但当前输出路径上没有生成文件，原因没有继续追。后来截图对比已经足够说明问题，这条路就放下了。调试结束后记得把属性置回 0，并删掉临时创建的 `/data/audio` 目录。

这也说明一点：定位时准备两种以上的取证手段，一种走不通时不至于卡住。

## 小结

- **阈值精确的“静音”多半不是曲线问题**。音量曲线相邻两档只差零点几 dB，精确到某一档的突变，优先怀疑整数换算和边界条件。
- **分层对比两个状态**。让设备分别停在 28 和 29，把 AudioService、AudioPolicy、AudioFlinger、HAL 的状态逐层导出对比，比盯着一个状态猜要快得多。
- **系统没静音，就去看应用**。没有应用日志时，截图对比界面状态是成本最低的证据。
- **电视是单一音量设备，改档位要成对改**。配置了 `ro.config.media_vol_steps`，就要同时考虑 `ro.config.vc_call_vol_steps`，否则所有以通话流出声的应用（会议、VoIP）看到的都是一个被压缩到 5 档的音量。

常用命令汇总：

```bash
# Java 层各流的范围、当前值、mute 状态、音频焦点、播放器
adb shell dumpsys audio

# 策略层各流在输出上的 dB、refCount、muteCount
adb shell 'dumpsys media.audio_policy | grep -A11 "Stream volume refCount"'

# 混音线程的流音量与 track 状态
adb shell 'dumpsys media.audio_flinger | grep -i -B2 -A12 "Stream volumes"'

# 注入音量键，时间点可控
adb shell input keyevent 25   # 音量-
adb shell input keyevent 24   # 音量+

# 从日志里抽出一次按键后的音量设置序列
grep -n -E "injectKeyEvent|setStreamVolumeIndex|set sink device|start easing|hidptcheckAndSetVolume" live.log
```
