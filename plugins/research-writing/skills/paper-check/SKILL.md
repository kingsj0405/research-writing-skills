---
name: paper-check
description: "Use before submitting or sharing a LaTeX paper or technical report, or when asked to check a manuscript: run scripted rule checks, batched LLM rule checks, a reviewer pass per section, and web-verified references, then merge the findings into one report with searchable quotes. Not for drafting text (use report-writing)."
---

# Paper check

Check the whole manuscript, not a sample. Every finding must quote text that the author can find with Ctrl+F. Line numbers may supplement a quote but never replace it, because the document keeps changing.

- Good: `Search: "substantially more than commonly assumed" — the claim has no citation`
- Good: `Figure 7, p.13, caption "cross-task transfer" — heatmap numbers too small`
- Bad: `Line 632 has an issue`

Write each phase's findings to a file as soon as they exist (`phase2_results.md` and so on). A long session can lose results that exist only in context.

## Scope

- **Draft stage**: run phases 1, 2 and 4.
- **Before submission**: run all six phases once. The full run starts many subagents (one per rule batch, one per section, several for references), so do not repeat it on every edit.

## Phases

1. **Prepare.** Find the `.tex` file with `\begin{document}`. Read the full source and all `.bib` files. If there is no compiled PDF, compile it. If compilation fails, stop and report the error.
2. **Scripted checks.** Read the rules in the `report-writing` and `figure-style` skills. Split them into rules a script can check and rules that need judgment. Write and run a script for the first group, for example: paragraph length, banned words (novel, delve, critical), dash count, contractions, `\citet`/`\citep` misuse, duplicate bib keys, excess decimal places, figures or tables never referenced, missing space before citations. Each check prints PASS, FAIL or WARN with a searchable location. Re-read the files on every run.
3. **LLM rule checks.** Check the judgment rules, and double-check phase 2. Give each subagent **at most five rules** and run them in parallel. Check content and language in the `.tex` source. Check layout and figures in the PDF, every page including the appendix. Read the original figure files from `\includegraphics`, not the shrunken PDF copy.
4. **Section review.** Start one subagent per main section (abstract, introduction, method, experiments, related work, conclusion) and one for the appendix. Each returns weaknesses ranked by importance and then strengths, from the view of a reviewer at the target venue. The rules are a minimum: also flag logic gaps, missing comparisons, unsupported claims and redundancy.
5. **Reference check.** For every bib entry, search the web to confirm the title, authors and year. Check whether an arXiv paper now has a published version. Give a verification URL for each entry. Never decide publication status from memory. Split the entries across parallel subagents.
6. **Report.** Merge the phase files only; do not re-check. Open with: "Verify every item by hand. Automated checks have false positives and false negatives." Then give:
   1. Summary: counts of 🔴 FAIL, 🟡 WARN, 🟢 PASS, 🔵 INFO, and every FAIL and WARN item
   2. Scripted checks, by category
   3. LLM rule checks: content, language, visuals, layout
   4. Section review: weaknesses and strengths per section
   5. Reference check: one row per entry with its URL
   6. Action items: must fix, should fix, nice to have

## Confidentiality

An unpublished manuscript is confidential. Do not send it to external services or models the author has not approved. Keep the report next to the manuscript or in a private location.

## Optional

- If the author wants a second language, write the report completely in the first language, then translate it into a separate file without shortening it.
- To make a PDF of the report, use a wide page (Letter or wider) so tables do not wrap, for example `pandoc REPORT.md -o REPORT.pdf --pdf-engine=xelatex -V geometry:paperwidth=10in -V geometry:margin=0.7in`.

Source: adapted from [ai-paper-checking](https://github.com/zlab-princeton-internal/ai-paper-checking) (MIT, Zhuang Liu). Changes: the rules come from this plugin's skills, the draft-stage scope is new, the bilingual output is optional, and a confidentiality rule is added.
