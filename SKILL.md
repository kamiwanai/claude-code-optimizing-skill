---
name: optimize-recent-changes
description: Use when user asks for a full optimization pass on recent code changes. Applies after implementing features or fixes — reviews git diff for correctness, simplicity, patterns, and style.
---

# Optimize Recent Changes

## Overview

Full optimization pass on recently changed code. Philosophy: **"Knowing everything you know now, implement the elegant solution."**

Not a code review — a ruthless rewrite if needed. The goal is the simplest, most coherent implementation given everything now known.

## Process

1. **Snapshot** — run `git diff` and `git status` to see what changed
2. **Understand intent** — what was the goal? What problem was being solved?
3. **Check correctness** — are there bugs, edge cases, or logic errors?
4. **Simplify ruthlessly** — remove unnecessary abstractions, dead code, redundant conditions
5. **Optimize patterns** — unify similar patterns, replace ad-hoc solutions with idiomatic ones
6. **Unify style** — consistent naming, formatting, and conventions throughout
7. **Rewrite if needed** — if the current implementation is awkward, start fresh with the clean solution
8. **Summary** — brief report of what was changed and why

## What to Optimize

| Area | Ask yourself |
|------|-------------|
| **Complexity** | Can this be 3 lines instead of 15? |
| **Duplication** | Is this pattern repeated elsewhere? |
| **Abstraction** | Is this abstraction earning its weight? |
| **Naming** | Does this name reveal intent? |
| **Control flow** | Can early returns eliminate nesting? |
| **Dependencies** | Is this import/util actually needed? |
| **State** | Is this state necessary, or can it be derived? |

## Principles

- **Minimum code** — three similar lines beat a premature abstraction
- **No speculative features** — optimize for current requirements only
- **Delete > comment out** — if it's dead, remove it
- **Trust the framework** — don't re-implement what the platform provides
- **Readability first** — clever code that needs a comment is worse than boring code

## Common Mistakes to Catch

- Error handling for scenarios that can't happen
- Backwards-compatibility shims for code only you use
- Helper functions used exactly once
- Feature flags that are always true/false
- Variables that hold the result of one expression and are used once
- Comments that describe *what* (not *why*) obvious code does

## Output Format

End with a concise summary:
```
Optimized: [list of key changes]
Reason: [core insight — what was wrong with the original approach]
```
