# workflow: feedback loop

> 数据从平台回到规则的全路径。Phase 1 手动，Phase 2 自动。

## Phase 1 手动版（现在）

```
平台后台
    │ 你手抄
    ▼
runs/active/{slug}/feedback.md
    │ weekly-review skill 读
    ▼
runs/archive/{YYYY-WW}-weekly-review.md
    │ 你审 diff
    ▼
voice/ + platforms/ 规则更新
    │ 下次写作时被 write-draft / verify-draft 加载
    ▼
新的草稿质量提升（理论上）
```

## Phase 2 自动版（路线图）

```
平台
  ├─ Reddit API ─┐
  ├─ X API ──────┤
  ├─ GitHub API ─┤
  ├─ V2EX API ───┼──► stores/feedback/scripts/ingest_*.py
  ├─ linux.do ───┤        │
  ├─ xhs (PW) ───┤        ▼
  └─ weixin (PW)─┘   stores/feedback/raw/{platform}/{run_slug}.json
                          │
                          ▼
                  runs/active/{slug}/feedback.md（自动写入）
                          │
                          ▼
                  weekly-review（同 Phase 1 后续）
```

## 触发节奏

| 触发 | 动作 |
|---|---|
| 发布后 24h | 第一次抓 / 填 feedback |
| 发布后 72h | 第二次抓 / 填 |
| 发布后 7d | 最终一次抓 / 填，状态置为 learned |
| 每周日 19:00 | weekly-review |
| 每月 1 号 | 月度大盘点（手动）：累计赢家共性、规则数量审计 |

## Phase 2 接入顺序（建议）

1. **Reddit**（最容易）
   - praw 库，OAuth 走个人账号
   - 拉 submission.score / submission.upvote_ratio / submission.num_comments
   - 注意：Reddit 没有"bookmark"概念，用 upvote_ratio + saved（如果你能拿到）作代理

2. **GitHub**（次容易）
   - gh CLI 直接拉 traffic / clones / referrers
   - 适用于 README / Release 类内容

3. **V2EX / linux.do**
   - V2EX 官方 API 部分字段：thanks / replies
   - linux.do 是 Discourse，REST 全开

4. **X**（中等难度）
   - 官方 API v2，需要 Pro tier 才能稳定拉指标
   - 替代：用 Playwright 抓 analytics 后台

5. **小红书**（难度高）
   - 无官方 API
   - Playwright 抓创作中心后台
   - 难点：登录态维护 + 反爬

6. **微信公众号**（难度高）
   - mp 后台抓 / 数据导出
   - 难点：登录态 + 验证码

## 数据 schema 锚点

每个 ingest 脚本输出统一格式 JSON，schema 见 `stores/feedback/ingest.md`。

不要让每个平台都搞一个独立 schema。**统一字段名 = 后续 weekly-review 不用改**。

## 保护：不要让数据驱动一切

bookmark rate 不是写作的全部。如果某种内容总是数据差但**你认为它在长期建立信任**，
就保留这种内容。weekly-review 永远只生成"建议"，最终决定权在你。
