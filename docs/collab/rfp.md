# RFP - Request for Proposal

**Project:** Tiferet Framework
**Repository:** https://github.com/greatstrength/tiferet

Start from [process.md](process.md) if you have not already. This page is the **document genre** for a Request for Proposal (RFP): who submits one, how it is written, how a large request is split into a Parent and Children, and how it moves from request to outcome. Implementing one is [tiferet-rfp-session](../../.agents/skills/tiferet-rfp-session/SKILL.md) and [process.md](process.md).

## What an RFP is for

An RFP is the principal customer feedback mechanism for a Tiferet-family project. Any request for a feature, an enhancement, or a bug fix is submitted as an RFP. A small or one-off item is a single RFP. An expansive feature is a Parent RFP with Child RFPs ([One RFP, or a Parent and Children](#one-rfp-or-a-parent-and-children)).

Anyone may submit one: a customer, a maintainer, or a public contributor, as long as the draft follows the genre below. The requester does not have to write the code. Other channels (email, chat) are for questions or for handing a draft to someone who files it; they are not a second way to request work.

Once accepted, an RFP is a bet you are willing to run on the long-lived proto branch. You settle vocabulary against the core domain documents, and you implement it on proto. It is not a TRD you wrote in a hurry. It is not how trunk ships. Opening a proto PR with no RFP behind it is out of process.

You do not need a TRD to implement on proto. The RFP *is* the specification for that strand.

## Analysis and design

Keep the two kinds of document apart. Mixing them is the most common way an RFP goes wrong.

**Analysis documents** are the core domain documents: the vision statement and the core-domain distillation. They stay close to domain experts and expert users. They are strictly analytical with respect to the domain. Concepts, and non-technical diagrams that explain concepts, are welcome. They carry no technical references, no code references, and no back-references to RFPs.

**Design documents** are RFPs. They are written for developers, and they are the product of the collaborated analysis between developers and expert users that the core domain documents record. An RFP extends that conceptual analysis into a design: components, rules, and code sketches.

References run one way: an RFP cites core domain document sections; a core domain document never cites an RFP. When an RFP settles a concept that belongs in the analysis, the distillation is amended in plain domain language, with no mention of the RFP, its id, or its code.

## Before you start

The domain should already have a vision statement and a core-domain distillation on trunk. Cite numbered distillation sections; a later reader should be able to walk from the RFP to the claim it is testing. If this RFP is amending that distillation, say so in the RFP and do the amendment in the same proto work, keeping the amendment analytical ([Analysis and design](#analysis-and-design)).

This repo's [binding.md](binding.md) tells you the proto branch name and the RFP id prefix. Read it before you invent either.

## From request to outcome

1. **Submit.** The requester drafts the RFP in this genre and publishes it as a GitHub issue, or hands the draft to a maintainer or agent who publishes it. A bug is an RFP whose Current State carries the reproduction (steps, expected, actual) and whose Proposal is the fix.
2. **Accept or reject in discovery.** RFPs are accepted or rejected as part of the discovery process. A new RFP starts at Status Draft. An accepted RFP is set Ready by the QA Operator at the round's final coherence test. A rejected RFP is closed as not planned by the maintainer, or by a QA Operator under the maintainer's grant, with a short reason on the issue.
3. **Build.** Implementation follows [Implementing on proto](#implementing-on-proto).
4. **Close the loop.** When the work is squash-merged and the issue is closed, the closing comment names the PR and, once known, the milestone or release that carries it, so the requester can see the outcome on the issue.
5. **Follow up.** A requester who disagrees with the outcome amends the RFP in place (Document state Amended) or opens a new RFP that depends on it. No RFP is rejected by silence.

## One RFP, or a Parent and Children

Write **one RFP** when the request fits one architectural boundary and one reviewable PR: most bug fixes, small enhancements, and one-off items.

Write a **Parent RFP with Child RFPs** when the request spans more than one architectural boundary or would need more than one PR. Split it before drafting: list the children, the boundary each owns, and their blocking order.

**The Parent** is cursory. It frames the initiative, states the conceptual model and the architectural boundaries, records the resolved decisions, gives a compact child roadmap with the dependency order, and lists umbrella acceptance criteria that hold once every child lands. It carries no implementation code sketches. It has no branch and no PR. On the board it has no Size and no Estimate; effort lives on the children.

**Each Child** is a full RFP in the same genre, scoped to one architectural boundary, for example: domain model, storage mapping, aggregate mutations, lifecycle domain events and catalogs, or import and export domain events. Each child has its own branch and its own PR to the proto branch, and is implementable once its blockers are done.

**GitHub wiring.** Every child is a native GitHub sub-issue of its parent. Every `Depends on` / `Blocks` line, on a parent or a child, is a native blocked-by / blocking edge. Commands are in [commands.md](commands.md#sub-issues-rfp-parent-and-children).

**Blocking.** Any RFP may block, or be blocked by, any other RFP: a single RFP, a parent, or a child, within one parent or across parents. When a parent is blocked by an outside RFP, none of its children start until that blocker is merged. External blockers of a child are also wired on its parent, so they are visible at the parent. A child may not block its own parent, and a parent may not block its own child. A blocked-by cycle is a stop: do not publish it.

**Closing the parent.** The parent goes In progress when its first child starts and In review when its last child is Done. The reviewer then confirms the umbrella acceptance criteria. The parent has no PR, so the project administrator, or a QA Operator under the administrator's grant, closes it once every child is closed.

## How we name them

```
<PREFIX><major>-RFP-<nnn>
```

`TLY1-RFP-001` and `TIF2-RFP-001` are the shape. Prefix and major come from [binding.md](binding.md). Numbers count up for that prefix and do not reset when you open the next grouping. Children take the next numbers after their parent.

The GitHub issue title carries the full id by default: `<PREFIX><major>-RFP-<nnn> - <Plain Title>`, for example `TIF2-RFP-<nnn> - <Plain Title>`. Every Tiferet-family repo files its issues on the shared org Project #2 board ([binding.md](binding.md)), where a bare `RFP-<nnn>` names a different RFP in each repo. A clear short title `RFP-<nnn> - <Plain Title>` is acceptable when the repo context makes it unambiguous to both humans and agents; the header always carries the full id. Issues already filed under the short form keep their titles; do not rename them.

## The document

Keep a local copy at `.rfp/<prefix-lower>-rfp-<nnn>-<kebab-title>.md`. That folder is gitignored on purpose - it is a working draft, not a committed artifact. The public copy is the GitHub issue body. Keep them in sync.

Plain ASCII only. One line per paragraph.

### Header

```markdown
# TIF2-RFP-001 - <Plain Title>

**Status:** Draft
**Document state:** Original | Amended | Frozen for reconstruction
**Domain:** `tiferet`
**Branch:** `v2.x-proto`
**Issue:** #N
**Parent:** TIF2-RFP-<nnn> (#N) - <Parent Title>
**Children:** TIF2-RFP-<nnn> (#N), TIF2-RFP-<nnn> (#N)
**Intended release:** vX.Y.0bN | vX.Y.Z
**Related:** core domain document sections; skill names as needed
**Depends on:** none | TIF2-RFP-<nnn> (#N) - one-line reason
**Blocks:** none | TIF2-RFP-<nnn> (#N) - one-line reason
```

`Status` is the board Status: its values are the Status field options in [binding.md](binding.md), referenced there and not redefined here. The author writes `Draft` and never changes it. The QA Operator sets `Ready` at the round's final coherence test; after that the issue moves through In progress, In review and Done as in [project_fields.md](project_fields.md#status-workflow). The header line mirrors the board value: whoever moves the board updates the line in the same step. No parenthetical, no date, no build state.

`Document state` is the RFP's own revision state, not a board value: `Original` when first published, `Amended` after an in-place amendment (add the Amendment note), and `Frozen for reconstruction` once a catalog freeze covers the RFP. The author sets Original and Amended; Frozen for reconstruction is set at code freeze, not by the author. Changing the document state never changes the board Status.

`Parent` appears only on a child, and `Children` only on a parent. A single RFP carries neither. Both are mirrored as GitHub sub-issues when you publish.

`Intended release` is optional. It names the release the requester or author is aiming at: a beta release for a feature initiative (`vX.Y.0bN`), or a patch release for a hotfix when one is necessary (`vX.Y.Z`). It is a target, not a milestone assignment; the milestone is still assigned by the maintainer or a QA Operator under the maintainer's grant.

`Depends on` / `Blocks` are required. When you publish the issue, mirror them as GitHub blocked-by / blocking. A header that is not wired on GitHub is incomplete.

### Body: three numbered sections, at most three deep

Headings are numbered (`1`, `1.1`, `1.1.1`), and an RFP goes no deeper than three levels. When an RFP is compiled from a knowledge base, numbering is on (`numbered=True`). Each depth has a job:

- **Depth 1 - black box.** The section's title and the conditions it must meet, readable without the detail below it.
- **Depth 2 - state machine.** The important technical details: states, rules, and transitions.
- **Depth 3 - clear box.** The full extent of detail needed to satisfy the context, including Python code sketches.

The layout is fixed:

```markdown
# 1. Summary
## 1.1 Motivation
## 1.2 Current State
# 2. Proposal
## 2.1 <First proposal item>
### 2.1.1 <Design detail>
## 2.2 <Next proposal item>
## 2.3 Test Cases
### 2.3.1 <Test target or test module>
# 3. Conclusion
## 3.1 Acceptance Criteria
## 3.2 Risks and Assumptions
## 3.3 Out of Scope
## 3.4 Related
```

An **Amendment note** comes first, before `1. Summary`, and only when Document state is Amended: what changed, what survived, and why you kept the same issue instead of opening a new one.

**1. Summary** - the shape you are settling, in the language the core domain documents already use. **1.1 Motivation** - why this RFP exists *now*, who asked for it, and which later RFPs will have to read whatever you decide here. **1.2 Current State** - what proto (or trunk) actually has today, plus the concrete precedents you are borrowing from. For a bug, the reproduction goes here.

**2. Proposal** opens with a **Component Inventory** table that lists every component the RFP adds (New), changes (Modified), or deliberately leaves alone (Untouched), with its component type and module. Each proposal item is then a depth-2 subsection that opens with four lines:

```markdown
- **Component type:** <for example, domain object, aggregate, mapper, domain event, asset catalog, utility function>
- **Change status:** New | Modified
- **Target module and symbol:** `<package.module>`, `<Symbol>`
- **Black-box responsibility:** <one sentence on what the component guarantees, seen from outside>
```

Resolve the questions in the proposal. Name the alternatives you considered and set down. Design details and code sketches go in depth-3 subsections, written to [tiferet-code-style](../../.agents/skills/tiferet-code-style/SKILL.md). Describe components by module and symbol; do not cite commit or branch shas or `file:line` locations, which go stale.

Place behavior where the architecture expects it:

- Operations over a collection the domain holds - tree walks, verification, compilation - are methods on the domain root object that holds that collection (for example a `Document` or its aggregate root), not functions that take an arbitrary list.
- Standalone functions stay strictly mechanical: parse, format, convert.
- Business and integrity rules belong in domain events, never in repositories or separate file checks.

**Test Cases.** An implementable RFP, a single RFP or a Child RFP, ends `# 2. Proposal` with a dedicated final depth-2 subsection, `## 2.<last> Test Cases`. Its depth-3 subsections are grouped by test target or test module. Each group names the target test module by path (for example `tiferet_kb/domain/tests/test_document.py`) and lists the test cases under three headings: happy path, edge cases, and failure cases. Each case is one line: the test name, what it asserts, and the `3.1 Acceptance Criteria` item it proves in brackets. Test names follow Tiferet's pytest conventions in [tiferet-code-testing](../../.agents/skills/tiferet-code-testing/SKILL.md): every name states the invariant it guards. Tests are part of the proposed design, so they sit in Proposal; `3.1 Acceptance Criteria` stays the binary checklist a reviewer ticks.

A Parent RFP omits `Test Cases`, just as it omits code sketches, a branch, a PR, Size, and Estimate, because it has no PR. Its test coverage lives on its Child RFPs.

**3. Conclusion** - **3.1 Acceptance Criteria**: binary assertions a proto implementor and a reviewer can check without taste; group them by component when there are many. **3.2 Risks and Assumptions**: mark each item **resolved** or still open; a resolved item that still looks open will be relitigated. **3.3 Out of Scope**: named, and either handed to a later RFP or explicitly deferred; "We'll see" is not a section. **3.4 Related**: core domain document sections, related RFPs, and skills.

A Parent RFP uses the same three sections. Its Proposal holds the conceptual model, the architectural boundaries, the resolved decisions, and the child roadmap, with no code sketches and no `Test Cases` subsection. Its acceptance criteria are umbrella criteria.

When the design is wrong, amend **in place** on the same issue. You are not rewriting the past; you are saying what the next implementation replaces.

## Implementing on proto

1. Publish the RFP as a GitHub issue and add it to the project at Status Draft ([binding.md](binding.md)). For a Parent and Children, publish the parent, then the children, then attach each child to the parent as a sub-issue. Wire blocked-by for every `Depends on` / `Blocks` line, then verify the wiring ([commands.md](commands.md#verify-the-wiring)). You do not assign or invent a milestone.
2. Once the QA Operator has set the issue to Ready, cut a branch from the proto branch in [binding.md](binding.md). The PR targets proto, not `main`. A parent gets no branch; each child does.
3. Implement against the proposal, the acceptance criteria, and the core domain document sections you cited. Review is against those. Nobody should be asking whether this matches trunk.
4. Title the PR `<PREFIX><major>-RFP-<nnn> - <Plain Title> (#issue)`. GitHub-link the PR to the RFP issue. Do not add the PR to a milestone. The body links `#issue` and does **not** use `Closes`, `Fixes`, or `Resolves` (proto will not honor them). A child PR links its own issue and adds `Refs #<parent>`.
5. After squash-merge: close the RFP issue yourself, with the closing comment from [From request to outcome](#from-request-to-outcome). Rename your local `.rfp/` working copy to `.rfp/<prefix-lower>-rfp-<nnn>-<kebab-title>.complete.md`. Do not tag. Do not bump the package version. Do not close a parent; that is the administrator's step.

Before the squash-merge, the PR is reviewed on the Prototype lens ([code_review.md](code_review.md)). Review and merge are outside these contribution guidelines. Code style comes first and is never waived. Then the RFP's content: that the proposal and acceptance criteria hold, and that the result aligns with the vision statement and the distillation sections you cited. Concept outranks artifact cataloging on this strand. The first line of the posted review is `Verdict: Approve` or `Verdict: Changes requested`. The implementing session does not review and does not merge. Proto PRs do not use `Closes`, `Fixes`, or `Resolves`. Proto PRs do not close their issue on merge; the RFP issue is closed after squash-merge.

The PR body lists the RFP's acceptance criteria as checkboxes, all unchecked. The Prototype reviewer checks each box as it verifies that item; the author never checks one.

## What this strand will not do

It will not merge, rebase, or cherry-pick proto onto trunk.

It will not invent "internal RFPs" that never become issues. If it is an RFP, it has an issue.

It will not take a feature, enhancement, or bug request through any channel but an RFP.

It will not cut a version tag. Versioning is a milestone closeout, not an issue-pull.
