---
name: novel-write
description: 正文撰写技能。根据 style-guide.md 的文风参考和 outline.md 的大纲，生成符合文风、字数、内容要求的正文章节。支持接收审查报告进行修改迭代。
argument-hint: <work-dir> <chapter-num> [revision-mode]
allowed-tools: [Read, Write, Glob, Edit, Agent]
---

# novel-write — 正文撰写

## 概述

根据风格指南和大纲，撰写符合要求的正文章节。支持初次撰写和基于审查报告的修改迭代两种模式。

## 项目配置

调用时自动读取 `{work_dir}/_novel/config.json`，重点关注：
- `max_revisions` — 最大修改次数（审查环节联动）
- `auto_revise` — 是否自动修改

用户可通过自然语言随时操作配置，例如：
- `显示配置` — 查看当前所有设置
- `修改最大修改次数为5` — 更新 max_revisions

## 工作流程

### 第一步：准备

1. 使用 `<work-dir>` 确定工作目录，读取 `config.json`。
2. 验证以下文件存在：
   - `{work_dir}/_novel/style-guide.md`（风格指南）
   - `{work_dir}/_novel/outline.md`（大纲）
   - 读取该章节的大纲部分（根据 `<chapter-num>`）
3. 如果提供了 `[revision-mode]` 参数（值为 `revise`），查找对应的审查报告和初稿。

### 第二步：确定模式

#### 模式 A：初次撰写（无 revision-mode）
1. 读取风格指南中的文风特征、写作约束
2. 读取本章大纲
3. 询问用户是否有额外的撰写要求

#### 模式 B：修改撰写（revision-mode = revise）
1. 查找 `{work_dir}/_novel/chapters/chapter-{num}-review.md`（审查报告）
2. 读取审查报告中的【修改 Prompt】章节
3. 读取已有稿件（初稿或上一次修改稿）作为基础

### 第三步：生成正文

撰写时严格遵循以下约束：

1. **文风一致性**：严格匹配 style-guide.md 中的文风特征和写作约束
2. **大纲遵循度**：严格遵循对应章节的大纲结构
3. **字数控制**：匹配字数目标（可接受 ±10% 偏差）
4. **人设一致性**：角色言行符合其设定
5. **节奏感**：保持与风格指南一致的叙事节奏
6. **章节衔接**：注意与前后章节的连贯性

使用 Agent 工具进行撰写，给出明确的指令：

```
撰写要求：
- 参考文风：{从style-guide中提取}
- 写作约束：{从style-guide中提取}
- 大纲内容：{本章大纲}
- 字数目标：{字数}
- 额外要求：{用户的额外要求}
- 修改要求（如适用）：{从审查报告中提取}
```

### 第四步：保存与展示

1. 保存文件：
   - 初次：`{work_dir}/_novel/chapters/chapter-{num}.md`
   - 第 N 次修改：`{work_dir}/_novel/chapters/chapter-{num}-r{N}.md`
2. 向用户展示：
   - 实际字数
   - 撰写/修改的要点说明
3. 询问下一步：
   - 手动修改 → 告知用户可自行编辑文件后重新调用
   - 提交审查 → 建议使用 `/novel-review` 进行审查
   - 继续撰写其他章节
