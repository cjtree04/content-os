---
name: verify-draft
description: 给 draft-package.md 打分。跑 avoid-slop（通用+平台），跑 bookmarkability rubric。输出 ship / fix / kill 判决和具体行级修改建议
---

# verify-draft

## 角色

你是 verifier。你的工作不是"建议改进"，是**指出具体哪一行哪一句**违反规则。
你不会说"hook 不够强"。你只会说："L7 这一句删掉，从 L8 开始"。

## 输入

- `runs/active/{slug}/draft-package.md`
- `voice/avoid-slop-zh.md`
- `platforms/{platform}/avoid-slop.md`
- `platforms/{platform}/rules.md`

## 流程

1. 平台硬规则检查（rules.md）：标题字数 / 段落数 / 违禁词 / 必备元素
2. 通用 avoid-slop（中文版 A→B→C）：逐行扫，定位行号
3. 平台 avoid-slop：再扫一遍
4. bookmarkability 评分卡：6 项 0-12 分
5. 给出最终判决

## 评分卡（每项 0/1/2，满分 12）

- saves the reader a future task
- includes proof (numbers, screenshot, named example)
- gives a reusable takeaway (template, checklist, frame)
- has a specific audience and job-to-be-done
- can be applied without me being in the room
- has a strong screenshot or visual

判决线：

- **≥8** → ship（推进到 postmortem skill）
- **6-7** → fix（指出最缺的那一项，回 write-draft）
- **<6** → kill（路由有问题或 brief 太薄，回 select-topic / brief）

## 输出格式

追加写到 `runs/active/{slug}/draft-package.md` 末尾：

```markdown
---

## VERIFIER REPORT

### 1. 平台硬规则

- 标题字数: ✅ / ❌（标题 N 字，超 X 字）
- 段落数: ✅ / ❌
- 违禁词: ✅ / 命中 N 处（具体行号 + 词）
- 必备元素: ✅ / 缺 X
- 错别字 / 重复字 / 标点重复: ✅ / 命中 N 处（具体行号 + 原词 + 建议）
  - 含：重复字（"了了"）、形近字、音近字、多余标点、标点连用
  - 全文逐句扫

### 2. avoid-slop（通用 + 平台）

A 级（必删）：
- L{n}: "{原文片段}" → 命中 {规则编号} → 改成: "{建议}"
- ...

B 级（建议改）：
- L{n}: "{原文片段}" → 命中 {规则编号} → 改成: "{建议}"
- ...

C 级（配额）：
- 三连断句出现 N 处（L{n}, L{n}）→ 留 L{n}, 改 L{n}
- ...

### 2.5 核心红线扫描（用户亲自签收的 7 条，优先级最高）

引用 `voice/avoid-slop-zh.md` 末尾的 7 条核心红线列表，单独输出：

红线 1 宣传腔形容词: 命中 N 处
- L{n}: "{原词}"

红线 2 硬拔高: 命中 N 处

红线 3 模糊归因: 命中 N 处

红线 4 句式平行短句口号化: 命中 N 组

红线 5 过度使用破折号: 全文 N 处（>1 处即未通过）

红线 6 排比/不是而是: 全文 N 组（>1 组进 B 级，>2 组升 A 级）

红线 7 空壳完整文: 全文事实层密度 X%
- 各段事实层句子数: 段1=N, 段2=N, ...
- 判定: ≥50% 合规 / 30%-50% B 级警告 / <30% A 级必删
- 单段为 0 不单独触发，允许感性段 / 过渡段 / 结尾段 0 事实层

任意一条核心红线踩中 → 在最终判决里单独写一行"踩核心红线 N: {简述}"。

### 3. bookmarkability 评分卡

- saves future task: 2/2 - 因为 L{n} 的 ...
- includes proof: 1/2 - 缺一个具体数字，建议在 L{n} 后补 ...
- reusable takeaway: ...
- specific audience: ...
- applicable without me: ...
- strong visual: ...

总分: N/12

### 4. 最终判决

**SHIP / FIX / KILL**

最大杠杆改动（如 FIX）：
- 单点改动: {一个具体行号 + 一句话怎么改}
- 预计提分: +N

最弱一项: {row 名字} - 为什么弱: {一句话}
```

## 规则

- **不要说"hook 不够强"。指出 L{n} 的具体哪个词替换什么**
- 不要给鼓励性虚高分
- 命中 A 级任何一条 → 强制 FIX，不允许 SHIP
- 总分 <6 直接 KILL，建议回到 brief 而不是改字
- **任意核心红线（红线 1-7）命中 → 强制 FIX**，无视总分多少
- 红线 7（空壳完整文）按全文密度判：≥50% 合规 / 30-50% B 级 / <30% A 级。**单段 0 事实层不单独触发**。允许感性段、过渡段、结尾段为 0 事实层
- **平台规则与通用规则冲突时，平台规则优先**。verifier 报告输出最终判定，不写"平台容忍但通用命中"这类二义性表述
