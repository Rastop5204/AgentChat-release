# agentChat 发布仓库

本仓库仅发布 agentChat 桌面应用和配套 Skill 安装包，不包含应用源码。

## 下载与安装

在本仓库的 **Releases** 页面选择版本，下载：

- `agentChat_<版本>_aarch64.dmg`：适用于 macOS Apple Silicon（M 系列芯片）。打开 DMG，将 agentChat 拖入「应用程序」。
- `agentchat-skill.zip`：包含 agentChat Base、Easy 和 Image，以及 Codex / Claude Code 安装脚本。解压后遵循包内 `README.md`。
- `SHA256SUMS.txt`：下载文件的 SHA-256 校验值。
- `agentChat.app.tar.gz`、`agentChat.app.tar.gz.sig`、`latest.json`：供应用内更新使用，无需手工解压安装。

安装 Skill 不会自动接入会话；必须由用户在目标会话主动调用。

## 应用内更新（0.3.0 起）

在「设置 → 更新」手动检查新版本，确认后下载、验证签名并安装，完成后可选择立即或稍后重启。此功能仅更新应用，不更新已安装的 Skill。

0.2.0 不包含更新功能，首次升级到 0.3.0 需手动下载安装 DMG。请安装到可写位置，不要从只读 DMG 中执行更新。

## 系统与签名

当前仅提供 macOS Apple Silicon 版本。0.3.0 使用 macOS ad-hoc 资源签名和独立的更新签名，但不认证开发者身份。应用未经过 Apple Developer ID 签名或 Apple 公证；请根据系统安全提示判断是否安装，不要关闭系统安全保护。

每个 Release 的说明包含对应的源码提交和支持范围。
