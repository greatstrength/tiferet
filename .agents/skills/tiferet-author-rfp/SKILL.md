---
name: tiferet-author-rfp
description: >
  Author or amend a Request for Proposal (RFP) for a Tiferet-family repo:
  one RFP for a small item, or a Parent RFP with Child RFPs for an
  expansive feature. Use when anyone requests a feature, enhancement, or
  bug fix, when the user wants a domain theory tested on the prototype
  strand, or to update an existing RFP in place. Not for trunk TRDs or
  Doc PRs.
---

# Author an RFP

## When to use

- A customer, maintainer, or contributor requests a feature, an enhancement, or a bug fix.
- Draft a new RFP, or a Parent RFP with its Child RFPs, or amend one in place on the same issue.

## When not to use

- Trunk reconstruction or hotfix - `tiferet-author-trd`.
- Docs/skills - no issue, no specification document; open a Doc PR.
- Implementing an already-published RFP - `tiferet-rfp-session`.
- Planning a prerelease or opening a milestone.

## Canonical source

- `docs/collab/rfp.md`
- `docs/collab/process.md`
- `docs/collab/binding.md`
- `docs/collab/commands.md`

## Inputs

Binding file (proto branch, RFP prefix). The request. Core domain document sections to cite. Optional existing issue number, parent issue number, and intended release.

## Procedure

1. Read binding.md. Prefix example: `TIF2`. Proto branch example: `v2.x-proto`.
2. Read the core domain documents (vision statement, distillation). They are analysis; the RFP is design. Cite their sections from the RFP; never edit them to point back at the RFP.
3. Decide the shape before drafting. One RFP when the request fits one architectural boundary and one PR. Otherwise a cursory Parent RFP plus one Child RFP per architectural boundary (for example domain model, storage mapping, aggregate mutations, lifecycle domain events and catalogs, import and export domain events). List the children and their blocking order first.
4. Draft `.rfp/<prefix-lower>-rfp-<nnn>-<kebab>.md` for each RFP with the genre in rfp.md:
   - Header: Status, Document state, Domain, Branch, Issue, Parent (child only), Children (parent only), Intended release (optional), Related, **Depends on**, **Blocks**.
   - Body: numbered headings, at most three deep (depth 1 black box, depth 2 state machine, depth 3 clear box). `# 1. Summary` with `## 1.1 Motivation` and `## 1.2 Current State`; `# 2. Proposal` with a Component Inventory table, then one `##` item per component that opens with Component type, Change status, Target module and symbol, and Black-box responsibility, and `###` subsections for design detail and Python code sketches; `# 3. Conclusion` with `## 3.1 Acceptance Criteria`, `## 3.2 Risks and Assumptions`, `## 3.3 Out of Scope`, `## 3.4 Related`.
   - Name components by module and symbol. No commit or branch shas, no `file:line` citations.
   - Test Cases: a single RFP or a Child RFP ends Proposal with a final depth-2 `## 2.<last> Test Cases`, grouped at depth 3 by test target or test module. Each group names the target test module by path and lists happy path, edge, and failure cases, each naming the `3.1 Acceptance Criteria` item it proves. Test names state the invariant (`tiferet-code-testing`). A Parent RFP omits Test Cases; its coverage lives on its children.
   - Placement: collection, tree, verification, and compilation operations are methods on the domain root object; standalone functions stay mechanical; business and integrity rules go in domain events, never repositories.
   - A bug: the reproduction (steps, expected, actual) goes in 1.2 Current State.
   - A Parent: framing, conceptual model, architectural boundaries, resolved decisions, compact child roadmap, umbrella acceptance criteria. No code sketches and no Test Cases.
5. Amendments: Document state = Amended, add Amendment note, keep the same issue. Do not open a new number. Board Status does not change.
6. Publish or refresh each GitHub issue body from its file. Title: `<PREFIX><major>-RFP-<nnn> - <Plain Title>`; a clear short title `RFP-<nnn> - <Plain Title>` is acceptable when the repo context is unambiguous, and the header always carries the full id. Add each new issue to the project at Status Draft and leave it there; the QA Operator sets Ready in discovery. On a Parent, set Priority only (no Size, no Estimate).
7. For a Parent and Children: publish the parent, then the children, then attach each child to the parent as a GitHub sub-issue (`docs/collab/commands.md`, integer database ids).
8. Wire GitHub blocked-by to match every `Depends on` / `Blocks` line, on parents and children alike (`docs/collab/commands.md`, integer database ids). Check for a cycle first, including a child blocking its own parent. Do not publish a cycle.
9. Verify the wiring (`docs/collab/commands.md`, Verify the wiring) and fix any mismatch while the issues are at Draft. Do not assign or invent a milestone.
10. If this amendment changes shape of a **frozen** RFP, say so. Do not keep reconstructing the old catalog.

## Outputs

- Local `.rfp/` file per RFP (gitignored).
- GitHub issue body per RFP (public copy). Posted on the **issue**, not a PR.
- Sub-issue links from each child to its parent.
- Blocked-by edges on GitHub.

## Guardrails

- Every RFP is an issue. No internal RFPs without an issue.
- Do not write a TRD. Do not put a `Version` line in an RFP header; that field belongs to a process we no longer run.
- Plain ASCII only. One line per paragraph. Headings no deeper than three levels.
- Never reference an RFP from a core domain document.
- Never proto -> trunk git.
- Do not tag. Do not bump the package version.
- Do not accept, reject, or set Ready on an RFP, and do not close a Parent RFP. Acceptance and rejection happen in discovery; the parent is closed by the project administrator.
- Attribute yourself in your own name, never another agent's (`docs/collab/process.md`, Attribution). On a shared bot account, end every issue, PR, and comment with `- <agent>@<platform> via <account>` (Shared bot accounts). Never merge, tag, bump the version, mint a freeze, or create or close a milestone (Agent guardrails).
