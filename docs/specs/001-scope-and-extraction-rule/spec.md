# 001. Scope and extraction rule

Issue: [#1](https://github.com/BenchCommons/tools-commons/issues/1). Decision: [ADR 0001](../../adr/0001-extract-shared-code-only-with-consumers.md). Status: proposed.

## Why

`tools-commons` is the shared library for the tools ([ADR 0005 in .product](https://github.com/BenchCommons/.product/blob/main/docs/adr/0005-tools-prefix.md)). Issue #1 lists candidates but does not say who owns the contracts they touch or when code moves here. This spec sets both. It adds no code.

## Requirements

- **R-1 Ownership.** Contracts stay with their owner repo (see [CONTRACTS.md](https://github.com/BenchCommons/.product/blob/main/CONTRACTS.md)). This repo may host code that implements a contract, never the contract text.
- **R-2 Extraction trigger.** Code moves here only when both hold: (a) the same logic is present in two repos, or in one repo plus a linked written need from a second, and (b) the owner of each copy decides, in its own spec or ADR, to depend on a pinned `tools-commons` tag.
- **R-2a "Same logic" is shown, not asserted.** The extraction issue links a comparison. It has two forms, depending on how many copies exist:
  - *Several copies:* compare every existing copy. The comparison lists the file and commit of each copy, a set of cases (inputs, flags or schemas) run through every copy, the observed result per copy and case, and the differences. Copies count as the same logic when every case gives the same result, or when each difference is listed and each owner accepts one behaviour.
  - *One copy plus a written need:* compare the single copy with the need. The comparison lists the file and commit of the copy, the behaviours the second repo asks for (linked from that repo), the cases that show which of them the copy already has, and a written justification of why extraction is warranted although only one copy exists. The owner of the second repo confirms the list of needed behaviours.

  A statement in a plan or issue that code is "reused" or "copied" is a lead, not evidence.
- **R-3 One spec per unit.** Each extracted unit gets its own spec here with consumers, API, version policy and a statement that the owner's contract is unchanged.
- **R-4 No premature stack.** Language, packaging and the pin format (release tag or git dependency) are decided in the spec of the first extracted unit. Python 3.12 is the expected language because tools-benchmark and tools-dataset use it, but nothing is fixed before that spec.

## Candidates from #1, as of this spec

Facts were read from GitHub on 2026-11-28 at the commits named. "Stays" means no extraction now. Each undecided candidate has an issue; this spec does not decide it.

| Candidate | Evidence | Decision |
|---|---|---|
| Catalog contract checker (`check_catalog.py`) | Owned by tools-benchmark spec 010 R-20; implemented in the draft [tools-benchmark#41](https://github.com/BenchCommons/tools-benchmark/pull/41); catalogs run it against a pinned tools-benchmark tag. | Stays in tools-benchmark. Not duplicated here. |
| Input contract checker (tools-dataset spec 001) | Contract owned by tools-dataset; not implemented ([tools-dataset#1](https://github.com/BenchCommons/tools-dataset/issues/1) open). | Stays. No evidence of reuse. |
| JSON Schema subset validator | Two copies with different behaviour: tools-benchmark `toolset/utils/jsonschema_lite.py` (#41 head `dec0fec`) supports `allOf` and `if/then` and ignores unknown keywords; catalog-ssg `tools/build_index.py` (`master` at `397cd07`) supports `format`, `uniqueItems` and `maximum` and raises `SchemaError` on an unsupported keyword. | Not shown to be the same logic (R-2a). Undecided: [#3](https://github.com/BenchCommons/tools-commons/issues/3). |
| Changed-since selection of implementation folders | catalog-web-frameworks `tools/catalog.py` (`main` at `9b58ea1`): `changed --since REF` (lines 8, 686-687). catalog-algorithms `scripts/hello.py` (`master` at `a866fab`): `--changed-since` (lines 200, 492), `changed_slugs` at line 358. Both diff against a ref and treat tooling changes as "run everything"; flag name and the unit selected differ. | Duplication of intent is confirmed; same logic is not shown. Undecided: [#4](https://github.com/BenchCommons/tools-commons/issues/4). |
| Retry wrappers for downloads | Live in tools-dataset ([ADR 0007](https://github.com/BenchCommons/tools-dataset/blob/main/docs/adr/0007-source-toolkit-lives-in-tools-dataset.md)); its consumers are dataset repos. | Stays in tools-dataset. Moves only through R-2. |
| Docker run helpers | No concrete duplicate cited. | Undecided: [#5](https://github.com/BenchCommons/tools-commons/issues/5). |

## Compatibility with tools-benchmark#41

Read at #41 head `dec0fec` against its base `master` (`0ab8ac8`). #41 is a draft.

- **Ownership of R-20 is unchanged.** tools-benchmark ships `tools/check_catalog.py`, and a catalog's CI runs it at a pinned tools-benchmark tag. The head adds to R-20 that catalog input is untrusted (manifest paths relative and inside the root, symlinks reported, duplicate index ids reported), and that `index.check` runs catalog code through the shell, so the checker should run only on trusted catalogs or with `--skip-index-check`. The head also changes spec 010 status from "proposed, awaiting review" to "in implementation".
- **"Stdlib only" means no third-party package.** `check_catalog.py` imports `toolset.utils.jsonschema_lite` (lines 32-34), so it needs a tools-benchmark checkout and does not run standalone. A shared copy of the validator would change that dependency, and only tools-benchmark can decide it.
- **Schema validation is not shared.** #41 uses its own validator and publishes its own schemas (`schema/*.schema.json`). Nothing here imports, redefines or changes them. The statement in its `plan.md` that it reuses the subset of catalog-ssg is not confirmed: see the validator row above.
- This PR changes no file in #41 or any consumer. If R-20 or the validator changes before merge, the rows above are the only text here to update.

## Pending decision: what 1.0.0 requires

Two statements in this PR pull in different directions, and this spec does not choose between them.

- The release tracker [.product#6](https://github.com/BenchCommons/.product/issues/6) has the milestone "Define and deliver the tools-commons scope with an exercised consumer", which reads as requiring at least one extracted unit with a consumer.
- Plan 001 allows that no candidate meets R-2 and the repo stays without code, with that outcome recorded in [#1](https://github.com/BenchCommons/tools-commons/issues/1).

The options and the question to the maintainers are in [#1](https://github.com/BenchCommons/tools-commons/issues/1). Until it is answered, neither reading is binding.

## Out of scope

Code, packaging, release pipeline, tests of extracted code, and any edit to a contract owned by another repo.

## Acceptance

ADR 0001 and this spec are approved by a maintainer through the review of the PR that adds them. Pending decisions are tracked in issues [#3](https://github.com/BenchCommons/tools-commons/issues/3), [#4](https://github.com/BenchCommons/tools-commons/issues/4) and [#5](https://github.com/BenchCommons/tools-commons/issues/5), all part of [#1](https://github.com/BenchCommons/tools-commons/issues/1).
