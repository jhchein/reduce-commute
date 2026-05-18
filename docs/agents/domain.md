# Domain Docs Layout

## Vocabulary

- Primary: `CONTEXT.md` at the repo root
- Created lazily — run `grill-with-docs` when terminology decisions arise
- If `CONTEXT.md` is absent, proceed silently; do not invent terms

## Architecture Decision Records

- Location: `project-spec/decisions/YYYY-MM-DD/slug.md` (date-organized, NOT sequentially numbered)
- Index: `project-spec/decisions/README.md`
- Three-gate rule — only create an ADR when all three are true:
  1. Hard to reverse
  2. Surprising without context
  3. The result of a real trade-off with genuine alternatives
- Reference format: "the 2026-04-22 networking ADR" (by date + slug, not by number)

## Before exploring any area

1. Read `CONTEXT.md` if it exists — use its vocabulary throughout
2. Scan `project-spec/decisions/` for ADRs touching the area
3. If a proposal contradicts an existing ADR, surface it explicitly rather than silently overriding
