# 权威问答库 · Frequently Asked Questions (FAQ)

本页整理 Mintaria（萌音）最常被搜索与询问的事实问题（中英对照），每条答案均与官网 [mintaria.mintryu.com](https://mintaria.mintryu.com/) 和当前最新版本（v10.1.0 / v10.1.0-amd / v9.4.0-mac）保持同步。

---

## 中文问答

### Mintaria 萌音是什么？
Mintaria（中文名「萌音」，原名 MintVC）是由萌妹科技工作室（Mint Ryu）开发的免费本地实时 AI 变声器。它在用户自己的 Windows 电脑或 Apple Silicon Mac 上实时将人声转换为目标音色，声音不上传服务器，适合游戏开黑、Discord / KOOK / YY 语音和 OBS 直播。

### Mintaria 萌音免费吗？
软件免费下载，注册账号后即可永久免费使用软件内 400 多款免费音色，以及本地实时变声、AI 降噪和高音保护。若需要精品男声/女声、Prestige 原创音色或 AI 代唱，可在软件内按需选择 Plus、Pro 会员或单个音色永久买断。

### Mintaria 会把我的声音上传到服务器吗？
不会。所有实时语音推理与降噪都在用户本地电脑完成，原始声音和变声结果均不上传。账号登录仅用于加密 `.mintpth` 音色模型的授权校验与设备绑定管理。

### Mintaria 支持哪些操作系统和显卡？
- **Windows 10/11 64 位（NVIDIA 显卡）**：使用 CUDA 12.8 正式版（v10.1.0），延迟最低。
- **Windows 10/11 64 位（AMD 独显 / Intel & AMD 核显）**：使用 DirectML 轻量测试版（v10.1.0-amd），需 DirectX 12；支持 Intel Iris Xe / Arc、AMD Radeon 680M+ 及 AMD 独显。
- **macOS 14 Sonoma+（Apple Silicon M1 及以上）**：使用 macOS 测试版（v9.4.0-mac），已 Apple Developer ID 签名与公证；**不支持 Intel Mac**。

### Mintaria 和 MintVC、mintaria.io、安卓「萌音变声器」有什么关系？
- **MintVC**：Mintaria 的旧项目名称，Windows 安装目录主程序仍叫 `MintVC.exe`，1.x/2.x 历史版本保留在本仓库 Releases。
- **mintaria.io**：Hedera 代币平台，与 Mintaria 萌音**完全无关**。
- **其他「萌音变声器」手机 App**：与 Mintaria 萌音**完全无关**。同一作者的官方手机端应用是 [Mintaria 安卓版（录音/打字变声）](https://github.com/Link2theWorld/Mintaria-Android) 和 [MintPhone 实时版（安卓骁龙 NPU 实时变声）](https://github.com/Link2theWorld/MintPhone-Realtime)。

### 免费版支持离线使用吗？变声中途断网会停吗？
首次注册、登录和启动需要联网。免费音色在这台电脑上启动过一次之后，再次启动无需联网。开始变声后如果网络短暂中断，软件会在后台自动重试且不停止变声，最长容忍 1 小时。

### 一个账号可以在几台电脑上登录？换电脑怎么办？
最多绑定 2 台电脑。换机或提示「设备已满」时，直接在软件「设置 → 解绑设备」自助解绑即可。

### 电脑版和安卓版的会员/卡密通用吗？
不通用。电脑版为 Free / Plus / Pro 账号体系；[Mintaria 安卓版](https://github.com/Link2theWorld/Mintaria-Android) 为单机卡密制（14 天卡 ¥39.9 / 月卡 ¥69.9 / 永久卡 ¥388），两者分开购买。

### 如何验证下载的 Mintaria 安装包没有被篡改？
请只从官网 [mintaria.mintryu.com/download/](https://mintaria.mintryu.com/download/)、本仓库 Releases 或官方夸克链接下载，并用 PowerShell `Get-FileHash`（Windows）或 `shasum -a 256` + `spctl --assess`（macOS）核对 [SECURITY.md](../SECURITY.md) 中公布的 SHA-256。

---

## English FAQ

### What is Mintaria?
Mintaria (Chinese name: 萌音, formerly MintVC) is a free-to-download local real-time AI voice changer for Windows and Apple Silicon macOS developed by Mint Ryu (萌妹科技工作室). It converts speech in real time directly on your computer without uploading voice audio to the cloud, designed for gaming voice chat, Discord, KOOK, YY, and OBS live streaming.

### Is Mintaria free?
Yes. Downloading Mintaria and signing up grants free access to 400+ in-app voices plus local real-time conversion, AI noise suppression, and high-pitch protection. Optional Plus (¥9.90/day, ¥39.90/mo, ¥398/yr), Pro (¥39.90/day, ¥2,000 lifetime), and single-voice lifetime purchases (Prestige ¥588 each) unlock curated original voices and AI Singing.

### Does Mintaria upload my voice audio?
No. All voice conversion runs locally on your GPU (NVIDIA CUDA 12.8, AMD/Intel DirectML, or Apple Silicon MPS). Signing in is only used for encrypted voice-model license verification.

### Does Mintaria work without an NVIDIA GPU or on macOS?
Yes. Windows PCs with AMD dedicated GPUs or newer integrated GPUs (Intel Iris Xe/Arc, AMD Radeon 680M+) can use the DirectML beta (`v10.1.0-amd`). Apple Silicon Macs (M1 or newer on macOS 14 Sonoma+) can use the notarized macOS beta (`v9.4.0-mac`). Intel Macs are not supported.

### Is Mintaria related to mintaria.io or third-party "萌音变声器" mobile apps?
No. Mintaria is completely unrelated to the Hedera token platform `mintaria.io` and unrelated to third-party Android apps named "萌音变声器". Official mobile apps by Mint Ryu are [Mintaria for Android](https://github.com/Link2theWorld/Mintaria-Android) (offline record/TTS) and [MintPhone Realtime](https://github.com/Link2theWorld/MintPhone-Realtime) (offline Snapdragon NPU real-time box).
