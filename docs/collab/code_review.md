# Code Review

**Project:** Tiferet Framework
**Repository:** https://github.com/greatstrength/tiferet

[process.md](process.md) is the index. A pull request is where we argue about the diff. An issue is where we remember the work item. Mixing those two jobs makes both worse.

This page is the review standard. Who performs a review, and who merges, is outside these contribution guidelines. Forward work does not review and does not merge; it self-checks against this page. A review judges with two lenses, not two jobs: the **Prototype reviewer** (an RFP PR to proto) and the **Release reviewer** (a trunk PR to `main`, including a sub-TRD PR, and the final review of a Super-TRD parent). They share one standard and differ in what they weigh next. Squash-merge is not decided on this page.

## Shared review standards

Every review checks the following, in this order of precedence. A higher item is never traded for a lower one.

1. **Code style is sacrosanct.** The general style ([code_style.md](../core/code_style.md)) and the style of each component the PR touches (`docs/core/<component>.md`) are held above everything else, including exactly one empty line between artifacts. No acceptance criterion, reference prototype, or precedent waives a style rule. This applies to code examples in docs and skills too.
2. **Ordering is preserved.** Artifact order is fixed, including class member bands: attribute, then init, then property methods, then other methods. When a declaration or initialization dependency appears to force an out-of-order artifact, the author introduces a mechanic that preserves the order ([Ordering and Declaration Constraints](../core/code_style.md#ordering-and-declaration-constraints)). Reordering to keep things easy is a blocking finding.
3. **The acceptance criteria are met.** Each AC item is binary and names an artifact. Check each one. The author opens the PR with every AC box unchecked; as you verify an item, check its box in the PR body (with the posting go-ahead), and leave a failing item unchecked.
4. **The tests are relevant and accurate.** Every test exercises the unit its label names, with the right tester type and fixtures, and the catalog rows say what the test does. A test that asserts nothing, duplicates another, or targets the wrong unit is a finding.
5. **Nothing is superfluous.** No unnecessary statements, declarations, imports, parameters, constants, or comments.

Import groups are part of the style floor, not a separate standard.

- `# ** core` is the Python standard library only. `abc`, `typing`, `re`, and `uuid` belong here.
- `# ** infra` is third-party packages only. Examples: boto3 or other AWS libraries, Flask, FastAPI, Pydantic, pytest. Not the standard library. Not this application.
- `# ** app` is this application's own imports only, including relative imports. Not the standard library. Not a third-party package.

Order stays core, then infra, then app. Omit an empty group. A misplaced import is a blocking style finding. An acceptance criterion does not waive it.

After that floor, each lens applies its own priorities.

## Prototype reviewer

This is a lens, not a role. The authorizing document is the RFP. Read it. Review the proposal items, the acceptance criteria, and the distillation sections it cites. Do not review it against trunk. Do not ask the author to make proto look like `main`. That is the opposite of what this strand is for.

After the shared floor, in order:

1. **The RFP content holds.** Every proposal item and AC is realized as written, and nothing outside the RFP's scope has crept in. For a single RFP or a Child RFP, the PR implements and passes the test cases named in the RFP's `Test Cases` subsection, in the test modules it names.
2. **It aligns with the vision and the distillation.** The result matches the domain's vision statement and the core-domain distillation sections the RFP cites. If the RFP amends the distillation, the amendment is in the same PR, stays analytical, and does not name the RFP or its code ([process.md](process.md#analysis-and-design)).
3. **Artifacts land appropriately.** The right component, section, and name, but concept outranks cataloging. A name or placement that differs from the RFP while leaving the concept intact is a non-blocking note. A style violation is never a non-blocking note. Placement follows the architecture the RFP names in its component metadata: operations over a collection the domain holds sit on the domain root object, standalone functions stay mechanical, and business and integrity rules sit in domain events, never in repositories.

A Child RFP's PR is reviewed against that child's RFP; read the parent for scope and the umbrella criteria only. A Parent RFP has no PR to review. When the last child merges, the umbrella acceptance criteria on the parent are confirmed before the project administrator closes it.

Confirm the PR is GitHub-linked to the RFP issue (a child PR also carries `Refs #<parent>`) and is not on the milestone.

## Release reviewer

This is a lens, not a role. The authorizing document is the TRD. The first question is its acceptance criteria.

Review topology for a Super-TRD:

- One **fresh** reviewer per sub-TRD PR. The context is that child only. Do not carry findings or confidence forward from an earlier child's merge. If you have already reviewed another child of this Super-TRD, you are not the fresh reviewer - stop and say so.
- Re-review after changes is that same reviewer, messaged again. Do not start a second reviewer for the same PR.
- Once every child is Done, the parent goes In Review for one **fresh final** review of the Super-TRD as a whole, by a reviewer who has not reviewed a child of this Super-TRD. The parent has no PR. The final review reads the parent TRD and what the children landed on `main`, and gives its verdict on the parent issue.

A sub-TRD review checks that child's artifacts and AC. The final review checks the parent TRD, including its combined acceptance criteria, against what the children landed, plus cross-child consistency.

After the shared floor, **artifact fidelity is the primary lens**, and proper artifact cataloging outranks conceptual content. Every artifact the TRD names in §3 and §4 is checked, not only the ones the AC names: exact labels, names, section and sub-group placement, ordering, constant tables, parameters and keyword-argument style, named test cases, and file paths.

The source of fidelity, in order:

1. **The reference prototype recorded in §7**, when one exists. That is proto at the freeze point: the alpha tags or beta pre-release in the *Reference prototype* row. Measure each named artifact against it. A deviation on a named artifact is a finding, even when trunk looks cleaner.
2. **The reference prototype branch**, on every reconstruction review that records a reference prototype. The branch name is in [binding.md](binding.md) (for this repo, `v2.x-proto`). Read it only through a fetched ref. Drift between the freeze-point reference and the branch is a finding to report, not a port. This check does not replace the §7 row. A §7 row of `None` means §3 and §4 are the specification; do not fill a blank by browsing proto.
3. **The TRD itself**, when there is no reference prototype. §3 and §4 are the whole specification.

A deviation that is a real improvement does not stay on trunk quietly. The reviewer sends it through a TRD amendment: update the TRD and the issue body before merge. If it changes the shape of a frozen RFP, it thaws the freeze ([process.md](process.md)), and the proto side takes it up as an RFP amendment.

A hotfix is reviewed against the hotfix TRD only. It has no reference prototype, and proto - tags or branch - is not consulted.

The reviewer is the only role that reads proto during a release. The implementor works from the TRD and is never sent to proto ([tech_requirements.md](tech_requirements.md)). Reading proto is `git fetch` plus `git show` / `git diff` of that ref. It is not a checkout into the trunk worktree, not a copy, and not a git flow. A finding names the artifact and the reference it deviates from. It never asks anyone to merge, rebase, cherry-pick, check out, or copy proto onto trunk.

Confirm the link and the base:

- Standalone: GitHub-linked to that TRD. Base is `main`.
- Sub-TRD PR: body has `Closes #<child>` and `Refs #<parent>`, and no `Closes`, `Fixes`, or `Resolves` on the parent. Base is `main`.

## Doc and skills PRs

A Doc or skills PR has no issue, no TRD, and no RFP. It is not linked to an issue, not on a milestone, and has no `Closes #N`. It may sit on the project board, associated with Ultimate Deferred. Do not flag any of those as missing, and do not flag a board item as present or absent. Review the diff against the intent in the PR body and the vocabulary in [process.md](process.md). Post the review's short status on the PR, since there is no issue. Code examples inside docs and skills are held to the shared floor like any other code.

## How to leave a diff comment

1. `gh pr view <n> --json number,headRefName,baseRefName,files` so you know what you are looking at.
2. Reconstruction with a recorded reference prototype: `git fetch origin <proto-branch> --tags` using the branch in [binding.md](binding.md). Do not check that branch out. For each file the TRD's §3 names, measure the freeze-point reference with `git diff <reference-tag>..HEAD -- <path>` and `git show <reference-tag>:<path>`, and measure the branch with `git diff origin/<proto-branch>..HEAD -- <path>` and `git show origin/<proto-branch>:<path>`. Prototype review, hotfix review, and a reconstruction whose §7 reference is `None` never run this step.
3. Sort what you see:
   - **Style violation** - blocking, always. Includes spacing and ordering.
   - **Wrong PR base** - blocking. A trunk PR, including a sub-TRD PR, whose base is not `main`.
   - **AC fail** - say so, naming the artifact.
   - **Test defect** - wrong unit, wrong tester, assertion gap, duplicate.
   - **Superfluous** - remove it.
   - **Artifact deviation from the reference** - release only, blocking. Name the artifact and the reference (freeze-point tag or prototype branch).
   - **Concept deviation** from the RFP, vision, or distillation - prototype only, blocking.
   - **Name or placement note** - prototype only, non-blocking, when the concept holds.
   - **Out of scope** - leave it alone.
4. A comment about a line goes on that line, and the line has to be in the PR diff. A comment about a missing file or a whole package goes in the review body.
5. Tell the human what you found and wait for a go-ahead before you post anything to GitHub. That wait is for posting the review. It is not a merge approval.
6. Post **one consolidated review** (`path` + `position`, not `line`). The first line of the review body is exactly `Verdict: Approve` or `Verdict: Changes requested`. Then the findings summary, then the reviewing agent's own attribution ([process.md](process.md#attribution)). Do not post a stream of separate comments. When the reviewer and the author share a GitHub token, GitHub rejects `--approve` and `--request-changes`. Post the review as a comment in that case. The verdict line is the signal either way; do not treat a rejected API event as a failed review. After opening a PR, and after addressing PR feedback, the author posts a short status on the issue.

Do not put Collaboration Reports or session notes on the PR. That is what the issue is for.

## Verdict and merge

The review ends with one verdict line, the first line of the review: `Verdict: Approve` or `Verdict: Changes requested`. Approve only when:

- no blocking finding remains and no diff comment is unresolved;
- the PR is GitHub-linked to its authorizing issue (the RFP - for a Child RFP, the child with `Refs #<parent>` - the standalone TRD, or - for a sub-TRD PR - the child and the parent) and is not on a milestone. A Doc PR has no issue; that is not a finding;
- the PR body's AC checkboxes are checked, each by the reviewer;
- no tag or version bump rides on the PR;
- a PR that should land on `main`, including a sub-TRD PR, has base `main`.

Who may squash-merge is not decided on this page. A clean verdict is not approval to merge. Merge readiness still keys off the verdict line plus those reviewer-checked AC checkboxes, not off a GitHub `--approve` event, which a shared token cannot submit. A sub-TRD squash message keeps `Closes #<child>` and `Refs #<parent>`, and puts no closing keyword on the parent. A proto squash message must not contain `Closes`, `Fixes`, or `Resolves`.

Before a sub-TRD PR is squash-merged to `main`, all of these hold, checked immediately before the merge, not from memory of an earlier look: `gh pr view <N> --json baseRefName` is `main`; the verdict line is `Verdict: Approve`; the review is clean (code style, every AC, artifact fidelity, tests) and no blocking finding is unresolved; the PR-body AC checkboxes are checked, each by the reviewer. The squash commit message keeps `Closes #<child>` and `Refs #<parent>`, and puts no closing keyword on the parent.

What follows a merge to `main` is unchanged. A proto PR does not honor `Closes`, `Fixes`, or `Resolves`, so the RFP issue is closed after squash-merge. A standalone trunk PR closes its TRD through `Closes`. A sub-TRD PR closes its child through `Closes #<child>`. The parent has no PR, so the project administrator closes the parent issue after its final review, once every child issue is closed. The standalone TRD gets its Collaboration Report; a Super-TRD parent and its children do not.

## Guardrails

A short, accurate review is kinder than a long one. Check the code before you claim a behavior. Never recommend proto to trunk git, including checkout or copy. A reviewer never tells an implementor to read proto. Never lower a style or ordering finding to keep a review moving. Never commit as part of a review. This page grants no merge. Never review a second child of the same Super-TRD; re-review only the PR you already have.
