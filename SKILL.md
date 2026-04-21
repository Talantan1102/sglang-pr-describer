---
name: sglang-pr-describer
description: |
  Draft a pull request description conforming to the sgl-project/sglang
  community conventions. Use when the user has staged or committed changes
  in an sglang fork and wants to open (or draft) a PR — they'll say things
  like "帮我写 PR 描述"、"生成 sglang PR"、"draft a PR for these changes"、
  "按社区规范写"、"write a pr description"、"PR template". The skill reads
  the local git state (branch, remote, diff, recent commits), classifies
  the change (new model / kernel / server / docs / bugfix / perf / chore),
  fills the Motivation / Modifications / Accuracy Tests / Benchmarking /
  Checklist / Review Process sections, flags which sections are CONDITIONALLY
  REQUIRED (accuracy/benchmark for model-output-changing code), and shows
  the draft for user confirmation before writing it to PR-DESCRIPTION.md
  or copying to clipboard. Do NOT use for: non-sglang repos (different
  conventions), PRs that are already open and just need a comment (use a
  different skill), or code review write-ups. Do NOT auto-push or
  auto-open the PR — the skill stops at a local draft file for the user
  to paste into GitHub.
---

# SGLang PR Describer

按 sgl-project/sglang 社区真实规范，把本地改动变成一份结构完整、reviewer 一看就知道该怎么 review 的 PR 描述。

## 为什么要这个 skill

SGLang 的 PR template 在 `.github/PULL_REQUEST_TEMPLATE.md` 里 GitHub 会自动填，
但**真正决定 PR 被不被 merge 的知识**在 template 之外：

- 哪些改动**必须**带 `Accuracy Tests`（动了模型输出）
- 哪些改动**必须**带 `Benchmarking`（动了 critical path）
- 什么样的 `Modifications` bullet 足够让 reviewer 看懂
- PR 标题的 prefix 约定（`[Feature]`、`[Bugfix]`、`[PD]`、`[LoRA]`、`[Log]`、`chore:`、`feat:` 等）
- `run-ci` label 怎么拿、CI 怎么 rerun
- 哪些"潜规则"会让你被打回（见 `references/reviewer_pitfalls.md`）

这些隐性知识散落在 maintainer 的 review comment 里。这个 skill 把它们固化成
**Agent 能执行的指令**。

## 何时使用

- 用户在本地 sglang fork 上改完代码、提了 commit，想要开 PR
- 用户说「帮我写 PR 描述」、「按社区规范生成」、「draft a PR」
- 用户粘了一段 `git diff` 或 `git log` 问「这要怎么描述」

## 何时**不**使用

- 非 sgl-project/sglang 的 repo — 规范不同，用别的 skill
- PR 已经开了，现在只是要补充评论 — 用 issue-reply 类 skill
- 用户只想知道"这是什么改动",不打算发 PR — 直接答就行

## 必须从用户/上下文问清楚的输入

分两档:**总是必需** 在 Step 1 汇总,**条件必需** 在 Step 3 按分类结果索要。

### 总是必需 (Step 1 收集)

1. **改动范围** — 从 `git diff --stat main...HEAD` 自动读
2. **当前分支** — 从 `git rev-parse --abbrev-ref HEAD` 自动读,且不能是 `main`
3. **目标上游** — 默认 `sgl-project/sglang` 的 `main`
4. **工作区是否干净** — `git status` 非空的话要在 Step 3 问用户
5. **这次改动的动机** — **必须问用户**,git 里没有

### 条件必需 (Step 3 收集,由 Step 2 分类决定)

Step 2 命中对应条件时,**这些项转为必需**,不问就不能进入 Step 5 填充:

6. **Accuracy 数据** — 当分类要求 Accuracy Tests (`model` / `attention-kernel` / `moe-kernel` / `quantization` / `sampling` / `speculative`)
7. **Benchmarking 数据** — 当分类要求 Benchmarking (`attention-kernel` / `moe-kernel` / `scheduler` / `sgl-kernel` / `pd-disagg` / 声称 perf)
8. **测试硬件 SKU** — 只要有 Benchmarking,就必须声明 (P9 陷阱)

### 选填

9. 相关 issue 编号 ("ref #N" / "fix #N")
10. 已有的 profiling trace / 外部文档链接

### 两条关键约束

- **动机 (Motivation) 必须用户亲口说。** Agent 从 diff 看得出"做了什么",看不出"**为什么做**";强行编会被 reviewer 打回。
- **条件必需项必须在 Step 3 向用户索取,不能由 Agent 单方面填 `TBD` / `N/A` 兜底。** 这是本 skill 的头号失败模式,详见 Step 3。

## 工作流

### Step 1 · 摸清本地状态

执行并汇总:

```bash
git rev-parse --abbrev-ref HEAD                     # 当前分支
git remote -v                                       # 有没有配 upstream
git log --oneline main..HEAD 2>/dev/null || \
  git log --oneline -10                             # 这次 PR 包含哪些 commit
git diff --stat main...HEAD 2>/dev/null || \
  git diff --stat HEAD~5                            # 改动的文件
```

