# SGLang PR 标题约定

> 基于对 sgl-project/sglang 近期合并 PR 的归纳。  
> **没有强制规范**,但 maintainer 会偏好符合这些约定的标题 —— 利于 scan、利于后续做 changelog。

---

## 两种 prefix 流派

SGLang 社区同时接受两种 prefix,choose one,不要混用:

### A. 方括号式 (更常见于 feature / module 类 PR)

格式: `[Tag] brief description`

常见 Tags (按频率):

- `[Bugfix]` / `[Fix]` — bug 修复
- `[Feature]` — 新功能
- `[New Model]` — 新模型支持
- `[PD]` — prefill-decode disaggregation 相关
- `[LoRA]` — LoRA 支持
- `[Log]` — 日志相关
- `[Spec]` / `[Speculative]` — speculative decoding
- `[Attention]`, `[MoE]`, `[Quant]`, `[Scheduler]`, `[Sampling]` — 按模块
- `[NPU]`, `[AMD]`, `[TPU]`, `[XPU]` — 按硬件
- `[Misc]` — 杂项
- `[Log]` — 日志改动
- `[CI]` — CI/build 相关
- `[Docs]` — 文档

### B. Conventional Commits 式 (更常见于 sgl-kernel / chore / docs)

格式: `<type>(<scope>): brief description`

- `fix`, `feat`, `perf`, `refactor`, `chore`, `docs`, `test`, `style`
- scope 可选: `(models)`, `(kernel)`, `(attention)`, `(server)`, `(ci)`
- scope 可以是硬件: `(npu)`, `(amd)`

---

## 真实合并 PR 示例

每条都是从 sgl-project/sglang 主干合并过的真实 PR 标题 (见 `references/reviewer_pitfalls.md` 里引用的 PR 编号):

```
[2/2] Fused qk_norm_rope for GLM4.6                           # #15305, 带序列标 [i/N]
[Feature] Support llguidance for constrained decoding         # #3298
[New Model] Gemma 4                                           # #21952
[PD] Support page size > 1                                    # #5561
[LoRA] add lora chunked req test and fix lora                 # #23179
[Bugfix] Guard .weight access in DeepseekV2AttentionMLA ...   # #23195
[Log] improve log error message related to mem_fraction_static # #23181

chore: bump sgl-kernel v0.3.6                                 # #9220
feat(observability): add OpenTelemetry tracing for all ...    # #23197
fix: update pr-test-sgl-kernel                                # in #5561 backlog

Enable IndexCache for DeepSeek V3.2                           # #21405 (无 prefix,整句作题)
```

---

## 好标题 vs 坏标题

**好** (#21405):

```
Enable IndexCache for DeepSeek V3.2
```

- 动词开头,祈使现在时
- 有模型上下文 (DeepSeek V3.2)
- 有具体 feature 名 (IndexCache)

**好** (#23181):

```
[Log] improve log error message related to mem_fraction_static
```

- Tag 清晰
- 动词 "improve"
- 具体指向 (mem_fraction_static)

**坏**:

```
fix bug                     # 没信息量
update code                 # 更没信息量
[Feature] improvements      # "improvements" 跟没说一样
Fix the thing that was      # 句子截断
fixed qwen                  # 过去时,且没前缀
```

---

## 三条硬规则

1. **小写开头** (prefix 后的 body)
   - ✅ `[Feature] add support for X`
   - ❌ `[Feature] Add support for X`

2. **不加句号结尾**
   - ✅ `[Fix] correct HCCL port default`
   - ❌ `[Fix] correct HCCL port default.`

3. **祈使现在时**,不要过去时
   - ✅ `add`, `fix`, `support`, `enable`
   - ❌ `added`, `fixed`, `supported`, `enabled`

---

## 两个 title 同时生成的建议

Skill 生成时,给用户 **2–3 个候选**让他挑:

例如改动是"给 Qwen2.5 加 Ascend chunked prefill 支持":

1. `[Feature] support chunked prefill for Qwen2.5 on Ascend`  ← 方括号式,Feature tag
2. `feat(models): support chunked prefill for Qwen2.5 on Ascend`  ← conventional
3. `[NPU] enable chunked prefill for Qwen2.5`  ← 硬件 tag 优先

让用户挑最贴合他想强调的维度。
