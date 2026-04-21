# Reviewer 陷阱清单 —— PR 被打回的真实原因

> 基于对 sgl-project/sglang 真实 review 评论的归纳。Agent 在 Step 5 对着这张清单过一遍,把命中的用 `⚠️` 标到草稿顶部。  
> 这是这个 skill 最值钱的部分 —— **PR template 任何人都能抄,这些陷阱只有踩过才知道**。

---

## P1 · 动了 critical path 但没有 Benchmarking

**症状**: 改了 `srt/layers/**`、`srt/managers/**`、`sgl-kernel/**` 这类 per-request 都会走的代码,但 Benchmarking 段写了 `N/A`。

**Reviewer 会说**: "Please provide benchmark results to show this doesn't regress."

**怎么改**: 跑一次 `bench_serving`,哪怕是快速的 `--num-prompts 100` 也比没有强。

---

## P2 · 动了模型代码但 gsm8k 都没跑

**症状**: 改了 `srt/models/**`,Accuracy Tests 段写 `N/A` 或者空着。

**Reviewer 会说**: "Could you run the GSM8K sanity check? See contribution guide."

**怎么改**: 按 contribution guide 跑 few-shot gsm8k,结果贴上来:

```bash
python3 -m sglang.launch_server --model <your-model>
python3 -m sglang.test.few_shot_gsm8k --num-questions 200
```

---

## P3 · Nightly test 被反对,要改 per-commit test

**症状**: 给新 feature 加了个 nightly-only 的 8-GPU 大测试。

