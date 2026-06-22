---
status: complete
---

# Novus Brand Positioning

This folder is the internal source of truth for Novus brand positioning.

Use it when you want AI or people to understand:

- Who Novus is
- What Novus believes
- How Novus is different
- How Novus should sound
- What Novus should say and avoid saying
- How to adapt the story across channels

## How To Use

Start with these files in order:

1. `00-summary.md`
2. `01-brand-story.md`
3. `02-mission-vision-values.md`
4. `03-differentiators.md`
5. `04-positioning-statement.md`
6. `05-audience-and-problems.md`
7. `06-message-pillars.md`
8. `07-proof-points.md`
9. `08-voice-and-tone.md`
10. `09-language-rules.md`
11. `10-channel-guidance.md`
12. `11-examples.md`

## What This Folder Is For

This folder is meant to help Novus stay consistent when writing:

- Company direction documents
- Leadership notes
- Website copy
- Proposal copy
- Presentation copy
- AI prompts and AI-generated drafts
- Internal positioning and messaging

For easier human reading, open `../index.html`.
That page includes the master brand system view with positioning included.
The markdown files are the final source of truth; the HTML is reference only.

## Self-Contained Rule

This folder is intended to stand on its own.

When using it with AI, treat the files in this folder as the only source of truth. Do not rely on references outside this folder.

## Reading Rule

If you only have time for one file, read `00-summary.md`.
If you need the sharpest view of differentiation, read `03-differentiators.md` and `04-positioning-statement.md` too.
If you need to write anything public-facing, read `08-voice-and-tone.md` and `09-language-rules.md` too.

## File Status

| File | Status | Notes |
|---|---|---|
| `00-summary.md` | complete | Short source-of-truth overview |
| `01-brand-story.md` | complete | Core belief, origin, and point of view |
| `02-mission-vision-values.md` | complete | Mission, vision, and full values set |
| `03-differentiators.md` | complete | Clear reasons Novus is different |
| `04-positioning-statement.md` | complete | Positioning language and anti-positioning |
| `05-audience-and-problems.md` | draft | Good first map, needs deeper segmentation |
| `06-message-pillars.md` | complete | Core messaging logic |
| `07-proof-points.md` | draft | Good start, needs richer proof library |
| `08-voice-and-tone.md` | complete | Voice and tone rules |
| `09-language-rules.md` | complete | Language guidance and claim rules |
| `10-channel-guidance.md` | draft | Needs channel templates and examples |
| `11-examples.md` | draft | Needs more reusable examples |

## AI Usage Prompt

Use this folder as the only source of truth for Novus brand positioning.

When writing, prefer files marked `status: complete`.
Treat files marked `status: draft` as partial source material that may need expansion.
Do not rely on any external context unless it is explicitly included in this folder.

Write in a calm, senior, business-led tone.
Keep the message client-centered, practical, and focused on adoption and sustainable impact.

If key information is missing or there are multiple plausible interpretations, ask a concise clarification question before writing.
If the missing detail is minor, make the most reasonable assumption and state it briefly.

## Expansion Notes

The following files are intentionally strong starting points, but still worth expanding later with more company-specific detail:

- `05-audience-and-problems.md` - add sharper audience segments, buying triggers, and objection patterns
- `07-proof-points.md` - add more proof examples, case patterns, and evidence by service line
- `10-channel-guidance.md` - add channel-specific templates, lengths, and do/don't examples
- `11-examples.md` - add real examples for website, proposal, slide, leadership, and AI prompts

## Status Rules

Use the frontmatter at the top of each file as the machine-readable status:

- `status: complete` = stable source material
- `status: draft` = useful, but still incomplete
- `needs_expansion: true` = intentionally marked for later enrichment

When AI writes from this folder, it should prefer `complete` files first and treat `draft` files as partial source material.
