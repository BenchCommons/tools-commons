# 001. Scope and extraction rule

Issue: [#1](https://github.com/BenchCommons/tools-commons/issues/1). Decision: [ADR 0001](../../adr/0001-extract-shared-code-only-with-consumers.md). Status: proposed.

## Why

`tools-commons` is the shared library for the tools ([ADR 0005 in .product](https://github.com/BenchCommons/.product/blob/main/docs/adr/0005-tools-prefix.md)). Issue #1 lists candidates but does not say who owns the contracts they touch or when code moves here. This spec sets both. It adds no code.

## Requirements

- **R-1 Ownership.** Contracts stay with their owner repo (see [CONTRACTS.md](https://github.com/BenchCommons/.product/blob/main/CONTRACTS.md)). This repo may host code that implements a contract, never the contract text.
- **R-2 Extraction trigger.** Code moves here only when the two conditions in ADR 0001 hold: logic present in two repos (or one repo plus a linked written need), and an owner decision to depend on a pinned `tools-commons` tag.
- **R-3 One spec per unit.** Each extracted unit gets its own spec here with consumers, API, version policy and a statement that the owner's contract is unchanged.
- **R-4 No premature stack.** Language, packaging and the pin format (release tag or git dependency) are decided in the spec of the first extracted unit. Python 3.12 is the expected language because tools-benchmark and tools-dataset use it, but nothing is fixed before that spec.

## Candidates from #1, as of this spec

Status uses facts checked on GitHub on 2026-11-28. "Stays" means no extraction now.

| Candidate | Evidence | Decision |
|---|---|---|
| Catalog contract checker (`check_catalog.py`) | Owned by tools-benchmark spec 010 R-20; implemented in the draft [tools-benchmark#41](https://github.com/BenchCommons/tools-benchmark/pull/41); catalogs run it against a pinned tools-benchmark tag. | Stays in tools-benchmark. Not duplicated here. |
| Input contract checker (tools-dataset spec 001) | Contract owned by tools-dataset; not implemented ([tools-dataset#1](https://github.com/BenchCommons/tools-dataset/issues/1) open). | Stays. No evidence of reuse. |
| JSON Schema subset validator | Two copies: `toolset/utils/jsonschema_lite.py` in the head of tools-benchmark#41 and `validate` in `tools/build_index.py` of catalog-ssg. tools-benchmark's plan says it reuses the subset catalog-ssg uses. | First extraction candidate. Not decided: needs R-2 owner decisions from both repos. |
| `changed --since` selection of implementation folders | Reported in #1 for catalog-algorithms and catalog-web-frameworks; not re-verified here. | Open. Verify the duplication before any spec. |
| Retry wrappers for downloads | Live in tools-dataset ([ADR 0007](https://github.com/BenchCommons/tools-dataset/blob/main/docs/adr/0007-source-toolkit-lives-in-tools-dataset.md)); its consumers are dataset repos. | Stays in tools-dataset. Moves only through R-2. |
| Docker run helpers | No concrete duplicate cited. | Open. Needs evidence. |

## Compatibility with tools-benchmark#41

- R-20 of spec 010 is unchanged: the checker is shipped by tools-benchmark and run by catalog CI at a pinned tools-benchmark tag.
- The PR does not import `tools-commons`, and this repo changes no file in it.
- If the validator is extracted later, tools-benchmark and catalog-ssg switch to the shared copy happen in their own PRs, after their owners accept R-2. Until then both keep their copies.
- The PR is a draft. If its R-20 changes, this table is the only place here that needs an update.

## Out of scope

Code, packaging, release pipeline, tests of extracted code, and any edit to a contract owned by another repo.

## Acceptance

- [ ] Maintainer approves ADR 0001 and this spec.
- [ ] Issue #1 candidates are tracked by the table above; each "Open" row becomes a verified decision or a linked issue before 1.0.0.
