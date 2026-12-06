# agentChat 发布仓库

本仓库仅发布 agentChat 桌面应用和配套 Skill 安装包，不包含应用源码。

## 下载与安装

在本仓库的 **Releases** 页面选择版本，下载：

- `agentChat_<版本>_aarch64.dmg`：适用于 macOS Apple Silicon（M 系列芯片）。打开 DMG，将 agentChat 拖入「应用程序」。
- `agentchat-skill.zip`：包含 agentChat Base、Easy 和 Image，以及 Codex / Claude Code 安装脚本。解压后遵循包内 `README.md`。
- `SHA256SUMS.txt`：下载文件的 SHA-256 校验值。

安装 Skill 不会自动接入会话；必须由用户在目标会话主动调用。

## 系统与签名

当前仅提供 macOS Apple Silicon 版本。应用未经过 Apple Developer ID 签名或 Apple 公证；请根据系统安全提示判断是否安装，不要关闭系统安全保护。

每个 Release 的说明包含对应的源码提交和支持范围。
