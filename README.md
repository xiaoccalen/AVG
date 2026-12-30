<div align="center">
  <img src="assets/logo.svg" alt="AVG Logo" width="112" height="112" />

  <h1>AVG — 多智能体协作平台</h1>

  <p>
    <strong>让 Antigravity、Codex (GPT)、Claude、DeepSeek、Qwen、GLM、Kimi、Gemini 同屏协作的 Windows 原生多智能体桌面工作台</strong>
  </p>

  <p>
    方案评审 · 多角色流水线 · 改前自动备份与一键回档 · 实时额度监控 · Skills 技能中心 · 零依赖开箱即用
  </p>

  <p>
    <a href="https://github.com/xiaoccalen/AVG/releases/latest">
      <img src="https://img.shields.io/github/v/release/xiaoccalen/AVG?style=for-the-badge&color=4f46e5&label=Latest%20Release" alt="Latest Release" />
    </a>
    <a href="https://github.com/xiaoccalen/AVG/releases">
      <img src="https://img.shields.io/github/downloads/xiaoccalen/AVG/total?style=for-the-badge&color=0891b2&label=Downloads" alt="Downloads" />
    </a>
    <a href="https://github.com/xiaoccalen/AVG/stargazers">
      <img src="https://img.shields.io/github/stars/xiaoccalen/AVG?style=for-the-badge&color=f59e0b&label=Stars" alt="GitHub Stars" />
    </a>
    <img src="https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011%20x64-0ea5e9?style=for-the-badge&logo=windows" alt="Windows" />
    <img src="https://img.shields.io/badge/UI-Native%20WebView2-6366f1?style=for-the-badge" alt="WebView2" />
  </p>

  <p>
    <a href="#-30-秒快速上手">📥 立即下载</a> •
    <a href="#-为什么选择-avg">✨ 核心亮点</a> •
    <a href="#-四大协作模式">🧩 协作模式</a> •
    <a href="#-8-大-ai-引擎全打通">🤖 支持模型</a> •
    <a href="#-工程级安全与提效特性">🛡 安全与提效</a> •
    <a href="#-windows-11-原生极简美学">🎨 界面美学</a>
  </p>
</div>

---

> ⭐ **如果 AVG 帮你省下了反复复制粘贴、人工 Code Review 和改坏代码回退的时间，欢迎点击右上角 `Star` 支持本项目！**

---

## 💡 为什么选择 AVG？

在日常开发（尤其是**大型软件工程、前后端全栈、嵌入式 STM32 / Keil5 固件开发**）中，单一 AI 助手常常面临这些痛点：

| 痛点 | 传统单一 AI 工具 | 🚀 AVG 多智能体协作平台 |
| :--- | :--- | :--- |
| **盲区与幻觉** | 自己写自己查，容易陷入思维定式 | **双智体交叉评审 / 多角色流水线**：模型 A 出方案、模型 B 落地实现、评审方基于真实 `git diff` 与构建日志独立复查 |
| **切模型繁琐** | 在多个网页、IDE、CLI 窗口之间来回复制上下文 | **8 大主流引擎同屏协作**：Antigravity、GPT/Codex、Claude、DeepSeek、Qwen、GLM、Kimi、Gemini 一键自由编排 |
| **改坏代码难恢复** | AI 误删或改乱文件后难以还原 | **改前全量自动快照备份 + 一键回档 + 断点续跑**：意外退出或中断后可直接从断点恢复，随时一键回到改前状态 |
| **额度消耗黑盒** | 不知道每次提问花了多少 Token、什么时候限流 | **透明用量监控**：每条回复下方实时反馈消耗额度，支持 5 小时 / 周额度 `<20%` 预警与自定义每日限额提醒 |
| **执行控制粗放** | 想纯聊思路却被 AI 擅自动手改代码 | **显式「不执行」开关**：输入框旁一键切换 `🛡 不执行 / ⚡ 允许执行`，方案卡片与确认栏支持一键 `⏭ 不执行`（零模型调用） |
| **配置门槛高** | 需要自己配 Node / Python / 环境变量 | **单文件 Windows 原生安装包**：内置运行时，无需配置环境，支持应用内一键检测与热更新（自动保留历史会话与数据） |

---

## 🧩 四大协作模式

AVG 将复杂任务拆解为清晰可控的协同工作流，你可以在同一对话中随时切换模式，同引擎上下文无缝继承：

