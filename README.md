# research-writing-skills

Claude Code skills for technical reports, research papers and their figures.

| Skill | Use it when |
|---|---|
| [`report-writing`](plugins/research-writing/skills/report-writing/SKILL.md) | You write a report or paper section for readers outside your team. It picks the reader and skeleton, then applies paragraph, claim, number and caption rules. |
| [`figure-style`](plugins/research-writing/skills/figure-style/SKILL.md) | You need a method diagram or result chart. It draws in code in a minimal academic style, then renders and inspects the image. |
| [`paper-check`](plugins/research-writing/skills/paper-check/SKILL.md) | You check a LaTeX manuscript before submission. It runs six phases and writes one report with searchable quotes. |

## Install

```bash
claude plugin marketplace add kingsj0405/research-writing-skills
claude plugin install research-writing@research-writing-skills
```

To use one skill only, copy its folder into `~/.claude/skills/` or your project's `.claude/skills/`.

## Use

- "Write the results section of this report for my manager." → `report-writing`
- "Redraw Figure 2 as a clean pipeline diagram." → `figure-style`
- "Check this paper before submission." → `paper-check`

## Credits

The rules adapt three guides by [Zhuang Liu](https://liuzhuang13.github.io/)'s lab at Princeton, released under MIT:
[writing-guide](https://github.com/zlab-princeton-internal/writing-guide),
[figure-guide](https://github.com/zlab-princeton-internal/figure-guide) and
[ai-paper-checking](https://github.com/zlab-princeton-internal/ai-paper-checking).
Read the originals for the full rules, examples and venue submission steps, which this repository leaves out.

The reader-first skeletons, the reproduction table, the figure style tokens and the confidentiality rule come from the author's own report practice.

## 한국어 안내

기술 리포트·논문·그림을 쓸 때 쓰는 Claude Code 스킬 세 개를 모은 저장소입니다. `report-writing`은 독자와 뼈대를 먼저 정하고 문단·주장·숫자·캡션 규칙을 적용합니다. `figure-style`은 그림을 코드로 그리고, 렌더한 이미지를 눈으로 확인합니다. `paper-check`는 투고 전 LaTeX 원고를 여섯 단계로 점검하고, 찾을 수 있는 원문 인용을 붙인 보고서를 만듭니다. 규칙의 상당 부분은 Princeton Zhuang Liu 랩의 MIT 가이드를 줄여서 고친 것이며, 원문 링크는 위 Credits 절에 있습니다.

## License

MIT. See [LICENSE](LICENSE).
