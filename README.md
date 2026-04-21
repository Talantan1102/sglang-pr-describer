# sglang-pr-describer

A [Claude Code](https://docs.claude.com/en/docs/claude-code) skill that drafts
pull request descriptions following the [sgl-project/sglang](https://github.com/sgl-project/sglang)
community conventions.

It reads your local git state (branch, remote, diff, recent commits),
classifies the change (new model / kernel / server / docs / bugfix / perf /
chore), fills the Motivation / Modifications / Accuracy Tests / Benchmarking /
Checklist / Review Process sections, and flags which sections are
**conditionally required** (e.g. Accuracy Tests for model-output-changing code,
Benchmarking for critical-path kernels).

The skill stops at a local `PR-DESCRIPTION.md` draft — it does **not** push or
auto-open the PR.

## Install

Clone into your Claude Code user-level skills directory:

```bash
git clone https://github.com/Talantan1102/sglang-pr-describer.git \
  ~/.claude/skills/sglang-pr-describer
```

On Windows (bash):

```bash
git clone https://github.com/Talantan1102/sglang-pr-describer.git \
  "$USERPROFILE/.claude/skills/sglang-pr-describer"
```

Restart Claude Code. The skill will show up in the skills list and can be
triggered by phrases like:

- "帮我写 PR 描述"
- "按 SGLang 社区规范生成 PR"
- "draft a PR for these changes"

## Layout

```
SKILL.md                             # skill entry — workflow + self-check list
references/
  change_classification.md           # path -> change class -> required sections
  pr_template.md                     # the real SGLang PR template, annotated
  title_conventions.md               # prefix rules ([Feature]/[Bugfix]/feat:/fix:)
  reviewer_pitfalls.md               # real reasons past PRs got bounced
```

## When not to use

- Non-sglang repos (the conventions don't apply).
- A PR that's already open and just needs a follow-up comment.
- You only want to understand a diff, not send it upstream.
