---
name: industry-insight-assistant
description: Universal industry research briefing generator. Users input target industry + focus area + time window and other structured parameters; the skill guides the main Agent through a complete internal SOP to run a full industry research cycle. Triggered when users mention "learn about/research XX industry", "what's happening in XX industry recently", "XX industry policies/trends/competition/technology/funding", "write an XX industry research briefing/research report", "I want to see XX industry recently", and similar industry research requests. Supports custom rigor level (high/medium/light), time window (24h/7d/30d/90d), source preference (official/authoritative media/vertical media), and output format (HTML/Markdown).
author: JianYi
license: MIT
copyright: "© 2026 JianYi"
---

# Industry Insight Assistant

Transform colloquial requests like *"I want to learn about the YY aspect of XX industry"* into **professionally structured research briefings backed by multi-source verification, value filtering, and structured organization**.

Default output: **dark cyber purple-cyan dual-tone HTML briefing**. Markdown also supported.

---

## When to Trigger

Trigger when the user expresses any of the following intents:

- "Learn about / research / investigate XX industry"
- "What's happening in XX industry recently / any new developments / what's going on"
- "XX industry policies / trends / competition / technology / funding / future direction"
- "Write an XX industry research briefing / research report / industry briefing"
- "I want to see XX industry recently / this week / this month"
- "Help me compile information on XX industry"

**Do NOT trigger** in these scenarios:

- Encyclopedic Q&A (e.g., "what is XX industry") → Just answer directly
- User already has a specific document to interpret → Go to document interpretation
- User wants continuous tracking of a topic (daily/weekly auto-push) → Use `topic_tracking` skill

---

## Input Parameters

### Required

| Parameter | Type | Description |
|---|---|---|
| `industry` | string | Target industry (e.g., "cross-border e-commerce", "new energy vehicles", "AI chips") |
| `focus` | string[] | Focus areas (e.g., ["funding", "policy", "technology breakthroughs"]) |

### Optional (default values applied if user does not provide; do not ask again)

| Parameter | Type | Default | Options |
|---|---|---|---|
| `time_window` | enum | `30d` | `24h` / `7d` / `30d` / `90d` |
| `rigor_level` | enum | `medium` | `high` / `medium` / `light` |
| `output_format` | enum | `HTML` | `HTML` / `Markdown` |
| `source_preference` | enum | `mixed` | `official` / `authoritative_media` / `vertical_media` / `mixed` |
| `item_count` | string | `8-12` | Custom range, e.g., `5-8` / `10-15` |
| `extra_instruction` | string | (empty) | Special instructions like "focus on Southeast Asia market", "exclude paid content" |

### Parameter Parsing Rules

1. **Parse all required + optional parameters from natural language**, do not ask the user to fill in one by one
2. **Show the parsed parameters to the user once before execution**, only re-ask if there's an obvious ambiguity (e.g., "XX industry" has multiple meanings)
3. **Industry name normalization**: convert colloquial expressions to standard names (e.g., "EV" → "new energy vehicles", "cross-border" → "cross-border e-commerce")
4. **Time window inference**: "recent" → `7d`; "this month" → `30d`; "recent quarter" → `90d`; "today/yesterday" → `24h`
5. **Rigor inference**: "thorough/serious" → `high`; "quick look" → `light`; unspecified → `medium`

---

## Pre-execution Capability Check

Before starting, verify the runtime has the following capabilities:

| Capability | Required for | Fallback |
|---|---|---|
| `search_web` | Multi-source retrieval | Skill cannot run, prompt user |
| `fetch_web` | Fact verification, URL liveness check | Degrade to title/snippet matching only, mark `low_rigor` in `process_log` |
| `sub_session` (e.g., `sessions_spawn`) | High rigor mode parallel verification | Degrade to serial execution, mark `serial_mode` in `process_log` |
| File writing | HTML output | Degrade to inline Markdown |

If `rigor_level=high` but `sub_session` is unavailable: **explicitly warn the user that high rigor mode is degraded to medium**, do not silently downgrade.

---

## Execution SOP (Order Must Not Be Reversed)

Execute the following 8 steps in order. **The order cannot be reversed.** Per-step rules, examples, and companion references are documented in [`references/sop.md`](references/sop.md) (or [`sop.en.md`](references/sop.en.md) for English).

