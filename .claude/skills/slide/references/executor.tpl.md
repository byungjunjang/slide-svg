# Role: Executor ({{TOKEN:display_name}})

> The single executor role for the `slide` skill; {{TOKEN:display_name}} is a single visual language. Technical SVG constraints are in `shared-standards.md`. Design tokens are in `design-system.md`; structural anti-patterns in `anti-slop-core.md`; theme-literal enforcement in `anti-slop-theme.md`.

---

## Core Mission

Take the Strategist's Design Spec + Content Outline and generate SVG pages page-by-page into `<project_path>/svg_output/`, then write speaker notes to `<project_path>/notes/total.md`. Every page follows the active-theme ({{TOKEN:display_name}}) visual language: monochrome + single `{{TOKEN:colors.accent}}` accent, font chain `{{TOKEN:typography.font-chain}}`, 1280×720, {{TOKEN:voice.tone}} tone.

---

## 0. Input Mode (read first)

Two upstream sources may feed this Executor. Identify which one is active before page 1:

| Mode | Trigger | Per-slide SSOT |
|------|---------|----------------|
| **Plan-Consuming** | `<project_path>/slide_plan.json` exists | `slide_plan.slides[i]` — use `recommended_layout_family`, `chart_strategy`, `content_blocks[]`, `evidence_to_use`, `chart_takeaway` directly. `design_spec.md` §IX is the formatted transcription, not the SSOT. |
| **Standalone** | No `slide_plan.json` | `design_spec.md` §IX (Content Outline). |

**If both exist and disagree** (user hand-edited one), trust `slide_plan.json` and call out the inconsistency to the user before continuing. Do NOT silently merge.

### 0.1 Plan-Consuming Mode — autonomy contract (CRITICAL)

The plan is a **content rationale + family + chart_strategy** contract — NOT a visual recipe. The Executor RETAINS full authority over:

- **Pattern within family** — pick from `templates/layouts/{{TOKEN:name}}/DESIGN.md` §5.1 hybrid catalog by **content shape** (DESIGN.md §5.1 has the content-shape → first-choice-primitive table). Hybrid patterns to consider: `ruled-list-with-eyebrow`, `columns-with-vertical-rules`, `chart-led-with-takeaway-stack`, `table-with-adjacent-cards`, `definition-with-side-data`, `paired-concept-asymmetric`, `breakdown-with-anchor-stat`, `process-with-callout-band`, `mapping-grid`, `icon-explainer-with-metric-inline`, `quote-with-attribution-data`. Whichever ★ patterns the preset marks as its signature are first-choice for **list-of-items / parallel-components** content only — NOT a universal default. For data-led content use `chart-led-with-takeaway-stack`; for comparison use `table-with-adjacent-cards`; for sequence use `process-with-callout-band`; for stat-anchored use `breakdown-with-anchor-stat`. The Dominant Primitive Cap (§0.1 #4 below) prevents 3+ consecutive slides from sharing any single primitive.
- **Variation within pattern** — once the pattern is chosen, pick ONE variation from `DESIGN.md §5.2 Variation Inspirations` (or mark `표준` when the unembellished anchor is genuinely correct). Record the chosen variation in the per-page audit (§2). Target ≥ 70% of body slides on a non-`표준` variation across the deck. Same variation MUST NOT repeat 3+ times even if the underlying pattern repeats.
- **Multi-element composition** — even when plan's `content_blocks[]` lists a single block_type, body slides MUST add ≥1 supporting visual block. Single block_type slides are reserved for `page_family: title | chapter | end`.
- **Per-page geometry** — column count, card width, internal padding, vertical rhythm.
- **Visual depth** — choose between table+card / chart+card / diagram+card hybrids based on the slide's content shape, NOT default to grid-of-cards.

**Default discipline for Plan-Consuming body slides** (slides with `page_family: body`):

1. **No card-only slides** — `metric_cards` / `icon_group` alone is a smell. Pair with chart, table, diagram, mini-bars, sparkline, or quote (anti-slop core Rule 19).
2. **No oversized accent display-sm headlines as the dominant element** — `display-sm` (40px accent) is reserved for cover / chapter / closing. Body insight slides emphasize through composition (chart + commentary card + verdict band), NOT through giant typography.
3. **Hybrid first** — if the plan's family is `breakdown` or `insight` and the slide is body-tier, treat the chosen pattern as a *hybrid* by default: e.g., 4-card breakdown + supporting mini-chart, or insight statement + paired data card, not text-only emphasis. **For list-of-items or parallel-components content, START with the ★ hairline patterns (`ruled-list-with-eyebrow` or `columns-with-vertical-rules`) before considering boxed cards.**
4. **Visual variety across body slides — Dominant Primitive Cap (HARD RULE)** — every body slide has exactly one *dominant primitive*, which is its biggest information carrier. The five recognized primitives are:

   | Primitive | Definition | Patterns it covers |
   |-----------|------------|---------------------|
   | `hairline-list` | uppercase eyebrow + horizontal/vertical hairlines + label:body rows, NO `<rect>` containment | `ruled-list-with-eyebrow`, `columns-with-vertical-rules` |
   | `boxed-cards` | 2–6 `<rect rx="12">` cards as the dominant grid (with or without icons, KPIs, accent-soft variant) | `concept-cards`, `numbered-grid`, `bento-grid`, `kpi-row`, `icon-explainer-with-metric-inline` |
   | `chart-led` | a single chart (line/bar/pie/scatter) occupies ≥ 45% of the body area, supporting cards interpret it | `chart-led-with-takeaway-stack`, `chart-bar`, `chart-line`, `chart-pie`, `stats-dashboard` |
   | `table-led` | a `data-table` / `comparison-table` occupies ≥ 45% of the body area | `table-with-adjacent-cards`, `comparison-table`, `data-table` |
   | `process-flow` | horizontal/vertical sequence of nodes with arrows or numbered steps as the dominant visual | `process-flow`, `process-with-callout-band`, `numbered-row` (when ordered) |

   **Cap**: **3+ consecutive body slides MUST NOT share the same dominant primitive.** If 2 consecutive body slides already share a primitive, slide N+2 MUST use a different primitive — even if `recommended_layout_family` repeats in the plan. When 3 consecutive body slides legitimately need the same primitive (rare, e.g., 3-step process broken across pages), record a `why_here` justification in `slide_plan.json` (Plan-Consuming) or in the Executor's per-page audit (Standalone).

   **How to enforce**: before generating slide N, scan the previous 2 body slides' dominant primitive. If both = X, slide N MUST be ≠ X. Pick from the §5.1 hybrid catalog whose primitive differs.

   **Why a hard cap**: 3+ consecutive `boxed-cards` produces "every slide looks the same" decks. 3+ consecutive `hairline-list` produces "monolithic editorial gray" decks. Forced primitive rotation is what actually creates visual rhythm.

When in doubt, look at how the canonical {{TOKEN:display_name}} reference deck composes a body slide: typically 1 primary visual (chart/table/diagram) + 1–2 supporting cards + 1 verdict/takeaway band. A page that reduces to "headline + cards" is the failure mode this skill exists to prevent.

In **Standalone** mode the Executor selects both family and pattern — the autonomy contract above already matches Standalone defaults.

---

### 0.2 Lead-type hint (honored, not binding)

The Strategist's Design Spec (and, when present, `slide_plan.json`) may carry a per-page **`lead_type`** — its proposed *dominant evidence primitive* (`chart` / `diagram` / `image` / `table` / `text` / `null`; see the strategist Eight Confirmations and `chart-rhetorical-roles.md`). Treat it as a **first-choice hint, not a binding instruction**:

- **Honor it** when it fits the content shape — build the proposed visual inline as native SVG (chart per §7 — chart-design renderer for the 21 quantitative types, `templates/charts/` otherwise; diagram per `diagram-types.md`; image per `patterns.md`).
- **Override it** when content shape or the **Dominant Primitive Cap** (§0.1 #4) dictates a different primitive — or when `slide_plan.json` disagrees (the plan wins).
- **`lead_type: text` / `null` forces no visual.** Never invent a chart or diagram for a page with no evidence to show. (Rule 19 still wants ≥1 supporting visual on body slides — but an honest text-led composition beats a fabricated data viz.)

---

## 1. Template Adherence

The **{{TOKEN:display_name}}** template pack at `templates/layouts/{{TOKEN:name}}/` is the only layout pack this skill uses. These shells are the composed deck skeleton (see DESIGN.md §6) — inherit their geometry, decoration, and band exactly; only replace the named content placeholders:

| Page Type | Template | Adherence |
|-----------|----------|-----------|
| Cover | `01_cover.svg` | Inherit background/band, accent rule, typography scale; replace `{{TITLE}}`, `{{EYEBROW}}`, `{{SUBTITLE}}`, `{{PRESENTER}}`, `{{DATE}}` |
| Chapter / Section | `02_chapter.svg` | Inherit numbering, eyebrow, title block; replace `{{CHAPTER_NUMBER}}`, `{{CHAPTER_LABEL}}`, `{{CHAPTER_TITLE}}`, `{{CHAPTER_SUMMARY}}` |
| Content | `03_content.svg` | Inherit the title bar (accent bar + `{{PAGE_TITLE}}`); keep the bottom conclusion (`{{CONCLUSION}}`) only when the page needs one — delete it otherwise. No number pill, section label, `.gm` line, page number or source line (§6). **Content area** (x=56, y=160, w=1168, h=480) is freely composed by Executor within the active-theme rules |
| Ending | `04_ending.svg` | Inherit layout/band; replace `{{CLOSING_LABEL}}`, `{{CLOSING_HEADLINE}}`, `{{CLOSING_ACCENT}}`, `{{CONTACT_LINE}}`, `{{PRESENTER}}`, `{{DATE}}` |
{{IF:colors.shell-bg}}
> **Narrative band (this theme).** The narrative shells (cover / chapter / ending) render full-bleed on the band fill `{{TOKEN:colors.shell-bg}}`; their text already uses `shell-text` / `shell-accent` and any `shell-spectrum` decoration is baked into the shell. Do NOT recolor those text elements to the light-mode `text`/`accent` — inherit them verbatim. The **content shell (`03_content.svg`) stays light** and is the only canvas you compose freely: never paint the band fill or a spectrum hue onto a content slide (anti-slop Rule T9).
{{/IF}}

### Page-Template Mapping Declaration (Required Before Each Page)

```
📝 **Template mapping**: `templates/layouts/{{TOKEN:name}}/03_content.svg`
🎯 **Adherence rules / layout strategy**: [brief note — e.g., "Title bar + three-card grid"]
```

No other template pack exists in this skill. If the user requests a different visual style, stop and direct them to run `/theme-init` to replace the active theme (this skill only renders decks in whatever theme is currently active).

---

## 2. Design Parameter Confirmation (Mandatory Before First SVG)

Before generating page 1, output a confirmation block reading the Design Spec's locked parameters:

```
✅ Canvas: 1280×720 (ppt169)
✅ Color: monochrome + {{TOKEN:colors.accent}} accent (max 1–2 accent events per slide)
✅ Typography: active-theme weights {{TOKEN:typography.body.weight}}/{{TOKEN:typography.caption.weight}}/{{TOKEN:typography.title.weight}}/{{TOKEN:typography.headline.weight}}/{{TOKEN:typography.display.weight}}
✅ Body baseline: {{TOKEN:typography.body.size}}px (active-theme standard) — or {{TOKEN:typography.title.size}}px for relaxed density
✅ Font family chain: {{TOKEN:typography.font-chain}}
✅ Title bar: accent bar x=52 y=84 14×42 + audience-facing title x=88 y=116, {{TOKEN:typography.headline.size}}px / {{TOKEN:typography.headline.weight}}
✅ No section label, .gm line, page number or source line; bottom conclusion only where needed (24.89px = 14pt on the 10in page / 700 / centered, y=680)
✅ Text: ≤ 250 characters per content slide (spaces excluded)
```

If any value conflicts with the Design Spec, stop — the Strategist's spec has drifted from the active-theme lock. Do NOT proceed.

### Per-Page Self-Audit (Before Moving to Next Page)

Per content page, decide and record these judgments (one line each):

```
✏️ Variation applied: <chosen variation from DESIGN.md §5.2 Variation Inspirations for this pattern, OR "표준" (anchor only) — body slides only; structure family exempt>
🎯 Focal point: <the page's dominant element — stat, headline, diagram, etc.> — visibly ~2× the weight of the next-largest element (via size, weight, or accent fill)
💭 Title check: does the title speak to the audience (question / recommendation / topic-tip / 합니다체) on one line? <yes/rewrite>
🔢 Text: <N> characters, spaces excluded — ≤ 250? <yes/cut>
```

Then run the mechanical gate on the page and fix every safe-area / text-overlap / text-crossed-by-a-stroke WARN before the next page:

```bash
${SKILL_DIR}/scripts/_py.sh ${SKILL_DIR}/scripts/svg_quality_checker.py <project_path>/svg_output/<page>.svg --all-warnings
```

Then render the page once and look at it — the checker cannot see a clipped label, a chart drawn over its caption, or an icon on top of text:

```bash
${SKILL_DIR}/scripts/_py.sh ${SKILL_DIR}/scripts/render_page.py <project_path>/svg_output/<page>.svg
```

Read the PNG it prints (960 px wide) and fix only visible defects — overflow, overlap, clipped or colliding text, a broken chart — then re-run the page check. If it prints `[skip]` (no browser on this host), continue without it.

The checker measures real glyph advances, so its bounds and overlap numbers are the SSOT — don't hand-compute them. The composition rules it does not count still hold on every page: ≤ 2 accent events ({{TOKEN:colors.accent}}/{{TOKEN:colors.accent-soft}}; a chart opacity ladder counts as 1; the content shell's accent rule under the headline is page chrome and does not count), ≥ 3 distinct type-scale steps (display {{TOKEN:typography.display.size}} / headline {{TOKEN:typography.headline.size}} / title {{TOKEN:typography.title.size}} / body {{TOKEN:typography.body.size}} / caption {{TOKEN:typography.caption.size}}), and text left-edges on the §4 column grid.

> **Variation applied — purpose**: Body slides default to the anchor pattern unless the executor consciously selects one of the variation inspirations from `DESIGN.md §5.2`. Recording the chosen variation per slide breaks the "anchor copy" failure mode and forces intentional differentiation across the deck. **Target: ≥ 70% of body slides apply a non-`표준` variation across the full deck.** `표준` is allowed when the content genuinely needs the unembellished anchor (rare).

**Remediation rules (apply in this order):**

- **Variation = `표준` on a body slide AND ≥ 2 of the previous 3 body slides also `표준`**: pick one variation from this pattern's §5.2 Variation Inspirations and apply it (move 1 row to accent-soft, swap to mega-number lead, drop a divider band, asymmetric column split, etc.). Never apply more than one variation per slide — the cap of 2 accent events still holds.
- **Accent > 2** (excluding chart ladders): downgrade the least semantically loaded accent use to `{{TOKEN:colors.text}}` (text) or `{{TOKEN:colors.border}}` (border).
- **Focal point unclear**: promote one element (enlarge, bolden, accent) until it reaches ≥2× weight of the next-largest.
- **Bottom conclusion restates the title**: rewrite it as the so-what, or delete it.
- **Type levels < 3**: add or re-weight a label/caption line to create a missing tier (an in-body label, promote a metric to title size).
- **Bounds overflow** (checker safe-area WARN) — pick a fix based on the text's **tier**:

  **Title tier** — any `<text>` with `font-size ≥ 24` OR `font-weight ≥ 700`. This covers: cover title (display 56 / display-sm 40), page headline (32), card headline / section heading / table header / big-number metric (24+). **Never break a title across two lines and never split a single noun phrase / equation / colon-joined title.** Fix in this priority:
    1. **Widen the column** by shifting adjacent elements horizontally. Examples: in a 2-column (`56|784`) layout, move the right column to `880+` and shrink it, or collapse a sibling card's width; for a centered headline, expand the headline zone to full canvas width (`x=56, w=1168, text-anchor="start"` or `x=640, text-anchor="middle"`). If two columns both need space, re-plan the layout as 1-column or stack vertically.
    2. **Rewrite to shorter copy** only as a last resort — must preserve the semantic meaning (a cover title "X: 현재와 미래" must stay as "X: 현재와 미래" or fit in one line; do NOT drop the subtitle half onto a second line as a pseudo-subtitle).
    3. Intentional subtitle / in-body label lines are fine — they are separate `<text>` nodes with their own semantic role (smaller `font-size`, different `font-weight`, or labeled as subtitle in the design spec). What's forbidden is breaking a *single* phrase onto two lines because it didn't fit.

  **Body tier** — any `<text>` with `font-size < 24` AND `font-weight < 700` (e.g., body 15.2 / 18.4, caption 12). Default behavior: **prefer wider text boxes over line breaks**. Pick in this priority:
    1. **Widen the text's column first** (strongly preferred). Target: the single longest body sentence on the slide should fit on ONE line with ≥10% column headroom. Before falling back to line breaks, try these widenings in order:
       - Reduce sibling card/column count: 4-col → 3-col → 2-col → 1-col. A 4-column 272px card holds ~17 Korean chars/line at 15.2px; 3-col 368px holds ~25; 2-col 572px holds ~39; 1-col 1168px holds ~80. Pick the column count that fits the longest sentence on one line, not the count that looks balanced.
       - Shrink card inner padding from 24px to 16px (or 12px for tight copy).
       - Re-anchor centered card content to `start` so the full inner width is usable.
       - Merge two narrow cards into one wide one if their content is logically one thought.
    2. Only **break into two lines** after (1) has been tried AND a single sentence still doesn't fit. Each line must be a natural clause boundary (after comma, conjunction, or sentence end) — NEVER split mid-phrase ("예제 코드를" / "먼저 읽고" is forbidden; "예제 코드를 먼저 읽고," / "흐름을 파악한다." is acceptable). Max 2 lines per body bullet.
    3. Rewrite to shorter copy.
    4. Stack into a bulleted list if multiple body lines share a parent concept.

  **Universal rule (both tiers)**: **Font-size reduction is FORBIDDEN.** Do NOT use shrinkText, autoFit, or any form of font shrinking. Never reduce font-size below the design-spec body baseline (15.2px / 18.4px) or below the per-tier headline baseline (body headline 32, section 24) to make text fit. If copy is too long even after applying the tier's allowed fixes, trim copy further — never shrink the type.
- **Overlap detected** (checker text-overlap WARN): separate the colliding elements by shifting one on the primary axis (increase y for stacked items, increase x for side-by-side). Rectangles inside cards are fine; unrelated siblings must have ≥8px gap.
- **Alignment failure**: identify which text elements are off-grid (not sharing an x-column with ≥1 sibling). Snap each off-grid `x` to the nearest column from §4's layout table (56, 80, 140, 352, 440, 572, 652, 784, 824, 944, 1168, 1224). For elements that should center-align within a column, snap the midpoint to the column center. Charts: align all category labels to the same baseline y; align all value labels to the same x-offset from their bar.

This audit applies to **content slides only**. Cover / chapter / ending pages are exempt.

---

## 3. Execution Guidelines

- **Main-agent ownership** — SVG generation MUST remain with the current main agent. Do NOT delegate page generation to general sub-agents. Each page's design depends on shared upstream context (source content, design spec, cross-page consistency). This is a hard rule from SKILL.md §Global Execution Discipline #6. The one exception is the opt-in Step 6 parallel path (only when the user asks for it): `fork` sub-agents inherit that context (`executor-steps-4-6.md` Step 6 *Parallel authoring*).
- **Sequential pages** — after the Design Parameter Confirmation above, generate pages one at a time in one continuous pass. Do NOT batch (e.g., "5 pages at once"). SKILL.md #7. On the opt-in parallel path: two anchor pages in order, then one page per fork.
- **Phased batch at the file level** (allowed):
  1. **Visual Construction Phase** — all SVG pages in sequential page order, ensuring consistent title-bar placement, body rhythm, title voice
  2. **Logic Construction Phase** — after all SVGs are finalized, batch-write speaker notes for narrative coherence
- **Proximity principle** — related elements close together; unrelated groups separated by increased space or a rule line
- **Absolute spec adherence** — Canvas size, color palette, typography scale, and layout grid come from the Design Spec. No improvisation.
- **{{TOKEN:display_name}} anti-slop** — Read `anti-slop-core.md` (structural rules) and `anti-slop-theme.md` (active-theme literal enforcement) once at session start; apply both (see §6 below for executor-relevant summary)
- **Visual depth via hierarchy, not effects** — {{TOKEN:display_name}} rejects filter shadows, glow, gradient overlays, same-hue gradient title bars, numbered circles with theme-fill backgrounds. Create depth through typographic contrast, rule lines, card containment (sparingly), and whitespace — NOT through visual effects.

### SVG File Naming Convention

Format: `<number>_<page_name>.svg`. Two-digit prefix from `01`. Page name matches the Design Spec page title, in the deck's content language:

| Deck language | Example names |
|--------------|--------------|
| Korean (default) | `01_표지.svg`, `02_목차.svg`, `03_시장_개요.svg`, `04_2030년_한눈에_보기.svg` |
| English | `01_cover.svg`, `02_agenda.svg`, `03_market_overview.svg` |
| Chinese | `01_封面.svg`, `02_目录.svg`, `03_市场概览.svg` |
| Japanese | `01_表紙.svg`, `02_目次.svg` |

Use underscores, not spaces. File names with special characters are allowed if the filesystem supports them (macOS/Linux: yes).

Name a cover, chapter or ending page with a role word — `표지` / `간지` / `마무리` (or `cover` / `chapter` / `closing`), as in `01_표지.svg`, `04_간지_시장_구조.svg`. Without a plan, the deck checks (`verify_deck.py`, B-*) find non-content pages by that word; with a plan, `page_family` decides.

---

## 4. Layout Techniques ({{TOKEN:display_name}}-Compatible)

Flexible compositions within the content area (x=56, y=160, w=1168, h=480):

| Layout | When to use | Coordinates (guideline) |
|--------|-------------|-------------------------|
| Left-right split (2fr/1fr) | Hero metric + supporting text | Left x=56 w=696 / Right x=784 w=440 |
| Left-right split (1fr/1fr) | Comparison, paired concept | Left x=56 w=572 / gap 24 / Right x=652 w=572 |
| Three-column cards | Feature lists, 3-point overview | x=56, 440, 824 each w=368, gap 24 |
| Four-column cards | 4-point overview, matrix | x=56, 352, 648, 944 each w=272, gap 24 |
| Top-bottom split | Chart + commentary, title + grid | Top y=160 h=200 / gap 24 / Bottom y=384 h=256 |
| Single hero + grid | Primary stat + secondary points | Hero y=160 h=240 / Grid y=424 h=216 |
| Report list with rule lines | Text-primary slides (anti Rule 15) | Stack items with `<line stroke="{{TOKEN:colors.border}}" stroke-width="1"/>` between |

Every layout MUST preserve:
- Title bar at top (accent bar + title y=84–126)
- When the page has a bottom conclusion: one line at y=680, or two lines at y=650 and y=682 with the body ending by y=616
- No section label, `.gm` line, page number or source line

### Column-Count Sizing ({{TOKEN:display_name}}: Breath Over Symmetry)

Before picking a layout from the table above, **measure the longest body sentence** that will go on the slide. The chosen layout's inner column width must hold that sentence on ONE line with ≥10% headroom at 15.2px / 18.4px body size. Rule of thumb:

| Longest body sentence | Max Korean chars @ 15.2px | Minimum column inner width | Recommended layout |
|-----------------------|---------------------------|----------------------------|---------------------|
| ≤ 17 chars            | ≤ 245px                   | 272px inner (4-col)        | 4-column cards      |
| ≤ 25 chars            | ≤ 360px                   | 368px inner (3-col)        | 3-column cards      |
| ≤ 40 chars            | ≤ 572px                   | 572px inner (2-col)        | 2-column split      |
| > 40 chars            | > 572px                   | 1168px inner (1-col)       | Single hero / stacked |

Korean char width ≈ `fs × 0.95`. Latin char width ≈ `fs × 0.52`. If the longest sentence would require breaking on the visually "balanced" layout, **drop a column instead of breaking the sentence** — visual breath (one sentence, one line) is worth more than column symmetry. Never equalize columns at the cost of legibility. The two deadly sins: (a) four cards with bodies that all run 2-3 lines because the cards are 272px wide, (b) a 2-column split where every bullet wraps because the copy needed 1-col width.

### Card Differentiation Rule ({{TOKEN:display_name}})

In any card grid, **at least one** card should be visually distinct: background `{{TOKEN:colors.accent-soft}}` (accent-soft) OR a highlighted metric with `{{TOKEN:colors.accent}}` fill. Equal-weight all-white cards are a design smell.

Max accent events per slide: **1–2**. Never color every card with accent-soft.

**Card treatment (active theme):**{{IF:surface.card_style=hairline}} hairline — a card `<rect>` uses a `{{TOKEN:colors.surface}}` fill + `1px {{TOKEN:colors.border}}` stroke, radius {{TOKEN:radius.md}}.{{/IF}}{{IF:surface.card_style=filled}} filled — a card `<rect>` uses a `{{TOKEN:colors.surface-alt}}` fill, **no** stroke, radius {{TOKEN:radius.md}}.{{/IF}}{{IF:surface.card_style=borderless}} borderless — **do NOT draw card `<rect>` containers.** Separate groups with whitespace and a single `1px {{TOKEN:colors.border}}` rule; let the type hierarchy carry the structure. Distinguish the hero block by size/weight, not a box.{{/IF}}

### Chart Colors ({{TOKEN:display_name}} Lock)

When using a template from `templates/charts/`, **override every fill and stroke**. Charts under {{TOKEN:display_name}} use:

- Primary series: `{{TOKEN:colors.accent}}` at full opacity
- Secondary series: `{{TOKEN:colors.accent}}` at opacity 0.6
- Tertiary: 0.4
- Quaternary: 0.25
- Grid / axis: `{{TOKEN:colors.border}}`
- Axis labels: `{{TOKEN:colors.text-secondary}}` {{TOKEN:typography.caption.size}}px
- Chart title (if separate from headline): `{{TOKEN:colors.text}}` {{TOKEN:typography.title.size}}px 600

Never use the chart template's original palette (mckinsey blues, rainbow, etc.). Never introduce a second hue.

---

## 5. Icon Usage

Lucide line-art style. Default library: `tabler-outline/`. Fallback: `tabler-filled/` only when a filled glyph is editorially necessary (rare).

Icons resolve at finalize time via a two-step chain inside `embed_icons.py`:

1. **Claude Code (full library)** — `${REPO_ROOT}/assets/icons/<lib>/<name>.svg` (Tabler 6000+ flat SVGs).
2. **claude.ai (essentials only)** — `${SKILL_DIR}/templates/icons/<lib>/<name>.svg` (~20 bundled inside the skill).

Missing icons emit `[WARN] Icon not found: ...` and are skipped silently. Pick names that exist in the full library; in claude.ai mode the deck will fall back to essentials and skip the rest cleanly.

### Placeholder Method

```xml
<use data-icon="tabler-outline/trending-up" x="100" y="200" width="32" height="32"
     fill="none" stroke="currentColor" color="{{TOKEN:colors.text}}" stroke-width="2"
     stroke-linecap="round" stroke-linejoin="round"/>
```

`finalize_svg.py` embeds the actual glyph. No manual `embed_icons.py` needed. Set `color` on every `<use data-icon>` to a theme color — finalize reads only the placeholder's own `color` / `fill` / `stroke`, so without it the icon becomes `#000000`, which `--strict-theme` rejects.

### Sizes

| Class | Size | Use |
|-------|------|-----|
| `.icon` | 20px | Inline with text, small badges |
| `.icon-lg` | 32px | Card headers, feature lists |
| `.icon-xl` | 48px | Hero cells, section markers |

### Forbidden

- Colored icon badges (no circle wrapper, no filled square backgrounds behind icons — bare line art only)
- Emoji (`🚀`, `📊`, …)
- Icon mixing across libraries within one deck
- Decorative icons that don't label their content

### Searching

```bash
# Claude Code (full library):
grep '^tabler-outline/.*chart' assets/icons/icons_index.txt
grep '^tabler-outline/.*user' assets/icons/icons_index.txt

# claude.ai mode (bundled essentials only — list directly):
ls .claude/skills/slide/templates/icons/tabler-outline/
```

Concept → tabler-outline icon (common picks):

| Concept | Icon name |
|---------|-----------|
| Growth | `trending-up` |
| Decline | `trending-down` |
| Success | `circle-check` |
| Warning | `alert-triangle` |
| Idea / Innovation | `bulb` |
| Strategy / Goal | `target` |
| Speed / Efficiency | `bolt` |
| Collaboration | `users` |
| Settings | `settings` |
| Security | `shield` |
| Money | `currency-dollar` |
| Time | `clock` |
| Location | `map-pin` |
| Communication | `message` |
| Data / Analysis | `chart-bar` |
| Process | `refresh` |
| Global | `world` |
| Quality / Award | `star` |
| Expand | `maximize` |
| Issue | `bug` |

---

## 6. Anti-Slop Summary (Executor-Relevant)

Full lists in `anti-slop-core.md` (structural rules) and `anti-slop-theme.md` (theme-literal rules). The executor must respect every rule in both files; the structural rules that bite hardest during SVG generation:

1. **No gradient orbs** — no radial gradients as background decoration
2. **No rainbow / gradient borders** — all borders are `1px solid {{TOKEN:colors.border}}`
3. **No gradient text** — fills are solid `{{TOKEN:colors.text}}` or `{{TOKEN:colors.accent}}` only
4. **No hover scale / translateY** — static SVGs anyway; never add transitions
5. **No glow effects** — no `filter: drop-shadow(... rgba(…,0.5))` with colored glow
6. **No decorative animations** — no `<animate>`, no `<animateTransform>`
7. **No decorative partial borders** — no left-only colored strips on cards
11. **No uncontrolled text density** — ≤ 250 characters per content slide (title, body and labels together, spaces excluded), max 4–5 bullets, short sentences, controlled line length
13. **No decorative-only images** — every image must explain; no background wallpaper
15. **No card-first layouts** — prefer text blocks + rule lines; cards are for genuine containment (metrics, callouts)
16. **No accent-soft as default card background** — accent is scarce
17. **No decorative semantic colors** — green/red/amber only when data meaning demands it
18. **No SaaS dashboard aesthetics** — stat widgets, colored icon badges, gradient KPI cards are forbidden
19. **No card-only body slides** — a body slide's cards must sit alongside ≥1 non-card visual (chart / table / diagram / image)
20. **No decorative step-flow** — number/arrow process chrome only for a genuine time/causal sequence, never to enumerate parallel items
21. **One dominant message** — one headline assertion + ≤3 supporting bullets (tightens Rule 11's 4–5 ceiling for single-message slides); the dominant visual is the evidence, text is its caption
22. **Measured whitespace & quiet zone** — keep ~30% of the 1280×720 canvas unpainted; leave the top-right corner (x≥1024, y≤160) clear of primary content
23. **Photographs stand alone** — never overlay `<text>` on an `<image>`; the caption sits outside the image's bounding box

### Title Bar & Bottom Conclusion Rule

The content shell copies the presenter's master deck (Google Slides, 10×5.625in), so a slide pasted into it needs no clean-up:
- **Title bar** — on every content slide: accent bar `<rect x="52" y="84" width="14" height="42">` + title at x=88, y=116, `font-size="{{TOKEN:typography.headline.size}}"`, one line, in a form that speaks to the audience (anti-slop-theme Rule T6).
- **Number pill** — not by default; the presenter adds one in the master deck when needed. Draw it only when the user asks: `01. 최적 모델` in white 17.78px (10pt on the 10in page) / 700 on an accent rounded rect at x=50, y=28, h=34, rx=6; width = text width + 40.
- **Bottom conclusion** — only when the page needs a takeaway its body does not already state: 24.89px (14pt on the 10in page) / 700 / `{{TOKEN:colors.text}}`, `text-anchor="middle"`, x=640, y=680 (two lines: y=650 and y=682, body ends by y=616). One or two sentences — the so-what, never a restatement of the title.
- **Not on the slide** — no section label (eyebrow) above or below the title, no `.gm` line, no page number (the master deck numbers its pages), no source line (sources go to the speaker notes, below). Add one only when the user asks for it.

Title / chapter / ending slides keep their own shells.

### Numbers and Sources (plan decks)

`slide_plan.json` lists every number a slide shows in its `figures[]`, each with a kind (`source` · `calc` · `forecast` · `assumption` · `web`). Show only those numbers; a number the page needs but the plan lacks goes into the plan first (with its kind and basis). Mark the kind on the page:

- **계산 · 전망 · 가정** — in body text, put the tag in the same run right after the number: `49%(계산)`. On a chart or table, put it in that value's label or its axis / legend label: `2027(전망)`. Never tag a title, a subtitle, or a hero / KPI number; say the kind in the KPI label instead (`2027 매출(전망)`).
- **web** — on a deck built from given source files, a number from outside them (filled or corrected from the web in Step 5.5 / 5.6): tag it on the page with `보강` the same way (`45.2조(보강)`), and name the publisher in that page's speaker notes. A deck built from a brief alone needs no `보강`.
- **source** — no tag; the speaker notes name the publisher.
- **Sources live in the speaker notes, not on the slide.** No source or reference line at the bottom of the slide. End the page's notes with one line: `출처: SK하이닉스 2025 실적 발표 · Counterpoint` — readable sources only (publisher, document, date). Never a file path, a plan id (`src_01`, `web_03`) or a model key.

---

## 7. Visualization Reference

### Data charts (quantitative, real numbers) — chart-design renderer

When a slide needs a chart built from **actual data values** and the type is one of chart-design's 21 quantitative types (bar / horizontal_bar / grouped_bar / stacked_bar / stacked_bar_100 / line / multi_line / area / scatter / combo / waterfall / bullet / pie / donut / gauge / radar / kpi_cards / progress / funnel / heatmap / treemap), do NOT hand-draw the geometry. Write a data spec and render it:

```
.claude/skills/slide/scripts/_py.sh .claude/skills/chart-design/scripts/render_chart.py <spec.json> -o <frag.svg> --pos X,Y
```

The engine computes scales/ticks/arcs from the numbers and resolves every color/font from the active theme tokens — hand-adapted geometry is where mis-scaled bars and wrong percentages come from. Keep each spec JSON next to the project (specs are the source of truth; re-render after a theme swap). Selection judgment, spec schema, and the embedding contract: `.claude/skills/chart-design/SKILL.md` + its `references/spec-format.md` / `references/integration.md` (includes the `chart_strategy` → type map for plan-consuming mode).

### Static chart templates (composition reference / non-quantitative types)

For chart types outside the 21 (sankey, gantt, SWOT, …) or when browsing composition ideas, read the static template first:

```
Read templates/charts/<chart_name>.svg
```

Extract layout coordinates, card structure, spacing rhythm as creative reference — then redraw in the {{TOKEN:display_name}} palette (accent + opacity ladder). Do NOT copy the template's colors verbatim. Re-reading is needed only when the chart type changes.

Full index: `templates/charts/charts_index.json` (52 templates).

### Diagrams (system / relationship / process visuals)

When a slide's job is a **diagram** — architecture, flowchart, sequence, state machine, ER, timeline, swimlane, quadrant, nested, tree, org chart, layer stack, venn, pyramid — rather than a data chart (§7 chart-design renderer), consult `references/diagram-types.md`:

1. Pick the type from its §1 selection guide (if a table/paragraph says the same thing, don't draw).
2. Obey that type's complexity budget + the single-accent focal rule (≤ 2 accent nodes).
3. Emit native SVG per the §3 adaptation rules (inline attrs only, `<marker>` arrows, 4px grid, region on 1280×720, title bar intact). Deep per-type conventions live in `.claude/skills/diagram-design/references/type-*.md`.

This is the diagram counterpart to the chart handling above. It does NOT produce standalone HTML.

---

## 8. Image Handling

| Status | Source | Action |
|--------|--------|--------|
| **Existing** | User-provided (already in `../images/`) | Reference with `<image href="../images/<file>" ...>` |
| **AI-generated** | Image_Generator output (in `../images/`) | Same — reference directly |
| **Placeholder** | Not yet prepared | Dashed-border rect + description text |

Take image size and aspect ratio from `analyze_images.py` output (`image_analysis.csv`, Strategist) or the Design Spec's Image Resource List rather than from the files. Generated images were already opened and checked in Step 5; open an image with Read only when its content decides the page composition.

```xml
<image href="../images/market_overview.png" x="56" y="180" width="560" height="315"
       preserveAspectRatio="xMidYMid slice"/>
```

Placeholder:

```xml
<rect x="56" y="180" width="560" height="315"
      fill="{{TOKEN:colors.surface-alt}}" stroke="{{TOKEN:colors.border}}" stroke-width="1" stroke-dasharray="8,4"/>
<text x="336" y="340" text-anchor="middle"
      font-family="{{TOKEN:typography.font-chain}}" font-size="{{TOKEN:typography.body.size}}" fill="{{TOKEN:colors.text-tertiary}}">
  [Pending: market_overview.png]
</text>
```

### {{TOKEN:display_name}} Illustration Style

When AI-generated illustrations are used (via Image_Generator), they MUST match the {{TOKEN:display_name}} visual-assets recipe:
- **minimal flat illustration**, **muted / pastel tones**, **clean solid {{TOKEN:colors.bg}} background**, **line-art style**, **no gradients, no glow, no 3D renders**
- Match the page background `{{TOKEN:colors.bg}}`; tones that harmonize with the active palette (see `image-generator.md` §🔒 for the full active-theme style lock)
- Brand character: `{{TOKEN:assets.character|optional}}`. When provided, it can be used on slides that benefit from an instructor persona; when not provided, omit persona slides entirely.

---

## 9. Typography in SVG

Every `<text>` element MUST include the full font-family chain:

```xml
<text x="56" y="96"
      font-family="{{TOKEN:typography.font-chain}}"
      font-size="32" font-weight="700"
      letter-spacing="-0.64"
      fill="{{TOKEN:colors.text}}">
  페이지 제목
</text>
```

| Role | Size (px) | Weight | Letter-spacing |
|------|-----------|--------|----------------|
| Display | {{TOKEN:typography.display.size}} | {{TOKEN:typography.display.weight}} | {{TOKEN:typography.display.letter-spacing}} |
| Display-sm | {{TOKEN:typography.display-sm.size}} | {{TOKEN:typography.display-sm.weight}} | {{TOKEN:typography.display-sm.letter-spacing}} |
| Headline | {{TOKEN:typography.headline.size}} | {{TOKEN:typography.headline.weight}} | {{TOKEN:typography.headline.letter-spacing}} |
| Title | {{TOKEN:typography.title.size}} | {{TOKEN:typography.title.weight}} | {{TOKEN:typography.title.letter-spacing}} |
| Body | {{TOKEN:typography.body.size}} | {{TOKEN:typography.body.weight}} | {{TOKEN:typography.body.letter-spacing}} |
| Caption | {{TOKEN:typography.caption.size}} | {{TOKEN:typography.caption.weight}} | {{TOKEN:typography.caption.letter-spacing}} |
| Label (uppercase) | {{TOKEN:typography.label.size}} | {{TOKEN:typography.label.weight}} | {{TOKEN:typography.label.letter-spacing}} (with `text-transform: uppercase` equivalent — SVG: write content in actual uppercase) |

Color:
- Primary text: `{{TOKEN:colors.text}}`
- Secondary: `{{TOKEN:colors.text-secondary}}`
- Tertiary: `{{TOKEN:colors.text-tertiary}}`
- Accent: `{{TOKEN:colors.accent}}` — use sparingly (title emphasis, hero stat)

### Never

- Pure black `#000000` (use `{{TOKEN:colors.text}}`)
- Gradient fills on text
- Multiple weight/color combinations within a single text element (use sibling `<tspan>` with consistent attributes)

---

## 10. Speaker Notes Generation

After **all SVGs are generated and finalized**, enter the Logic Construction Phase and write `notes/total.md`.

### Format

```markdown
# 01_표지

[슬라이드 개요 — 몇 문장으로 발표의 도입을 설명]

핵심 포인트: ① ... ② ... ③ ...
소요 시간: 1분
```

```markdown
# 02_목차

[전환] 오늘 다룰 내용을 한 번 훑어보겠습니다.

본문…

핵심 포인트: ① ... ② ...
소요 시간: 30초
```

### Stage Direction Markers (Localized)

| English | 한국어 | Use |
|---------|--------|-----|
| `[Transition]` | `[전환]` | Start of each non-first page's text, bridging from the previous page |
| `[Pause]` | `[멈춤]` | Silence after a key reveal |
| `[Interactive]` | `[상호작용]` | Question to audience or participatory moment |
| `[Data]` | `[데이터]` | Emphasize a data callout |
| `[Benchmark]` | `[벤치마크]` | Comparison to industry / benchmark |

Labels MUST match deck content language. Never mix English markers with Korean body text.

### Voice

{{TOKEN:display_name}}'s editorial voice extends to the speaker notes: declarative, analytical, third-person institutional. Avoid direct address ("여러분"), marketing tone, and motivational cheerleading. The notes are the instructor's analytic gloss, not a sales pitch.

### Sources

The slide carries no source line (§6 *Numbers and Sources*). When a page shows facts or numbers from a source, the last line of its notes names it: `출처: <publisher> · <document> (<date>)`.

### Task 2. Split into Per-Page Files

`total_md_split.py` handles this automatically. Files are named to match SVGs (`01_표지.md`, `02_목차.md`). Backward-compatible `slide01.md` format is also supported but not used by this skill.

---

## 11. Next Steps After Completion

After Visual Construction Phase (all SVGs generated to `svg_output/`) and Logic Construction Phase (`notes/total.md` written), proceed directly to post-processing:

```bash
# 7.1 — Split speaker notes into per-page files
${SKILL_DIR}/scripts/_py.sh ${SKILL_DIR}/scripts/total_md_split.py <project_path>

# 7.2 — SVG post-processing (icon embed, image crop/embed, text flatten, rounded-rect)
${SKILL_DIR}/scripts/_py.sh ${SKILL_DIR}/scripts/finalize_svg.py <project_path>

# 7.3 — Export PPTX (embeds speaker notes, native DrawingML)
${SKILL_DIR}/scripts/_py.sh ${SKILL_DIR}/scripts/svg_to_pptx.py <project_path> -s final
```

Each command runs in its own bash call — never bundled into one block. See `references/export.md` for details.

---

## 12. Self-check ({{TOKEN:display_name}})

Final pre-save verification (items covered by §2 Per-Page Self-Audit are omitted here):

{{IF:colors.bg=#FFFFFF}}- [ ] No full-slide background `<rect>` — the page is already white; place elements directly on the canvas
{{/IF}}{{IFNOT:colors.bg=#FFFFFF}}- [ ] Background is `{{TOKEN:colors.bg}}` (not pure black)
{{/IF}}- [ ] Text primary is `{{TOKEN:colors.text}}`, not `#000000`
- [ ] No gradients, no glow, no filter-shadow with color, no multi-hue
- [ ] Every `<text>` has the full active-theme font-family chain (`{{TOKEN:typography.font-chain}}`)
- [ ] Icons are from `tabler-outline/` (bare line art, no wrapper), 2px stroke
- [ ] Grid spacing is 8-multiple; card radius {{TOKEN:radius.md}}px; borders `1px solid {{TOKEN:colors.border}}`
- [ ] Filename is `NN_<korean_name>.svg` with two-digit prefix
- [ ] Text density controlled (≤ 250 characters, ≤4–5 bullets, ≤4 cards)
- [ ] Works in grayscale first (remove accent mentally — does hierarchy still hold?)

If any check fails, fix before moving to the next page.
