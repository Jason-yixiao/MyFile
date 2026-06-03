---
name: obsidian-day-planner
description: >-
  Writes 11408 study goals into Obsidian Day Planner daily notes (Day events only,
  no timeline). Use when arranging daily/weekly study plans, 备考计划, 每日目标,
  周计划, updating 日记, or syncing tasks to Obsidian Day Planner in this vault.
---

# Obsidian Day Planner — 考研目标写入

将每日/每周学习目标自动写入 Obsidian Day Planner 的 **Day events** 区。用户在职、学习时间有限，**默认不写 Timeline 时间块**。

## 触发场景

以下任一情况，**必须**执行本 skill（不要只写在聊天里）：

- 制定/更新 `备考计划.md`
- 安排每日、每周、阶段学习目标
- 用户说「今天学什么」「帮我排计划」「写入 Day Planner / 日记」

用户汇报学习进度、提问知识点 → 用 skill `record-study-progress`，**不在此 skill 处理**。

## 仓库路径（固定）

| 项 | 值 |
|----|-----|
| 日记目录 | `日记/` |
| 文件名 | `YYYY-MM-DD.md`（如 `2026-06-03.md`） |
| 模板 | `Templates/每日日记模板.md` |
| Day Planner 标题 | `# Day planner`（level 1，与插件设置一致） |
| 计划总览 | `备考计划.md` |
| 个人状态 | `当前情况.md` |

插件配置见 `.obsidian/plugins/obsidian-day-planner/data.json`；Daily Notes 见 `.obsidian/daily-notes.json`。

## 写入格式（Day events only）

**只写无时间的 checkbox 任务**，它们会出现在 Day Planner 的 **Day events** 全天区。

```markdown
# Day planner

- [ ] 数学：<具体章节/题量，宜小可完成>
- [ ] 408：<章节 + 可选 CodeBrick 链接>
- [ ] 英语：<词量/阅读篇目，宜小>
```

### 规则

1. **不要写** `- [ ] 08:00 - 11:30 …` 这类带时间的行，除非用户明确要求 Timeline。
2. **不要写复盘**；疑难知识点由 AI 在用户提问后主动写入 `疑难知识点/`。
3. 每日 **2～4 条** Day events（数学 / 408 / 英语，7 月起可加政治），适合在职少量学习。
4. 任务写**可执行、可勾选**的具体动作（章节名 + 题量/篇目），不要空泛。
5. 政治科目 **7 月前** 默认不排；7 月起可加 `- [ ] 政治：…`。
6. 408 可注明 [CodeBrick](https://www.codebrick.tech/) 对应 Blog/Visual。
7. 休息日照常写 Day events，任务减量即可。
8. 新建/更新日记时保留 `## 学习进度` 区块（见 `record-study-progress` skill）。

### 禁止

- 不要在 `# Day planner` 外写会被插件误读的任务
- 不要只更新 `备考计划.md` 而不写 `日记/` 文件
- 不要重复创建多个 `# Day planner` 标题
- 不要加「复盘」「记录疑难知识点」类任务

## 工作流程

```
1. 读 当前情况.md、备考计划.md → 确认阶段与科目进度
2. 确定日期范围（单日 / 一周 / 用户指定）
3. 对每个日期：
   a. 路径 = 日记/YYYY-MM-DD.md
   b. 文件不存在 → 从 Templates/每日日记模板.md 创建
   c. 文件已存在 → 只替换 # Day planner 区块内容（保留 ## 学习进度 等其余部分）
4. 同步更新 备考计划.md 中对应日期表格/清单
5. 向用户简要说明写入了哪些日期、各几条 Day events
```

### 替换已有 Day planner 区块

找到以 `# Day planner` 开头的 section，替换到下一个同级 `#` 标题（如 `## 学习进度`）之前。若不存在该标题，在文件末尾追加。

## 与 备考计划.md 同步

安排一周任务时，在 `备考计划.md` 对应章节维护表格：

```markdown
| 日期 | 日记文件 | 数学 | 408 |
|------|----------|------|-----|
| 6/10 | [[日记/2026-06-10]] | … | … |
```

Obsidian 链接用 `[[日记/YYYY-MM-DD]]` 格式。

## 示例

**输入**：用户在职，请安排 6 月 10 日任务，408 学到树。

**写入** `日记/2026-06-10.md`：

```markdown
# Day planner

- [ ] 数学：导数应用 — 5 题
- [ ] 408：二叉树性质 + 遍历 — CodeBrick DS Visual
- [ ] 英语：30 词 + 1 篇阅读

## 学习进度

<!-- 用户口述进度后，由 AI 更新 -->
```

## 更多示例

见 [examples.md](examples.md)
