---
name: report-writing
description: "Use when writing or revising a technical report, research write-up, team report or paper section for readers outside the author's team: choose the reader, pick a skeleton, and apply paragraph, claim, number and caption rules. Not for checking a finished LaTeX manuscript end to end (use paper-check) or for drawing figures (use figure-style)."
---

# Report writing

Write for the reader, not for yourself. Assume the reader is a senior person outside your field who will act on what you write.

## 1. Choose the reader first

| Reader | When | What comes first |
|---|---|---|
| An executive who must decide | Operations, data, infrastructure, cost | The conclusion and the decision you ask for |
| An advisor hearing a student explain research | Papers, research projects | Background and terms, then the research question, method and evidence |

Executive skeleton: `0 Reproduction` → `1 Summary` → `2 Decisions requested` (table: decision, proposal, cost, evidence section) → `3 Background` (term table) → `4.. Finding N` (one figure or table each) → `Proposed plan` → `Caveats` → `Next steps`.

Advisor skeleton: `0 Reproduction` → `1 Summary` → `2 Background` (how it works, term and hyper-parameter table) → `3 Related work` → `4 Research question and starting point` → `5 Setup and measurement` → `6 Results` (one subsection per question) → `7 Discussion` → `8 Next experiments` → `9 Limitations`.

## 2. Front matter

1. **Section 0 is a reproduction table**: data path, host or environment, image, command, commit. No prose.
2. **Section 1 is a 3 to 6 sentence summary**: what you asked, what you found (with at least one number), and what the reader should do. Put the recommendation in one bold sentence.
3. State the core contribution in 2 to 3 sentences. Repeat it in the summary, the introduction and the conclusion.

## 3. Body rules

- **One paragraph, one point.** A reader must be able to summarize each paragraph in one short sentence. Split longer paragraphs. Merge paragraphs under three lines.
- **One claim, one figure or table.** Write section and figure titles as the finding ("Slow trials pass less and cost more"), not as a label ("Analysis").
- **Most evidence supports the core claims.** For each finding, name the summary claim it supports. Move side analysis to an appendix.
- **Do not overclaim.** When unsure, add the condition under which the claim holds.
- **Collect caveats in one section**: confounders, work in progress, things you did not measure. Do not blur every result with them.
- **Show failures.** Include at least one real failure case or raw sample (data, trajectory, model output), not only aggregate numbers.
- **Keep method detail out of the introduction.** Data versions, tools and hyper-parameters go to the method section or the reproduction table.
- **No section with a single subsection.** Merge it or add a second one.
- **The conclusion adds something.** It gives implications, interpretation or next steps, not a paraphrase of the summary.

## 4. Words and numbers

- Drop internal nicknames. Use field-standard terms and define each new term once in a term table. Most good papers introduce one new term.
- Expand each abbreviation on first use. Spell one thing one way throughout (not "GPT-5-thinking" here and "GPT-5 (thinking)" there).
- Cut words that carry no meaning ("X is a method that does" → "X does").
- Avoid self-praise (novel, critical, great) and AI-sounding words (delve). Use "new" or "comprehensive" only when true.
- Do not write "commonly assumed" or "widely believed" without a citation.
- Avoid contractions and keep dashes rare.
- Use the precision the result needs (81.2%, not 81.23%). Use the same precision in prose and tables.

## 5. Figures, tables and captions

- Reference every figure and table in the text at least once.
- Give core figures and tables a detailed caption that states the takeaway. Put captions below.
- Proofread captions again after the last edit. Captions change last and carry the most typos.
- Apply the same standards to the appendix as to the main body.
- For figure style, use the `figure-style` skill.

## 6. Before you hand it over

1. Check that every number in the summary matches its table or figure.
2. Search the text for people's names if the report leaves your team. Check figure text and alt text too, not only the body.
3. If the report exists in two languages, check that both versions contain the same set of numbers.
4. Render the final page and look at it. A successful build does not prove the figures render.

Sources: the reader-first skeletons come from the author's own report practice. Sections 3 to 5 adapt [writing-guide](https://github.com/zlab-princeton-internal/writing-guide) (MIT, Zhuang Liu).
