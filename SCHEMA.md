# Wiki Schema

## Domain

AI/ML 技术学习、Hermes Agent 技能框架、LLM 研究、工具评测。

**核心主题：**
- LLM 模型（架构、训练、推理、评测）
- AI Agent 框架（Hermes、Claude Code、Codex 等）
- 技术工具（开发、部署、监控）
- 学习笔记（论文、教程、实践）

## Conventions

- **文件命名：** 小写、连字符、无空格（如 `transformer-architecture.md`）
- **每个页面必须有 YAML frontmatter**（见下方模板）
- **使用 `[[wikilinks]]` 链接页面**（每页至少 2 个出站链接）
- **更新页面时必须更新 `updated` 日期**
- **新页面必须添加到 `index.md`**
- **每个操作必须追加到 `log.md`**

## Frontmatter

```yaml
---
title: 页面标题
created: YYYY-MM-DD
updated: YYYY-MM-DD
type: entity | concept | comparison | query
tags: [标签列表]
sources: [raw/路径]
---
```

## Tag Taxonomy

### 模型相关
- `model` - LLM 模型
- `architecture` - 模型架构
- `training` - 训练技术
- `fine-tuning` - 微调方法
- `inference` - 推理优化
- `evaluation` - 模型评测

### Agent 相关
- `agent` - AI Agent
- `framework` - 框架/工具
- `skill` - 技能模块
- `tool` - 工具集成
- `mcp` - Model Context Protocol

### 技术相关
- `deployment` - 部署方案
- `optimization` - 性能优化
- `security` - 安全相关
- `devops` - 运维工具

### 学习相关
- `paper` - 论文笔记
- `tutorial` - 教程
- `practice` - 实践经验
- `comparison` - 对比分析

### 元信息
- `person` - 人物
- `company` - 公司/组织
- `product` - 产品
- `open-source` - 开源项目

## Page Thresholds

- **创建页面：** 实体/概念在 2+ 来源中出现，或在一个来源中是核心主题
- **添加到现有页面：** 来源提到了已覆盖的内容
- **不创建页面：** 仅提及一次的次要细节、超出领域的内容
- **拆分页面：** 页面超过 200 行时，拆分为子主题
- **归档页面：** 内容完全过时时，移动到 `_archive/`，从 index 移除

## Entity Pages

每个重要实体一个页面：
- 概述 / 是什么
- 关键事实和日期
- 与其他实体的关系（`[[wikilinks]]`）
- 来源引用

## Concept Pages

每个概念/主题一个页面：
- 定义 / 解释
- 当前认知状态
- 开放问题或争议
- 相关概念（`[[wikilinks]]`）

## Comparison Pages

对比分析：
- 对比什么、为什么对比
- 对比维度（表格形式）
- 结论或综合
- 来源

## Update Policy

当新信息与现有内容冲突时：
1. 检查日期 — 新来源通常覆盖旧来源
2. 如果确实矛盾，同时记录两个观点并标注日期和来源
3. 在 frontmatter 中标记：`contradictions: [page-name]`
4. 在 lint 报告中标记供用户审查
