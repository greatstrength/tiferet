# Project Fields - Tiferet Projects

**Project:** Tiferet Framework  
**Repository:** https://github.com/greatstrength/tiferet

## Purpose

This document defines the canonical GitHub Project field set used across Tiferet-family projects. Status and assignment follow [main.md](main.md) (trunk) and [rfp.md](rfp.md) (prototype). Doc PRs and Tests PRs have no issue; the PR itself may be a board item, associated with Ultimate Deferred ([doc.md](doc.md), [process.md](process.md#what-you-submit)). No other PR is a board item. Field/option **ids** live in [binding.md](binding.md); example commands in [commands.md](commands.md). The goal is a single, consistent triage model - Priority, Size, story points, and dates - that an agent or human can apply identically on every project.

## Field Set

### Triage fields (set at triage / during the workflow)

- **Status** - workflow state: Draft, then Ready, In progress, In review, Done (see [main.md](main.md) and [rfp.md](rfp.md)). A new RFP issue starts at **Draft**; its author leaves it there, and the QA Operator moves it to **Ready** at the round's final coherence test. A new TRD issue starts at **Ready**, except a Super-TRD parent, which starts at **Backlog**. Use blocked-by relationships for dependency ordering rather than Backlog.
- **Priority** - `P0`/`P1`/`P2`; sequence and criticality.
- **Size** - `XS`-`XL`; fast t-shirt judgment.
- **Estimate** - numeric story points on a Fibonacci scale; the additive rollup/velocity metric. Kept under GitHub's built-in **Estimate** field name (it stores the point value).
- **Start date** / **End date** - actual cycle-time bounds.

### Automatic / contextual (no policy required)

Milestone, Labels, Repository, Linked pull requests, Assignees, Reviewers, Created, Updated, Closed, Parent issue, Sub-issues progress.

### Deferred

- **Iteration** - not used at this time. Agent-driven throughput is not bound to fixed, recurring human sprint capacity, and the **Milestone** already serves as the scope boundary while Priority + dependency order sequence the work. Keep the field defined (hidden) for future human-team adoption; if a cadence is ever required, treat the Milestone as the iteration rather than adding a parallel time-box.

## Status Workflow

Status tracks each issue through its lifecycle. Transitions are driven by branch, PR, and merge events and mirror the Per-Issue Workflow in [main.md](main.md):

1. **Draft** - RFP issues only: published and wired, not yet through the QA Operator's final coherence test. The author never moves an RFP out of Draft. Set **Priority**, **Size**, and **Estimate** when the RFP issue is created; a Parent RFP gets Priority only ([RFP parents and children](#rfp-parents-and-children)).
2. **Ready** - ready to implement. An RFP issue reaches Ready when the QA Operator sets it at the final coherence test; a TRD issue is created at Ready after human approval, with **Priority**, **Size**, and **Estimate** set at creation.
3. **In progress** - work has started / the feature branch is cut. Set the **Start date**.
4. **In review** - the PR is opened (standalone trunk or Super-TRD child to `main`, proto to the proto branch). Diff comments that require code send status back to **In progress**, then return to **In review**.
5. **Done** - for an RFP, the proto PR is merged and the issue is closed by hand (proto does not honor `Closes`); for a standalone trunk TRD, the Collaboration Report is posted. Set the **End date** and close the issue. A Super-TRD child is Done and closes when its sub-TRD PR is squash-merged to `main`, through `Closes #<child>`. Neither the children nor the parent get a Collaboration Report. The parent goes In Review once every child is Done, for a final review of the Super-TRD as a whole, then Done. The parent has no PR, so the project administrator closes the parent issue after its final review, once every child issue is closed.

In short: a new RFP issue starts at **Draft** and the QA Operator sets **Ready** at the final coherence test; a new TRD issue starts at **Ready**; starting an issue moves it to **In progress**; PR opened, **In review**; PR merged to the branch that closes the issue, **Done** and issue closed (close RFP issues yourself after a proto squash). A Super-TRD parent starts at **Backlog**; the first mover (the agent running a fan-out, or otherwise the first child implementer) moves it to **In progress** before any child branch is cut, and a child cannot be started until the parent is **In progress**. Otherwise **Backlog** is available but not used for new issues - blocked-by relationships communicate dependency ordering without reflecting it in Status.

## RFP parents and children

A Parent RFP and each of its Child RFPs are separate board items ([rfp.md](rfp.md#one-rfp-or-a-parent-and-children)).

- **Children** carry the effort: Priority, Size, and Estimate are set on each child, and each child moves through the Status workflow above on its own.
- **The parent** carries Priority only. It has no Size and no Estimate, so effort is never counted twice in a milestone rollup. Its **Sub-issues progress** field is the gauge of how far the initiative has come.
- The parent starts at **Draft** with its children and is set **Ready** together with them at the final coherence test. It moves to **In progress** when its first child starts, to **In review** when its last child is Done, and to **Done** when the project administrator closes it after the umbrella acceptance criteria are confirmed.
- The parent and its children go on the same milestone, assigned by the maintainer or a QA Operator under the maintainer's grant.

## Priority

Priority is read off the TRD **Prerequisites** table rather than guessed:

- **P0** - critical path; the issue appears as a prerequisite for other issues (root/unblocker).
- **P1** - required for the milestone, independently workable, blocks little.
- **P2** - trailing or externally gated (tests, docs, companion-coupled work).

For feature releases (as opposed to parity/tracking milestones), Priority may also fold in user/business value.

## Size and Story Points

**Size** is the quick human judgment; **Estimate** is the additive numeric value derived from Size on a Fibonacci scale:

| Size | Estimate (points) | Typical TRD signature |
|------|-------------------|------------------------|
| XS | 1 | one file, trivial or no logic |
| S | 2 | rename-only, ≤ 3 files |
| M | 3 | small net-new unit, contained |
| L | 5 | net-new behavior **or** broad multi-file change |
| XL | 8 | complex net-new with edge cases, or high coupling |

### Sizing rubric (read from the TRD)

Score using signals already present in the TRD:

- number of rows in **Components Affected** (files touched);
- **new files / net-new behavior** vs. rename-only;
- count of **Acceptance Criteria**;
- cross-package risk or "land jointly with companion" coupling;
- number of **Prerequisites**.

Rename-only or few files → XS/S; net-new logic or a wide blast radius → L; coupling or high risk → bump one size.

### Splitting rules

- **XXL (≥ 13) - must split.** No single issue may exceed XL/8 points; break it into multiple TRDs/issues. This matches Agile guidance to decompose oversized stories and reinforces one-TRD-per-issue granularity.
- **XL (8) - consider splitting.** Treat XL as a soft warning rather than a hard stop: it is a gray area, so split when a natural seam exists and the pieces stand on their own; otherwise proceed as a single issue.

## Start / End Date

- **Start date** - set when Status → In progress (feature branch cut).
- **End date** - set when Status → Done (PR merged).

Together these give per-issue and per-milestone cycle time; the automatic **Created**/**Closed** timestamps serve as an audit backup. Agents set these as part of the per-issue workflow in [main.md](main.md) - two field writes, at the In progress and Done transitions.

## Cross-Project Standardization

1. **Same field set everywhere.** Field names, types, option sets, semantics, and the Size→points map above are identical across all Tiferet projects.
2. **IDs are per-project.** Resolve them with `gh project field-list <number> --owner <org> --format json` and record them in that repo's [binding.md](binding.md).
3. **Bootstrapping a new project.** Same field set: Status, Priority, Size, Estimate, Start date, End date. Leave Iteration unused. Record ids in that repo's `docs/collab/binding.md`.

## Milestones vs fields

GitHub Milestone is the scope boundary. Title shapes ([binding.md](binding.md)):

- Proto grouping: `vX.Y.0aN` or `vX.Y.0bN`
- Trunk release: `vX.Y.Z`

RFP issues go on a proto grouping milestone (alpha or beta), and TRD issues go on a trunk release milestone. The PR does not go on a milestone ([process.md](process.md#issues-prs-and-blocking)). Individual contributors do not create, assign, or close milestones; the maintainer, or a QA Operator under the maintainer's grant, assigns the issue ([binding.md](binding.md)).

Priority, Size, and Estimate apply to issues on both strands, except a Parent RFP, which carries no Size or Estimate. An RFP's optional `Intended release` header line is a target the author names; it is not a milestone assignment ([rfp.md](rfp.md#header)). Reconstruction issues also cite a freeze id in the TRD; that is not a project field.

## Worked Example - Milestone 1 (#28)

Applied values for the Domain Infrastructure milestone (≈ 34 points total):

| Issue | Priority | Size | Points |
|-------|----------|------|--------|
| #848 Domain Naming | P0 | S | 2 |
| #849 Mapper Naming | P0 | L | 5 |
| #850 Interfaces | P0 | M | 3 |
| #851 Utils TOML | P1 | M | 3 |
| #852 Request Validation | P1 | L | 5 |
| #853 Logging Settings | P1 | M | 3 |
| #854 Domain Cleanup | P2 | L | 5 |
| #855 Tests Relocation | P2 | L | 5 |
| #856 Docs | P2 | M | 3 |
