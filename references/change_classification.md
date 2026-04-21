# SGLang 改动分类 —— 按路径决定条件必需项

> **用法**: Step 2 按 diff 的文件路径匹配这张表,得出改动类别。类别决定 Accuracy / Benchmarking 是否必需。

---

## 分类表 (从上到下优先匹配)

| 路径模式 | 类别 | Accuracy? | Benchmarking? | PR title prefix 建议 |
|---|---|---|---|---|
| `docs/**`, `**/*.md` 且 **只** 改这些 | `docs-only` | 否 | 否 | `docs:` |
| `.github/**`, `ci/**`, `Dockerfile*`, `scripts/ci/**` | `ci-build` | 否 | 否 | `chore:` 或 `[CI]` |
| `test/**`, `**/test_*.py` 且 **只** 改这些 | `tests-only` | 否 | 否 | `test:` 或 `[Test]` |
| `python/sglang/srt/models/**` | `model` | **是** | 建议 | `[New Model]` / `[Model]` / `feat:` |
| `python/sglang/srt/layers/attention/**` | `attention-kernel` | **是** | **是** | `[Attention]` / `feat:` / `perf:` |
| `python/sglang/srt/layers/moe/**` | `moe-kernel` | **是** | **是** | `[MoE]` |
| `python/sglang/srt/layers/**` (其他) | `layer` | **是** | **是** | `[Layer]` / `perf:` |
| `python/sglang/srt/layers/quantization/**` | `quantization` | **是** | 建议 | `[Quant]` |
| `python/sglang/srt/managers/**` | `scheduler` | 视情况 | **是** | `[Scheduler]` / `perf:` |
| `python/sglang/srt/server/**`, `**/openai_api/**` | `server` | 视情况 | 建议 | `[Server]` / `[API]` |
| `python/sglang/srt/sampling/**` | `sampling` | **是** | 建议 | `[Sampling]` |
| `python/sglang/srt/speculative/**` | `speculative` | **是** | **是** | `[Spec]` / `[Speculative]` |
| `python/sglang/srt/disaggregation/**`, `**/pd_**` | `pd-disagg` | 是 | **是** | `[PD]` |
| `python/sglang/lora/**`, `**/lora/**` | `lora` | 是 | 建议 | `[LoRA]` |
| `sgl-kernel/**` | `sgl-kernel` | **是** | **是** | `kernel:` / `chore:` (对于 bump 版本) |
| `python/sglang/srt/log*/**`, `**/logging.py` | `logging` | 否 | 否 | `[Log]` |
| 混合: 实现 + test 一起改 | 按实现部分分类 | ↑ | ↑ | ↑ |
| 匹配不上 | `misc` | 否 (但要说明) | 否 (但要说明) | `[Misc]` |

---

## 合并规则

一个 PR 动了多个类别时,**取并集**:

- Accuracy: 任一类别需要,就需要
- Benchmarking: 任一类别需要,就需要
- Title prefix: 选最"重"的类别 (新模型 > kernel > layer > server > docs)

**举例**:

- 改了 `models/qwen.py` + `test/test_qwen.py` → `model` (Accuracy 必需)
- 改了 `layers/attention/flashinfer.py` + `docs/flashinfer.md` → `attention-kernel` (Accuracy + Benchmarking 都必需)
- 只改了 `docs/index.md` → `docs-only` (都不需要)

---

## "条件必需"到底怎么判

Accuracy Tests 判定逻辑:

1. 改动**可能**改变模型输出? → 必需
2. 改动**可能**引入数值误差 (quantization, kernel fusion, low-precision)? → 必需
3. 纯 orchestration / scheduling / logging? → 不需要,但说明一下

Benchmarking 判定逻辑:

1. 改动在 **每个 request 的 critical path** 上? → 必需
2. 改动**声称**是性能优化 (title 带 `perf:`, commit message 带 "optimize")? → 必需
3. 纯功能补丁 / bugfix? → 不需要,除非 maintainer 追问

**原则**: 宁可写 `N/A, <reason>`,不要不写。空着等于"没测",reviewer 会问。

---

## 特殊:SGL-Kernel 的多 PR 流程

动 `sgl-kernel/**` 比普通 PR 多一步 (来自 contribution guide):

> Submit a PR to update the sgl-kernel source code **without using it in sglang
> python package** (e.g., #8884). Bump the version of sgl-kernel (e.g., #9220).
> Once merged, this will trigger an automatic release of the sgl-kernel wheel
> to PyPI.

所以动 sgl-kernel 时,**提醒用户**这是一个 PR 序列的一部分,不是单 PR。Skill 在生成描述时应该加一段:

```markdown
## Note on sgl-kernel PR sequence

Per the contribution guide, sgl-kernel changes go through a 3-PR flow:

1. Update kernel source (this PR)
2. Bump sgl-kernel version — separate PR
3. Update `sgl-kernel` version in `sglang/python/pyproject.toml` — separate PR
```

---

## 新 contributor 的坑

几个用户经常混淆的分类:

- **"我改了 server 层的一个 bug,影响返回内容的格式"** —— 这是 `server`,不是 `model`。Accuracy 不是必需,但建议贴一个 before/after 的 API 响应对比。
- **"我给 Qwen 模型加了一个新的 config 选项"** —— 落在 `models/`,Accuracy **必需**。
- **"我只是把一个函数从 A 文件挪到 B 文件"** —— 看挪到哪里。如果是 `srt/**` 下的重构,按目标路径分类,title 用 `refactor:`。
