---
name: figure-style
description: "Use when a report, paper or slide needs a clean method diagram, pipeline overview or result chart: decide the one claim, draw it in code (SVG/HTML or matplotlib) in a minimal academic style, render it, and inspect the image before handing it over. Not for interactive dashboards."
---

# Figure style

A reader should get the core claim from the key figures and their captions alone, without reading the body text.

## Procedure

1. **Fix the numbers first.** Load every number from the result file or script that produced it. Record that source in the figure script's docstring. Never retype numbers by hand.
2. **Write the claim in one sentence.** Title = the claim, with one number. Subtitle = scope and date. Keep a diagram to 5 to 7 blocks, each with a one-line title and at most two lines of body text.
3. **Pick one place to emphasize.** Use one accent color for the one thing the figure must point at (the exception path, the best result). Draw baselines and comparisons in gray.
4. **Draw it in code.** Use SVG/HTML or Python for diagrams and matplotlib for plots. Store the source next to the output so anyone can change it. If the layout is still open, put 3 or 4 layout options side by side on one page and choose one.
5. **Render and inspect the image.** Open the rendered PNG or PDF and check the list below. Repeat steps 4 and 5 until nothing is left to fix (usually 2 or 3 rounds).

## Style tokens (minimal academic)

| Item | Value |
|---|---|
| Background | White, no filled panels unless they replace divider lines |
| Boxes | Thin pure-black border, square corners. Text fills the box; no large gaps on all four sides |
| Text | Black. Gray only for secondary elements, never as the darkest color. Sans-serif (Helvetica or Arial; a sans-serif CJK font for Korean, Chinese or Japanese) |
| Arrows | Thin, pure black, sharp heads, short enough to just fill the gap between boxes |
| Emphasis | One accent color, one place |
| Bold | None in diagrams, except a few words that need it |

## Inspection checklist

- Text in the figure is close to the caption size at 100% zoom, never much smaller. This is the most common mistake.
- No text overflows a box. No arrow crosses text.
- Y-axis ticks are round numbers (30, 50, 70), set by hand, not auto-generated decimals.
- Line and scatter plots are slightly wider than tall. Bars are sharp rectangles.
- Add a faint dashed grid only when the reader must read values off a line plot.
- Every number matches the source from step 1.
- Large boxes that split across pages are closed on all four sides in each part.
- Tables have no vertical lines.

## Output

- For papers, export vector PDF. For HTML figures, do not go through PNG: print with headless Chrome (`--print-to-pdf --no-pdf-header-footer`), then crop with `pdfcrop`. In matplotlib, use `bbox_inches='tight'`.
- For web reports, inline the SVG so the page has no external image files.
- Make one version per language. Axis labels, legends and alt text must be in the language of that version.

## Do not

- Do not let an image-generation model draw data plots or diagrams with numbers. It changes the numbers.
- Do not send unpublished numbers or partner names to external figure services. If you must, send the structure only and replace the text locally.

Sources: the style tokens and the render-and-inspect loop come from the author's own figure practice. The checklist adapts [figure-guide](https://github.com/zlab-princeton-internal/figure-guide) (MIT, Zhuang Liu).
