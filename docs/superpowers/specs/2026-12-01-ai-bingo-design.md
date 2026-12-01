# Design: AI Bingo

## Intent

- Buzzword-bingo joke for meetings and keynotes: every field says "AI", mark one each time someone says it.
- Same mechanics as `el-clasico-bingo` (see `2026-10-31-el-clasico-bingo-design.md`).

## Goals

- Playable on a phone during a meeting, one screen, no scrolling.
- English copy.

## Non-goals

- No varied buzzwords, no random board: all 25 fields say "AI".
- No "SI" field. SI appears only in the subtitle.
- No shared code with `el-clasico-bingo`; each game stays a self-contained `index.html`.

## Anti-goals

- Any external request (CDN, fonts, analytics, cookies).

## Approaches considered

1. **Copy `el-clasico-bingo/index.html` and change copy and colours (chosen)**: proven layout, tests carry over.
2. Generic bingo engine shared by both games: needs a build step or shared file, which breaks the repo's self-contained folder rule.

Chosen: option 1, as the user asked for the same mechanics as El Clásico.

## Game: ai-bingo

### Rules (from El Clásico)

- 5x5 board, every field labelled "AI".
- Centre is the free space: pre-marked, disabled.
- Tap to mark, tap again to unmark.
- 12 lines (rows, columns, diagonals); fireworks + "BINGO!" banner on each newly completed line.
- Reset button top-right clears all marks except the centre.
- State in `localStorage` under `ai-bingo:v1` (try/catch).

### Copy (decided)

- `lang="en"`, `<title>AI Bingo</title>`.
- Heading "AI <span>Bingo</span>".
- Subtitle "Any meeting. Any keynote. Until SI."
- Rule: "Hit = every time someone says "AI"".
- Cards: "Per hit" / "1 shot", "Bingo" / "5 shots".
- Banner: "BINGO!" / "5 shots".
- Reset `aria-label`: "Reset game"; board `aria-label`: "Bingo board"; centre `aria-label`: "AI, free space".

### Look

- As El Clásico (background #121212, fields #1E1E1E, system font, bold), accents swapped:
  - primary (marked fields, "Bingo", banner): cyan #22D3EE
  - secondary (line highlight, hit card border): violet #A78BFA
- Fireworks palette in cyan / violet / white tones.

## Left to the builder

- Exact shades for the fireworks palette.
- Subtitle colour split.