**硬门闸**:

- 当前分支是 `main` / `master` → 拒绝生成,告诉用户"按 SGLang 规范
  不能从 main 发 PR,请 `git checkout -b <feature/xxx>` 后再来"
- `git diff` 完全为空 → 告诉用户没改动

### Step 2 · 分类改动

按改动路径匹配到 **SGLang 的改动类别**(详见 `references/change_classification.md`):

| 路径模式 | 类别 | 条件必需项 |
|---|---|---|
| `python/sglang/srt/models/**` | 新模型 / 模型改动 | **Accuracy Tests 必需**,Benchmarking 建议 |
| `python/sglang/srt/layers/**`, `sgl-kernel/**` | Kernel / Layer | **Accuracy + Benchmarking 都必需** |
| `python/sglang/srt/server/**`, `**/openai_api/**` | Server / API | Benchmarking 建议,Accuracy 视情况 |
| `python/sglang/srt/managers/**` | Scheduler / Core | **Benchmarking 必需**,Accuracy 视情况 |
| `docs/**`, `**/*.md` 且只改这些 | Docs | Accuracy/Benchmarking 都不需要 |
| `.github/**`, `ci/**`, `Dockerfile*` | CI / Build | 不需要,但 PR 标题前缀 `chore:` |
| `test/**` 且只改这些 | Tests | 不需要 |
| 跨多个类别 | 取并集,按"最严格"的走 | —— |

把分类结果清单列给用户,**让他确认**或修正。

### Step 3 · 数据收集门闸 (BLOCKING GATE)

Step 2 的分类若命中任何"条件必需"项,**必须在此停下,不能直接进 Step 4**。
按下面的清单向用户索要数据,**收到用户答复后**才能继续。

**这一步存在的原因**: 如果 Agent 直接用 `TBD` / `N/A` 兜底生成草稿,等于把"数据缺失"推给 reviewer,reviewer 一眼就能看出 PR 没准备好。该问的必须在开草稿前问。这是本 skill 的头号失败模式。

**按分类索要的具体内容**:

- **Accuracy 条件必需** (`model` / `attention-kernel` / `moe-kernel` / `quantization` / `sampling` / `speculative`):
  - 测过的模型 + 配置 (TP 规模、graph on/off、MTP 有无、变体)
  - 评测工具 + 原样命令 (`lm_eval` / `few_shot_gsm8k`, 含 `--num-questions`)
  - 每组的具体分数 (gsm8k / ceval / 其他; 带 stderr 最佳)
  - 参照 baseline (GPU main / 上一版同 backend / 等)

- **Benchmarking 条件必需** (`attention-kernel` / `moe-kernel` / `scheduler` / `sgl-kernel` / `pd-disagg` / `speculative` / 声称 perf):
  - `bench_serving` 完整命令 (input/output len、num-prompts、request-rate)
  - 完整 `============ Serving Benchmark Result ============` 输出块 (本 PR + baseline 各一份)
  - 是否覆盖多 request rate (reviewer 常问 1 / 5 / 10 / 20, 见 P10)
  - **硬件 SKU** — H20×8 / H200 / B200 / MI300X / Ascend 910B 等 (P9,必须声明)

- **工作区未提交改动** (`git status` 非空):
  - 这些文件要不要并入本 PR?
  - 并入 → Modifications 要扩,Accuracy/Benchmarking 覆盖范围可能也要扩
  - 不并入 → 草稿里不提,提醒用户 commit 前 `git stash` 或 revert

**一次问完,别反复打扰**。推荐格式:

```
按 Step 2 分类 (<classes>),本 PR 开草稿前还需要以下信息:

精度 (条件必需):
  1. <具体问题>
  2. <具体问题>

性能 (条件必需):
  3. <具体问题>
  4. 测试硬件 SKU?

其他:
  5. 未提交改动的去向?
```

**用户的三种回复模式**:

| 用户回复 | 处理方式 |
|---|---|
| 贴了完整数据 | 正常进 Step 4,用数据填充 |
| "先出草稿,这几项我之后自己填" | 进 Step 4,对应段写 `TBD — 用户明确延后`;在最终回复开头**单独列出**还有哪几项待补 |
| "这个 PR 不适用" (例如纯 refactor 无行为变化) | 按不需要处理,写 `N/A — <用户给的原因>` |

**绝不**在用户没表态的情况下,由 Agent 单方面把条件必需项降级为 `TBD` / `N/A`。

---

### Step 4 · 生成 PR 标题

按 `references/title_conventions.md` 的规则:

- Prefix (二选一):
  - **方括号式**: `[Feature]`、`[Bugfix]`、`[Fix]`、`[PD]`、`[LoRA]`、`[Log]`、`[New Model]`、`[Misc]`
  - **Conventional commit**: `feat: …`、`fix: …`、`perf: …`、`chore: …`、`docs: …`、`refactor: …`
- Body: 小写开头,祈使现在时,不加句号,≤ 72 char
- 有关联 issue 时在 body 里提一下不是在 title 里 (title 空间珍贵)

