# Contributing to Tiferet

Thank you for wanting to contribute. This page is the front door. The map of how work actually moves is [docs/collab/process.md](docs/collab/process.md) - read that before you invent a branch name.

## Getting started

1. Fork the repository and clone your fork.
2. Cut a branch from the right base (proto for an RFP, `main` for a standalone trunk TRD, a Super-TRD child, or docs).
3. Set up a virtual environment and install in development mode with the `test` extra:

```bash
python3.10 -m venv venv
source venv/bin/activate
pip install -e '.[test]'
```

4. Confirm the suite passes before you change anything:

```bash
pytest
```

The `test` extra in `pyproject.toml` brings `pytest`, `pytest_env`, and `pytest-asyncio`. A plain `pip install -e .` leaves them out, and the async tests fail.

## How work is authorized

Trunk and prototype are two independent histories of the same version family. What crosses from prototype to trunk is a **catalog** of named artifacts, never a git merge.

| You want to… | You submit | It lands on | The guide |
|---|---|---|---|
| Request a feature, enhancement, or bug fix, or test a domain theory | an **RFP** (Request for Proposal): one RFP for a small item, a Parent RFP with Child RFPs for an expansive feature; customers and public contributors welcome if it follows the genre | the proto branch | [rfp.md](docs/collab/rfp.md) |
| Rebuild a frozen catalog, or hotfix a mechanical defect | a **TRD** | `main` | [main.md](docs/collab/main.md), [tech_requirements.md](docs/collab/tech_requirements.md) |
| Change docs or agent skills | a **Doc PR** - no issue, no TRD | `main` | [doc.md](docs/collab/doc.md) |

As an individual contributor you typically do one of three things: **write and/or implement one RFP**, **propose a hotfix or standalone TRD**, or **implement one published TRD (or one Super-TRD child)**. You do not plan a release, mint a freeze, or tag a version. You do not perform the review, and you do not assign a milestone.

Commands used across all of that: [docs/collab/commands.md](docs/collab/commands.md). Facts that belong only to this repo: [docs/collab/binding.md](docs/collab/binding.md).

## Common practices

### Issues

An RFP always has an issue. A reconstruction or hotfix always has a TRD issue. A Doc/skills PR has no issue: no milestone, no project-board item, no `Closes #N`. It goes straight from a `docs-<context>` branch to a PR to `main`.

Wire `Depends on` / `Blocks` (RFP header or TRD section 7) as GitHub blocked-by when you publish the issue, and attach each Child RFP to its Parent RFP as a GitHub sub-issue.

### Specifications

- Prototype: the RFP genre in [rfp.md](docs/collab/rfp.md): three numbered sections (Summary, Proposal, Conclusion), at most three deep. No TRD.
- Trunk reconstruction: a TRD that cites a **freeze id**. Written in the target language. Never "copy from proto."
- Trunk hotfix: a TRD marked hotfix. No freeze.
- In a TRD's Detailed Requirements, each numbered block is one component: Implementation, then Tests. Tests are cases in tester language. Do not paste pytest or YAML. Acceptance Criteria cite the test name and do not restate the case. See [tech_requirements.md](docs/collab/tech_requirements.md).
- Docs and skills: the PR body, using the words in process.md.

### Implement

- Read **`tiferet-code-style`** before you write code. If the skill is missing, [docs/core/code_style.md](docs/core/code_style.md) is the fallback.
- Read the **`tiferet-code-<component>`** skill for each layer you touch. More than one layer: also `tiferet-code-architecture`.
- Docstrings and `docs/guides/`: **`tiferet-guide-docs`**.
- Tests: `pytest`, after `pip install -e '.[test]'`.

### Commit hygiene

Keep functional changes out of the same commit as docs, config, or packaging. Title by scope - `Events - AddFeature Event`, `Docs - Process and Skills`. When an AI agent collaborated, it attributes itself in its own name - never another agent's. On a shared bot account it signs `- <agent>@<platform> via <account>` instead. See [Attribution](docs/collab/process.md#attribution) and [Shared bot accounts](docs/collab/process.md#shared-bot-accounts). Never commit unless someone asked you to. Merge, tag, version bump, freeze, and milestone actions are [Agent guardrails](docs/collab/process.md#agent-guardrails). Review and merge are outside these contribution guidelines.

