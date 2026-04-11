---
title: Hermes Agent
created: 2026-04-12
updated: 2026-04-12
type: entity
tags: [agent, framework, open-source, python]
sources: []
---

# Hermes Agent

## 概述

Hermes Agent 是一个功能丰富的 AI Agent 框架，支持多平台部署（CLI、Telegram、Discord、Slack、WhatsApp 等），具备技能系统、MCP 集成、上下文压缩等高级特性。

## 核心特性

### 多平台支持
- **CLI** — 交互式命令行界面，支持 slash 命令、自动补全
- **Telegram** — Bot 集成，支持语音消息、图片分析
- **Discord** — Bot 集成，支持频道消息
- **Slack** — App 集成，支持工作区消息
- **WhatsApp** — 通过 Twilio API 集成
- **其他** — Signal、Matrix、Mattermost、飞书、钉钉等

### 技能系统
- 78+ 内置技能，覆盖多个领域
- 用户可自定义技能（`~/.hermes/skills/`）
- 技能包含：SKILL.md（指令）、references/（参考资料）、templates/（模板）、scripts/（脚本）

### 工具集成
- **文件操作** — read_file, write_file, patch, search_files
- **终端执行** — terminal, process（后台进程管理）
- **网络访问** — web_search, web_extract
- **代码执行** — execute_code（Python 沙箱）
- **子代理** — delegate_task（并行任务委托）
- **MCP** — 原生 MCP 客户端，支持工具发现

### 高级特性
- **上下文压缩** — 自动压缩长对话历史
- **Prompt Caching** — Anthropic 提示缓存支持
- **持久化记忆** — memory 工具存储用户偏好和关键事实
- **会话搜索** — session_search 搜索历史对话
- **Cron 调度** — 定时任务执行

## 技术架构

```
hermes-agent/
├── run_agent.py          # AIAgent 核心对话循环
├── model_tools.py        # 工具编排和调度
├── cli.py                # CLI 入口
├── gateway/              # 消息平台网关
├── tools/                # 工具实现
├── agent/                # Agent 内部模块
└── hermes_cli/           # CLI 子命令
```

## 相关实体

- [[frank]] — 用户，使用 Hermes Agent 作为个人助理
- [[llm-wiki]] — 使用 LLM Wiki 模式构建知识库

## 技能分类

| 分类 | 技能数 | 示例 |
|------|--------|------|
| autonomous-ai-agents | 4 | claude-code, codex, opencode |
| creative | 7 | ascii-art, excalidraw, p5js |
| data-science | 1 | jupyter-live-kernel |
| devops | 1 | webhook-subscriptions |
| email | 1 | himalaya |
| gaming | 2 | minecraft-modpack-server, pokemon-player |
| github | 5 | github-auth, github-pr-workflow |
| mlops | 14 | llama-cpp, vllm, axolotl, unsloth |
| note-taking | 1 | obsidian |
| productivity | 6 | notion, google-workspace, linear |
| research | 4 | arxiv, blogwatcher, polymarket |
| software-development | 6 | plan, tdd, systematic-debugging |

## 配置

- 主配置：`~/.hermes/config.yaml`
- 环境变量：`~/.hermes/.env`
- 技能目录：`~/.hermes/skills/`
- 皮肤目录：`~/.hermes/skins/`

## 来源

- 项目代码：内部开发
- AGENTS.md：开发指南文档
