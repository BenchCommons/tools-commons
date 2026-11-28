# 001. Plan

1. Merge ADR 0001 and spec 001 (documentation only).
2. Verify the open candidates in the spec table against the consumer repos: `changed --since` in catalog-algorithms and catalog-web-frameworks, Docker run helpers, and the JSON Schema validator copies.
3. For the first candidate that meets R-2, write spec 002 here with consumers, API, language, packaging and pin format, and ask each owner repo to accept the dependency in its own spec or ADR.
4. Only then add code, tests and CI for that unit, and update `AGENTS.md` with the stack and runbooks (as its Role section promises).

Risks: owner repos may prefer to keep their copies (then this repo stays empty and 1.0.0 needs a decision on that); tools-benchmark#41 may change R-20 before merge.