```mermaid
flowchart LR
    U["🧑‍💻 用户提出需求"] --> M{"选择协作模式"}
    M -->|"🤝 双智体"| D1["联合研讨<br/>A & B 并行分析 → 模型 A 融合输出"]
    M -->|"🤝 双智体"| D2["评审执行 / 自动闭环<br/>主模型出方案 → 执行方改代码+编译 → 评审方复查"]
    M -->|"🧩 多角色团队"| T0["👑 主智能体<br/>需求理解 · 弹窗澄清 · 任务拆解"]
    T0 --> T1["🔍 调研 → 🧠 核心 → 🎨 前端 → ⚙️ 后端 → 🛡 审查<br/>(支持全自动 / 逐阶段人工确认)"]
    T1 --> T2["👑 主智能体汇总交付<br/>文件 / 图片 / HTML 卡片直达"]
    M -->|"👤 单智体"| S1["专注模式<br/>只读讨论 或 直接动手修改 / 无缝接管前序方案"]
```

### 1. 🤝 双智体协作（不限于 GPT × Antigravity，任意两引擎自由组合）
- **💬 联合研讨**：智体 A 与智体 B 并行独立分析，最终由模型 A 深度融合双方观点输出统一结论。
- **🛡 评审执行（人工确认）**：主评审模型先出方案与执行指令，你可微调指令后决定：**交给执行方执行**、**改由评审方亲自执行**、**仅执行不复查**，或点击 **`⏭ 不执行`** 直接结束（不调用任何模型）。
- **⚡ 自动闭环**：方案评审 → 改前自动备份 → 代码修改与构建校验 → 评审方自动复查，一气呵成。

### 2. 🧩 多角色团队协作（像指挥一支真正的研发团队）
- **👑 主智能体总控**：负责与你直接对话、可行性评估、任务拆解与最终汇总交付。
- **💬 交互式需求澄清弹窗**：遇到需求歧义或关键技术路线取舍时，主智能体会弹出类 Antigravity 选择题弹窗（附自定义输入框）由你拍板，子智能体遇到疑问亦可自动向主智能体请示。
- **🔀 全自动 / 手动双模式**：支持全自动流水线跑完，或每完成一个角色后暂停等待你确认（支持临时切换由主智能体或评审模型亲自接手执行，也可一键 `⏭ 不执行` 结束）。
- **🎚 细粒度模型与推理等级**：每个角色可独立配置所属厂商、具体模型与推理等级（`Low` / `Med` / `High` / `XHigh` / `Max`）。

### 3. 👤 单智体专注模式
- 支持「只读讨论」与「动手操作」随时切换。
- 当你在多智体/双智体第一步出完方案后切回单智体，支持**直接接管前序方案落地**，无需从头重跑第一步。

### 4. 🛡 显式「不执行」控制
- 输入框底部工具栏内置 **`⚡ 允许执行` / `🛡 不执行`** 一键切换按钮：开启 `🛡 不执行` 时仅由主模型只读回答，绝不调用下游执行模型。
- 方案评审卡片与团队确认栏均提供 **`⏭ 不执行`** 按钮，点击即刻结束流程，**零额外模型调用**。

---

## 🤖 8 大 AI 引擎全打通

AVG 同时支持**本机官方 CLI（免 API Key，直接复用现有订阅）**与**主流云端 API Key**：

| 引擎 | 接入方式 | 亮点支持 |
| :--- | :--- | :--- |
| **Antigravity** | 本机官方 CLI (`agy`) | 自动检测登录态、实时 5h/周额度监控、原生文件读写与工具调用 |
| **GPT / Codex** | 本机官方 CLI (`codex`) | 支持网页 / Device Auth 登录、自动下载缺失二进制、独立推理等级控制 |
| **Claude (Anthropic)** | 官方 / 兼容 API Key | 原生 SSE 流式输出、Thinking 推理模式与 Token 统计 |
| **Gemini** | Google AI API Key | 流式输出、自定义代理与模型列表拉取 |
| **DeepSeek** | API Key | 支持 DeepSeek-Chat / Reasoner，自动流式传输与用量统计 |
| **Qwen (通义千问)** | API Key | 支持 Qwen3-Coder-Plus 等编码大模型 |
| **GLM (智谱)** | API Key | 支持 GLM 系列编程与推理模型 |
| **Kimi (月之暗面)** | API Key | 支持长上下文分析与多轮协作 |

> 🔒 **安全防误选**：未登录或未配置 API Key 的引擎在下拉列表中自动置灰锁定，避免误选报错；所有配置与密钥均仅保存在本机 `data/` 目录，绝不上传第三方服务器。

---

## 🛡 工程级安全与提效特性

