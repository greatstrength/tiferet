---
name: tiferet-rfp-session
description: >
  Implement a published RFP on the prototype branch: cut the branch,
  implement against the RFP AC, open a PR to proto linked to that issue,
  and close the issue after squash. No tag. No version bump.
---

# Implement an RFP on prototype

## When to use

- A published RFP issue exists and the user wants it implemented on proto. For a Parent RFP, implement its Child RFPs one at a time; the parent itself is never implemented.

## When not to use

- Trunk work - `tiferet-implement-trd`.
- Drafting the RFP - `tiferet-author-rfp`.
- Docs/skills.
- Closing a milestone or cutting a release.

## Canonical source

- `docs/collab/rfp.md`
- `docs/collab/process.md`
- `docs/collab/binding.md`
- `docs/collab/commands.md`

## Inputs

RFP issue number (a single RFP or a Child RFP). Parent issue number, if any. Binding (proto branch, prefix).

## Procedure

1. Read the RFP issue (current amended body). Review is against that proposal, AC, and cited core domain document sections - not trunk. For a child, read the parent for scope and umbrella criteria only. If the issue is a Parent RFP, stop: it has no branch and no PR.
2. Confirm the RFP issue is at Status Ready (set by the QA Operator; an RFP at Draft is not ready to implement). Check the issue's blocked-by, and for a child the parent's blocked-by too; do not start while any blocker is unmerged. Cut a branch from the proto branch in binding.md. PR will target proto.
3. Implement and test. Read `tiferet-code-style` and the component skills you touch. Follow the RFP's component metadata for placement: operations over a domain collection on the domain root object, mechanical standalone functions, business and integrity rules in domain events, never in repositories. Implement and pass the test cases listed in the RFP's `Test Cases` subsection, in the test modules it names, alongside the acceptance criteria.
4. Self-check against the shared review standards in `docs/collab/code_review.md` before asking for review: code style first (exactly one empty line between artifacts, artifact order preserved with an order-preserving mechanic if a dependency seems to force an exception), then the RFP's content, then alignment with the vision statement and the cited distillation sections, then relevant and accurate tests and nothing superfluous.
5. Commit. Stop before push if the human has not approved opening the PR.
6. PR title: `<PREFIX><major>-RFP-<nnn> - <Plain Title> (#issue)`. **GitHub-link** the PR to the RFP issue. Do not add the PR to a milestone. Body links `#issue` and does **not** use `Closes`, `Fixes`, or `Resolves`. A child PR also adds `Refs #<parent>`.
7. After the PR opens, post a short status on the **RFP issue**. Do not review and do not merge. Review and merge are outside these contribution guidelines. After addressing PR feedback, post another status.
8. After squash-merge: close the RFP issue by hand if it is still open, with a closing comment that names the PR so the requester sees the outcome. For a child, post a short status on the parent; never close the parent. Rename the local `.rfp/` working copy to `.complete.md`. Run the closeout cleanup in `docs/collab/process.md` (worktree and its registration, local branch, temp files); confirm the remote branch was removed at closing, and report it if it was not. Do not tag. Do not bump the package version.

## Outputs

- PR targeting proto, linked to the RFP issue (and `Refs #<parent>` for a child), with the RFP's AC as checkboxes, all unchecked.
- Short status on the issue.
- Issue closed after squash.

## Guardrails

- No TRD.
- Never proto -> trunk git.
- Never open a branch or PR for a Parent RFP, and never close one.
- Never review. Never merge. Review and merge are outside these contribution guidelines.
- Never tag or bump version on this PR.
- Never check an AC box on your own PR. The Prototype reviewer checks each one as it verifies it.
- Closeout leaves nothing behind: remove the worktree and its registration, the local branch, and every temp file; confirm the remote branch was removed at closing (`docs/collab/process.md`).
- Never put temporary information on external or cloud storage unless the human explicitly authorizes it.
- Attribute yourself in your own name, never another agent's (`docs/collab/process.md`, Attribution). On a shared bot account, end every issue, PR, and comment with `- <agent>@<platform> via <account>` (Shared bot accounts). Never merge, tag, bump the version, mint a freeze, or create or close a milestone (Agent guardrails).
