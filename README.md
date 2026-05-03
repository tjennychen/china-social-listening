# China Social Listening

Discovery-first brand listening orchestration for Claude Code. End-to-end workflow from research-brief discovery through client docx, built for Xiaohongshu (XHS, 小红书) and adjacent Chinese social platforms.

## Why this exists

Most brand-listening tooling makes one of two mistakes. The first is to preload campaign vocabulary (the brand's own taglines, asset names, talent handles) into the analysis. That contaminates the inductive read: every "topic" the tool surfaces is already framed by what the marketing team wanted to hear, and the consumer voice is filtered out before it reaches the deck. The second is to skip the discovery phase entirely, pull a generic dataset, and produce an unfocused study that answers no real strategic question.

This skill enforces both rules. Phase 0 asks 8 calibration questions before any data is touched, so the study is scoped to a strategic decision, not a vague brief. Phase 4 derives topics inductively from the data itself, with zero preloaded vocabulary, even when the operator offers example terms. The result is a defensible read of consumer voice, mapped back to the client's actual question.

## What it does

8-phase orchestration:

1. **Discovery.** Calibration questions before any data is touched. Locks the strategic frame.
2. **Data pull.** Delegates to the `qiangua-research` skill for a methodology-documented 千瓜 xlsx.
3. **Contamination funnel.** Raw waterfall reporting plus sales-associate detection (regex + flagged personal accounts).
4. **Author segmentation.** 6 segments: brand-or-business, kol-real, kol-sa, shoumi-real, shoumi-sa, other.
5. **Inductive topic discovery.** Stratified sample of 500 posts read by hand, grouped into 8 to 15 topics, vocabulary captured as regex.
6. **Mapping back to the research goal.** Flexible per study (asset resonance, message resonance, competitive co-mention, sentiment, audience expansion, crisis signal).
7. **Synthesis.** FINDINGS.md (5 to 7 falsifiable findings, each with a skeptic check) and METHOD.md (audit trail).
8. **Visualization and client docx.** Delegates to `data-visualizer` for an HTML deck, then assembles the docx by inheriting prior-version structure.

## Install

```bash
git clone https://github.com/tjennychen/china-social-listening ~/.claude/skills/china-social-listening
```

Sister skills also recommended:

- [`qiangua-research`](https://github.com/tjennychen/qiangua-research) for Phase 2 data pull.
- [`data-visualizer`](https://github.com/tjennychen/data-visualizer) for Phase 7 HTML deck.

## How to use

In a Claude Code session, type:

```
/china-social-listening
```

The skill starts the discovery phase and asks 6 to 8 calibration questions before any data is touched. After explicit confirmation of the research brief, it runs the 8-phase pipeline end to end. The deliverable is a client-ready docx that inherits structure from a prior reference document if one exists.

## Design principles (lessons learned the hard way)

- **Discovery before data.** A study with the wrong frame produces a confident answer to the wrong question.
- **Pure inductive over keyword-search.** Preloaded vocabulary contaminates topic discovery, even when the terms come from the operator.
- **Conservative scoring over generous interpretation.** Score 2 on the 0 to 3 rubric requires multiple posts showing the framework's specific register, not generic category vocabulary.
- **Engagement-aware, not just post-count.** A topic that wins on posts but loses on engagement tells a different story than the headline number suggests.
- **Inherit prior-version structure, don't replace it.** Brand teams read across versions; rewriting the document loses the comparison.

## Voice rules

The skill bakes in a specific writing voice for client deliverables. No em dashes. No hyphens in flowing prose (compound modifiers and technical identifiers like `kol-real` are fine). No prescriptive language: describe what the data shows and let the client decide. English translation appears alongside every Chinese term on first occurrence (例如 通勤 (commute), 宋雨琦 (Yuqi)). Internal column names like `lcc` never reach client copy: the client-facing label is "engagement", defined as a 4-field sum (likes, comments, shares, collects). The tone is moderator playbook, not consultant methodology.

## Methodology origin

This skill was developed during a real consulting engagement, a brand resonance study for a US luxury accessories label on the China market. The 5 audit lessons it codifies came from contamination problems discovered mid-study and were too expensive to re-discover on the next engagement.

## License

MIT
