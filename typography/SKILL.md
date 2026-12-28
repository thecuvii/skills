---
name: typography
description: "Opinionated web and UI typography rules for hierarchy, proximity over dividers, dense type scales, size-tuned leading and tracking, line wrapping, x-height matching, tabular numerals, CJK/mixed-script copy, and CLS-free font loading. Use when designing, implementing, or reviewing UI, docs, or landing page typography, or fixing AI slop like excessive row dividers, full-width paragraphs, uniform line heights, oversized inline code, or misaligned numbers. Not for print typesetting, font file authoring, or general layout grid architecture."
license: MIT
metadata:
  author: cuvii
  version: "0.1.0"
  source: "https://cuvii.dev/notes/typography/"
---

# Typography

Apply structure first and styling second. A page's hierarchy must read clearly when squinted at as blocks of gray and whitespace, before a single word is read.

## 1. Classify the Surface First

Identify the surface before setting font sizes, leading, or wrapping. Do not apply dense-app sizing to long-form prose or marketing display rules to settings panels.

| Surface | Body size | Leading (Latin) | Measure (Latin) | Primary goal |
| --- | --- | --- | --- | --- |
| Dense App UI (Linear / Craft Agents) | `14–15px` (with `11/12/13px` below) | `1.35–1.6` | Constrained panels, `≤ 640px` for prose | Fine small-end hierarchy, zero divider clutter |
| Editorial / Docs | `15–16px` sans (`17–18px` low x-height serif) | `1.5–1.65` | `45ch–65ch` | Sustained reading comfort, clean rag |
| Marketing / Landing | `16–18px` body, `32–64px+` display | `1.05–1.15` display, `1.5–1.6` body | Phrase-based headlines, `≤ 60ch` body | Intentional line breaks, tight display rhythm |

## 2. Load References Only When Needed

- **Choosing or pairing typefaces, or matching serif/sans x-height**: read `references/typefaces.md`.
- **Web font loading, FOUT/CLS metric overrides, subsetting, or language switchers**: read `references/font-loading.md`.
- **Chinese, Japanese, or Korean copy (including mixed Latin/CJK)**: read `references/cjk.md` before setting font stacks, measure, leading, tracking, or wrapping.

## 3. Hierarchy and Proximity

- Pull the fewest levers needed (space, size, weight, color). Do not stack larger size, heavier weight, accent color, and borders together; when everything shouts, nothing stands out.
- **Ban routine row dividers.** Do not place hairline borders or `<hr>` elements between settings rows, list items, or cards by default. Separate groups by proximity instead: tight inner spacing (`4px` between label and description) and 4× to 6× larger outer spacing (`24px` between groups). Add a divider only when spacing alone cannot separate dense sibling rows.
- **Make heading spacing asymmetric.** Put 3× to 4× more space above a heading than below it (e.g., `22px` top, `6px` bottom) so the heading visually binds to the paragraph below it, not the one above. Even a heading matching body size and weight reads as a heading when spacing is asymmetric.

## 4. Dense UI Type Scale

For dense app UI, reject Tailwind's coarse `12 / 14 / 16px` jumps at the small end. Start with fine 1px steps and tune once real text is on screen:

- `11px`: keyboard shortcuts, micro badges, uppercase section labels
- `12px`: filenames, tags, secondary chips
- `13px` / `18px` line-height: tool calls, dense metadata, table cells
- `14px`: panel titles, form labels, compact controls
- `15px` / `24px` line-height: primary body copy, issue descriptions, replies
- `20px` and `30px+`: reserved for settings headers, page titles, or editorial display

Keep most app screens to 4–6 active sizes.

## 5. Measure, Leading, Tracking, and Color

- **Cap Latin prose at `45ch–65ch`** (`~450px–660px` at `16px` Inter; `640px` is a solid default) instead of stretching full container width. `ch` scales with font size; widen `line-height` slightly as columns get wider.
- **Use unitless `line-height`** so spacing scales with font size; fixed pixel line heights crowd larger type.
- **Tune leading and tracking to each role** instead of applying `line-height: 1.5` and `letter-spacing: 0` everywhere:
  - Small all-caps labels (`11–12px`): `letter-spacing: 0.06em` to `0.09em`, `line-height: 1.2–1.35` (tight uppercase reads cramped).
  - Latin body (`14–16px`): `line-height: 1.5–1.6`; for `15px` Inter, `-0.011em` tracking evens out the block.
  - Display headlines (`32–48px+`): `line-height: 1.05–1.15` (e.g., `1.06` at `48px`), `letter-spacing: -0.02em` to `-0.03em` (large sizes magnify letter gaps).
- **Tune typographic color with variable weights.** When body copy feels heavy at `500` and light at `400`, reach for an intermediate variable weight such as `450` (e.g., Inter Variable at `15px / 450 / 1.6`).
- **Guard descenders on clipped controls.** Whenever buttons, pills, or single-line inputs use `overflow: hidden`, verify tight `line-height` does not clip descenders (`p`, `y`, `g`).

## 6. Line Wrapping, Mixed Fonts, Numerals, and Truncation

- **Headings**: default to `text-wrap: balance` to keep two-line headings roughly even and prevent orphaned final words. On landing-page hero headlines where phrasing beats equal line widths, break intentionally by clause or sentence instead.
- **Body paragraphs**: apply `text-wrap: pretty` to avoid a single short word (runt) on the last line. For high-craft static editorial sites needing paragraph-wide rag balancing or justification, reach for Good Rag (left-aligned) or Justif (justified).
- **Bound pairs**: keep inseparable short pairs (e.g., `24&nbsp;px`, brand names, short trailing phrases) together with `&nbsp;`, not hardcoded `<br>`, which breaks across viewport widths.
- **Justified text**: avoid `text-align: justify` on narrow web columns unless backed by hyphenation or a paragraph-wide engine; greedy line-by-line justification creates rivers.
- **Calibrate inline `<code>` by perceived size.** Step inline monospace down `1–2px` (`~0.875em`, e.g., `14px` monospace inside `16px` Inter) so wide monospace glyphs match the surrounding paragraph's typographic color. For serif/sans x-height calibration, see `references/typefaces.md`.
- **Align numerals with `tabular-nums`.** Apply `font-variant-numeric: tabular-nums` to tables, prices, counts, timestamps, timers, KPI readouts, and any vertically aligned or live-updating numbers so columns align and ticking values never jitter. Use a monospace font for code, keyboard shortcuts, and version numbers.
- **Truncate with CSS, not literal dots.** Use `text-overflow: ellipsis` (with `overflow: hidden` and `white-space: nowrap` or `-webkit-line-clamp`) instead of hardcoding `"..."` so cut-offs adapt to container width.

## 7. Review Format and Done Condition

When auditing or reviewing existing UI typography, present every finding in a single Markdown table before making edits:

| Before | After | Why |
| --- | --- | --- |
| `<hr>` between every settings item | `4px` inner gap, `24px` group gap | Proximity groups rows without divider clutter |

Before finishing any implementation or review, confirm the resulting code satisfies Sections 1 and 3–6 (plus every loaded reference file) with no unrequested row dividers, uncalibrated mixed-font spans, or clipped descenders.
