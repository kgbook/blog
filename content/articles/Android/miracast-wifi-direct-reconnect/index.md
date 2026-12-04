+++
title = "为什么反复投屏后偶尔连不上？一次 Miracast 重连排查"
description = "从 Windows 11 多轮投屏后偶发重连失败出发，讲清设备发现、Wi-Fi Direct 组复用，以及 Android 8.0 的缓存刷新如何误删配对凭据。"
date = 2026-12-04
path = "2026/12/04/miracast-wifi-direct-reconnect"

[taxonomies]
categories = ["Android"]
tags = ["Android TV", "Miracast", "Wi-Fi Direct", "故障排查"]
+++

Windows 11 按下 Win+K，能搜到一台运行 XShare 的 Android 8.0 电视。连续做几轮投屏、正常断开、再连接，前几轮都能出画面，某一轮却会卡在连接阶段。失败出现在哪一轮会变。重开电脑的 Wi-Fi 偶尔能恢复，反复投屏后仍可能碰到问题。

有一次连续投屏成功十轮，第十一轮在无线安全握手时失败。另一次失败更早，抓包显示电视拒绝了复用旧无线组的邀请。回查前一轮日志发现，**那一轮明明播放成功，电视系统却在刚连上时就把下次复用要用的配对记录删了。** 这条线索把修复位置指向了电视固件。

<!-- more -->

## Win+K 列表里的电视，离出画面还有几步？

