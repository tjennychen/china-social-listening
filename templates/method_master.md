# METHOD: {brand} {study scope} (v{n})

Audit trail master. Every percentage, topic share, and asset count in `FINDINGS.md` is traceable to a backup CSV row, a reproduction script, or a 千瓜 raw record by NoteIdKey, through this document.

## Pipeline overview

```
1. Data pull         → raw.json (N unique posts, raw 千瓜 GetNoteHotList)
                       Window: {start} to {end}, {N} days
                       Keywords: {list of keywords + match strategy}
                       Sorts: [7, 0]; slice: {N}-day; chunks: {N} fired, {N} capped at 350

2. Filter waterfall  → raw_sa_audit.md
                       Drop stages: IsBusiness > IsAdNote > brand-name-in-nickname >
                       mall-name-in-nickname > seller-phrase-in-body > soft-promo > SA regex
                       Cleaned pool: {N} posts. Funnel-show only, not the analysis pool.

3. Author segmentation → corpus_segmented.csv
                       6 mutually exclusive segments: brand-or-business, kol-real, kol-sa,
                       shoumi-real, shoumi-sa, other.
                       Adds: is_sa_flagged, author_segment columns.

4. Organic-only pool → corpus_organic.csv
                       Filter: is_sa_flagged == False AND author_segment in (kol-real, shoumi-real)
                       n = {N} posts ({N} shoumi-real + {N} kol-real). The analysis pool.

5. Phase A topic discovery → topic_inventory.md
                       Stratified sample 500 posts. Pure inductive read.
                       NO campaign vocabulary preloaded. {N} topics derived.
                       Output: topic_definitions.csv + topic_distributions.csv +
                       topic_assignments.csv + cited_examples.csv + inductive_sample_500.csv.

6. Phase B mapping   → {framework}_mapping.md
                       Take Phase A topics as fixed input. Apply {framework} rubric.
                       Conservative 0 to 3 scoring.
                       Output: per-topic scores CSV + aggregate roll-up CSV + score audit trail.

7. Synthesis         → FINDINGS.md (5 to 7 findings) + this METHOD.md + FINDINGS.html (deck) +
                       client docx (inherits from {prior version} structure).
```

## Source pool architecture

| Pool | n | What it is | Used for |
|---|---:|---|---|
| Raw 千瓜 pull | {N} | Unique by NoteId. Includes generated, promotional, SA. | Funnel denominator, raw waterfall headline. |
| Cleaned | {N} | Post filter waterfall through soft promo. | Funnel-show only, not analysis. |
| SA-clean | {N} | Cleaned + SA regex hard drop. | Sub-view, reconciles to brief. |
| Organic-only | **{N}** | SA-clean + author_segment in (kol-real, shoumi-real). | **Analysis pool. All Phase A and B numbers cite this pool.** |

## Engagement definition

`engagement = liked_count + comments_count + share_count + collected_count` (4 field sum, all nullable, coerced to 0).

The 3 field lcc (liked + comments + collected) is internal only. Do not use lcc in client facing copy. Engagement footprint usually diverges from post footprint by 10 to 30 percentage points; report both views in any segment cut.

## Topic derivation method

500 post stratified sample of the organic-only pool. Stratification: 60% top engagement quartile, 40% rest, stratified within each by author_segment. Random seed {N} for reproducibility.

Single-rater inductive read of each post (title + rich_text + tag_list + topwords). Recurring concepts grouped into topics. Each topic captured as a regex pattern. Pattern applied to the full organic pool via vocabulary regex over (title + rich_text).

NO campaign vocabulary preloaded. The topics describe what consumers wrote, not what the brand campaigned. Posts can belong to 2 or more topics; multi membership is permissive on purpose.

## Mapping framework (Phase 5)

**Framework selected:** {brand asset resonance / campaign message resonance / competitive co mention / sentiment by topic / audience expansion / crisis signal / other}

**Rubric:** 0 = none, 1 = ambient adjacency only, 2 = implicit (multiple posts show the framework's specific register without naming it; 2+ tokens co occurring), 3 = explicit (uses the framework's named vocabulary directly).

**Reference vocabulary for score 3:** {list the framework's named anchors. For asset resonance, this is the campaign asset list. For sentiment, the seed lexicon. For competitive co mention, the brand list.}

**Aggregate roll up:** {state the headline percentage that answers the Phase 0 question. E.g. "Asset X reaches a single-digit percentage of organic consumer voice, and the engagement-share is roughly two to three times the post-share."}

## Voice rules

- No em dashes. No hyphens in prose. Use commas or colons. Hyphens OK in technical identifiers (kol-real, shoumi-real, is_sa_flagged, brand-or-business).
- No prescriptive language ("cut it", "you should", "is not optional"). Describe data; let client decide.
- Use "engagement" not "lcc" in client facing copy.
- Short punchy sentences. Fragments are fine.
- Direct quotes land alone. No heavy framing.
- Moderator playbook tone, NOT consultant methodology. Cut translation-feel vocab (心智地图, 自发品牌唤醒, 终极价值, 欲望感).
- Skeptic check at the end of each finding.

## Reproducibility ladder

**Level 1:** every number in FINDINGS.md cites a backup CSV row or named post.

**Level 2:** every backup CSV is produced by a reproduction script in `scripts/`. Scripts use stdlib only where feasible.

**Level 3:** scripts run end to end on a fresh machine given the raw 千瓜 pull plus the qiangua-research SKILL.md vocab definitions.

**Level 4:** the qiangua-research skill is the documented method for redoing the pull. Regeneration requires API access and a 千瓜 cookie.

**Level 5:** topic discovery is reproducible at the inductive level. The 500 post sample is preserved in `inductive_sample_500.csv` with fixed random seed and stratification logic documented above. A second analyst could re-read the same 500 posts and produce a different topic taxonomy; the inter-rater check is enabled by the preserved sample.

## Open methodological questions

Honest list of where another analyst would push back. Fill in per study. Carry forward at minimum:

1. **Single-rater inductive discovery.** The topic taxonomy is one analyst reading 500 posts. A second rater would split or merge differently. The preserved sample enables a second-rater check.
2. **Single-rater Phase 5 scoring.** The score 1 to 2 line is the load bearing judgment call. The audit trail (sample of scored posts) enables a second-rater check.
3. **Topic vocabulary regex precision.** Posts using different vocabulary to express the same concept are missed. Topic shares are conservative for any topic whose vocabulary the rater undercaught.
4. **千瓜 surfacing bias.** The organic pool is what 千瓜 surfaced inside its hot rank crawl coverage. 千瓜 over-indexes commercial content because brand researchers pay for it. Direction of bias is uncertain without an XHS census.

Add study-specific open questions below.