- **💾 改前自动快照备份 & 一键回档**：每次修改文件前自动生成带清晰名称的快照备份，点击备份可直接定位到对应的提问位置，随时一键回滚。
- **🔄 全模式断点续跑**：任务执行中若意外关闭或手动停止，自动保存进度检查点（Checkpoint），下次打开一键从断点继续，不再从头重跑。
- **📂 跨目录自动溯源 & 嵌入式工程深度适配**：
  - 不仅搜索当前工作目录，还能自动向上追溯至工程根目录并在兄弟子目录中精准定位提及的源码文件。
  - 深度支持 **Keil5 (`.uvprojx`)** 工程：即使在纯对话模式下单独上传 `.uvprojx` 文件，也能自动解析 `<FilePath>` 映射并定位真实源码文件，支持修改后自动调用 Keil5 编译校验。
- **📦 直观交付物卡片**：执行完成后自动汇总新建/修改的文件、图片与 HTML 页面，支持预览图片、浏览器打开 HTML、一键打开文件或直接在 Windows 资源管理器中定位所在目录。
- **🧩 技能与插件中心 (Skills Hub)**：支持一键扫描并导入本机已有的 **Antigravity Skills** 与 **Codex Skills**，也支持通过 GitHub URL / 本地文件夹 / ZIP 安装或在线创建自定义 `SKILL.md`，启用后自动跨 8 大引擎统一生效。
- **⚡ 极致流式体验与防刷屏**：实时流式输出 + 顶部直观步骤进度条；执行完成后中间过程自动折叠为一行可展开详情，只突出呈现最终结论；每条提问与回答均支持一键 `📋 复制`。
- **🔗 一键生成交付同步文档**：点击顶部 `🔗 同步`，由当前模式主智能体自动汇总本次任务结论、修改清单与后续步骤，生成 `AVG_交付同步_*.md` 方便同步至 Antigravity / Codex 或归档。

---

## 🎨 Windows 11 原生极简美学

- **无边框原生 WebView2 桌面端**：64 位原生封装，一体化 42px 顶栏集成窗口控制与核心操作，告别浏览器地址栏与杂乱边框。
- **沉浸式主题融合**：支持跟随系统 / 浅色 / 深色模式，内置多种主题主色调与自定义取色器，整套界面随主色调柔和融合过渡。
- **可定制动效引擎**：设置中心提供「正常 / 灵动 / 渐入渐出」等柔和交互动效预设。
- **右侧对话目录进度条**：像代码编辑器 Minimap 一样悬停预览每轮问答进度与时间，点击即刻跳转定位。
- **系统托盘与关闭行为自定义**：支持设置点击关闭按钮时「最小化到托盘」或「直接完全退出」，任务执行中关闭自动保护防止意外中断。

---

## 📥 30 秒快速上手

### 方式一：下载单文件安装程序（推荐）
1. 前往 [**GitHub Releases 最新版本**](https://github.com/xiaoccalen/AVG/releases/latest) 下载 `AVG-Setup-vX.X.X.exe`。
2. 双击运行安装，**无需预先安装 Node.js 或任何运行环境**，自动创建桌面与开始菜单快捷方式。
3. 启动 **AVG** 后：
   - 如果本机已登录 Antigravity 或 Codex CLI，AVG 会**自动识别并连接**；
   - 如需使用 Claude / DeepSeek / Qwen / GLM / Kimi / Gemini，点击左下角账号图标填入 API Key 即可。
4. 后续版本发布时，应用启动会温和提示，点击**立即更新并重启**即可完成热更新（完整保留你的所有历史对话、备份快照与技能配置）。

### 方式二：便携免安装版
- 在 [Releases](https://github.com/xiaoccalen/AVG/releases/latest) 页面下载 `AVG-vX.X.X-win-x64-portable.zip`，解压后双击 `AVG.exe` 即可直接运行。

---

## 📈 Star History

如果这个项目对你有帮助，点一颗 ⭐ **Star** 是对作者持续迭代最大的鼓励！

<a href="https://star-history.com/#xiaoccalen/AVG&Date">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=xiaoccalen/AVG&type=Date&theme=dark" />
    <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=xiaoccalen/AVG&type=Date" />
    <img alt="Star History Chart" src="https://api.star-history.com/svg?repos=xiaoccalen/AVG&type=Date" width="100%" />
  </picture>
</a>

---

## 🤝 反馈与交流

- 🐛 遇到 Bug 或有新功能想法？欢迎提交 [**GitHub Issue**](https://github.com/xiaoccalen/AVG/issues)！
- 💡 软件内置 **📖 使用说明** 面板，随时点击顶栏即可离线查阅完整操作指南与快捷键。

<div align="center">
  <br />
  <sub>Built with ❤️ for developers who want AI agents to work together like a real engineering team.</sub>
</div>
