# AGENTS.md — tools-commons

Follow the org-wide rules in [BenchCommons/.github AGENTS.md](https://github.com/BenchCommons/.github/blob/main/AGENTS.md) and the decisions in [.product](https://github.com/BenchCommons/.product).

## Role
Tool (`tools-*`): a shared library for the other tools. Contracts are owned by the repo that consumes them (see `.product/CONTRACTS.md`). This repo implements reusable checkers for those contracts but never redefines them.

Spec 001 ([#1](https://github.com/BenchCommons/tools-commons/issues/1), `docs/specs/001-scope-and-extraction-rule/`) sets scope and when code moves here; it adds no code. Repo-specific stack and runbooks are added with the spec of the first extracted unit. Code moves here only under ADR 0001.
