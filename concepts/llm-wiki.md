---
title: LLM Wiki
created: 2026-04-12
updated: 2026-04-12
type: concept
tags: [knowledge-management, llm, learning]
sources: []
---

# LLM Wiki

## 概述

LLM Wiki 是 Karpathy 提出的一种知识管理模式：使用 LLM 维护一个持久化、交叉链接的知识库，随着时间推移不断积累和深化。

## 核心理念

### 三层架构

```
Layer 1: raw/          # 原始素材（不可变）
Layer 2: entities/     # 实体页面
         concepts/     # 概念页面
         comparisons/  # 对比页面
         queries/      # 查询结果
Layer 3: SCHEMA.md     # Schema 定义
```

### 关键原则

1. **持久化** — 知识存储在文件中，跨会话保持
2. **交叉链接** — 使用 `[[wikilinks]]` 连接相关页面
3. **增量更新** — 新信息追加到现有页面，不覆盖
4. **来源追溯** — 每个事实都有来源引用
5. **操作日志** — log.md 记录所有变更

## 与 Notion 的区别

| 维度 | LLM Wiki | Notion |
|------|----------|--------|
| 目标 | AI 知识积累 | 项目管理、协作 |
| 维护者 | AI Agent | 人工编辑 |
| 链接 | 自动交叉链接 | 手动链接 |
| 格式 | Markdown 文件 | 数据库 + 页面 |
| 同步 | Git / Obsidian Sync | Notion 云 |

**建议分工：**
- **Wiki** — AI 技术学习、论文笔记、工具评测（AI 维护）
- **Notion** — 项目管理、任务跟踪、团队协作（人工维护）

## 使用场景

1. **论文学习** — 阅读 arxiv 论文，提取关键概念，创建实体页面
2. **工具评测** — 测试新工具，记录发现，对比分析
3. **知识积累** — 持续学习某个领域，构建知识图谱
4. **问题追踪** — 记录遇到的问题和解决方案

## 相关概念

- [[hermes-agent]] — 使用 Hermes Agent 的 llm-wiki 技能维护 Wiki
- [[frank]] — 用户，构建 AI 技术知识库

## 实现细节

### Wiki 目录结构

```
~/wiki/
├── SCHEMA.md           # Schema 定义
├── index.md            # 内容目录
├── log.md              # 操作日志
├── raw/                # 原始素材
│   ├── articles/       # 文章
│   ├── papers/         # 论文
│   ├── transcripts/    # 转录
│   └── assets/         # 资源
├── entities/           # 实体页面
├── concepts/           # 概念页面
├── comparisons/        # 对比页面
├── queries/            # 查询结果
└── _archive/           # 归档
```

### 页面模板

```markdown
---
title: 页面标题
created: YYYY-MM-DD
updated: YYYY-MM-DD
type: entity | concept | comparison | query
tags: [标签列表]
sources: [raw/路径]
---

# 页面标题

## 概述

简短描述。

## 内容

详细内容...

## 相关页面

- [[related-page-1]]
- [[related-page-2]]

## 来源

- 来源引用
```

## 来源

- Karpathy's LLM Wiki 技能文档
