# SGLang PR Template — 逐节说明与示例

> **来源**: 基于 sgl-project/sglang 真实合并 PR 的归纳（如 #21405 IndexCache for DeepSeek V3.2、#3156 FP8 unit tests、#4770 DeepEP dp attention）。  
> **用法**: 生成 PR 描述时按此顺序填各 section。标 *条件必需* 的 section,Agent 要根据改动类别判断是否必需。

## Template 骨架

```markdown
## Motivation
<why this PR exists — 1-2 sentences, with issue refs if any>

## Modifications
<what specifically was changed — bullet list>

## Accuracy Tests
<only required for model-output-changing code; otherwise write N/A>

## Benchmarking and Profiling
<only required for perf-critical paths; otherwise write N/A>

## Checklist
- [ ] Format your code according to the [Format code with pre-commit](https://docs.sglang.io/developer_guide/contribution_guide.html#format-code-with-pre-commit).
- [ ] Add unit tests according to the [Run and add unit tests](https://docs.sglang.io/developer_guide/contribution_guide.html#run-and-add-unit-tests).
- [ ] Update documentation according to [Write documentations](https://docs.sglang.io/developer_guide/contribution_guide.html#write-documentations).
- [ ] Provide accuracy and speed benchmark results according to [Test the accuracy](https://docs.sglang.io/developer_guide/contribution_guide.html#test-the-accuracy) and [Benchmark the speed](https://docs.sglang.io/developer_guide/contribution_guide.html#benchmark-the-speed).
- [ ] Follow the SGLang code style [guidance](https://docs.sglang.io/developer_guide/contribution_guide.html#code-style-guidance).

## Review Process
1. Ping Merge Oncalls to start the PR flow. See the [PR Merge Process](https://github.com/sgl-project/sglang/blob/main/.github/MAINTAINER.md#pull-request-merge-process).
2. Get approvals from [CODEOWNERS](https://github.com/sgl-project/sglang/blob/main/.github/CODEOWNERS) and other reviewers.
3. Trigger CI tests with [comments](https://docs.sglang.io/developer_guide/contribution_guide.html#how-to-trigger-ci-tests) or contact authorized users to do so.
   - `/tag-run-ci-label`, `/rerun-failed-ci`, `/tag-and-rerun-ci`
4. After green CI and required approvals, ask Merge Oncalls to merge.
```

---

## Section 逐节说明

### `## Motivation` (必需)

**回答"为什么"**。Reviewer 扫 PR 的第一件事就是看这里决定"值不值得 review"。

**格式约定**:

- 1–2 句,最多 3 句
- 经常就是 `fix #<issue-N>` 或 `ref #<N>`,如果 issue 里已经把背景讲清楚了,就不要在 PR 里重复
- 多 commits 的 PR 用一句话总括动机,不要把每个 commit 的动机都列出来