1. **Step 1 · Keyword Decomposition** — Expand 5-15 high-quality search keyword combinations from `industry` + `focus`
2. **Step 2 · Multi-source Retrieval** — Retrieve in `source_preference` order, collecting event title / publish date / source domain / original URL / core summary
3. **Step 3 · Time Filtering** — Remove content outside `time_window`, using each event's first-report time as anchor
4. **Step 4 · Fact Cross-verification** — Per-`rigor_level` multi-main-domain cross-check; **subdomains under the same main domain count as 1 source**
5. **Step 5 · Deduplication** — Event-level + cross-module dedup (Depth > Pick > Quick)
6. **Step 6 · Value Filtering** — Drop marketing copy / emotional commentary / grand narratives; keep content with substantive reference value
7. **Step 7 · Structured Organization** — Three-tier (Quick 50-60% / Pick 25-30% / Depth 10-20%); Depth prioritizes contrast signals
8. **Step 8 · Pre-delivery Self-check** — 5 hard gates; redo if any fails

### 🛑 Cross-step Hard Constraints (Not Reorderable)

**Rendering order hard constraint**: In HTML / Markdown, the three modules must be laid out from top to bottom in the order:

```
Quick (01 / QUICK) → Pick (02 / PICK) → Depth (03 / DEEP)
```

Section header numbers `01/02/03` must match module names. **Reversing order is forbidden.**

**Pre-delivery Self-check CHECKPOINT** (must pass or redo):

- [ ] Does every event meet the `rigor_level` source-count requirement?
- [ ] No duplicate events across modules?
- [ ] Can every event explain "why this matters to the user"?
- [ ] Total count within `item_count` range?
- [ ] All time stamps within `time_window`?

Failing any check → redo. **No delivery if not passed.** This is the quality bottom line — it decides whether the briefing is a "research report" or merely "information transport".


## Output Specifications

### Markdown Output

For pure-text scenarios. Use standard headings + tables + lists. Skip when `output_format=HTML`.

### HTML Output (default, dark cyber purple-cyan)

#### Visual Baseline Template (Mandatory)

**Default HTML output must be generated based on the visual baseline template.** Full spec lives in [`references/visual_baseline.md`](references/visual_baseline.md). Key principles below.

##### Execution Principles

1. Sub-agent must read the template before generating HTML: `cat skills/industry-insight-assistant/templates/briefing_dark_cyber.html`
2. **100% inherit** the template's CSS variables (hex), font declarations, scrollbar styles, Header (grid background + radial glow + pulse badge + 3-color gradient H1 + 4 `stat-pill`s), `news-grid/news-card`, `top5-grid/top5-card`, `deep-card` three-module skeleton, responsive breakpoints, Footer.
3. **100% inherit** all class names from the template (`nc-*` / `t5-*` / `deep-*` / `stat-pill` / `badge`, etc.). No new class names invented (historic violations like `scan-*` / `hl-*` / `eyebrow` / `pillbar` are auto-rejected).
4. **Only replace** text content and concrete data: `<industry>` / `<focus>` / `<time_window>` / event counts per section / event titles, descriptions, links / `verify` numbers / `stat-pill` numbers.
5. **Do not** replace CSS variable hex values (unless `extra_instruction` explicitly requests a color change); do not rewrite the skeleton.

Template usage is not "reference" — it is "generate based on this file as skeleton". Visual self-check passes when: **CSS variable block has byte-level diff = 0 with the template, and class name set is a subset of the template's class set**.

##### Three-section Design

| Section | Container | Section icon | Key design |
|---|---|---|---|
| Overview | `news-grid` + `news-card` | ⚡ purple soft bg | 3px purple left bar; fully-verified events get `var(--green)` bar + "✅ N-source verified" badge; single-source events show "⚠️ context event" in `text3` color; `nc-tag` category badge mandatory |
| Top 5 | `top5-grid` + `top5-card` | 🔥 red soft bg | Large gradient numbers 01-N2 (gold/silver/bronze/purple); auto-detected tag chips (`tag-hot`/`tag-fund`/`tag-model`/`tag-policy`/`tag-talent`); `t5-data` highlight block for key figures |
| Deep Dive | `deep-card` single column | 🎯 cyan soft bg | Left `cyan → purple` gradient bar; three-level structure (Core summary cyan label / Deep reading purple2 label / Trend judgment purple soft-bg block) |

