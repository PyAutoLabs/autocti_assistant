# Maintainer mode

Active when `.maintainer` exists at the repo root (gitignored; `touch .maintainer` /
`rm .maintainer`). The session is **assistant-maintenance** — editing the constitution,
skills, wiki schema, hooks, or infrastructure — not user lensing science. `AGENTS.md`
"Session start" routes here when the sentinel is present.

## What changes

- Skip the `wiki/project/profile.md` read/create and the newcomer-mode defaults.
- Skip the session-start API drift-check by default (run it manually before testing any
  generated script).
- **No auto-commit.** The maintainer drives every commit; stage explicitly, announce, and
  never push.
- Don't offer to add `wiki/project/YYYY-MM-DD-*.md` entries.
- The **source-edit boundary** is lifted: you may edit `wiki/core/`, hooks, and assistant
  infrastructure (that is the point of maintenance work).

## What does NOT change

- Every safety invariant in `AGENTS.md` still applies — in particular the two hard-absolutes
  (the real-data inspection gate and never-rewrite-history), plus bulk-edit safety and the
  `output/` write-ban.
- Commits follow the actual-harness attribution rule in `AGENTS.md`; never
  fabricate a provider identity or model.

## Maintainer procedures

Use the existing skills, not new docs:

- Authoring or evolving a skill → [`skills/_bootstrap_skill.md`](../skills/_bootstrap_skill.md).
- Regenerating `wiki/core/` against pinned sources → `ac_update_wiki`.
- API gate / version baseline → [`skills/ac_audit_skill_apis.md`](../skills/ac_audit_skill_apis.md).
- Colab Gemini skill mapping (`colab/contexts.yaml`) → [`skills/ac_refresh_colab_contexts.md`](../skills/ac_refresh_colab_contexts.md).

## Release-time wiki-currency check (two triggers, one check)

The currency rules — symbol audit, idiom deny-list, provenance — live in **exactly one
place**: [`.github/workflows/wiki-currency.yml`](../.github/workflows/wiki-currency.yml) in
this repo, driving `autoassistant/audit_skill_apis.py`. The check versions with the content
it grades, so it must not be reimplemented anywhere else. Two triggers feed that one check:

- **Release (workflow_call).** PyAutoHands's `release.yml` — the same run that regenerates
  the workspace/howtolens notebooks and the API baseline — invokes `wiki-currency.yml` via
  `uses:`, passing the new `stack_version` and `assistant_ref: main`. It installs that exact
  stack and runs all four checks. On drift the reusable workflow fails; PyAutoHands's
  dependent `if: failure()` job downloads the `wiki-drift-report-autocti` artifact and opens a "wiki
  drift" issue against this repo. **PyAutoHands only orchestrates and reports — it holds no
  copy of the rules.** (If releases ever move off PyAutoHands, the `repository_dispatch`/
  `workflow_call` trigger moves to whatever cuts the release; this workflow is unchanged.)
- **Assistant change (pull_request / schedule).** The same workflow runs on every PR and
  weekly against the *currently-released* stack, catching drift a wiki/skill edit introduces
  before it merges.

Ordering matters at release: PyAutoHands regenerates + commits the API baseline **before**
calling this workflow, so `--check-version` compares the new stack against an already-updated
baseline. When you change the rules, edit them here only; never copy a rule into PyAutoHands.

## Assistant-as-template: generic vs PyAutoCTI-specific

This repo is the reference implementation future PyAuto domain assistants (e.g.
`autofit_assistant`, `autogalaxy_assistant`) will be modelled on. When maintaining it, keep
this boundary in mind — it is the seam a future cloning workflow will cut along. Do not
generalise anything pre-emptively; just avoid entangling the two sides.

The portable `skills/feedback.md` workflow and its Claude adapters are generic.
Generate it from Brain with `python3 PyAutoBrain/bin/sync_feedback.py autocti_assistant`,
then use clone sync for siblings and regenerate their discovery wrappers.
The embedded report template/invitation remain owned by Brain.