When a PR is squash-merged, clean up after yourself: remove the worktree and its registration, the local branch, and every temp file. The remote source branch is removed at closing by the one who merged; confirm it is gone and report it if it is not. Temporary information never goes to external or cloud storage (gists, pastebins, uploaded images) unless a human explicitly authorizes it. See [docs/collab/process.md](docs/collab/process.md#closeout-leaves-nothing-behind).

### Pull requests

RFPs target proto. Standalone trunk and Doc target `main`. A Super-TRD child targets `main` too; the parent has no branch or PR of its own. GitHub-link the PR to the authorizing issue (a Doc PR has none). A child PR uses `Closes #<child>` and `Refs #<parent>`, and never puts `Closes`, `Fixes`, or `Resolves` on the parent. Do not put the PR on a milestone. Proto PRs do not auto-close issues - close the RFP issue after squash.

The PR is a **review surface**: what changed, AC checkboxes (opened unchecked; the reviewer checks each one as it verifies it), comments that point at a line. Short status notes belong on the **issue**; on a Doc PR, which has no issue, they stay on the PR. A Collaboration Report is a standalone trunk TRD closeout and also belongs on that issue.

### Review

Diff comments stay on the PR. Every review holds code style first, including one empty line between artifacts and fixed artifact ordering. Review then applies the Prototype lens (the RFP's content against the vision and the distillation sections it cites) or the Release lens (artifact fidelity against the reference prototype recorded in the TRD and, read-only, against the prototype branch, or against the TRD alone when there is no prototype). The first line of the posted review is `Verdict: Approve` or `Verdict: Changes requested`. The judgment is [code_review.md](docs/collab/code_review.md). Review and merge are outside these contribution guidelines. Forward work does not review and does not merge.

### Collaboration Report

Standalone TRD only, posted on the originating **issue** when the work is done. See [collab_report.md](docs/collab/collab_report.md).

## Working with AI agents

Skills live at [`.agents/skills/`](.agents/skills/) and are auto-discovered in this checkout. Copying them to `~/.agents/skills/` is optional. If you do, delete stale `tiferet-*` copies first or they will shadow this repo. Every skill follows [docs/collab/agents/SKILL_TEMPLATE.md](docs/collab/agents/SKILL_TEMPLATE.md).

**Process**

- `tiferet-author-rfp` - draft or amend one RFP, or a Parent RFP with its Child RFPs; publish the issues; attach sub-issues; wire blocked-by.
- `tiferet-rfp-session` - implement one published RFP on proto; link the PR to that issue; close the issue after squash.
- `tiferet-author-trd` - one hotfix or standalone reconstruction TRD (reconstruction needs an existing freeze id).
- `tiferet-implement-trd` - implement one published TRD, or one Super-TRD child on a PR to `main`.
- `tiferet-collab-report` - standalone TRD closeout on the issue.

**Docs:** `tiferet-guide-docs`.

**Code style:** `tiferet-code-style` every session; `tiferet-code-architecture` when more than one component changes; then `tiferet-code-domain`, `events`, `mappers`, `interfaces`, `contexts`, `repos`, `assets`, `blueprints`, `utils`, `di`, `testing`.

A global rule you can paste into your agent: [docs/collab/agent_rule.md](docs/collab/agent_rule.md).

## Code style

Artifact comments (`# ***`, `# **`, `# *`), RST docstrings, commented snippets, consistent spacing. The full guide is [docs/core/code_style.md](docs/core/code_style.md).

## Reporting issues

Every request for a feature, an enhancement, or a bug fix is an RFP that follows [rfp.md](docs/collab/rfp.md), filed on the GitHub issue tracker. A bug report is an RFP whose Current State carries the steps to reproduce and the expected versus actual result. The RFP issue is where you hear back: it is accepted or rejected in discovery, and its closing comment names the outcome.

## License

Contributions are licensed under the [BSD 3-Clause License](LICENSE).