Win+K 里出现电视名称，至少说明 Windows 拿到了设备的发现信息。要在电视上看到画面，两台设备还要建立一条能传数据的连接。在这次现场，两端使用的是 Miracast 的 Wi-Fi Direct 直连方式。Windows 担任**组主**（Group Owner，简称 GO），它在这条连接里承担类似无线接入点的职责，电视作为客户端加入。Wi-Fi Direct 可以让设备在无需共同接入一个路由器的情况下直接通信。 [Android Wi-Fi Direct 指南](https://developer.android.com/develop/connectivity/wifi/wifi-direct)

```mermaid
flowchart TD
    A["发现设备<br/>Win+K 显示电视名称"] --> B["建立 Wi-Fi Direct 组<br/>协商新组或邀请复用旧组"]
    B --> C["完成 WPA 握手<br/>确认密钥并启用链路保护"]
    C --> D["建立投屏会话<br/>RTSP 协商，RTP 传送音视频"]
```

**新组**需要协商组主并配对。在这次现场，新组通过 WPS 交换连接所需的凭据，随后用 WPA 四次握手确认双方掌握匹配的密钥。**持久组**允许系统留下配对记录，断开后无线组可以消失，记录仍可供下轮使用。发送端再次投屏时，可以先发一条邀请，请对端用双方之前保存的记录重建同一个组。接受邀请后，设备仍要完成 WPA 握手。 [Android 的持久组邀请处理](https://android.googlesource.com/platform/external/wpa_supplicant_8/+/oreo-release/wpa_supplicant/p2p_supplicant.c#2923)

无线连接可用后，XShare 才接手这轮投屏。RTSP 负责协商和控制播放，RTP 负责运送媒体数据。现场的 `PLAY 200` 表示 Windows 同意开始传输，再结合收到 RTP 和播放器进入播放状态，才能确认这轮投屏确实走通了。 [RTSP 协议说明](https://www.rfc-editor.org/rfc/rfc2326.html#section-10.5)

## 为什么多轮都能播，某一轮却连不上？

### 电视日志显示，配对记录在成功播放前就被删了

电视整机的 Android 日志里，`wpa_supplicant` 记录底层无线连接，`WifiP2pService` 记录 Android 框架操作，`XShareWifiDirect` 和 `Miracast` 记录应用接手和播放。下面从同一轮摘出关键行，省略进程号和无关字段，组名和设备地址用方括号代称。

```text
19:16:10.985 wpa_supplicant    Registering network to hidl control: 1
19:16:13.108 wpa_supplicant    P2P-GROUP-STARTED p2p0 client ssid="[组 A]" freq=2412 [PERSISTENT]
19:16:13.148 WifiP2pService    called onDeleteGroup() netId=1
19:16:13.148 wpa_supplicant    Deregistering network from hidl control: 1
19:16:13.157 wpa_supplicant    Configuration file '[配置文件]' written successfully
19:16:13.286 XShareWifiDirect  P2P source accepted interface=p2p0
19:16:16.279 Miracast          wfd rtsp -> PLAY [播放地址] cseq=3
19:16:16.309 Miracast          wfd rtsp <- 200 cseq=3 body=[]
19:16:23.543 wpa_supplicant    P2P-GROUP-REMOVED p2p0 client reason=REQUESTED
```

`netId=1` 是电视给条目分配的本地编号。在删掉它之前，系统刷新组列表时读到的条目 `1` 对应本轮 SSID（无线组名称）「组 A」。**成组后约 40 毫秒，框架就发起了删除。** 底层随即注销同一编号并写回配置。此时 XShare 尚未接手，用户也还没有断开。

再打开电视网络接口的抓包，把 TCP 端口 `7236` 解码为 RTSP，筛选 `tcp.stream == 18 && rtsp`。帧 `12266` 是电视发出的 `PLAY`，帧 `12296` 是 Windows 返回的 `200 OK`。按同一 TCP 流、相反收发方向和相同的请求序号 `CSeq: 3` 配对，可以确认 Windows 批准了播放。这轮已经建立的无线连接继续工作，删掉的是以后用来重建这个组的记录。

### 空口抓包显示，Windows 下次确实想用回这个组

这里用旁路网卡抓 802.11 管理帧，才能看到建网前的无线邀请。用 Wireshark 的显示过滤器筛出 P2P 邀请请求（子类型 `3`）和响应（子类型 `4`）。

```text
wifi_p2p.public_action.subtype == 3 || wifi_p2p.public_action.subtype == 4
```

| 空口帧号 | 抓包电脑时间 | 方向与报文 | Dialog Token | 关键字段 |
| --- | --- | --- | --- | --- |
| `2953` | 19:16:45.121557 | Windows → 电视，Invitation Request | `45` | `Invitation Flags = 0x01`，请求复用持久组。Group ID 指向原组主和「组 A」。 |
| `2954` | 19:16:45.128851 | 电视 → Windows，Invitation Response | `45` | `Status = 8`，未知组。 |

在 Wireshark 展开这两帧的 Wi-Fi P2P 字段，用相反的收发方向和相同的 **Dialog Token**（这次对话的编号）把请求与响应配成一对。然后把请求中的 **Group ID**（组主设备地址和 SSID）与上一轮日志里的组主和 SSID 对照。这样就能确认 Windows 请求的是刚刚播过的组。空口报文使用 Group ID，电视日志中的 `netId=1` 只在电视本地有意义。

两处时间采用不同的设备时钟。同一条邀请在旁路是 `19:16:45.121557`，电视收到时记作 `19:16:27.464`，本轮相差约 17.7 秒。电视端的日志也给出了拒绝理由。

```text
19:16:27.464 wpa_supplicant  P2P: Received Invitation Request from [Windows] (freq=2412)
19:16:27.468 wpa_supplicant  P2P: Invitation from [Windows] requested reinvocation of an unknown group
19:16:27.524 wpa_supplicant  P2P: Invitation from peer [Windows] was rejected (status 8)
```

这一轮随后还有设备搜索流量。信道 1 的旁路记录没有再看到这对设备进行新组协商，电视也没有记录新组启动。作为对照，电视在稍早的 `19:16:06.188` 也记录过一次状态 `8` 的拒绝。同一台 Windows 随后转入新组协商，`19:16:13.108` 建组成功。**是否继续建新组，决定了这次凭据丢失会表现为恢复成功，还是停在“连接不上”。** 现场能确认两种走法，Windows 在什么条件下选择其中一种仍需发送侧日志。

## 一个缓存回调，为什么会删掉实际凭据？

电视系统有两份相关数据。`wpa_supplicant` 持久保存实际配对记录，Android 框架的 `WifiP2pGroupList` 在内存里缓存组信息。反汇编这台电视的固件，可以看到 `WifiP2pServiceImpl` 处理组启动事件时走的是 `updatePersistentNetworks(NO_RELOAD)`。这条路径会保留旧缓存，再加载底层列表。

缓存里已经有编号 `1`，加载时再次把同一个编号交给 `LruCache.put()`。下面是 AOSP 源码中的相应片段，两行之间省略了缓存大小统计。写入同一个键会替换原对象，随后触发 `entryRemoved()`。 [Android 8.0 的 `LruCache.put()` 实现](https://raw.githubusercontent.com/aosp-mirror/platform_frameworks_base/android-8.0.0_r1/core/java/android/util/LruCache.java#L152)

```java
previous = map.put(key, value);
// ...
if (previous != null) {
    entryRemoved(false, key, previous, value);
}
```

`WifiP2pGroupList` 里处理该回调的两行也很关键。即使本次操作是在替换旧对象，回调仍用旧对象的编号通知删除监听器。 [AOSP 的 `WifiP2pGroupList` 源码](https://android.googlesource.com/platform/frameworks/base/+/0f69536/wifi/java/android/net/wifi/p2p/WifiP2pGroupList.java)

```java
if (mListener != null && !isClearCalled) {
    mListener.onDeleteGroup(oldValue.getNetworkId());
}
```

再往下一层，电视固件中 `onDeleteGroup` 的反汇编有下面这条调用，省略了类名前缀。它把回调收到的编号直接传给底层，接上了日志里的 `onDeleteGroup(1)` 和底层注销记录。

```text
0x0f3c42  invoke-virtual {v0, v4}, WifiP2pNative.removeP2pNetwork:(I)Z
```

**内存中被换下的是旧对象，底层收到的却是“删除编号 1”。** 刚加载进来的新对象还在用这个编号，实际的配对记录就这样被删了。

修复采用了 Android 8.1 已使用的全量刷新方式。下方只展示组启动分支这一处逻辑变化。 [AOSP 组启动时的刷新逻辑](https://android.googlesource.com/platform/frameworks/opt/net/wifi/+/9341b1ef1369ad3ffc5a34c383a0e497a14849db/service/java/com/android/server/wifi/p2p/WifiP2pServiceImpl.java#1955)

```diff
- updatePersistentNetworks(NO_RELOAD);
+ updatePersistentNetworks(RELOAD);
```

这里的 `RELOAD` 指重新加载组列表。它先清空框架的内存缓存，`WifiP2pGroupList.clear()` 在清空期间把 `isClearCalled` 设为 `true`，所以刚才的回调不会通知底层删除。随后重新读取实际保存的配对记录，空缓存中也没有同编号的旧对象可替换。用户显式删除保存的组时，原有删除回调照常执行。

XShare 在 Android 报告成组后才拿到连接并开始 RTSP。上面这轮的 `19:16:13.148` 与 `19:16:13.286` 把两层的边界划了出来。发起删除的是先运行的 Android 系统服务，修复也要落在这段组启动逻辑上。

## 怎样证明改动真的让旧组恢复了？

只看“改完又能投屏”还少一环。Windows 有时会另建新组，完全绕过被删掉的旧组。我们把验收条件定在**同一个组**上，要求先证明记录还在，再证明网络和播放器都使用这次复用的连接。

### 同一个组启动事件，对照两版字节码

我们从测试电视提取 Android Wi-Fi 服务的 DEX 字节码。在这版固件的组启动分支中，`-get0()` 读取 `NO_RELOAD`，`-get1()` 读取 `RELOAD`。下面是同一条指令的修改前后对照，省略了反汇编中的完整类名。变化的是调用目标的编号，随后重新计算 DEX 校验。

```diff
- 0x0f613e  71 00 eb 22 00 00  invoke-static {}, WifiP2pServiceImpl.-get0()
+ 0x0f613e  71 00 ec 22 00 00  invoke-static {}, WifiP2pServiceImpl.-get1()
```

在电视上的独立 Android 运行时进程里，两版都执行实际的组启动处理函数。测试先放入同一编号的旧缓存，再用替身底层服务提供一份已保存的新记录，统计框架发出的删除操作。下面是对照程序的输出。

```text
PASS event=147485 patched=false refresh=1 deletions=1 profilePresent=false
PASS event=147485 patched=true refresh=1 deletions=0 profilePresent=true
PASS explicit deletion
```

这里的 `PASS` 表示程序观察到了各版本预期的行为。原版刷新一次就产生一次误删，修改版同样刷新一次，记录仍保留。显式删除的对照确认了正常的删除入口依旧有效。这个试验覆盖缓存和回调，真实的无线建组由接下来的投屏验证覆盖。

### 从空口邀请一直跟到电视出画面

测试电视临时加载修改版。第一次播放并正常断开后，用 supplicant 的 `list_networks` 查询组列表，仍能看到 `1  [组 B]  [组主地址]  [DISABLED][P2P-PERSISTENT]`。这里的 `DISABLED` 表示这条保存的配置当前未启用，`P2P-PERSISTENT` 表示它仍作为持久组记录存在。组 B 是修改版首轮创建的组。

| 采集位置与帧号 | 看到了什么 | 能确认什么 |
| --- | --- | --- |
| 空口帧 `428` → `429` | 对话 `49`，Windows 邀请复用「组 B」，类型为持久组复用。电视回复 `Status = 0`，双方约定工作信道为 `6`。 | Windows 用回首轮的组，电视接受。 |
| 电视接口帧 `55–58` | EAPOL-Key 消息 `1 → 2 → 3 → 4`，重放计数（Replay Counter）依次为 `0、0、1、1`。 | 复用的连接完成了 WPA 四次握手。 |
| 电视接口帧 `78` → `79` | TCP 流 `3` 中，电视发 `PLAY`，Windows 回 `200 OK`，两帧的 `CSeq` 均为 `3`。 | 投屏控制会话建立。 |

电视日志把这三段串到实际播放。以下时间都来自电视。

```text
19:44:56.786 wpa_supplicant  P2P-GROUP-REMOVED p2p0 client reason=REQUESTED
19:46:05.103 wpa_supplicant  P2P-INVITATION-ACCEPTED sa=[Windows] persistent=1
19:46:06.311 wpa_supplicant  P2P-GROUP-STARTED p2p0 client ssid="[组 B]" freq=2437 [PERSISTENT]
19:46:09.056 Miracast        wfd rtsp -> PLAY [播放地址] cseq=3
19:46:09.067 Miracast        wfd rtsp <- 200 cseq=3 body=[]
19:46:09.077 Miracast        wfd RTP first sequence=41 bytes=1316
19:46:10.265 PlayerSession   stream: state LOADING -> PLAYING generation=3 position-ms=0 duration-ms=-1
```

```mermaid
sequenceDiagram
    participant W as Windows 11
    participant T as Android TV
    W->>T: 邀请复用上次的 Wi-Fi Direct 组
    alt 原版故障轮次
        T-->>W: 状态 8，未知组
        Note over W,T: 本轮未继续协商新组
    else 修改版真机复测
        T-->>W: 状态 0，接受邀请
        Note over W,T: 完成 WPA 四次握手
        T->>W: RTSP PLAY
        W-->>T: RTSP 200，随后发送媒体数据
    end
```

复测中，电视成功复用了原组并开始播放，无需重做 GO 协商或 WPS 配对。试验结束后恢复了电视原版系统。这组证据验证了**凭据误删所致的重连失败**，覆盖一次完整的实机复用。正式固件构建与长时间多轮验收仍待完成。

## 现场还有哪些失败？

连续十轮成功后，`19:11` 的第十一轮走到了另一处。电视日志先报 `WPS-SUCCESS`，几秒后连续丢弃 WPA 握手报文，最后报告成组失败。电视接口抓包的帧 `89668` 和 `89669` 分别是握手消息 `1` 和 `2`。帧 `89832`、`90052` 和 `90250` 都是消息 `3`，本轮没有观察到消息 `4`。

```text
19:11:13.511 wpa_supplicant  p2p0: WPS-SUCCESS
19:11:16.266 wpa_supplicant  p2p0: WPA: Could not verify EAPOL-Key MIC - dropping packet
19:11:17.267 wpa_supplicant  p2p0: WPA: Could not verify EAPOL-Key MIC - dropping packet
19:11:18.284 wpa_supplicant  p2p0: WPA: Could not verify EAPOL-Key MIC - dropping packet
19:11:23.512 wpa_supplicant  P2P-GROUP-FORMATION-FAILURE
```

`MIC` 是用会话密钥计算的消息校验值。上面的日志说明电视在检查 WPA 消息时拒绝了它。本轮走过的步骤比「未知组」更远，现有记录只能确认报文到达电视时校验失败。另两轮还出现了扫不到组（`14:36:02.269 No suitable network found`）、WPS 后补扫被延迟（`18:07:51.558 Delay station mode scan while P2P operation is in progress`）。这些情况各有不同的失败位置。

下次复测可以分别记录**配对记录是否保留、复用邀请是否被接受、无线握手是否完成、电视是否播出画面**。这样，即使同样看到“连接不上”，也能判断这一次停在了哪一步。
