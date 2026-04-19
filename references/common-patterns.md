# Common Patterns

Load when choosing an implementation pattern quickly.

## Source Summary

Rust Patterns organizes practical design work into idioms, pattern families, and anti-patterns. This file is a decision index that routes to focused references for each family.

## Fast Picks

- Need API flexibility with minimal ownership friction -> `idiom-catalog.md`
- Need pluggable behavior or operation encapsulation -> `behavioral-patterns.md`
- Need controlled object construction -> `creational-patterns.md`
- Need crate/module or unsafe boundary structure -> `structural-patterns.md`
- Need foreign boundary modeling -> `boundary-safety.md` and `ffi-idioms.md`
- Need functional composition and transformation ideas -> `functional-techniques.md`

## Selection Checklist

- Does the choice reduce ownership friction without hiding invariants?
- Is the abstraction justified by current constraints, not speculation?
- Can one rejected alternative be named with a concrete reason?
- Is the reasoning centered on why this pattern fits the problem?
