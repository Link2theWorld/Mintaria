# 安全政策与安装包校验 · Security Policy

## 1. 官方下载渠道与防篡改校验

请**仅从以下官方渠道**下载 Mintaria 安装包，切勿运行来路不明的第三方搬运或「破解版」：

- Mintaria 官网下载页：<https://mintaria.mintryu.com/download/>
- GitHub 官方 Releases：<https://github.com/Link2theWorld/Mintaria/releases>
- 官网与本仓库公布的官方夸克网盘链接

### Windows 校验 SHA-256（PowerShell）

下载完整安装包（或运行 `Merge-Mintaria-Setup.cmd` / `Merge-Mintaria-AMD-Setup.cmd` 合并分卷）后，在安装包目录运行：

```powershell
Get-FileHash ".\Mintaria Setup.exe" -Algorithm SHA256
# 轻量版：
Get-FileHash ".\Mintaria-AMD-Setup.exe" -Algorithm SHA256
```

对比输出与本仓库 [README.md](README.md#当前版本下载与-sha-256-校验) 或 Release 中 `*-SHA256SUMS.txt` 的值：

- `v9.2.0`（NVIDIA 正式版）：`45a689078306200f5eb7abc6a3ad8cd5cc289dc65d84d66c9caf1a7d1a9a9d0c`
- `v9.2.0-amd`（AMD/Intel 轻量测试版）：`f6683c6e27d0e224f783abf0f9c8e29467cfde187a2ff96edb7bdabe99050c2a`

> Windows 轻量版与部分历史安装包未经商业代码签名，Windows SmartScreen 可能会提示未知发布者。请**务必先核对 SHA-256 完全一致**，再选择「更多信息 → 仍要运行」。如校验值不一致，请立即删除文件并重新从官方渠道下载。

### macOS 校验 SHA-256 与 Apple 公证（Terminal）

```bash
shasum -a 256 Mintaria-9.2.0-macOS-arm64.dmg
# 安装至 /Applications 后核验 Apple Developer ID 签名与公证：
spctl --assess --verbose=2 /Applications/Mintaria.app
```

- `v9.2.0-mac`（Apple Silicon 测试版）：`d2ac3e1b15aa9894a4c9eca048517853b064e33968909b5f39a7b8b8fc551caa`
- `spctl` 应显示 `source=Notarized Developer ID`。

## 2. 隐私与本地安全边界

- 实时语音转换完全在用户本机执行，原始语音与变声后语音不上传服务器。
- 账号登录仅用于加密音色模型的授权校验与设备绑定管理（每账号最多 2 台设备）。
- 完整隐私政策见 <https://mintaria.mintryu.com/privacy/>。

## 3. 报告安全漏洞 · Reporting a Vulnerability

**请勿在公开 GitHub Issue 中披露安全漏洞、授权绕过细节、账号密码或支付订单号。**

请通过以下任一私密渠道报告：

1. GitHub 私密安全通告：<https://github.com/Link2theWorld/Mintaria/security/advisories/new>
2. 邮件联系安全与开发者邮箱：`i@fand.dev`（或客服邮箱 `me@mintryu.com`）

请在报告中说明：受影响版本号、操作系统与复现步骤。我们会在确认后尽快评估并发布修复版本。
