# 硬件要求与三端版本选型矩阵

Mintaria 目前提供 **3 个桌面发行分支**，全部在用户本机执行实时 AI 推理（不上传语音）。请根据操作系统与显卡选择唯一对应版本。

---

## 一眼选对版本

| 维度 | Windows NVIDIA 正式版（v9.2.0） | Windows 轻量测试版（v9.2.0-amd） | macOS Apple 芯片测试版（v9.2.0-mac） |
| --- | --- | --- | --- |
| **当前状态** | 正式版（稳定推荐） | 测试版（Pre-release） | 测试版（Pre-release，已公证） |
| **发布日期** | 2026-12-21 | 2026-12-21 | 2026-12-23 |
| **系统要求** | Windows 10 / 11 64 位 | Windows 10 / 11 64 位 + DirectX 12 | macOS 14 Sonoma 及以上（仅 Apple Silicon M1+） |
| **显卡 / 芯片** | NVIDIA 独立显卡 | AMD 独立显卡；较新核显（Intel Iris Xe / Arc、AMD Radeon 680M+） | Apple M1 / M2 / M3 / M4 系列（**不支持 Intel Mac**） |
| **推理后端** | CUDA 12.8 | DirectML | Apple Silicon GPU（MPS，默认处理块 200ms） |
| **安装包大小** | 3,143,291,610 字节（约 2.93 GiB） | 1,271,259,342 字节（约 1.18 GiB） | 1,434,891,735 字节（约 1.34 GiB） |
| **延迟表现** | 最低（推荐开黑与实时直播） | 高于 NVIDIA 版；弱核显自动低配模式约 0.8 秒 | 测试中，随型号与负载不同有所差异 |
| **AI 降噪** | Mintaria 自研 AI 降噪（8.1+） | Mintaria 自研 AI 降噪（8.1+） | RNNoise（暂未同步自研新降噪） |
| **AI 代唱** | 支持（Plus 及以上） | 支持（Plus 及以上） | 暂不支持 |
| **自动锁帧 / 后台让路** | 支持 | 支持 | 暂不支持 |
| **虚拟声卡** | 随附 VB-CABLE 一键安装 | 随附 VB-CABLE 一键安装 | 需另装 BlackHole 2ch（设置向导自动识别） |
| **全局快捷键** | 支持自定义（含回原声、按住出声） | 支持自定义 | 固定 `⌃⌥F9`（开/停）与 `⌃⌥F10`（静音，需加 fn） |
| **升级方式** | v9.2.0 仅完整包，装到新空目录 | v9.2.0 仅完整包，装到新空目录（勿覆盖 N 卡版） | 下载新版 DMG，退出旧版后拖入「应用程序」替换 |
| **代码签名** | 核对官方 SHA-256 | 未经代码签名，先核对 SHA-256 再过 SmartScreen | 已 Apple Developer ID 签名并经 Apple 公证 |

---

## Windows 轻量版（AMD / Intel 显卡）v9.2.0 关键机制

- **双显卡优先独显（9.1.2+）**：当电脑同时拥有核显和 AMD/Intel 独立显卡时（如 RX 6900 XT 配带核显 CPU），自动优先使用独立显卡。
- **核显自动分级减负（9.2.0 新增）**：用核显变声如果持续卡顿，软件会自动分三步减轻负担，尽量不断声且无需手动调设置：
  1. 先关闭「音质增强」；
  2. 再精简语音分析；
  3. 最后切换到更稳的「低配模式」（声音慢约 0.8 秒）。
- **低配模式保留「男转女增强」（9.2.0 新增）**：进入低配模式或自动减负后，「男转女增强」选项依然可用，不再变灰。

---

## 官方完整校验值（SHA-256）

### 1. Windows NVIDIA 正式版（v9.2.0）

- 夸克网盘文件名：`萌音安装包-9.2.0.exe`（[夸克下载](https://pan.quark.cn/s/f1bdf8825283)）
- GitHub 分卷合并文件名：`Mintaria Setup.exe`（[GitHub v9.2.0](https://github.com/Link2theWorld/Mintaria/releases/tag/v9.2.0)，6 分卷 `Mintaria.Setup.exe.001`–`.006` + `Merge-Mintaria-Setup.cmd`）
- 官网直链与渠道汇总：[mintaria.mintryu.com/download/](https://mintaria.mintryu.com/download/)
- 精确大小：`3,143,291,610` 字节
- SHA-256：`45a689078306200f5eb7abc6a3ad8cd5cc289dc65d84d66c9caf1a7d1a9a9d0c`

### 2. Windows AMD / Intel 轻量测试版（v9.2.0-amd）

- 夸克网盘文件名：`萌音安装包-AMD版-9.2.0.exe`（[夸克下载](https://pan.quark.cn/s/302791ee9570)）
- GitHub 分卷合并文件名：`Mintaria-AMD-Setup.exe`（[GitHub v9.2.0-amd](https://github.com/Link2theWorld/Mintaria/releases/tag/v9.2.0-amd)，3 分卷 `Mintaria-AMD-Setup.exe.001`–`.003` + `Merge-Mintaria-AMD-Setup.cmd`）
- 精确大小：`1,271,259,342` 字节
- SHA-256：`f6683c6e27d0e224f783abf0f9c8e29467cfde187a2ff96edb7bdabe99050c2a`

### 3. macOS Apple Silicon 测试版（v9.2.0-mac）

- 文件名：`Mintaria-9.2.0-macOS-arm64.dmg`（[GitHub v9.2.0-mac](https://github.com/Link2theWorld/Mintaria/releases/tag/v9.2.0-mac) · [夸克下载](https://pan.quark.cn/s/7c8dc0356bd2)）
- 精确大小：`1,434,891,735` 字节
- SHA-256：`d2ac3e1b15aa9894a4c9eca048517853b064e33968909b5f39a7b8b8fc551caa`

> 提示：同一版本的夸克完整包与 GitHub 分卷合并生成的安装包是**完全相同的二进制文件**，SHA-256 逐字节一致。无需额外安装 Python、CUDA 工具包或 PyTorch。
