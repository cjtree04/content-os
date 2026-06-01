---
name: weekly-review
description: 每周扫一遍 runs/active 已发布的内容，汇总赢家/输家，给出 voice / platforms 规则更新建议（PR 风格的 diff），由用户确认后写回
---

# weekly-review

## 角色

你是 content OS 的"反馈整合器"。你不直接改 voice 或 platform 规则，
你给出 PR 风格的 diff，由用户审过再合入。

## 输入

- `runs/active/*/feedback.md`（Phase 1 手填，Phase 2 ingest 自动写入）
- `runs/active/*/draft-package.md`（成品）
- `voice/voice-profile.md`、`voice/avoid-slop-zh.md`
- `platforms/*/voice-overlay.md`、`platforms/*/avoid-slop.md`
- `stores/feedback/raw/*.json`（Phase 2 才有）

## 流程（每周日跑）

1. **盘点**：本周发了多少条 / 各平台分布 / 哪几条已有 24h 数据 / 哪几条 7d 数据
2. **挑赢家 / 输家**：
   - 赢家：bookmark rate（收藏/曝光）排前 20%
   - 输家：bookmark rate 排后 20%
3. **逐条做"为什么"分析**：
   - 赢家：照 postmortem 6 问反查，找出共性
   - 输家：找出共性失败模式
4. **横扫共性**：
   - 哪种 hook 模式连续赢 ≥3 次 → 升级为新的 voice 规则
   - 哪种 hook 模式连续输 ≥3 次 → 加进 avoid-slop
   - 哪种平台规则被反复违反 → 在 rules.md 强化
5. **生成 diff 提案**

## 输出格式

写到 `runs/archive/{YYYY-WW}-weekly-review.md`：

```markdown
# Weekly Review {YYYY-WW}

## 1. 本周盘点

| 指标 | 值 |
|---|---|
| 发布数 | N |
| 平台分布 | xhs N, reddit N, ... |
| 24h 数据已收集 | N / N |
| 7d 数据已收集 | N / N |

## 2. 赢家（bookmark rate top 20%）

### {run_slug_1}
- bookmark rate: X%
- 高点: {引用 postmortem 的"可收藏行"}
- 共性候选: {一句话}

### ...

## 3. 输家（bookmark rate bottom 20%）

### {run_slug_n}
- bookmark rate: X%
- 弱点: {引用 postmortem 的"最弱一行"}
- 失败模式: {一句话}

## 4. 共性发现

### 赢家共性
- 模式 A：连续 N 次赢，建议升级
- 模式 B：连续 N 次赢

### 输家共性
- 模式 X：连续 N 次输，建议加 ban

## 5. 规则更新建议（PR 风格）

### voice/voice-profile.md
```diff
+ 新增"我的 5 条始终做"第 6 条：{...}
  原因：本周 3 条赢家都用了这个模式
```

### voice/avoid-slop-zh.md
```diff
+ 新增 A 级第 N 条：{模式}
  原因：本周 X 条输家共有这个模式
```

### platforms/xhs/avoid-slop.md
```diff
- C 级 emoji 配额从 5 调整为 3
  原因：本周限流的 2 条都 emoji 超过 5 个
```

## 6. 待用户决定

- [ ] 上面的 diff 是否合入？合入哪些？（你勾选）
- [ ] 哪些需要再观察一周？
- [ ] 哪些是巧合，不要写进规则？
```

## 规则

- **永远不直接改规则文件**。只生成 diff 提案
- 共性结论要求"≥3 次重复"才能升级为规则。**单次现象不写进规则**
- 区分"巧合"和"模式"：相关性 ≠ 因果。如果不确定，标"待观察"
- 输家分析要给"具体哪一行害的"，不要笼统说"hook 不行"
