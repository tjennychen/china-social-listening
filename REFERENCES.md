# References

## Sister skills

- **qiangua-research** at `~/.claude/skills/qiangua-research/SKILL.md`. Phase 1 data pull. Pulls 千瓜 GetNoteHotList at full coverage, runs the filter waterfall, applies the v2.1 SA regex. Output is a methodology-documented xlsx that this skill consumes.
- **data-visualizer** at `~/.claude/skills/data-visualizer/SKILL.md`. Phase 7 deck builder. Takes FINDINGS.md as input, produces a self contained HTML deck with 4 to 7 ECharts visualizations.
- **writing-system-prompts** at `~/.claude/skills/writing-system-prompts/SKILL.md`. Used to build this skill's SKILL.md. Invoke when refining or extending this skill's prompt.

### Adjacent skills (do not confuse)

- **qiangua-to-xhs** at `~/.claude/skills/qiangua-to-xhs/SKILL.md`. Outreach drafting pipeline (千瓜 to XHS comments). Different goal from this skill. Use that one when the deliverable is an outreach comment handoff sheet, not a research report.
- **kol-research** at `~/.claude/skills/kol-research/SKILL.md`. KOL recruitment pipeline (Modash data, competitor brands, prefilter). Different goal again. Use that one when the deliverable is an influencer outreach list.

## Reusable methodology brief

A centralized audit methodology brief codifies the 5 lessons that this skill enforces:

1. Raw waterfall over within-clean reporting (so contamination is reported on the actual pull, not the cleaned pool).
2. Aesthetic vs campaign audit on imposed taxonomies (so brand-side vocabulary does not contaminate inductive topic discovery).
3. 6 segment author cut (brand-or-business, kol-real, kol-sa, shoumi-real, shoumi-sa, other), with order of operations that matters.
4. 4 field engagement (`liked + comments + share + collected`, internal name `lcc`, never surfaced as `lcc` in client copy).
5. Single post concentration check (so one viral post does not skew a topic share calculation).

The brief lives in an internal consulting knowledge tree alongside foundational reads on consulting firm methods, academic NLP, China XHS methods (KFS, 反漏斗, AIPS, 千瓜), glocal brand frameworks, and qualitative research methods. Read those foundational briefs before starting a study on a category you have not analyzed before.

## Case study (internal)

The methodology in this skill was developed during a real consulting engagement: a brand resonance study for a US luxury accessories label on the China market. The 5 audit lessons it codifies came from contamination problems discovered mid-study, when an early version of the analysis turned out to be biased by preloaded campaign vocabulary and within-clean reporting. The case files (study CLAUDE.md, FINDINGS exemplar, METHOD exemplar, topic inventory, asset relationship mapping, contamination funnel writeup, prior-version reference docx) are private to that engagement. The methodology lessons stand on their own and are reusable across any brand or category.
