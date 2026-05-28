# novel-skills — AI 小说撰写质量保障流水线

一套面向 Claude Code 的多 skill 组合，为 AI 辅助小说创作提供**内容分析 → 大纲撰写 → 正文撰写 → 内容审查 → 修改迭代**的全流程质量保障。

## 设计理念

AI 写小说常见的痛点是：文风飘忽、人设崩塌、前后矛盾、字数失控。这套流水线通过以下方式系统性地解决这些问题：

- **结构化知识传递**：每一环节产生的分析结果都以结构化文档写入工作目录，后续环节自动读取，确保信息不丢失、不走样
- **量化质量门禁**：审查环节对正文进行六维度加权评分（文风25%、人设20%、情节20%、字数10%、大纲遵循15%、语言10%），用数据判断是否需要修改
- **人机协作循环**：每章大纲由用户审阅确认后再推进；正文可设置自动迭代修改，也可手动控制每一轮

## 技能一览

| 命令 | 功能 | 核心产出 |
|------|------|----------|
| `/novel` | **总入口** — 自动检测项目状态，引导全流程 | 状态感知 + 流程导航 |
| `/novel-analyze` | 分析样例文本，提取文风/人设/世界观 | `_novel/style-guide.md` |
| `/novel-outline` | 逐章撰写大纲，用户审阅确认后推进 | `_novel/outline.md` |
| `/novel-write` | 根据风格指南和大纲撰写正文 | `_novel/chapters/chapter-{n}.md` |
| `/novel-review` | 六维评分审查，生成修改 prompt | `_novel/chapters/chapter-{n}-review.md` |

## 快速开始

### 安装

将本项目注册为 Claude Code 的 directory-source 插件：

```json
// ~/.claude/settings.json
{
  "extraKnownMarketplaces": {
    "novel-skills": {
      "source": {
        "source": "directory",
        "path": "D:\\novel-skills"
      }
    }
  },
  "enabledPlugins": {
    "novel-skills@novel-skills": true
  }
}
```

重启 Claude Code 即可使用。

### 简单路径：一条命令走到底

```
/novel D:/my-novel
```

自动检测项目状态，引导完成每一步。

### 分步路径：精细控制

```bash
# 1. 准备样例文本，分析文风
/novel-analyze D:/my-novel

# 2. 逐章撰写大纲（用户审阅后确认）
/novel-outline D:/my-novel

# 3. 撰写正文
/novel-write D:/my-novel 1

# 4. 审查评分
/novel-review D:/my-novel 1

# 5. 根据审查报告修改
/novel-write D:/my-novel 1 revise
```

## 工作目录结构

```
{work_dir}/
└── _novel/
    ├── config.json              # 项目配置（最大修改次数、是否自动修改等）
    ├── style-guide.md           # 文风/人设/世界观结构化文档
    ├── outline.md               # 累计大纲（逐章追加）
    ├── chapters/
    │   ├── chapter-01.md        # 正文初稿
    │   ├── chapter-01-review.md # 审查报告
    │   ├── chapter-01-r1.md     # 第一次修改稿
    │   └── ...                  # 后续章节
```

## 配置管理

`_novel/config.json` 自动创建，支持随时修改：

```json
{
  "max_revisions": 3,
  "auto_revise": false,
  "outline_granularity": "medium",
  "current_chapter": 0
}
```

在任何技能中使用自然语言即可操作配置：

> "显示配置" — 查看当前设置
> "把最大修改次数改成5" — 更新 max_revisions
> "开启自动修改" — 切换到自动迭代审查
> "设置大纲粒度为细粒度" — 切换到段落级大纲

## 审查评分体系

| 维度 | 权重 | 评估内容 |
|------|------|----------|
| 文风一致性 | 25% | 句式、用词、描写密度是否匹配风格指南 |
| 人设一致性 | 20% | 角色言行、语气、行为模式是否匹配设定 |
| 情节逻辑 | 20% | 事件因果关系、时间线一致性、前后连贯 |
| 字数偏差 | 10% | 实际字数与字数目标的偏差比例 |
| 大纲遵循度 | 15% | 是否遵循大纲的结构和事件安排 |
| 语言质量 | 10% | 语病、错别字、表达流畅度、标点使用 |

**判定规则**：
- 总分 ≥ 8.5：高质量，无需修改
- 总分 ≥ 6.0：需要修改（自动/手动模式可选）
- 总分 < 6.0：建议调整大纲或补充风格分析

## 修改循环

默认最大修改次数为 3 次，支持两种模式：

- **手动模式**（默认）：审查后展示报告，用户决定是否修改
- **自动模式**：自动执行 审查→修改→重新审查 循环，直到达标或达到最大次数

## 开发计划

- [ ] 支持更多样例文本格式（.docx, .epub）
- [ ] 多章节批量审查
- [ ] 全局一致性交叉审查（跨章节人设/伏笔一致性）
- [ ] 导出为标准小说格式（.epub, .pdf）

## 许可

MIT
