---
status: complete
---

# Novus Typography

This folder defines how Novus type should look, feel, and behave across brand materials.

It is the typography layer of the wider Novus brand system.

## Core Decision

- Display / title font: Fraunces
- Body font: Aptos
- Fallbacks: Georgia for title fallback, Aptos / Segoe UI / Arial for body fallback

## Use It For

- web pages
- slides
- proposals
- reports
- reference docs

## Source Of Truth

Use the markdown files in this folder as the final source of truth for type decisions.

The master HTML in the brand-system root is reference only.

## File Order

1. `00-summary.md`
2. `01-font-families.md`
3. `02-hierarchy.md`
4. `03-formatting-rules.md`
5. `04-usage-by-medium.md`
6. `05-do-dont.md`
7. `06-examples.md`
8. `07-spacing.md`
9. `08-qa-notes.md`

## File Status

| File | Status | Notes |
|---|---|---|
| `00-summary.md` | complete | Short overview |
| `01-font-families.md` | complete | Primary and fallback fonts |
| `02-hierarchy.md` | complete | Hierarchy and scale guidance |
| `03-formatting-rules.md` | complete | Capitalization, emphasis, spacing |
| `04-usage-by-medium.md` | complete | Use by web, slides, and docs |
| `05-do-dont.md` | complete | Guardrails and anti-patterns |
| `06-examples.md` | complete | Sample usage patterns |
| `07-spacing.md` | complete | Spacing scale and layout rules |
| `08-qa-notes.md` | complete | Review checklist |

## AI Usage Prompt

Use this folder as the only source of truth for Novus typography.

Prefer Fraunces for display moments and Aptos for working text.
Use the fallback stack when needed, but do not invent unrelated type styles.
Keep the system readable, practical, and aligned with the rest of the brand.
