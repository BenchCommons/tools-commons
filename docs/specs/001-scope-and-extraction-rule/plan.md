# 001. Plan

1. Merge ADR 0001 and spec 001 (documentation only). `AGENTS.md` says the stack and runbooks arrive with the first extracted unit.
2. Settle each candidate through its issue: [#3](https://github.com/BenchCommons/tools-commons/issues/3) (JSON Schema validator), [#4](https://github.com/BenchCommons/tools-commons/issues/4) (changed-since selection), [#5](https://github.com/BenchCommons/tools-commons/issues/5) (Docker run helpers). Each follows R-2a and ends in an owner decision or a closure.
3. For the first candidate that meets R-2, write spec 002 here with consumers, API, language, packaging and pin format, after each owner repo has accepted the dependency in its own spec or ADR.
4. Only then add code, tests and CI for that unit, and add the repo's stack and runbooks to `AGENTS.md`.

Risks: owner repos may keep their copies, in which case this repo stays without code; whether that satisfies release 1.0.0 is a pending decision recorded in [#1](https://github.com/BenchCommons/tools-commons/issues/1) and in spec 001; tools-benchmark#41 may change R-20 or its validator before merge.
