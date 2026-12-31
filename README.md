# Claude Desk

Claude Desk 是一个面向 Windows 的独立桌面 AI 编程助手，基于 [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness)（MIT）与 Claude Agent SDK 构建，提供类似 Claude Code 的智能体能力，以及更直观、可扩展的桌面图形界面。

> 本仓库只提供项目介绍与编译好的 Windows Release 版本，不包含源代码。

## 下载与运行

1. 打开 [Releases](https://github.com/dabaimi-nice/claude-desk/releases) 页面，下载最新的 `Claude-Desk-*-win-x64.zip`。
2. 解压到任意目录，双击 **`Claude Desk.exe`** 即可运行。
3. 无需单独安装 Node.js、Electron 或 Claude Code，运行环境已打包在 Release 中。

首次打开后，进入 **设置 → 模型** 添加自定义模型提供方（OpenAI / Anthropic 兼容 API）和 API Key 组，然后即可开始对话。

## 核心功能

- **独立桌面客户端**：Electron 桌面应用，无需浏览器登录页或账号模块。
- **自定义模型与 API Key 故障切换**：支持自定义 Base URL、模型列表与多 Key 组；单个 Key 失效、限流或余额不足时，自动切换到同提供方内的下一个可用 Key。
- **Auto 模型模式**：在模型选择器中固定常用模型并设置优先级顺序；Auto 模式下按优先级调用模型，遇到渠道不稳定、超时或请求失败时自动切换到下一个模型。
- **图片与文件附件**：支持粘贴/选择图片，直接发送给具备视觉能力的模型识图；同时支持附加任意类型的文件（文本、代码、JSON、文档等）并作为上下文交给模型读取。
- **Skills 与 Agents 管理**：在界面中自行添加、编辑和删除本地 Skills 与 Agent 预设，分别保存在用户目录中，重启后保留。
- **内置浏览器与电脑操作能力**：
  - 通过 Playwright MCP 提供网页打开、页面读取、截图、点击等浏览器自动化工具。
  - 通过 Computer Use MCP 提供桌面应用观察与操作 API，可查看屏幕、点击和输入。
- **对话与工作区体验**：
  - 自动生成概括式会话标题，支持重命名与归档。
  - 加宽的对话卡片与工作区会话卡片布局。
  - 会话右键菜单支持导出 Markdown 对话日志（包含消息、工具调用与工具结果）。
  - 支持导入对话、多语言界面、深色/浅色/跟随系统外观，以及应用内浏览器侧栏。
- **完全权限模式**：工具调用默认自动放行，避免频繁确认弹窗；危险操作请在清楚后果的情况下使用。

## 数据与配置

- 应用配置、模型选择、技能、Agent 预设、会话记录和日志均保存在本机用户目录（Claude Desk 数据目录）中。
- 自定义提供方的 API Key 仅保存在本机凭据配置里，不会随项目或 Release 上传。
- 卸载或迁移时，备份对应的用户数据目录即可保留配置与历史会话。

## 系统要求

- Windows 10 / 11 x64
- 建议 8GB 以上内存（Electron + Chromium 运行时占用相对较高）
- 使用内置浏览器与 Computer Use 功能时需要本机安装 Microsoft Edge 或 Chrome；缺少时对应工具会给出提示，不影响普通对话与编程功能。

## 许可与致谢

- 上游 DeepSeek Harness 采用 MIT 许可，详见 `LICENSE`。
- Claude Desk 打包使用 Claude Agent SDK / Claude Code 运行时，其许可与使用条款归 Anthropic 所有；Electron 及其他第三方组件遵循各自许可。