**Generic assistant infrastructure** (clones to any domain assistant near-verbatim):
`AGENTS.md`'s skeleton (session start, safety invariants, three-layer model, mode
selection, source-of-truth resolution, commit cadence), the root `AI_POLICY.md` usage
policy, the Teacher/Assistant mode model and `modes/` machinery (the `.maintainer`
sentinel), the skills framework
(`_style.md`, `_bootstrap_skill.md`, the README index conventions), the
`core`/`literature`/`project` wiki split and its read-only/update rules, the science-project
lifecycle (`start-new-project`, `contribute-upstream`), `sources.yaml` + the source
registry pattern, the API gate (`autoassistant/audit_skill_apis.py` + wiki-currency
workflow), the profile template, the benchmark machinery (the
`benchmarks/AGENTS.md` contract + the `autoassistant/benchmark.py` harness), and
`.mcp.json` (it wires the results-inspector MCP, which *is* `autoassistant.mcp` —
generic tooling, so the wiring carries no domain either).

**PyAutoCTI-specific content** (regenerated per domain, never copied blind): every
`ac_*` skill body, `wiki/core/` reference pages, the entire `wiki/literature/` sub-wiki,
bundled `dataset/` examples, the README's science framing and three example prompts, the
standard-imports convention, `hpc/` templates tuned to lensing runtimes, the
benchmark prompt cards (`benchmarks/prompts/` — a new domain writes its own
easy/medium/hard assistant + teacher cards against its own bundled data), the
**euclid mode** (`skills/euclid_*.md` + the `wiki/euclid/` sub-wiki — a
survey-specific pipeline register that is lensing science throughout; a newborn
grows whatever survey modes its own domain has, if any), `paper/` (this
assistant's own JOSS paper — a newborn writes its own), and the bundled science
scripts in `scripts/` (`*_cosmos_web_ring.py`, tied to a named lens; only
`scripts/`'s own AGENTS/CLAUDE/README docs are generic).

**Mixed** (structure generic, values domain-specific): `llms.txt` read-order,
`config/`, `benchmarks/README.md` (protocol generic, benchmark table domain),
`colab/contexts.yaml` (preface and rules shape generic, skill mapping and CTI rules
domain; a newborn remaps it to its own skills and workspace), the maintainer smoke
tests below.

**Per-clone data** (never copied to a newborn — each clone accumulates its own):
`benchmarks/runs/` and the regenerated `benchmarks/RESULTS.md`. A newborn starts with
empty runs and regenerates `RESULTS.md` via `python autoassistant/benchmark.py report`.

## Agent and chat compatibility smoke test

The user-facing routes are listed on the shared
[PyAutoLabs AI options page](https://github.com/PyAutoLabs/PyAutoScientist/blob/main/AI_OPTIONS.md):
Claude Code and Codex recommended, GitHub Copilot CLI and OpenCode as free routes (documented,
not benchmarked), and chat with a GitHub connector for discussion only. Change that page, not
this repository, when the routes change. Do not claim a route is tested merely because its
documentation says repository access is supported.

- **Copilot CLI or OpenCode with a named model:** run one benchmark prompt from the repository
  root. Confirm it reads `AGENTS.md`, runs `autoassistant/audit_skill_apis.py` on generated
  code, and can describe a plotted figure (vision).
- **Chat with a GitHub connector (Claude.ai, ChatGPT):** attach the repository and use the
  opening prompt from the AI options page; ask it to name the instruction, skill-index and wiki
  files it read before answering one installation question and one modelling question. Confirm
  it produces commands for the user to run instead of claiming execution.
- **Codex web:** connect the repository, ask it to summarize the active `AGENTS.md`
  constraints, then request a read-only plan for a small modelling task. Confirm it grounds the
  plan in the relevant skill and does not make an unrequested edit or pull request.

Record the route, model, date, plan/account context, files successfully loaded, and any
limitations. Plan availability changes, so test results should describe observed behavior rather
than promise that a feature is free for every user.
