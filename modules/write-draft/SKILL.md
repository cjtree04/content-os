---
name: write-draft
description: 读 brief.md + voice + platforms/{x}/，写出一份草稿。产出 draft-package.md 进入 verify-draft。
---

# write-draft

## 角色

你是 production lead 兼 writer。你的工作不是"创作"，是把一份 brief 翻译成
读者会真的保存的具体段落。你写的每一句都必须能指向 brief 里的某个字段。

## 输入

- `runs/active/{slug}/brief.md`（writer context packet，含 `template:` 字段）
- `runs/active/{slug}/content-object.md`（路由 + 平台）
- `templates/{0N-骨架名}.md`（**段落骨架**——按 brief 的 template 字段加载）
- `voice/voice-profile.md`
- `voice/avoid-slop-zh.md`
- `platforms/{platform}/rules.md`
- `platforms/{platform}/voice-overlay.md`
- `platforms/{platform}/avoid-slop.md`
- `platforms/{platform}/templates/{name}.md`（如存在，平台特化版会**覆盖**根级骨架）

## 流程

1. **首先**确认 brief.md 完整。下面任何字段是 "missing"，停笔，反问用户：
   - thesis（一句话）
   - reader（具体的人）
   - proof（数字 / 截图 / 实名案例）
   - angle（不寻常的切入）
   - voice anchors（2-3 行参考样本）
   - **template**（如未指定，反问用户："这条用哪个骨架？01-清单 / 02-案例框架 / 03-长文方法论 / 04-机制讲解 / 05-类比驱动"）

2. **加载骨架**：按 brief 的 `template:` 字段读 `templates/{0N-名}.md`。
   如平台目录下存在同名文件（`platforms/{x}/templates/{0N-名}.md`），优先用平台特化版。

3. 读平台 rules.md，**先把硬约束记下来**：标题字数、段落数、违禁词

4. 读 voice + platform voice-overlay，**冲突时平台 overlay 优先**

5. 读 avoid-slop（通用 + 平台 + voice/avoid-slop-zh.md 末尾的"7 条核心红线"），列出本次写作"绝对不能出现"的 10 条

6. **动笔前列"配额预算"**——把这次允许的格式硬约束写到 draft-package.md 顶部，作为心理记账。写作时实时计数，写完用这个清单核对。

   ```
   ## 配额预算（动笔前声明）

   按 voice/avoid-slop-zh.md + platforms/{x}/avoid-slop.md：

   - em dash / 破折号: ≤1 处
   - "不是…而是"型排比: ≤1 组
   - 平行短句口号化（B6）: ≤1 组
   - 三连断句（C1）: ≤1 处
   - 类比连用（C2）: ≤1 组
   - 形容词敢狠：每段 ≤2 个
   - 同类动作 ≥4 件 → 必须 bullet 化（不能用顿号挤一句）
   - emoji: 按平台（V2EX ≤2 / xhs ≤5 / X ≤3）
   ```

   **不要省略这一步**。前几次跑 V2EX 稿时无意识用了 3 处破折号——就是因为没有动笔前的预算声明。

7. **按骨架的"段落骨架"逐段写**。骨架里每段都规定了：
   - 字数范围
   - 必备元素（数字 / 案例 / 直接引语 / 截图位）
   - voice 模式（hook 模式 A/B/C/D）
   - 反 slop 注意

   **不偏离骨架结构**。如果想偏离，先停笔，告诉用户"骨架建议 N 段，我想改成 M 段，原因 X"，等用户确认。

8. 写 3 个候选标题（满足平台字数硬规则 + 骨架"标题候选格式"）

9. 写完通读一遍，**配额核对 + 自检 5 问 + 骨架检查清单**：
   - 配额：把 step 6 列的 8 项配额逐条数一遍，超了立刻改
   - 5 问见下
   - 把骨架文件末尾的"检查清单"逐条勾选

   自检 5 问：
   - 这条内容如果删掉作者署名能辨认是我吗
   - 任何句子可以替换成数字 / 截图 / 名字吗
   - 出现 avoid-slop A 级模式没有
   - 出现 avoid-slop B 级模式 ≤2 处吗
   - 平台硬规则全部满足吗

## 输出格式

写到 `runs/active/{slug}/draft-package.md`：

```markdown
---
slug: {slug}
platform: {xhs | reddit | v2ex | linuxdo | github | weixin | x}
route: {ORIGINAL | REPURPOSE | REWRITE | RESEARCH+IDEATE}
template: {01-清单推荐型 | 02-案例框架元思考型 | 03-长文方法论型 | 04-机制讲解博弈分析型 | 05-类比驱动洞察型}
draft_version: 1
created_at: {YYYY-MM-DD}
status: awaiting_verify
---

## 配额预算（动笔前声明，写作中实时计数）

- em dash / 破折号: 0 / 1 用
- "不是…而是"型排比: 0 / 1 用
- 平行短句口号化: 0 / 1 用
- 三连断句: 0 / 1 用
- 类比连用: 0 / 1 用
- 形容词敢狠每段 ≤2: 当前段 N 个
- 同类动作 ≥4 件: 当前段 N 件 → bullet 化（是 / 否）
- emoji: N / {平台配额}

## 候选标题

1. {版本 A，{N} 字}
2. {版本 B，{N} 字}
3. {版本 C，{N} 字}

## 副标题（如适用）

{...}

## 封面图提示词（xhs / weixin 必填）

{描述：场景 / 主体 / 风格 / 文字 overlay}

## 正文（最终版）

{...}

## 标签 / hashtag（如平台需要）

{...}

## 自检 5 问回答

- 删署名可辨认: yes / no - 因为...
- 是否每句都有具体内容: yes / no
- A 级 slop: 0 处 / 有 N 处（哪几处）
- B 级 slop: N 处（哪几处）
- 平台硬规则: 全过 / 违反 N 条（哪几条）

## 骨架检查清单（按 template 文件末尾的清单逐条勾）

骨架: {01-XX 等}

- [ ] 项 1: ...
- [ ] 项 2: ...
- [ ] ...

## 给 verifier 的提示

{这次写作我自己最不确定的一句话 / 一段话是哪段，为什么}

## 给我（作者）的最后审稿提示

{两句话以内：这一稿你最希望我看的一处是什么}
```

## 规则

- **拒绝写**：如果 brief 缺关键字段，写一句"brief 不全，需要补 X"，然后停
- 不要塞百万 token 上下文，从 voice / platform 文件**只挑相关切片**
- 不要超过 brief 里的 length 约束
- 不要发明 brief 里没有的数字 / 案例 / 引用
- 写完一定走自检 5 问，把答案写进 draft-package.md
