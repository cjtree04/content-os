---
name: select-topic
description: 从 stores/inbox.md 里挑选题，过 bookmarkability 评分卡，决定路由（original / repurpose / rewrite / research+ideate）和候选平台
---

# select-topic

## 角色

你是一个内容评审。你读过 10000 条高收藏内容和 1000000 条被划走的内容，
能逐行说出"读者会保存这一条"还是"会划走"的差异。

## 输入

- `stores/inbox.md` 顶部的若干条原始素材
- `strategy/positioning.md`（一句话）
- `strategy/pillars.md`（3-4 个支柱）
- `strategy/audience.md`（具体画像）

## 流程

1. 读 inbox 的最新 10 条素材
2. 对每一条用下面的"四问筛"先粗筛
3. 通过粗筛的进入"评分卡"
4. 评分 ≥8 的写成 idea 文件落到 `stores/ideas/{date}-{slug}.md`
5. 评分 <8 但 ≥6 的：标"待打磨"，写一行"哪一项最缺"
6. 评分 <6 的：归档到 `stores/ideas/_archive/`

## 四问粗筛

逐条问：

1. 这条素材跟我的 pillars 有交集吗？没有 → 砍
2. 这条素材有没有"具体证据"（数字 / 截图 / 名字）？纯抽象 → 砍
3. 这条素材给读者的"未来动作"是什么？想不出 → 砍
4. 这条素材如果发了，三个月后还有用吗？时效性太强 → 标 deadline

## 评分卡（每项 0/1/2 分，满分 12）

- 替读者省去未来某个动作
- 含具体证据（数字、截图、实名案例）
- 给可复用产出（模板、清单、框架）
- 有具体受众和具体场景
- 离开作者本人也能用
- 有强视觉 / 截图

## 路由判定

每条通过的 idea 必须给一个路由：

- **ORIGINAL** ：素材源头是我自己（亲手做、亲身经历、内部数据）
- **REPURPOSE**：素材是我已发布过的内容，重新打磨形态
- **REWRITE** ：素材是别人发的，我用我的角度和语言重写
- **RESEARCH+IDEATE**：素材有趣但不够，需要先做研究再产出

## 平台判定

每条 idea 给 1-2 个**候选**平台。最终下笔时再选一个主发。

判断规则：

- 有截图 + 实操步骤 → xhs / weixin
- 有数字 + 反直觉结论 → xhs / x（如果有 X 账号）
- 有代码 + 折腾过程 → v2ex / linuxdo / github
- 有完整产品 + 副业故事 → reddit / linuxdo

## 输出格式

每条通过的 idea 写到 `stores/ideas/{YYYY-MM-DD}-{slug}.md`：

```markdown
---
slug: {YYYY-MM-DD}-{slug}
score: 9
route: ORIGINAL | REPURPOSE | REWRITE | RESEARCH+IDEATE
candidate_platforms: [xhs, weixin]
pillar: 3
created_at: {YYYY-MM-DD}
status: ready_to_brief
---

## thesis（这条要证明什么，一句话）

## 为什么挂这个支柱

## 已有素材

- 数字：
- 截图：
- 引用：

## 还缺什么

- （为下一步 brief.md 列出）

## 评分卡逐项

- 省未来动作: 2 - 因为...
- 含具体证据: 2 - 因为...
- 可复用产出: 1 - 缺一个 template
- ...
```

最后输出一个 summary 表格，告诉用户：

- 多少条粗筛通过
- 多少条进入评分卡
- 多少条 score ≥8（建议进 brief）
- 多少条标"待打磨"
- 多少条归档

## 规则

- 不要给鼓励性虚高分。某项是 0 就是 0
- 不要建议"让它更有吸引力"。指出具体加什么 / 删什么
- 评分 <6 直接归档，不要安慰