生成 2–3 个候选,让用户挑。

### Step 5 · 按真实 template 填充各 section

打开 `references/pr_template.md` 看完整真实 template,按下面顺序填:

1. **Motivation** (必需)
   - 一两句话说清"**为什么**做这件事"
   - 有 issue 关联就写 `fix #N` 或 `ref #N`
   - **不能只复述 Modifications 的内容**

2. **Modifications** (必需)
   - Bullet list,每条写一个**有辨识度的具体改动**
   - ❌ "Refactor the code" ✅ "Port IndexCache from THUDM/IndexCache into `deepseek_v2.py`,
     add `skip_topk` / `next_skip_topk` flags"
   - 如果改动 ≥ 5 处,分子标题分组

3. **Accuracy Tests** (类别要求时必需)
   - 给出可复现的启动命令 (`sglang.launch_server` 或 `sglang serve`)
   - 给出评估命令 (`lm_eval` / `few_shot_gsm8k` / 自定义测试)
   - **对比表格**: 这个 PR 的结果 vs main 的结果
   - 不需要的类别 → 写 `N/A, <class>类改动不影响模型输出`

4. **Benchmarking and Profiling** (类别要求时必需)
   - 给出 `bench_serving` 命令
   - 给出**两组完整的 benchmark 输出** (this PR / main)
   - 人工总结改进百分比: Throughput `+X%`, TTFT `-Y%`, TPOT `-Z%`
   - 不需要的类别 → 同上写 `N/A`

5. **Checklist** (5 项固定,照抄)
   - `[ ] Format your code according to the [Format code with pre-commit]...`
   - `[ ] Add unit tests according to the [Run and add unit tests]...`
   - `[ ] Update documentation according to [Write documentations]...`
   - `[ ] Provide accuracy and speed benchmark results...`
   - `[ ] Follow the SGLang code style [guidance]...`
   - 哪些能勾哪些不能,**Agent 不替用户勾** — 这是用户对自己工作的承诺

6. **Review Process** (固定 4 步,照抄)
   - 列出 `/tag-run-ci-label`、`/rerun-failed-ci`、`/tag-and-rerun-ci` 等命令
   - 提示"需要 CODEOWNERS approval"

### Step 6 · 过 reviewer 陷阱清单

生成草稿后,对着 `references/reviewer_pitfalls.md` 过一遍。每条都检查,把命中的用
`⚠️` 标在草稿顶部给用户看:

- 文件超过 2000 行? → 建议拆文件
- 单个测试运行超过 500 秒? → 建议拆测试
- 加了 nightly test? → 建议改 per-commit test (这是 Fridge003 在 PR #21405 说过的)
- 动了 critical path 但没有 benchmark? → 标红
- 同一 PR 改了实现又改了对应测试? → 提醒 reviewer 可能问

这是 skill 区别于 "通用 PR 生成器" 的关键:**带审查视角的自检**。

### Step 7 · 给用户看草稿 + 写文件

回复用户:

```
已按 SGLang 社区规范生成 PR 描述草稿 (标题 + 正文)。
<⚠️ 陷阱清单 (如有)>

---
<完整草稿>
---

接下来:
- 满意 → 保存到 PR-DESCRIPTION.md? (回复「存」)
- 想改某处 → 告诉我改哪里
- 直接去 GitHub 贴 → 回复「复制」,我不存盘
```

用户确认后:
- 「存」 → 写到 `./PR-DESCRIPTION.md`,告诉用户路径
- 「复制」 → 把完整 markdown 再打印一遍方便整段复制
- **不** 跑 `gh pr create`,不做 push —— 这个 skill 只管生成,不管发布

## 回复前自检清单

Agent 输出最终草稿前,过一遍。**任一项不满足,补齐再输出。**

- [ ] **Step 1**: git 状态是真跑了命令读出来的,不是编的?
- [ ] **Step 2**: 分类是查了 `change_classification.md` 的?分类结果给用户确认过?
- [ ] **Step 3 (门闸)**: 条件必需项触发时,我**真的向用户问了、也收到答复**了吗?
  - 若用户回复"先出草稿",我在最终回复开头单独列了待补项吗?
  - **没经用户表态就把条件必需项降级为 `TBD` / `N/A` —— 违反门闸,打回重做。**
- [ ] **Step 5**: Motivation 是用户亲口说的?不是从 diff 推的?
- [ ] **Step 5**: 我没替用户勾 Checklist 任何一项?
- [ ] **Step 6**: 对着 `reviewer_pitfalls.md` 逐条过了?命中的在草稿顶部标了 `⚠️`?
- [ ] **Step 7**: 草稿给用户看过、收到"存"/"复制"确认再写文件?

---

参考文件:

- `references/pr_template.md` —— SGLang PR 的真实 template 逐节说明(含示例)
- `references/change_classification.md` —— 按路径分类 + 条件必需项映射
- `references/title_conventions.md` —— PR 标题 prefix 约定 + 好/坏例子
- `references/reviewer_pitfalls.md` —— 历史 PR 被 reviewer 打回的真实原因
