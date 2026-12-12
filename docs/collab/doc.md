# Doc - Documentation and Skills

**Project:** Tiferet Framework
**Repository:** https://github.com/greatstrength/tiferet

[process.md](process.md) is the index. This page is the lightest of the three strands: you are changing the words we use to work, not the software those words describe.

## What belongs here

Standalone documentation and agent-skill changes - collaboration guides, style docs, the README, tutorials, the committed skills in `.agents/skills/`. Not a reconstruction. Not a hotfix. Process-skill rewrites are Doc PRs.

**You do not need an issue or a TRD.** You do not need a milestone or a release. The PR is acceptable on the project board, associated with Ultimate Deferred, so the maintainer can see it and trace it back. The pull request *is* the authorizing document. Docs evolve with the situation, so they go straight to a branch and a PR. Write the title and body in the language of this process - trunk, prototype, catalog, freeze, RFP, TRD, issue versus PR - so someone six months from now can tell what you did without a specification sitting next to it.

A Doc PR has no issue, no TRD, no milestone, and no `Closes #N`. It may go on the project board as a PR item, associated with Ultimate Deferred. Do not open an issue for it. Discussion lives on the PR. It is still a PR: agents never push to `main`. Review and squash-merge are outside these contribution guidelines ([process.md](process.md#agent-guardrails)).

If a Doc PR body lists acceptance criteria, every box starts unchecked. The reviewer checks each one as it verifies it.

## The branch

From `main`: `docs-<lowercase-hyphenated-context>`.

`docs-process-collab-and-agents-skills` and `docs-contribution-streams` are the idea.

## The loop

1. Cut the branch from `main`.
2. Write the docs or skills. New or rewritten skills follow [agents/SKILL_TEMPLATE.md](agents/SKILL_TEMPLATE.md). Skills stay terse; these guides may take a breath.
3. Open a PR targeting `main`. Title it `Docs - <Capitalized Semantic Title>`. Do not link an issue or add a milestone. The PR may be added to the project board, associated with Ultimate Deferred. The body says what changed and why.
4. Review comments and short status notes stay on the PR.
5. After the squash-merge, pull `main` and delete the local branch.

## Guide-doc changes

If you are adding or updating something under `docs/guides/`, start from the matching genre template in [docs/guides/templates/](../guides/templates/) rather than inventing a sibling from memory. The **`tiferet-guide-docs`** skill is the short version of that advice.

## Core domain documents are analysis

The vision statement and the core-domain distillation are **analysis documents** ([process.md](process.md#analysis-and-design)). Write them for domain experts and expert users. Keep them strictly analytical about the domain: concepts, and non-technical diagrams that explain concepts, are welcome. Do not add technical references, code references, or back-references to RFPs. An RFP may cite a distillation section; a distillation section never cites an RFP.

A Doc PR that edits a core domain document is reviewed on that rule. Technical design belongs in an RFP ([rfp.md](rfp.md)), not here.

## Distillation on proto is not this stream

When an RFP settles a decision and you fold it into the distillation **on the prototype branch**, that is prototype work. It rides with the RFP, not with a Doc PR on trunk. The folded text stays analytical and does not name the RFP.

Bringing that distillation onto trunk happens after a catalog freeze - either as a Doc PR, or as part of the reconstruction milestone. Either way, do not introduce proto vocabulary on trunk that the freeze did not name. Trunk should not have to guess.
