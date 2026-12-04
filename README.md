# CPX² Music Core

CPX² Music Core 是一款为 Apple 芯片 Mac 打造的音乐播放器。用一个窗口播放本地和 NAS 曲库、控制 Apple Music 与 QQ 音乐，并把声音送到 USB 解码器或网络播放器。由 **CPX² Audio Studio** 制作。

[下载最新版](https://github.com/wocaishipc-glitch/CPX2-Music-Core/releases/latest) · [版本记录](https://github.com/wocaishipc-glitch/CPX2-Music-Core/releases) · [反馈问题](https://github.com/wocaishipc-glitch/CPX2-Music-Core/issues)

## 主要功能

- **曲库**　添加本地、移动硬盘与已挂载的 NAS 文件夹，支持 CUE 分轨、搜索、收藏和歌单。
- **播放与输出**　在一处控制本地播放、Apple Music 和 QQ 音乐。可选本机、USB 独占、UPnP 或兼容接收器的 RAAT 直连。
- **歌词与整理**　同步歌词、外文翻译、迷你播放器，以及可先核对结果再保存的 AI 曲库整理。

## RAAT 直连

本地音乐由 Music Core 解码成双声道 PCM，再经局域网发送到兼容的 RAAT 接收器。1.52 起，Music Core 可发现不同品牌的 RAAT 设备，在核对设备信息后显示品牌、型号和 IP。已在 **FiiO SR11** 实机验证。其他型号需试听确认，兼容性取决于接收器固件是否接受 CPX² 播放模块并支持对应的 PCM 输出。要求指定签名的设备可以尝试自身支持的 UPnP 模式。

1. 让 Mac 和接收器接入同一局域网，打开设备的 Roon／RAAT 模式。飞傲 SR11 请选「ROON」。Music Core 在 Mac 上发起直连，无需另装 Roon Server。
2. 点击播放器底栏的「RAAT」。已选过设备时，会直接切换到记住的接收器。首次使用会自动扫描，只找到一台时会直接选中。也可以在「输出与中转 → 播放输出」重新扫描或手动填入设备 IPv4 地址。
3. 点击底栏的 ⓘ 查看「信号路径」，核对实际输出的采样率、位深及接收端缓冲和帧计数。排查连接时，可在「工具 → 诊断日志」查看和导出记录。

## 实时中转

- **在 Music Core 里听在线音乐**　连接已安装的 Apple Music「音乐」App 或 QQ 音乐后，用 Music Core 的播放键控制当前来源。输出选「RAAT」或「UPnP」时，会自动启动中转，把原生 App 播放后的 PCM 发到已选接收器。切换输出时会尝试接续当前曲目，听感上可能有短暂停顿。在线来源的实际输出规格可在 ⓘ 中查看，是否经过重采样取决于来源和输出链路。
- **在其他 App 里直接播放**　打开「输出与中转 → 外部应用中转」，可以跟随当前 Mac 输出设备，也可以推送到支持实时音频流的 UPnP 接收器。单路格式确认后，会在设备支持的范围内对齐采样率和位深。格式未知时，跟随模式保持当前输出设置。有两路或以上同时播放时，使用 48 kHz 混合输出，位深以设备实际支持为准。
- **接收器与权限**　SR11 使用 RAAT 时选「ROON」，使用 UPnP 时选「DLNA」。初次使用网络输出和音频中转时，按 macOS 提示授权本地网络和系统音频录制。部分 UPnP 设备仅支持播放完整文件，实时中转需要接收器支持实时 HTTP 音频。

## 下载与安装

需要 **Apple 芯片 Mac · macOS 15 或更新版本**。在 [Releases](https://github.com/wocaishipc-glitch/CPX2-Music-Core/releases/latest) 的 **Assets** 下载 `CPX2-Music-Core-*.zip`，解压后把 App 拖到「应用程序」。应用由 CPX² Audio Studio 自签名，详细步骤见压缩包内的《使用说明》。

提交问题时，请附上 macOS 版本、Music Core 版本、接收器型号与固件版本，以及所用的音频格式和复现步骤。
