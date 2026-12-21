# Studio 桌面客户端发布与更新源

本仓库仅托管 **Studio** 桌面客户端的安装包、校验和与客户端自动更新清单，不包含源码。

## 最新版直接下载

- **macOS (Apple Silicon / M1–M4)**：[Studio-mac-arm64.dmg](https://github.com/ljiulong/team-studio-releases/releases/latest/download/Studio-mac-arm64.dmg)
- **Windows (64 位安装版)**：[Studio-win-x64-setup.exe](https://github.com/ljiulong/team-studio-releases/releases/latest/download/Studio-win-x64-setup.exe)
- **全部历史版本与校验和**：[GitHub Releases](https://github.com/ljiulong/team-studio-releases/releases)

## 首次打开说明（未签名构建）

- **macOS**：首次打开如提示“无法验证开发者”，前往 **系统设置 → 隐私与安全性** 点击 **仍要打开**（或在终端执行 `xattr -dr com.apple.quarantine /Applications/Studio.app`）。
- **Windows**：如 SmartScreen 弹出提示，点击 **更多信息 → 仍要运行**。

## 完整性校验

每次发布均附带 `SHA256SUMS.txt`，下载后可对比 SHA-256 摘要：

```bash
# macOS / Linux
shasum -a 256 -c SHA256SUMS.txt --ignore-missing

# Windows PowerShell
Get-FileHash .\Studio-win-x64-setup.exe -Algorithm SHA256
```
