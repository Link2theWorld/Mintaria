# 硬件要求与三端版本选型矩阵

Mintaria 目前提供 **3 个桌面发行分支**，全部在用户本机执行实时 AI 推理（不上传语音）。请根据操作系统与显卡选择唯一对应版本。

---

## 一眼选对版本

| 维度 | Windows NVIDIA 正式版（v10.1.0） | Windows 轻量测试版（v10.1.0-amd） | macOS Apple 芯片测试版（v9.4.0-mac） |
| --- | --- | --- | --- |
| **当前状态** | 正式版（稳定推荐） | 测试版（Pre-release） | 测试版（Pre-release，已公证） |
| **发布日期** | 2027-01-01 | 2027-01-01 | 2026-12-26 |
| **系统要求** | Windows 10 / 11 64 位 | Windows 10 / 11 64 位 + DirectX 12 | macOS 14 Sonoma 及以上（仅 Apple Silicon M1+） |
| **显卡 / 芯片** | NVIDIA 独立显卡 | AMD 独立显卡；较新核显（Intel Iris Xe / Arc、AMD Radeon 680M+） | Apple M1 / M2 / M3 / M4 系列（**不支持 Intel Mac**） |
| **推理后端** | CUDA 12.8 | DirectML | Apple Silicon GPU（MPS，默认处理块 200ms） |
| **安装包大小** | 3,185,969,056 字节（约 2.97 GiB） | 473,870,426 字节（约 452 MiB） | 1,434,797,429 字节（约 1.34 GiB） |
| **延迟表现** | 最低（推荐开黑与实时直播） | 高于 NVIDIA 版；弱核显自动低配模式约 0.8 秒 | 测试中，随型号与负载不同有所差异 |
| **AI 降噪** | Mintaria 自研 AI 降噪（8.1+） | Mintaria 自研 AI 降噪（8.1+） | RNNoise（暂未同步自研新降噪） |
| **AI 代唱** | 支持（Plus 及以上） | 没有，需要请继续用 [v9.2.0-amd](https://github.com/Link2theWorld/Mintaria/releases/tag/v9.2.0-amd) | 暂不支持 |
| **自动锁帧 / 后台让路** | 支持 | 支持 | 暂不支持 |
| **虚拟声卡** | 随附 VB-CABLE 一键安装 | 随附 VB-CABLE 一键安装 | 需另装 BlackHole 2ch（设置向导自动识别） |
| **全局快捷键** | 支持自定义（含回原声、按住出声） | 支持自定义 | 固定 `⌃⌥F9`（开/停）与 `⌃⌥F10`（静音，需加 fn） |
| **升级方式** | v10.1.0 仅完整包，装到新空目录 | 没有软件内更新，下载完整包装到新空目录（勿覆盖旧版或 N 卡版） | 下载新版 DMG，退出旧版后拖入「应用程序」替换 |
| **代码签名** | 核对官方 SHA-256 | 未经代码签名，先核对 SHA-256 再过 SmartScreen | 已 Apple Developer ID 签名并经 Apple 公证 |

---

## Windows 轻量版（AMD / Intel 显卡）v10.1.0 关键机制

- **双显卡优先独显（9.1.2+）**：当电脑同时拥有核显和 AMD/Intel 独立显卡时（如 RX 6900 XT 配带核显 CPU），自动优先使用独立显卡。
- **全新变声引擎（9.3.0 起）**：专门给没有 N 卡的电脑写的，安装包从 1.18 GiB 缩小到约 452 MiB。
- **首次测速（9.3.0 起）**：第一次点「开始变声」会给显卡测一次速，自动挑最快的算法，大约半分钟，慢的电脑可能要一分多钟；以后每次开始只要几秒。
- **自动选更稳的方式**：电脑跟不上时自动换到「低配模式」（声音慢约 0.8 秒）；核显太慢，或者变声途中被游戏等程序占住、忙不过来时，自动改用处理器变声（9.4.1 起）；引擎中途出错会自己重启。
- **低配模式也能用「男转女增强」**。
- **这一版没有「AI 代唱」**，需要这个功能请继续用 [v9.2.0-amd](https://github.com/Link2theWorld/Mintaria/releases/tag/v9.2.0-amd)；登录、设置和导入过的音色两个版本共用，打开新版前请先完全退出旧版。

---

## 官方完整校验值（SHA-256）

### 1. Windows NVIDIA 正式版（v10.1.0）

- 夸克网盘文件名：`萌音安装包-10.1.0.exe`（[夸克下载](https://pan.quark.cn/s/12b2bc491678)）
- GitHub 分卷合并文件名：`Mintaria Setup.exe`（[GitHub v10.1.0](https://github.com/Link2theWorld/Mintaria/releases/tag/v10.1.0)，7 分卷 `Mintaria.Setup.exe.001`–`.007` + `Merge-Mintaria-Setup.cmd`）
- 官网直链与渠道汇总：[mintaria.mintryu.com/download/](https://mintaria.mintryu.com/download/)
- 精确大小：`3,185,969,056` 字节
- SHA-256：`6e42a6807c36f00fbe2a6b1e88ef8443d36bbf2844382deee7664da02ed3f04b`

### 2. Windows AMD / Intel 轻量测试版（v10.1.0-amd）

- 夸克网盘文件名：`萌音安装包-AMD版-10.1.0.exe`（[夸克下载](https://pan.quark.cn/s/3499235193f0)）
- GitHub 文件名：`Mintaria-AMD-Setup.exe`（[GitHub v10.1.0-amd](https://github.com/Link2theWorld/Mintaria/releases/tag/v10.1.0-amd)，单个安装包，不用合并分卷）
- 精确大小：`473,870,426` 字节
- SHA-256：`62a3a1d399f4718e8c5ecc0c9ec24adbb1d76741f423f39da3325ec848c4c6ed`

### 3. macOS Apple Silicon 测试版（v9.4.0-mac）

- 文件名：`Mintaria-9.4.0-macOS-arm64.dmg`（[GitHub v9.4.0-mac](https://github.com/Link2theWorld/Mintaria/releases/tag/v9.4.0-mac) · [夸克下载](https://pan.quark.cn/s/7c8dc0356bd2)）
- 精确大小：`1,434,797,429` 字节
- SHA-256：`f2408d4115a3b16e61e8710476fd6dbfd8a26b58c2e2eae5cca8a290dbd15806`

> 提示：同一版本的夸克完整包与 GitHub 上的安装包（N 卡版为分卷合并后）是**完全相同的二进制文件**，SHA-256 逐字节一致。无需额外安装 Python、CUDA 工具包或 PyTorch。
