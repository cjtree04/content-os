# workflow: weekly review

> 每周日 30 分钟。这是反馈循环最关键的 30 分钟。
> 没有这一步，整套系统会和"不写"无差别。

## 时间表

| 时段 | 动作 | 时长 |
|---|---|---|
| 周日 19:00 | 把本周已发布且过 72h 的内容数据手抄进 feedback.md（Phase 1） | 15 min |
| 周日 19:15 | 跑 weekly-review skill，得到 PR 风格 diff | 5 min |
| 周日 19:20 | 审 diff，决定哪些合入哪些观察 | 10 min |
| 周日 19:30 | 把决定合入的写回 voice / platforms 文件 | 自动 |

## 本周必做的 4 件事

### 1. 数据回填

每条已发布且过 72h 的内容，手填以下字段到 `runs/active/{slug}/feedback.md`：

- views（曝光）
- likes（点赞）
- bookmarks（收藏）★最关键
- comments（评论数）
- shares（转发数）
- top_comments（≥3 条最值得记的评论原文）

### 2. 跑 weekly-review

```
weekly-review skill
```

输出会落到 `runs/archive/{YYYY-WW}-weekly-review.md`。

### 3. 审 diff

逐条看：
- 这个共性是真的还是巧合？
- 这条 ban 进规则后会不会一并 ban 掉某些好东西？
- 这条改完，下周怎么验证？

### 4. 合入或保留

- 合入 → 直接编辑对应 voice / platforms 文件
- 不合入 → 在 weekly-review 文件里标"observed only, revisit next week"

## 用什么数据决定赢家 / 输家

**唯一硬指标：bookmark rate = bookmarks / views**

不是 likes，不是 comments，不是 shares。

为什么：bookmark 是读者向未来自己许下的"我以后还会用到这条"承诺。
点赞是社交礼貌，评论是即时反应，bookmark 是稀缺信号。

辅助指标（仅在 bookmark rate 持平时用）：
- 评论质量（不是数量）：有没有"我也是这样"或"这个我没想到"
- DM follow-up：有没有人因为这条联系你

## 警惕

- **单条爆款不写进规则**。一条爆是运气，三条都按同一模式爆是模式
- **数据样本 <5 条不出结论**。Phase 1 手填可能丢字段，少于 5 条不要急着改 voice
- **不要把 voice / avoid-slop 改成长篇大论**。每月最多新增 5 条。多了规则失控
