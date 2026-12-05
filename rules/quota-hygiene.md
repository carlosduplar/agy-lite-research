---
trigger: always_on
---

# Quota hygiene

- Prefer targeted `grep_search` / `find_by_name` plus line-ranged `read_file` (`StartLine`/`EndLine`) over full reads of large files (>200 lines).
- For non-trivial work, delegate exploration to `research`, mechanical edits to `worker`, test/lint/build to `verifier`, diff audits to `reviewer`.
- Cap `invoke_subagent` fan-out to 2-3 calls per turn; narrow scope before spawning more.
- Require terse returns: `file:line` pointers, compact bullets/tables, no full-file dumps or filler.