**好例子** (来自 #21405):

```markdown
## Motivation

fix #21286
```

就这么短。因为 issue #21286 里把 IndexCache 是什么、为什么要 port 讲得很清楚了。

**好例子** (来自 #4770):

```markdown
## Motivation

Previously, DeepEP only supported cases where dp = tp in the dp attention.
This PR extends support to the case where 1 <= dp < tp.
```

一句话画出"before → after"的对比。

**坏例子** (应避免):

```markdown
## Motivation

Improve performance.
```

(太空,任何 PR 都能这么写)

```markdown
## Motivation

This PR adds IndexCache support. It modifies deepseek_v2.py to add
skip_topk flag. It also adds unit tests ...
```

(这是 Modifications 的内容,不是 Motivation)

---

### `## Modifications` (必需)

**回答"做了什么"**。Bullet list,每条一个**可辨识**的具体改动。

**好例子** (来自 #21405):

```markdown
## Modifications

- Port https://github.com/THUDM/IndexCache
- add ut for deepseek-v3.2
```

**好例子** (来自 #3298,更详细):

```markdown
## Modifications

Added llguidance constrained backend to support masked decoding &
json/ebnf/regex testcases. We have plan to further support fast-forward
decoding in the near future.
```

**规模建议**:

- 改动 ≤ 3 处: 短 bullets 就行
- 改动 4–10 处: 正式 bullet list,每条 1 句
- 改动 > 10 处: 用子标题分组 (比如 "### Core changes" / "### Tests" / "### Docs")

---

### `## Accuracy Tests` (条件必需)

**什么时候必需**: 改动可能影响模型输出。包括:

- `python/sglang/srt/models/**` 里的任何改动
- `python/sglang/srt/layers/attention/**`, `python/sglang/srt/layers/moe/**`
- 量化相关 (`quantization/**`)
- Sampling (`sampling/**`)
- Speculative decoding

**什么时候不需要**: 纯 docs / CI / build / server 层 refactor / logging 改动

**格式**:

1. 启动命令块
2. 评估命令块
3. 对比表格 (this PR 和 main,至少一个模型)

**好例子** (来自 #21405):

```markdown
## Accuracy Tests

```
python3 -m sglang.launch_server \
  --model-path /ssd/hf_models/DeepSeek-V3.2-Exp --tp 8 \
  --mem-fraction-static=0.9 --tool-call-parser deepseekv32 \
  --reasoning-parser deepseek-v3 \
  --json-model-override-args '{"index_topk_freq": 4}'
```

```
lm_eval --model local-completions \
  --model_args "base_url=http://127.0.0.1:30000/v1/completions,\
model=/ssd/hf_models/DeepSeek-V3.2-Exp,num_concurrent=100,\
tokenized_requests=False" \
  --tasks gsm8k
```

gsm8k with DeepSeek-V3.2-Exp with this PR:

|Tasks|Version|     Filter     |n-shot|  Metric   |   |Value |   |Stderr|
|-----|------:|----------------|-----:|-----------|---|-----:|---|-----:|
|gsm8k|      3|flexible-extract|     5|exact_match|↑  |0.9583|±  |0.0055|

main:

|Tasks|Version|     Filter     |n-shot|  Metric   |   |Value |   |Stderr|
|-----|------:|----------------|-----:|-----------|---|-----:|---|-----:|
|gsm8k|      3|flexible-extract|     5|exact_match|↑  |0.9598|±  |0.0054|
```

**关键**: 两张表的分数**不需要完全相等**,只要 stderr 内就行。reviewer 看的是"没有明显劣化"。

**不需要时怎么写**:

```markdown
## Accuracy Tests

N/A — this PR only touches the scheduler logic and does not affect
model outputs.
```

---

### `## Benchmarking and Profiling` (条件必需)

**什么时候必需**: 动了 critical path (scheduler, kernel, attention, moe, dispatch)。

**格式**:

1. `bench_serving` 命令
2. 两组完整输出 (this PR / main)
3. 改进汇总行: `Throughput ~+X%`, `TTFT ~-Y%`, `TPOT ~-Z%`

**好例子** (来自 #21405):

```markdown
## Benchmarking and Profiling

Throughput improved ~ +6.4%
TTFT improved ~ -5.4%
TPOT improved ~ -5.5%

```
python3 -m sglang.bench_serving \
  --backend sglang \
  --host 127.0.0.1 \
  --port 30000 \
  --model /ssd/hf_models/DeepSeek-V3.2-Exp \
  --dataset-name random \
  --num-prompts 500 \
  --random-input-len 1024 \
  --random-output-len 512
```

this PR:

```
============ Serving Benchmark Result ============
Backend:                                 sglang
...
Request throughput (req/s):              4.42
Input token throughput (tok/s):          2236.90
Output token throughput (tok/s):         1163.42
...
```

main:

```
============ Serving Benchmark Result ============
Backend:                                 sglang
...
Request throughput (req/s):              4.15
Input token throughput (tok/s):          2101.31
Output token throughput (tok/s):         1092.90
...
```
```

**常见追加要求** (reviewer 可能问):

- 不同 request rate (1, 5, 10, 20) —— 见 #21405 的 review 过程
- 硬件平台声明 —— "H20x8" / "H200" / "B200" / "MI300X"

---

### `## Checklist` (必需 5 项固定)

**照抄,Agent 一项都不能替用户勾**。用户自己根据实际完成情况勾选。

5 项内容 (不要改措辞):

1. Format your code according to the [Format code with pre-commit]
2. Add unit tests according to the [Run and add unit tests]
3. Update documentation according to [Write documentations]
4. Provide accuracy and speed benchmark results according to [Test the accuracy] and [Benchmark the speed]
5. Follow the SGLang code style [guidance]

每条后面都是一个到 https://docs.sglang.io/developer_guide/contribution_guide.html 的锚点链接。**链接不能漏**,漏了 reviewer 能一眼看出你没看 template。

---

### `## Review Process` (必需 4 步固定)

内容完全照抄 (见顶部骨架)。**不能省略这段**,很多 contributor 忘了加,reviewer 会补评论补上 —— 那会拖慢 PR。

关键是这段里的几个 slash command,**要让用户知道** (skill 可以在给草稿时附带说明):

- `/tag-run-ci-label` —— 加 `run-ci` label 让 CI 跑
- `/rerun-failed-ci` —— 重跑失败的 CI
- `/tag-and-rerun-ci` —— 两个都做

但**只有授权用户能触发**。新 contributor 需要找 maintainer。
