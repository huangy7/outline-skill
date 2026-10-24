# outline-skill

用于在 [Outline](https://www.getoutline.com/) 知识库中管理、规范排版与沉淀笔记文档的开源 Agent Skill 与 CLI 工具。

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE) [![Node.js Version](https://img.shields.io/badge/node-%3E%3D18-brightgreen.svg)](package.json) [![Agentskills](https://img.shields.io/badge/spec-agentskills.io-purple.svg)](https://agentskills.io) [![Discussions](https://img.shields.io/badge/community-discussions-blue.svg)](https://github.com/huangy7/outline-skill/discussions)

[English](README.md) | 简体中文 · [Outline 官网](https://www.getoutline.com/) · [Agent Skills 规范](https://agentskills.io/) · [讨论区](https://github.com/huangy7/outline-skill/discussions)

专为 **Google Antigravity**、**Claude Code**、**Cursor**、**Codex** 以及遵循 [Agent Skills 规范](https://agentskills.io/) 的 AI 编码代理打造。

![outline-skill 工作流架构演示](assets/demo.svg)

- **标准 Agent Skill 规范** — 完全遵循 `agentskills.io` 标准，天然支持被 `npx skills` 及各大 AI 编码助手检索使用
- **Outline 排版护栏** — 自动去除冗余标题冲突、规范 Outline 原生高亮块（`:::info`、`:::tip` 等）以及代码块和表格格式
- **双引擎运行架构** — 优先使用 Outline 原生 MCP 工具，未配置时无缝降级到零外部依赖的 Node.js 客户端

```bash
npx skills add huangy7/outline-skill -g
```

运行环境要求：Node.js >= 18，以及 Outline API Token（可在 Outline 后台「设置」->「个人账户」->「API 令牌」中生成）。支持 Google Antigravity、Claude Code、Cursor 或作为独立命令行使用。

免责声明：outline-skill 是一个开源社区项目，与 Outline 官方（General Outline Inc.）无直接附属关系。

---

## 为什么选择 outline-skill？

当 AI 编码助手直接生成原始 Markdown 并同步到 Outline 知识库时，普遍存在以下痛点：

- **标题重复冲突**：Outline 文档在元数据中已有独立文档标题，AI 生成的内容经常在正文开头重复输出 `# 标题`，导致视觉与结构冗余。
- **高亮块语法不匹配**：AI 通常使用通用引用块（`> 说明`），而 Outline 支持更直观的原生高亮块语法（`:::info`、`:::tip`、`:::warning`、`:::danger`）。
- **MCP 服务依赖门槛**：很多开发环境没有提前配置或启动 Outline MCP 服务。`outline-skill` 内置轻量客户端，无需 MCP 也能即开即用。

---

## 核心特性

- **标准 Agent Skill 规范**：完全遵循 `agentskills.io` 规范，可通过 `npx skills` 自动发现并安装。
- **Outline 格式护栏**：
  - 自动消除标题重复，防止首行 `# Title` 碰撞。
  - 规范化转换为 Outline 原生 Callout 语法（`:::info`、`:::tip`、`:::warning`、`:::danger`）。
  - 确保代码块语言标注正确、表格对齐规范。
- **双引擎架构**：
  - **原生 MCP 支持**：如果当前环境配置了 Outline Model Context Protocol 服务，自动复用对应工具接口。
  - **零依赖 CLI 降级**：内置基于 Node 18+ 原生 `fetch` 的单文件客户端（`scripts/outline-client.mjs`），开箱即用。
- **知识沉淀工作流**：
  - 自动将排错诊断记录、会话总结整理为符合团队规范的 Runbook。
  - 创建新文档前自动检索同名知识，防止文档重复建设。
  - 自动归类存入匹配的知识库集合（Collection）。

---

## 安装方式

### 方式 1：通过 `skills` CLI 通用安装（推荐）

通过社区标准 `skills` 工具全局安装至所有支持的 AI 代理：

```bash
npx skills add huangy7/outline-skill -g
```

或仅安装至指定 AI 代理：

```bash
# Claude Code
npx skills add huangy7/outline-skill --agent claude-code

# Google Antigravity / Gemini CLI
npx skills add huangy7/outline-skill --agent gemini-cli
```

### 方式 2：交互式配置向导

运行内置向导，配置连接信息并自动安装：

```bash
npx outline-skill setup
```

向导将引导配置：
1. Outline 实例地址（例如 `https://note.yourdomain.com` 或 `https://app.getoutline.com`）
2. API 令牌（在 Outline「设置」->「个人账户」->「API 令牌」中创建）
3. 自动调用 `auth.info` 验证连通性并保存配置

### 方式 3：手动克隆

直接克隆至对应 Agent 的技能目录：

```bash
# Google Antigravity
git clone https://github.com/huangy7/outline-skill.git ~/.gemini/config/skills/outline-wiki

# Claude Code
git clone https://github.com/huangy7/outline-skill.git ~/.claude/skills/outline-wiki

# Universal Agent Skills
git clone https://github.com/huangy7/outline-skill.git ~/.agents/skills/outline-wiki
```

---

## 配置说明

支持通过环境变量或本地配置文件提供凭证。

### 环境变量

```bash
export OUTLINE_URL="https://note.yourdomain.com"
export OUTLINE_API_KEY="ol_api_xxxxxxxxxxxxxxxxxxxx"
```

### 配置文件

创建文件 `~/.config/outline-skill/config.json`：

```json
{
  "url": "https://note.yourdomain.com",
  "token": "ol_api_xxxxxxxxxxxxxxxxxxxx"
}
```

---

## 对话交互用法

安装后，直接在 AI 会话中下达自然语言指令：

- *"请帮我总结这次 Docker 升级遇到的排错过程，并在 Outline 的运维知识库中生成一份 Runbook。"*
- *"在 Outline 中搜索数据库备份策略相关的文档。"*
- *"帮我整理当前会话的技术方案并更新到 Outline 架构设计笔记中。"*

AI 代理将自动调用此技能，检测知识库集合、套用 Outline 规范排版并保存文档。

---

## CLI 独立命令

内置客户端也可直接在终端或 CI/CD 脚本中运行：

```bash
# 验证鉴权状态
node scripts/outline-client.mjs auth:check

# 列出知识库集合
node scripts/outline-client.mjs collections:list

# 搜索文档
node scripts/outline-client.mjs documents:search --query "Docker"

# 创建文档
node scripts/outline-client.mjs documents:create \
  --title "服务器运维手册" \
  --collection "<collection-id>" \
  --file "./guide.md"

# 追加内容至现有文档
node scripts/outline-client.mjs documents:update \
  --id "<document-id>" \
  --append "### 更新记录\n- 2026-10-09 更新配置说明"
```

---

## 项目结构

```text
outline-skill/
├── SKILL.md                 # Agent Skills 规范入口定义
├── package.json             # npm 包及可执行脚本配置
├── bin/
│   └── cli.mjs              # 交互式初始化配置脚本
├── scripts/
│   └── outline-client.mjs   # 零依赖 Node.js Outline REST 客户端
├── references/
│   ├── formatting-guide.md  # Outline 排版与 Callout 语法规范
│   └── workflows.md         # 文档管理工作流指南
├── assets/
│   └── demo.svg             # 工作流架构示意图
├── LICENSE                  # MIT 开源许可证
├── README.md                # 英文说明文档
└── README.zh-CN.md          # 中文说明文档
```

---

## 社区交流

- **GitHub Discussions 讨论区**：[交流使用心得、探讨功能规划与工作流](https://github.com/huangy7/outline-skill/discussions)
- **Issue 反馈**：[提交 Bug 报告或功能建议](https://github.com/huangy7/outline-skill/issues)

---

## 参与贡献

欢迎提交代码、反馈问题或贡献排版模板。请通过 GitHub 提交 Issue 或 Pull Request。

## 致谢

- 特别鸣谢 [Megaphone](https://github.com/2104178150-ai/megaphone)（[在线体检工具](https://2104178150-ai.github.io/megaphone/)）：感谢作者在 [#3](https://github.com/huangy7/outline-skill/issues/3) 中提供的开源发布就绪度诊断与优化建议，帮助本项目完善了首屏演示图、中文文档与落地体验。

## 开源许可

本项目基于 MIT License 协议开源，详见 [LICENSE](./LICENSE)。
