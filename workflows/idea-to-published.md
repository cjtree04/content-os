# workflow: idea → published

> 一条内容从 inbox 到 published 的全流程。任何 skill 工作前先看一眼这张图。

## 状态机

```
captured (in inbox)
    │
    ▼
idea_review        ← select-topic skill
    │   route 决策：ORIGINAL / REPURPOSE / REWRITE / RESEARCH+IDEATE
    │   候选平台决策
    ▼
brief_ready        ← 用户填 brief.md（writer context packet）
    │
    ▼
drafting           ← write-draft skill 写 draft-package.md
    │
    ▼
verification       ← verify-draft skill 跑 avoid-slop + 评分卡
    │   score ≥8 → 进 postmortem
    │   score 6-7 → 回 drafting
    │   score <6 → 回 brief_ready
    ▼
postmortem         ← postmortem skill 强制 point at exact lines
    │
    ▼
author_review      ← 你亲自最终看一遍，定稿
    │
    ▼
scheduled          ← 你贴到平台 / 排期工具
    │
    ▼
published
    │
    ▼
feedback_24h       ← 24h 后填 feedback.md
    │
    ▼
feedback_72h       ← 72h 后再填一次
    │
    ▼
feedback_7d        ← 7 天后最终填
    │
    ▼
learned            ← 进入 weekly-review，规则更新
```

## run folder 命名

```
runs/active/{YYYY-MM-DD}-{slug}-{platform}/
```

例：`2026-05-10-topic-xhs/`

## run folder 内必须文件

| 文件 | 何时建 | 谁建 |
|---|---|---|
| content-object.md | 进 brief_ready 时 | select-topic skill |
| brief.md | 进 brief_ready 时 | 用户主笔 |
| draft-package.md | drafting 时 | write-draft skill |
| feedback.md | published 后 | 用户 / Phase 2 ingest |

## 用户操作时序（Phase 1 手动版）

```
周一上午
1. 扫 X / 小红书 / RSS / DM，把素材贴 stores/inbox.md
2. 跑 select-topic（"select-topic 看下我的 inbox"）
3. 用户审 stores/ideas/ 里新生成的文件，删掉觉得不对的

周一下午
4. 选 1-3 条 idea，给每条建 run folder
5. 用户填 brief.md（30 分钟一条以内）

周二 - 周五
6. 跑 write-draft（按 run folder slug）
7. 跑 verify-draft → 看判决
   - SHIP → 进 8
   - FIX → 自己改或重跑 write-draft
   - KILL → 回到 brief 重写
8. 跑 postmortem
9. 用户最终审稿、定标题、发布
10. 在 feedback.md 写"published_at"和"url"

发布后
11. 24h 后回填 feedback.md（手抄数据）
12. 72h / 7d 同上

周日
13. 跑 weekly-review skill
14. 用户审 PR 风格 diff，选择性合入到 voice / platforms
```

## 失败回退路径

- verify-draft 判 KILL 多次 → 不是文笔问题，回去检查 brief.md / idea 本身
- postmortem 找不到"可收藏行" → 这条本质不是 bookmarkable，发短帖 / 不发都行，但别强行发长帖
- feedback 数据连续差 → 检查 audience.md，不是平台规则的问题
