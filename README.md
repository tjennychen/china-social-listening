📖 中文文档: [README.zh.md](README.zh.md)

# Xiaohongshu (小红书 / Red Note) Brand Listening

Discovery first brand listening orchestration for Claude Code, built for **Xiaohongshu (小红书, also known as Red Note in English)**. End to end workflow from research brief discovery through client docx, with a methodology forged on real China consumer research engagements.

> Xiaohongshu (小红书, also known as Red Note in English) is the dominant Chinese social commerce platform with 300M+ monthly active users, used as the primary discovery channel for fashion, beauty, lifestyle, and travel. After the TikTok migration moment in early 2025 it picked up significant English language adoption under the Red Note name.

## Why Xiaohongshu / Red Note brand listening is hard

Most XHS analytics tooling makes one of two mistakes. The first is to preload campaign vocabulary (the brand's own taglines, asset names, talent handles) into the analysis. That contaminates the inductive read: every "topic" the tool surfaces is already framed by what the marketing team wanted to hear, and the consumer voice on Xiaohongshu is filtered out before it reaches the deck. The second is to skip discovery entirely, pull a generic Red Note dataset, and produce an unfocused study that answers no real strategic question.

This skill enforces both rules. Phase 0 asks 8 calibration questions before any data is touched, so the study is scoped to a strategic decision, not a vague brief. Phase 4 derives topics inductively from the data itself, with zero preloaded vocabulary, even when the operator offers example terms. The result is a defensible read of Xiaohongshu consumer voice, mapped back to the client's actual question.

A second hard problem on Xiaohongshu specifically is **contamination**. The platform mixes paid brand posts, sales associate (SA) posts, and genuine consumer posts in the same feed. A naive read treats SA posts as consumer voice and gets the brand sentiment wildly wrong. The contamination funnel in Phase 2 catches this.

## What it does

8 phase orchestration tuned for Xiaohongshu / Red Note brand listening:

1. **Discovery.** Calibration questions before any data is touched. Locks the strategic frame.
2. **Data pull.** Delegates to the `qiangua-research` skill, which queries 千瓜 (Qiangua), a Xiaohongshu KOL marketing platform that surfaces XHS posts via API. Output is an xlsx with full methodology notes.
3. **Contamination funnel.** Raw waterfall reporting plus sales associate detection (regex + flagged personal accounts). Catches the trap of reading SA posts as consumer voice, which contaminates most Xiaohongshu studies.
4. **Author segmentation.** 6 segments: brand-or-business, kol-real, kol-sa, shoumi-real, shoumi-sa, other.
5. **Inductive topic discovery.** Stratified sample of 500 XHS posts read by hand, grouped into 8 to 15 topics, vocabulary captured as regex.
6. **Mapping back to the research goal.** Flexible per study (asset resonance, message resonance, competitive co mention, sentiment, audience expansion, crisis signal).
7. **Synthesis.** FINDINGS.md (5 to 7 falsifiable findings, each with a skeptic check) and METHOD.md (audit trail).
8. **Visualization and client docx.** Delegates to `data-visualizer` for an HTML deck, then assembles the docx by inheriting the prior version's structure.

## Install

```bash
git clone https://github.com/tjennychen/china-social-listening ~/.claude/skills/china-social-listening
```

Sister skills also recommended:

- [`qiangua-research`](https://github.com/tjennychen/qiangua-research) for Phase 2 Xiaohongshu data pull.
- [`data-visualizer`](https://github.com/tjennychen/data-visualizer) for Phase 7 HTML deck.

## How to use

In a Claude Code session, type:

```
/china-social-listening
```

The skill starts the discovery phase and asks 6 to 8 calibration questions before any Xiaohongshu data is touched. After explicit confirmation of the research brief, it runs the 8 phase pipeline end to end. The deliverable is a client ready docx that inherits structure from a prior reference document if one exists.

## Design principles (lessons learned the hard way)

- **Discovery before data.** A study with the wrong frame produces a confident answer to the wrong question.
- **Pure inductive over keyword search.** Preloaded vocabulary contaminates topic discovery on Xiaohongshu, even when the terms come from the operator.
- **Conservative scoring over generous interpretation.** Score 2 on the 0 to 3 rubric requires multiple posts showing the framework's specific register, not generic category vocabulary.
- **Engagement aware, not just post count.** A topic that wins on posts but loses on engagement tells a different story than the headline number suggests.
- **Inherit the prior version's structure, don't replace it.** Brand teams read across versions; rewriting the document loses the comparison.

## Voice rules

The skill bakes in a specific writing voice for client deliverables. No em dashes. No hyphens in flowing prose (compound modifiers and technical identifiers like `kol-real` are fine). No prescriptive language: describe what the data shows and let the client decide. English translation appears alongside every Chinese term on first occurrence (例如 通勤 (commute), 宋雨琦 (Yuqi)). Internal column names like `lcc` never reach client copy: the client facing label is "engagement", defined as a 4 field sum (likes, comments, shares, collects). The tone is moderator playbook, not consultant methodology.

## Methodology origin

This skill was developed during a real China consumer research engagement, a brand resonance study on Xiaohongshu for a US fashion accessories label. The 5 audit lessons it codifies came from contamination problems discovered mid study and were too expensive to rediscover on the next engagement.

## License

MIT
