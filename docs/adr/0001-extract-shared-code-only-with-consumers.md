# 0001 — Shared code moves here only with a measured need and named consumers

## Status
Proposed (2026-11-28). Needs maintainer approval. Related: [ADR 0005 in .product](https://github.com/BenchCommons/.product/blob/main/docs/adr/0005-tools-prefix.md), [spec 001](../specs/001-scope-and-extraction-rule/spec.md).

## Context
ADR 0005 in .product created `tools-commons` for code shared by the tools, such as contract checkers and common CLI helpers. Issue [#1](https://github.com/BenchCommons/tools-commons/issues/1) lists candidates, and one of them, the catalog contract checker, overlaps with a contract that tools-benchmark owns:

- tools-benchmark spec 010, rule R-20, says tools-benchmark ships `tools/check_catalog.py`, and that a catalog's CI runs it against a pinned tools-benchmark tag. The open PR [tools-benchmark#41](https://github.com/BenchCommons/tools-benchmark/pull/41) (draft, head `dec0fec`) implements it there.
- `AGENTS.md` here says this repo implements reusable checkers for contracts but never redefines them.

Without a rule, issue #1 and R-20 read as two different homes for the same checker.

## Decision
- A contract is owned, specified and versioned by its owner repo. `tools-commons` never owns or redefines a contract.
- Code moves to `tools-commons` only when both hold:
  1. at least two repos already contain the same logic, or one repo contains it and a second repo has a written, linked need for it. "Same logic" is shown by a linked comparison, as defined in R-2a of [spec 001](../specs/001-scope-and-extraction-rule/spec.md), not asserted;
  2. the owner of each copy accepts, in its own spec or ADR, to depend on `tools-commons` at a pinned release tag.
- Until then the code stays where it is. This repo does not copy it, and it does not publish a package for it.
- A move is one `tools-commons` spec per extracted unit. It names the consumers, the API and the version policy, and it states that the owner's contract text does not change.

## Consequences
- Catalog contract checking stays in tools-benchmark (R-20). Nothing in PR #41 has to change for this ADR.
- `tools-commons` has no code until the first unit meets the rule. What release 1.0.0 of this repo requires when no unit meets it is not decided here: the [release tracker](https://github.com/BenchCommons/.product/issues/6) asks to "define and deliver the tools-commons scope with an exercised consumer", and the [plan](../specs/001-scope-and-extraction-rule/plan.md) allows an empty repo if owners keep their copies. See the pending decision in [#1](https://github.com/BenchCommons/tools-commons/issues/1) and in spec 001.
- Reviewers can reject an extraction proposal that lacks named consumers or an owner decision.
