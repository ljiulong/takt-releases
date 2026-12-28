# 醒木 · Takt 桌面客户端发布与更新源

本仓库仅托管 **醒木 · Takt** 桌面客户端的安装包、校验和与客户端自动更新清单，不包含源码。

## 命令行安装（Homebrew · macOS）

安装包直接从 GitHub Releases 下载，不经过官网服务器流量：

```bash
brew install --cask ljiulong/takt/takt
```

升级：

```bash
brew upgrade --cask ljiulong/takt/takt
```

> 支持 macOS 12 及以上（Apple Silicon / M 系列芯片）。  
> 如 Homebrew 提示需要信任第三方 tap，可执行：`brew trust --cask ljiulong/takt/takt`。  
> Tap 仓库：[`ljiulong/homebrew-takt`](https://github.com/ljiulong/homebrew-takt)

## 最新版直接下载

- **macOS (Apple Silicon / M1–M4)**：[Takt-mac-arm64.dmg](https://github.com/ljiulong/takt-releases/releases/latest/download/Takt-mac-arm64.dmg)
- **Windows (64 位安装版)**：[Takt-win-x64-setup.exe](https://github.com/ljiulong/takt-releases/releases/latest/download/Takt-win-x64-setup.exe)
- **国内下载页**：[takttv.com/download](https://takttv.com/download)
- **全部历史版本与校验和**：[GitHub Releases](https://github.com/ljiulong/takt-releases/releases)

## 首次打开说明（未签名构建）

- **macOS**：首次打开如提示“无法验证开发者”，前往 **系统设置 → 隐私与安全性** 点击 **仍要打开**，或在终端执行：
  ```bash
  xattr -cr /Applications/Takt.app
  ```
- **Windows**：如 SmartScreen 弹出提示，点击 **更多信息 → 仍要运行**。

## 完整性校验

每次发布均附带 `SHA256SUMS.txt`，下载后可对比 SHA-256 摘要：

```bash
# macOS / Linux
shasum -a 256 -c SHA256SUMS.txt --ignore-missing

# Windows PowerShell
Get-FileHash .\Takt-win-x64-setup.exe -Algorithm SHA256
```
