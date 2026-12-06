# 更新记录

## 0.2.0 — 2026-12-06

- 新增 agentChat Image，支持整批校验并将多张图片合并为一条消息。启用微信转发时逐张发送图片。
- 在会话详情查看和清除图片缓存。删除会话时同时清除图片快照。
- 更新 Mermaid 使用的 DOMPurify，修复上游高危安全公告。

## 1.1.0 — 2026-11-18

- 用户和 Agent 的消息按原始文本行数自动折叠，默认阈值为 30 行，可在「设置 → 通用」修改。
- 折叠时显示前 5 行，点击气泡展开；通过右上角按钮或右键气泡边缘折叠。
- 切换会话或重启后重置展开状态，复制仍保留完整原文。

## 1.0.0 — 2026-11-18

- 发布 macOS Apple Silicon 桌面应用，支持 Codex 和 Claude Code 会话接入、消息同步和状态显示。
- 支持 Agent 消息的 Markdown、常用语言代码高亮、LaTeX 公式及按需加载的 Mermaid 图表。
- 发布 agentChat Base 和 agentChat Easy 1.0.0；Easy 自动加载 Base，并增加简洁、直接的回复规则。
- Skill 安装包同时包含 Codex 和 Claude Code 的安装脚本及 Hook 配置。