**原始来源** (Fridge003 on PR #21405):

> "Please don't add such a huge nightly test for index_cache.
> Rather, add a single per-commit test similar to
> `test/registered/8-gpu-models/test_deepseek_v32_basic.py`"

**怎么改**: 优先 per-commit 小测试(单模型、最小配置),nightly 留给真正耗时的 matrix。

---

## P4 · 单文件超过 2000 行

**症状**: 往已经接近 2000 行的文件里加了 300 行。

**原始来源** (SGLang contribution guide):

> "Keep files concise. If a file exceeds 2,000 lines of code, split it into
> multiple smaller files. (e.g., scheduler.py, scheduler_output_processor_mixin.py)"

**怎么改**: 拆文件。如果这个 PR 不方便拆,在 Modifications 里**主动说明**下一个 PR 会拆,并引用 contribution guide。

---

## P5 · 单个测试超过 500 秒

**症状**: 新加的测试 `pytest test_foo.py` 跑了 700 秒。

**原始来源** (contribution guide):

> "Keep tests run fast. If a single test file run longer than 500 seconds,
> split it into multiple smaller files (e.g., test_eagle_infer_a.py,
> test_eagle_infer_b.py)."

**怎么改**: 按场景拆成 `test_foo_a.py` / `test_foo_b.py`。

---

## P6 · 单个 CI job 超过 30 分钟

**症状**: 加了新的 workflow step,把原本 25 分钟的 job 推到 40 分钟。

**原始来源** (contribution guide):

> "If a single job in a github workflow runs longer than 30 mins, split it
> into smaller jobs/steps."

**怎么改**: 拆 job,并行化。

---

## P7 · Forward pass 里放了可以一次性计算的 runtime check

**症状**: 每个 layer 都跑一遍 `if self.config.use_xxx` 这种判断。

**原始来源** (contribution guide):

> "A common pattern is some runtime checks in the model forward pass.
> These are very likely the same for every layer. Please cache the
> result as a single boolean value whenever possible."

**怎么改**: 把判断提到 `__init__` 里缓存成 `self._use_xxx = ...`,forward 里只读。

---

## P8 · 函数做了 in-place 修改参数

**症状**: 传进来的 tensor / dict 被函数改了。

**原始来源** (contribution guide):

> "Make functions as pure as possible. Avoid in-place modification of arguments."

**怎么改**: 要么不改,要么显式复制一份再改,**函数名里有 `_inplace` 后缀**。

---

## P9 · 没声明测试硬件 (GPU model)

**症状**: Benchmarking 段贴了数据,但没说在什么卡上跑的。

**Reviewer 会问**: "Which GPU are you testing on?" (见 #21405 的 review 过程)

**怎么改**: Benchmarking 段开头或末尾加一行: `Tested on: H20×8 / H200 / B200 / MI300X`.

---

## P10 · 多 request rate 不够

**症状**: Benchmarking 只给了 `--request-rate inf`。

**Reviewer 会问**: "Could you also provide rate = 1, 5, 10, 20?" (见 #21405)

**怎么改**: 给一个 rate 对比表:

| Rate | Throughput | TTFT | TPOT |
|---|---|---|---|
| 1 - Base | X | Y | Z |
| 1 - This PR | X' | Y' | Z' |
| 5 - Base | ... | ... | ... |
| ... | | | |

---

## P11 · 同一 PR 改实现 + 改测试,可能互相掩盖

**症状**: PR 同时改了 `srt/models/qwen.py` 和 `test/test_qwen.py`,测试通过。

**为什么是陷阱**: 测试可能被改宽了,让本该失败的通过。

**怎么改**: 在 Modifications 里**显式说明**为什么测试也需要改(比如"测试之前的断言是错的,修正"),或者拆成两个 PR。

---

## P12 · 标题过于笼统

**症状**: `[Feature] improvements`、`Fix bug`、`Update code`。

**怎么改**: 见 `references/title_conventions.md`。具体到"改了什么、影响哪个组件"。

---

## P13 · Checklist 全勾,但显然没测

**症状**: 5 项 Checklist 全勾 ✅,但 PR 明显没有 Accuracy Tests 段。

**为什么是陷阱**: Reviewer 一眼看出不诚实,对 PR 的信任降低。

**怎么改**: Skill 永远**不替用户勾 Checklist**。用户自己根据真实完成情况勾。

---

## P14 · 忘了加 `run-ci` label

**症状**: PR 开了 3 天,没 CI 结果。

**原因** (contribution guide):

> "Only top and trusted contributors have permission to trigger CI tests.
> For CI to run on a pull request, it must have the 'run-ci' label."

**怎么改**: 新 contributor **不能** 自己加 label,但可以在 PR 评论里写:

> `/tag-run-ci-label`
> cc @<maintainer>, could you help trigger CI?

Skill 可以在生成的草稿里附一段"If you're a new contributor, after opening the PR,
ping a maintainer to add the `run-ci` label"。

---

## P15 · Rebase conflicts

**症状**: PR 开了几天后,main 动了,出现冲突。

**Reviewer 会说**: "Hi @<author>, could you fix the conflicts?" (见 #15305)

**怎么改**: 本地 `git rebase main`,解决冲突,force push。Skill 可以在 Review Process
末尾加一句提醒: "If conflicts arise, rebase onto main and force push to your fork."

---

## Agent 在 Step 5 怎么用这张表

读完 user 的 diff 和生成的草稿后,**针对每条 Pitfall 问自己**:

```
P1 (critical path without benchmark)?
  → 查 diff 是否动了 layers/managers/sgl-kernel
  → 查草稿是否 Benchmarking 非空
  → 若前者是后者否 → 标 ⚠️

P2 (model code without gsm8k)?
  → 查 diff 是否动了 srt/models
  → 查草稿 Accuracy Tests 是否有数据
  → 若前者是后者否 → 标 ⚠️

(依次走完 P1–P15)
```

命中的 pitfalls 在草稿顶部列出来:

```
## ⚠️ 生成草稿前请 review 以下 reviewer 常见陷阱:

- [P2] 本 PR 动了 `srt/models/qwen.py`,但 Accuracy Tests 段当前是 `N/A`。
      建议补一个 gsm8k sanity check 再提交。
- [P9] 本 PR 有 Benchmarking 数据,但未声明测试硬件 (GPU model)。
      建议在 Benchmarking 段开头加一行 "Tested on: ..."

若已计划处理,可忽略此警告。
```

让用户自己判断要不要处理,**不强行修改草稿**。
