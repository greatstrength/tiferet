# Binding - Tiferet Framework

**Project:** Tiferet Framework
**Repository:** https://github.com/greatstrength/tiferet

This file is the local phone book, not the process. Skills should read `docs/collab/binding.md` in whatever repo they are standing in. If that file is missing, they fall back to https://github.com/greatstrength/tiferet/blob/main/docs/collab/binding.md.

## Strands

| Fact | Value |
|---|---|
| Trunk branch | `main` |
| Prototype branch | `v2.x-proto` |
| Prototype strand active | yes |
| RFP id prefix | `TIF2` |
| RFP major | `2` |
| Next freeze id pattern | `TIF2-FREEZE-<nnn>` (per milestone, not per version) |

## GitHub

| Fact | Value |
|---|---|
| Owner / repo | `greatstrength/tiferet` |
| Project | Tiferet Framework (#2) |
| Project node id | `PVT_kwDOCKXjws4A7Y85` |
| Project administrator | `ashatz` |

## Issue relationships

| Relationship | How it is recorded on GitHub |
|---|---|
| Parent RFP and its Child RFPs (`Parent` / `Children` header lines) | native sub-issues: each child is a sub-issue of its parent |
| `Depends on` / `Blocks` on any RFP (single, parent, or child) | native blocked-by / blocking edges |
| Board view | the automatic **Parent issue** and **Sub-issues progress** fields |

Both endpoints take an issue's integer database id, not its number. Commands are in [commands.md](commands.md#sub-issues-rfp-parent-and-children).

## Project field ids (project #2)

- Status (`PVTSSF_lADOCKXjws4A7Y85zgvs_j4`): Backlog=`f75ad846`, Draft=`f60647be`, Ready=`08afe404`, In Progress=`47fc9ee4`, In Review=`4cc61d42`, Done=`98236657`
- Priority (`PVTSSF_lADOCKXjws4A7Y85zgvs_no`): P0=`79628723`, P1=`0a877460`, P2=`da944a9c`
- Size (`PVTSSF_lADOCKXjws4A7Y85zgvs_ns`): XS=`eff732af`, S=`9592a5a3`, M=`9728cbdc`, L=`c53df028`, XL=`7b141a16`
- Estimate (`PVTF_lADOCKXjws4A7Y85zgvs_nw`): number
- Start date (`PVTF_lADOCKXjws4A7Y85zgvs_n4`)
- End date (`PVTF_lADOCKXjws4A7Y85zgvs_n8`)

The Status options above are the one Status vocabulary for issues on this project, and the RFP header `Status` line uses the same values ([rfp.md](rfp.md)). Amended and Frozen for reconstruction are an RFP's Document state, not Status options.

Field and option ids are unique per GitHub Project. Resolve them on another project with `gh project field-list <number> --owner <org> --format json` and record them in that repo's `docs/collab/binding.md`.

## Milestone title shapes

- Proto grouping: `vX.Y.0aN` (git tag when that milestone closes) or `vX.Y.0bN` (GitHub Release marked pre-release when that milestone closes)
- Trunk release: `vX.Y.Z`

Individuals do not create, assign, or close milestones, and do not cut tags.