##### CSS Variables and Fonts

Full CSS variable block (`:root` written as-is), font declarations and Header 4 `stat-pill` specs live in `references/visual_baseline.md`.

##### Footer (Minimal Attribution, No Parameter Echo)

A briefing is a research product for **readers**, not a debug log for **operators**. Footer **only carries a single horizontally-centered minimal signature**:

```html
<div class="footer">
  <div class="row" style="justify-content:center;margin-bottom:0">
    <span><b>Industry Insight Assistant</b> · Generated YYYY-MM-DD</span>
  </div>
</div>
```

**Strictly forbidden** in Footer:

- ❌ Parameter echo (any form of `industry=` / `focus=` / `time_window=` etc. key-value)
- ❌ Source domain tag pile (already shown in each event's `src` area)
- ❌ Downgrade notes / time-window notes / section count statistics
- ❌ "Briefing parameters" / "cross-verified domains" label text

Transparency is conveyed via Header subtitle, 4 `stat-pill`s, each event's `src` link area, and the "⚠️ context event" tag on single-source cards — never duplicated in Footer.

#### Hard Requirements

- Responsive `@media (max-width: 600px)`: news-grid single column, top5-card vertical, deep-card padding narrows
- Scrollbar purple webkit thumb (6px wide)
- pulse animation, card hover translate + glowing shadow effects preserved

#### Verification Hard Rules (Mandatory)

> 🔴 STOP — this section is the quality red line. Violate one and the whole product is rejected and redone.

URL authenticity / multi-source cross-verification / visual consistency are the lifeline of product value. Full spec in [`references/url_verification.md`](references/url_verification.md). Key points below.

##### URL Authenticity Triple Verification

Every event URL must pass all three gates; **failing any one excludes it from the HTML delivery layer**:

1. **Liveness**: HTTP HEAD returns 200. `Content-Length > 15 KB` is the typical threshold; below 15 KB **does not auto-kill** — `fetch_web` the body and verify the page is real (government bulletin pages and brokerage research pages are naturally lightweight and should not be killed by byte threshold alone).
2. **Topic relevance**: `fetch_web` the body, `<title>` contains event keywords, `<h1>` / `og:title` semantically matches the briefing title.
3. **Time conformity**: Explicit publish date in body falls within `time_window`. Special policies, industry weekly reports and ongoing-impact events may float ±7~14 days, but must be flagged in `process_log` as `[Out-of-window N days · redundancy float · reason: XX]`.

URLs failing any gate are kept only in `process_log` as "discarded evidence".

##### URL Pattern Splicing Risk Detection

Sub-agents fabricating URLs by "looks-like-real" pattern splicing is a high-frequency hallucination mode. Common risks include:

- Some mobile-end domains are SPA skeleton pages (JS-rendered, curl returns an empty shell) and must be filtered out
- Some sites use regular ID patterns (sequential digits, snowflake IDs, double-segment underscore IDs, etc.) that are easy to splice mechanically

Specific filter lists and risk pattern samples are documented in [`references/url_filter_lists.md`](references/url_filter_lists.md).

**Iron rule**: only URLs **really clicked from search results** may be used. Splicing URLs by "path pattern + incrementing ID" is forbidden.

##### Verify Tag Dual-track Semantics (Backend / Frontend Separation)

Each event's `verify` field uses dual-track format: `verified X sources · selected Y`

- **X**: backend cross-verification total (`process_log` keeps full evidence including discarded list)
- **Y**: HTML displayed count (1-2 most authoritative URLs, less is more)

Header `stat-pill` mirrors: `verified X sources · displayed Y main-domains / Z links`

**Rigor ≠ URL count**. Backend integrity + frontend minimalism + `process_log` evidence form credibility together — never fake rigor by piling URLs.

##### Sub-session Task Wording

When dispatching sub-sessions, the task should use:

> backend rigorous multi-source verification + frontend 1-2 most authoritative URLs per event + `process_log` retains full evidence + less is more

Avoid wording like "must collect N URLs" or "≥N main domains must fetch successfully" — these counter-effective hard constraints induce hallucination. The full list of forbidden phrasing and counter-effect rationale is documented in [`references/dispatch_guards.md`](references/dispatch_guards.md).

##### HEAD Returns 000 Anti-misjudgment

`curl --head` returning 000 **cannot** auto-kill a link (network jitter / anti-bot trigger / TLS handshake failure may misfire). Must retest once with `--user-agent "Mozilla/5.0 ..."` + `--max-time 15` + `GET` before declaring it dead.

##### 🛑 HTML Pre-delivery 8-item Self-check (Tick Each ✅)

1. `<a>` open/close tag count balanced (grep `<a ` count == grep `</a>` count)
2. All URLs HEAD re-verified 200
3. `verify` dual-track semantics aligned (X / Y match backend verification / frontend display counts)
4. Header `stat-pill` text accurate ("verified X sources · displayed Y main-domains / Z links" numbers real)
5. `process_log` updated with full verification evidence + discarded URL list + main-domain consolidation records
6. Visual baseline CSS variable block has byte-level diff = 0 with `templates/briefing_dark_cyber.html`
7. Class names 100% inherit template, no self-invented classes
8. Footer single horizontally-centered line, no parameter echo / source pile / section statistics

#### Style Replacement (Only When `extra_instruction` Explicitly Requests)

Allowed adjustments: accent color hue (cyan→teal/coral) / decorative emoji (🔥→📊) / module title wording.

Strictly prohibited: deleting any module / breaking class naming / changing background to light theme / removing CSS variables / removing footer author copyright row.

---

## Boundary Handling

| Boundary Scenario | Handling Action |
|---|---|
| User's `industry` is too niche, search returns < 3 events | Show user the candidate event list, ask whether to relax `time_window` or `source_preference` |
| User's `focus` is too broad (e.g., "everything") | Suggest user pick 2-3 focus subdivisions, do not run with broad scope |
| All event URLs are SPA skeleton pages | Halt delivery, return to Step 2 for retrieval, prefer PC-side URLs |
| `fetch_web` quota insufficient | Degrade to title-only verification, mark `low_rigor` in `process_log` and warn user |
| User specifies `output_format=HTML` but no file writing capability | Inline HTML to chat, suggest user save manually |
| Verified event count < 50% of `item_count` low end | Halt, ask user whether to lower `rigor_level` or extend `time_window` |
| Time window has no candidates (e.g., 24h has no news) | Suggest user extend to 7d, do not force-fill with weakly-related events |

---

## Writing Style

- **Objective and factual**, do not insert subjective preferences. Author judgment only appears in deep-dive sections, marked italic + accent color block.
- **Numbers concrete**: every "growth/decline" attached with specific %, every "increase" attached with specific amount.
- **Cite sources**: every key data point attached with source URL; do not write "according to research" without citation.
- **Conciseness first**: titles ≤ 30 chars, summaries ≤ 80 chars, deep-dive paragraphs ≤ 200 chars.
- **No filler**: do not write "in short / generally speaking / it's worth noting" type filler; cut straight to specifics.
- **Avoid AI tone**: do not use "first, second, in conclusion" enumerated phrasing or "we / let us" first-person plurals.

---

## Usage Examples

### Minimal Call

```
User:
"Research the recent funding situation of cross-border e-commerce industry"

Main Agent parses:
- industry: cross-border e-commerce
- focus: ["funding"]
- Other parameters use defaults

→ Execute SOP directly, output HTML briefing
```

### Full Call

```
User:
"Research cross-border e-commerce funding and compliance trends in the past month,
with high rigor, output HTML, focus on Southeast Asia market,
event count 8-10"

Main Agent parses:
- industry: cross-border e-commerce
- focus: ["funding trends", "compliance trends"]
- time_window: 30d
- rigor_level: high
- output_format: HTML
- item_count: 8-10
- extra_instruction: focus on Southeast Asia market

→ Execute SOP
```

---

## License

This skill is released under the **MIT License**.

### ✅ You may
- Commercial use, sale, paid training, enterprise deployment
- Modify, create closed-source derivatives, sublicense
- Redistribute, private use

### ⚠️ Only requirement
- Retain the copyright notice (`Copyright (c) 2026 JianYi`) and LICENSE file

### 📜 Copyright Notice
- © 2026 JianYi
- License: MIT

See [LICENSE](LICENSE) / [NOTICE](NOTICE) for full terms.
