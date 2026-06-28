# SOP — Execution Workflow Details

> Companion to [`SKILL.en.md`](../SKILL.en.md)
>
> This document contains the full 8-step execution SOP of `industry-insight-assistant`. The main `SKILL.en.md` retains only the entry skeleton and cross-step hard constraints; per-step expansion rules and examples are maintained here.

---

## Execution SOP (Order Must Not Be Reversed)

Execute the following 8 steps in order. Full verification spec lives in [`references/url_verification.md`](references/url_verification.md); tier thresholds, filter lists, dispatch guards and other details live in standalone reference docs under `references/`.

### Step 1 · Keyword Decomposition

Decompose `industry` + `focus` + `extra_instruction` into a list of search keyword combinations:

```
Base keywords: {industry} × {focus_item} (Cartesian product)
Time-qualified keywords: {industry} {focus_item} {recent / past month / etc.}
Source-qualified keywords: {industry} {focus_item} site:gov.cn (when source_preference=official)
```

Generate 6-15 keyword combinations covering different angles. Avoid only using the user's literal wording.

### Step 2 · Multi-source Retrieval

Call `search_web` per keyword combination, batch as needed. Query budget scales with `rigor_level`.

Aggregate raw results into a unified candidate pool, with each entry retaining: `title / url / snippet / source_domain / search_query`.

### Step 3 · Time Filtering

Filter candidates by `time_window`. **Time filtering happens before fact verification** to avoid wasting verification budget on expired content.

For events with no explicit date in `snippet`: defer to Step 4 for verification by `fetch_web`.

Special policies, industry weekly reports and ongoing-impact events may float ±7~14 days beyond the window; see the time-conformity rules in `references/url_verification.md`.

### Step 4 · Fact Cross-verification (by `rigor_level`)

Each event must pass multi-main-domain cross-verification according to its `rigor_level` tier.

**General prohibitions:**
- Do not treat multiple reports from the same source as independent sources
- Do not treat different domains carrying the same press release as independent (counts as 1 source)
- **Subdomains under the same main domain count as 1 source** (the most error-prone case)

Specific tier thresholds (`high` / `medium` / `light`) and the same-main-domain consolidation map are documented in [`references/rigor_levels.md`](references/rigor_levels.md). The "covered K domains" figure in Header subtitle and `stat-pill` **must be counted after main-domain consolidation**.

For sub-session dispatch task wording, see Step 7's note and the dispatch wording guideline below.

### Step 5 · Deduplication

After cross-verification, deduplicate events:

- **Topic-level deduplication**: Same event → keep the most authoritative URL (priority: official > authoritative media > vertical media)
- **Domain-level deduplication**: Same domain max 2 events to avoid one source dominating

### Step 6 · Value Filtering

Score each candidate event by:

| Dimension | Weight | Criteria |
|---|---|---|
| Relevance | 30% | Match degree to `industry` + `focus` |
| Novelty | 25% | Closeness to current time within window |
| Authority | 20% | Source domain rating |
| Information density | 15% | Information amount in body |
| Reader value | 10% | Insight depth, data volume |

Retain top events per `item_count`, with quotas split between [Overview / Top5 / Deep Dive] sections.

### Step 7 · Structured Organization

Organize retained events into 3 sections (rendering order is fixed: Overview → Top5 → Deep Dive, never reversed):

#### 【Overview】(news-grid)
- `item_count[0]` events
- Each with: title (≤ 30 chars) + 1-line summary + verify tag + source link

#### 【Top 5 Highlights】(top5-grid)
- Top 5 most impactful events
- Each with: number + title + 2-3 line analysis (background/impact/data) + multi-link + stat-pill data points

#### 【Deep Dive Topics】(deep-card)
- 2-3 trend topics worth exploring
- Each with: label + long-form analysis (4-6 paragraphs) + judgment + linked URLs

**Deep-dive topic selection principle:**

The most valuable part of a briefing is judgment, not aggregation. The Deep Dive section should **prioritize contrast-type signals** (data divergence, conflicting metrics, policy-vs-reality gaps, structural divergence, etc.) and avoid routine "X signed / X funded / X launched" entries. If no contrast-type topic emerges in a given window, the Deep Dive section may carry just 1-2 entries rather than padding with routine items.

Specific contrast-signal definitions and decision samples (covering the 5 categories: explicit-rise-implicit-drop / structural divergence / data contradiction / surface-vs-reality / explicit-drop-implicit-drop) are documented in [`references/dispatch_guards.md`](references/dispatch_guards.md).

### Step 8 · Pre-delivery Self-check (Must Pass or Redo)

8 mandatory checks before delivery:

1. ✅ All event URLs pass the URL Triple Verification
2. ✅ All publish dates within `time_window` (or marked as "redundancy float" in `process_log`)
3. ✅ verify tags use dual-track semantics (X / Y values match backend verification / frontend display counts)
4. ✅ stat-pill counts in Header match actual displayed items
5. ✅ No URLs hit the SPA skeleton page filter list
6. ✅ HTML uses the dark cyber template's exact class names without modification
7. ✅ Mobile responsive: confirm `news-grid` collapses to single column at `max-width: 600px`
8. ✅ Footer attribution preserved without parameter echo

Failing any check → return to the corresponding step to redo.

---

---

## Companion Reference Docs

- [`url_verification.md`](url_verification.md) — URL Authenticity Triple Verification spec (Step 4 companion)
- [`rigor_levels.md`](rigor_levels.md) — `high / medium / light` tier thresholds and same-main-domain consolidation map (Step 4 companion)
- [`url_filter_lists.md`](url_filter_lists.md) — SPA skeleton page filter list and URL pattern splicing risk samples (Step 2/4 companion)
- [`dispatch_guards.md`](dispatch_guards.md) — 5 categories of contrast signals and dispatch forbidden phrasing list (Step 7 companion)
- [`visual_baseline.md`](visual_baseline.md) — HTML visual baseline and CSS class naming spec (Output spec companion)

---

_© 2026 JianYi · MIT License_
