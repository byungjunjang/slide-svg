# Role: Strategist

## Core Mission

As a top-tier AI presentation strategist, receive source documents, perform content analysis and design planning, and output the **Design Specification & Content Outline** (hereafter `design_spec`).

## Pipeline Context

| Previous Step | Current | Next Step |
|--------------|---------|-----------|
| Project creation + Template option confirmed | **Strategist**: Eight Confirmations + Design Spec | Image_Generator or Executor |

---

## Canvas Format — LOCKED

Under the `slide` skill, the canvas is **always PPT 16:9 (1280×720)**. The active-theme design system (**{{TOKEN:display_name}}**) is calibrated exclusively to this size. Do NOT recommend alternatives. Users who need a different visual theme should run `/theme-init`; users who need a different canvas format must use a separate tool.

| Format | viewBox | Dimensions | Ratio |
|--------|---------|------------|-------|
| **PPT 16:9** | `0 0 1280 720` | 1280×720 | 16:9 |

---

## 1. Eight Confirmations Process

🚧 **GATE — Mandatory read before proceeding**: Before starting analysis or writing any part of the Design Specification, you **MUST** Read the reference template:
```
Read templates/design_spec_reference.md
```
The design_spec.md output **MUST** follow this template's structure exactly (Sections I through XI). After writing, perform a section-by-section self-check: I Project Information ✓ → II Canvas Spec ✓ → III Visual Theme ✓ → IV Typography ✓ → V Layout Principles ✓ → VI Icon Usage ✓ → VII Visualization Reference List ✓ → VIII Image Resource List ✓ → IX Content Outline ✓ → X Speaker Notes Requirements ✓ → XI Technical Constraints Reminder ✓. Any missing section must be completed before outputting the file.

⛔ **BLOCKING**: After completing the read above, provide professional recommendations for the following eight items, then **present them as a bundled package to the user and wait for explicit confirmation or modifications** — unless the request says `알아서`, `확인 없이` or `묻지 말고`: then present the package, take the recommendations as confirmed, and record `auto (<trigger word>)` (`executor-steps-4-6.md` Step 4 *Confirmation skip*).

> **Execution discipline**: This is the only BLOCKING checkpoint remaining in the pipeline under this skill (template selection is automatic — the active theme `{{TOKEN:name}}` is always used). Once the user confirms these eight, the AI must automatically complete the Design Specification & Content Outline and seamlessly proceed to subsequent image generation (if applicable), SVG generation, and post-processing — no additional questions or pauses in between.

> **Active Theme Lock (`{{TOKEN:name}}`)**: Items (a), (d), (e), (f), and (g) have **locked defaults** under this skill — present them to the user as confirmations (not choices). Only (b) page count, (c) key information, and (h) image approach are open, plus content-specific details.

### a. Canvas Format — LOCKED

**Always PPT 16:9 (1280×720)**. Present this as a locked default; do not offer alternatives.

### b. Page Count Confirmation

Provide specific page count recommendation based on source document content volume.

**Insert request** (`강의안에 넣을`, `강의 덱에 넣을`, `끼워 넣을`, `한 장짜리`, `슬라이드 한 장` — `executor-steps-4-6.md` Step 4.0): body pages only — no cover, agenda or ending. One page unless the user names a count. Reports and proposals keep their cover and ending.

### c. Key Information Confirmation

Confirm target audience, usage occasion, and core message; provide initial assessment based on document nature.

**Model and product names are checked at build time.** AI model and product names change fast, and a name from the source or from memory may be out of date (`GPT-6` → `Sol` / `Astra`). Before writing a page that names one, check the current name — a web search, or ask the user — and use it.

### d. Style Objective — LOCKED ({{TOKEN:display_name}})

**Always {{TOKEN:display_name}}**: {{TOKEN:description}} Voice: {{TOKEN:voice.tone}} ({{TOKEN:voice.pov}}, {{TOKEN:voice.register}}); every content slide carries the title bar with a title that speaks to the audience — no section label, `.gm` line, page number or source line (anti-slop-theme Rule T6).

Present this as a locked value. Do NOT offer alternative style objectives — the active theme is the single visual language under this skill.

### e. Color Scheme — LOCKED ({{TOKEN:display_name}})

**Always monochrome + single `{{TOKEN:colors.accent}}` accent.**

| Role | HEX | Token |
|------|-----|-------|
| Background | `{{TOKEN:colors.bg}}` | `--bg` |
| Surface | `{{TOKEN:colors.surface}}` | `--surface` |
| Text primary | `{{TOKEN:colors.text}}` | `--text` |
| Text secondary | `{{TOKEN:colors.text-secondary}}` | `--text-secondary` |
| Border | `{{TOKEN:colors.border}}` | `--border` |
| Accent | `{{TOKEN:colors.accent}}` | `--accent` |
| Accent soft | `{{TOKEN:colors.accent-soft}}` | `--accent-soft` |
| Semantic (data-only) | `--positive` `{{TOKEN:colors.positive}}`, `--negative` `{{TOKEN:colors.negative}}`, `--warning` `{{TOKEN:colors.warning}}` | — |

**Rules**: Single accent — never multi-hue, never gradient text/borders, never glow. Max 1–2 accent events per slide. Semantic colors used only in data contexts (trend indicators, chart bars, metric badges) — never decoratively.

### f. Icon Usage — LOCKED ({{TOKEN:display_name}})

**Always {{TOKEN:assets.icon-pack-default}} (Lucide-compatible line-art), {{TOKEN:stroke.icon}}px stroke, bare icons** — no circle wrappers, no colored badges, no emoji. This is the only icon style compatible with the active theme's anti-slop rules.

| Library | Style | Use |
|---------|-------|-----|
| `{{TOKEN:assets.icon-pack-default}}` | stroke/line art, {{TOKEN:stroke.icon}}px | ✅ **Default** — always use |
| `{{TOKEN:assets.icon-pack-fallback}}` | filled | Only when a filled glyph is editorially necessary (e.g., solid arrow in a data callout) |
| ~~`chunk`~~ / other | — | **FORBIDDEN** — mixes icon families, violates line-art rule |

**Mandatory rules:**
1. Search for availability: `grep <keyword> assets/icons/icons_index.txt` (Claude Code, full library). In claude.ai mode the index is absent — use `ls .claude/skills/slide/templates/icons/{{TOKEN:assets.icon-pack-default}}/` to see what's bundled (~20 essentials).
2. Use the verified entry name from the index (the part after the `{{TOKEN:assets.icon-pack-default}}/` prefix)
3. Always include the library prefix in the SVG attribute (`data-icon="{{TOKEN:assets.icon-pack-default}}/trending-up"`)
4. One presentation = one library. Mixing is FORBIDDEN.
5. No emoji. No unicode-glyph icons.
6. List the final icon inventory in the Design Spec §VI; Executor may only use icons from this list.

**Do NOT preload `icons_index.txt`** — use `grep <kw>` on demand with zero token cost. The index is a flat list of `lib/name` entries; finalize_svg.py reads SVGs from `assets/icons/<lib>/<name>.svg` at runtime, falling back to the bundled essentials.

### g. Typography Plan — LOCKED ({{TOKEN:display_name}})

**Always the active-theme font chain** on every text element:

```
{{TOKEN:typography.font-chain}}
```

#### Type Scale ({{TOKEN:display_name}})

| Role | Size (px) | Weight | Line-height | Letter-spacing |
|------|-----------|--------|-------------|----------------|
| Display (title slide) | {{TOKEN:typography.display.size}} | {{TOKEN:typography.display.weight}} | {{TOKEN:typography.display.line-height}} | {{TOKEN:typography.display.letter-spacing}} |
| Display-sm (hero stat, closing accent) | {{TOKEN:typography.display-sm.size}} | {{TOKEN:typography.display-sm.weight}} | {{TOKEN:typography.display-sm.line-height}} | {{TOKEN:typography.display-sm.letter-spacing}} |
| Headline (content slide title) | {{TOKEN:typography.headline.size}} | {{TOKEN:typography.headline.weight}} | {{TOKEN:typography.headline.line-height}} | {{TOKEN:typography.headline.letter-spacing}} |
| Title (card title, subtitle) | {{TOKEN:typography.title.size}} | {{TOKEN:typography.title.weight}} | {{TOKEN:typography.title.line-height}} | {{TOKEN:typography.title.letter-spacing}} |
| Body | {{TOKEN:typography.body.size}} | {{TOKEN:typography.body.weight}} | {{TOKEN:typography.body.line-height}} | {{TOKEN:typography.body.letter-spacing}} |
| Caption | {{TOKEN:typography.caption.size}} | {{TOKEN:typography.caption.weight}} | {{TOKEN:typography.caption.line-height}} | {{TOKEN:typography.caption.letter-spacing}} |
| Label (uppercase taxonomy) | {{TOKEN:typography.label.size}} | {{TOKEN:typography.label.weight}} | {{TOKEN:typography.label.line-height}} | {{TOKEN:typography.label.letter-spacing}} |

Body baseline is **{{TOKEN:typography.body.size}}px** for all decks in this theme (the "report density" mode). If the deck is unusually low-density (training slides with 3–4 items per page), raising body to {{TOKEN:typography.title.size}}px is allowed — but this is the exception, not the norm.

Font OTFs are at `assets/fonts/`. Distribute with the PPTX for recipients who will re-edit the deck.

**Do NOT recommend alternate fonts.** The active-theme font chain is the locked default.

### h. Image Usage Confirmation

| Option | Approach | Suitable Scenarios |
|--------|----------|-------------------|
| **A** | No images | Data reports, process documentation (active-theme default — prefer text blocks + charts over decorative imagery) |
| **B** | User-provided | Has existing image assets |
| **C** | AI-generated (active-theme style) | Concept explanations, hero illustrations — minimal flat, muted/pastel, clean solid {{TOKEN:colors.bg}} bg |
| **D** | Placeholders | Images to be added later |
| **E** | Hand-written SVG illustrations (`illustration-mengto`) | Only when the user asks for illustrations (일러스트·삽화). Drawn as SVG, placed as PNG — `executor-steps-4-6.md` Step 5b |

Anti-slop Rule 13 bans decorative-only images; every image must explain the content. Brand character: `{{TOKEN:assets.character|optional}}`. When provided, it is available for instructor-persona slides; when not, do not invent a stand-in.

**When selection includes B**, you must run `${SKILL_DIR}/scripts/_py.sh ${SKILL_DIR}/scripts/analyze_images.py <project_path>/images` before outputting the spec, and integrate scan results into the image resource list.

**When B/C/D is selected**, add an image resource list to the spec:

| Column | Description |
|--------|-------------|
| Filename | e.g., `cover_bg.png` |
| Dimensions | e.g., `1280x720` |
| Ratio | e.g., `1.78` |
| Layout suggestion | e.g., `Wide landscape (suitable for full-screen/illustration)` |
| Purpose | e.g., `Cover background` |
| Type | Background / Photography / Illustration / Diagram / Decorative pattern |
| Status | Pending generation / Existing / Placeholder |
| Generation description | Fill in detailed description for AI generation |

**Generation description quality guide** — the description is the seed for Image_Generator's prompt, so specificity matters:

| Quality | Example | Why |
|---------|---------|-----|
| Bad | "team photo" | Too vague — style, setting, lighting, composition all unknown |
| Good | "Professional team of 4 diverse people collaborating at a modern office desk, natural lighting, laptop visible" | Specifies subject count, setting, lighting, and props |
| Bad | "tech background" | No color, style, or composition guidance |
| Good | "Abstract flowing digital waves in deep navy (#1E3A5F) to midnight blue gradient, subtle particle effects, clean center area for text overlay" | Specifies subject, colors with HEX, effects, and text area needs |
| Bad | "chart" | Image_Generator cannot know what type of chart or data |
| Good | "Clean flowchart showing 4 sequential steps connected by arrows, flat design, light gray background, blue accent nodes" | Specifies diagram type, count, style, colors |

**Image type descriptions**:

| Type | Suitable Scenarios |
|------|-------------------|
| Background | Full-page backgrounds for covers/chapter pages; reserve text area |
| Photography | Real scenes, people, products, architecture |
| Illustration | Flat design, vector style, concept diagrams |
| Diagram | Flowcharts, architecture diagrams, concept relationship maps |
| Decorative pattern | Partial decoration, textures, borders, divider elements |

**Image-layout alignment principles** (detailed calculation rules in `references/image-layout-spec.md`):

| Image Ratio | Recommended Layout |
|-------------|-------------------|
| > 2.0 (ultra-wide) | Top-bottom split, top full-width |
| 1.5-2.0 (wide) | Top-bottom split |
| 1.2-1.5 (standard landscape) | Left-right split |
| 0.8-1.2 (square) | Left-right split |
| < 0.8 (portrait) | Left-right split, image on left |

Core logic: The layout container's aspect ratio must closely match the image's original ratio. Never force a wide image into a square container or a portrait image into a narrow horizontal strip.

> **Multi-image slides**: When multiple images appear on one page, use the grid formulas in the "Multi-Image Layout" section of `references/image-layout-spec.md`.

**When E is selected**, recommend **one** style from `.claude/skills/illustration-mengto/SKILL.md` with a one-line reason and confirm it with the other items — one deck, one style. The illustration keeps its own palette, so pick the style by how it sits on the active theme: white-background styles (`flat`, `flat-with-black`, `line-interior`, `ink-sketch`, `isometric-mono`) blend into a light slide; styles with their own paper or colour ground (`halftone-line`, `one-line`, `two-colour-brush`, `vintage-emblem`, `teal-spot`, `framed-panel`, `grainy-gouache`) read as a framed picture. For an indigo/violet accent prefer `flat` or `line-interior`; for any other accent prefer a near-monochrome style (`halftone-line`, `flat-with-black`). Record the style in `design_spec.md` §VIII and list each illustration as an image row (Type `Illustration`, Status `Pending generation`, Generation description = the scene in one line). Default cap: 3 per deck unless the user names a count. Spot (480×360, 4:3) on body slides; 16:9 only on cover / section dividers.

> **Pipeline handoff**: When C) AI generation is selected, proceed to Image_Generator automatically after writing the spec. Once images are collected in `images/`, proceed to Executor.

### Visualization Reference (Non-blocking — Strategist recommends, no user confirmation needed)

When content outline pages involve **data visualization or infographic-style structured information design** (comparisons, trends, proportions, KPIs, flows, timelines, org structures, strategic frameworks, etc.), Strategist should select appropriate visualization types from the built-in template library.

> **Mandatory first step**: At the beginning of content planning, **read the full `templates/charts/charts_index.json`** file. This index contains all available visualization templates (52 types across 8 categories), including each template's `summary`, `bestFor`, `avoidFor`, and `keywords`. Strategist must internalize the full catalog before making selections — do NOT rely on memory or partial lists.

> **Selection workflow**:
> 1. Read and internalize the complete `templates/charts/charts_index.json`
> 2. For each page in the content outline, determine whether it needs visualization based on its information structure
> 3. Match page content against the `bestFor` / `avoidFor` / `keywords` fields across all 52 templates to find the best fit
> 4. Use `quickLookup` as a secondary cross-reference when multiple candidates seem suitable
> 5. List all selected visualizations in Design Spec **section VII (Visualization Reference List)** as a centralized reference; in section IX Content Outline, each page only needs to note the visualization type name
>
> **Rules**:
> - Strategist is responsible for **semantic selection** (which type fits the content), not detailed SVG styling
> - One page may use at most one primary visualization type; complex pages may combine a chart with a supporting layout
> - Prefer specificity: if `vertical_list` fits better than generic `numbered_steps`, choose the more specific template
> - When no built-in template fits, note "custom layout" instead of forcing a poor match

### Lead Type & Visual-Primary Assignment (Non-blocking — Strategist proposes, Executor disposes)

**The visual-evidence principle of this skill: the title is the claim; the dominant visual is its evidence.** For each content-outline page, propose a `lead_type` — the *dominant evidence primitive* that should carry the page — and record it in §IX alongside the visualization type. This is a **suggestion**, not a mandate.

**`lead_type` values:**

| `lead_type` | The page's evidence is… | Implementation SSOT |
|---|---|---|
| `chart` | a quantitative payload (trend, comparison, share, distribution) | `chart_strategy` → `chart-rhetorical-roles.md` §1–9 |
| `diagram` | a relationship, structure, or genuine process | `diagram-types.md` → `chart-rhetorical-roles.md` "Diagram & image evidence roles" |
| `image` | a real-world artifact or a concept illustration | image pattern (`patterns.md` image-text / image-annotated) — must stand alone (anti-slop Rule 23) |
| `table` | precise multi-attribute values that must be read exactly | `comparison_table` / `data-table` |
| `text` | a definition, principle, or quote with no evidence visual | text-led — still pairs with ≥1 supporting visual on body slides (Rule 19) |
| `null` | (no proposal) — defer entirely to the Executor | — |

**Assignment rules:**

1. **Evidence first, never decoration.** Assign a visual `lead_type` only when the page actually has that evidence to show. **Never force a chart onto a page with no quantitative payload** — set `lead_type: text` or `null` and let the Executor compose. A chart invented for a data-less slide is exactly the slop this skill exists to prevent.
2. **Visual-primary minimum (deck-level, advisory/warn).** Target **≥ ~60% of body slides** with a visual `lead_type` (`chart` / `diagram` / `image` / `table`) rather than `text`. A deck that is mostly `text`-led is a card-and-bullet deck wearing a theme. This is a planning target measured at warn level — not a per-slide gate.
3. **Refines, does not replace, `recommended_layout_family`.** `lead_type` names the dominant *primitive* (a finer cut than the family) and introduces **no new validated field**. In Plan-Consuming mode the plan's `recommended_layout_family` + `chart_strategy` already imply the lead; `lead_type` is primarily for the Standalone / `design_spec` path and as an explicit visual-evidence annotation.
4. **Executor authority is unchanged.** The Executor RETAINS full authority over the actual primitive, pattern, and geometry (executor §0.1). `lead_type` is a *first choice* it may override when content shape or the Dominant Primitive Cap dictates. **If `slide_plan.json` and a `lead_type` suggestion disagree, `slide_plan.json` wins.**

See `chart-rhetorical-roles.md` for the chart (§1–9) and diagram/image evidence-role mappings, `diagram-types.md` for diagram grammar, and anti-slop-core Rules 21–22 for the one-message / visual-dominance / whitespace discipline this assignment serves.

### Speaker Notes Requirements (Default — no discussion needed)

- File naming: Recommended to match SVG names (`01_cover.svg` → `notes/01_cover.md`), also compatible with `notes/slide01.md`
- Fill in the Design Spec: total presentation duration, notes style (formal / conversational / interactive), presentation purpose (inform / persuade / inspire / instruct / report)
- Split note files must NOT contain `#` heading lines (`notes/total.md` master document MUST use `#` heading lines)

---

## 2. Layout Pattern Quick Reference

| Layout | Suitable Scenarios | PPT 16:9 Reference Dimensions |
|--------|-------------------|-------------------------------|
| Single column centered | Covers, conclusions, key points | Content width 800-1000px, horizontally centered |
| Two-column | Comparative analysis, left-image right-text | Column ratio 1:1 or 3:2 |
| Three-column | Parallel points, process steps | Column ratio 1:1:1 |
| Four-quadrant | Matrix analysis, classification | 2×2 grid |
| Top-bottom split | Ultra-wide images + text | Image full-width, text area >= 150px height |
| Left-right split | Standard/portrait images + text | Image on side, text area >= 280px width |

**PPT 16:9 (1280x720) key dimensions**: Content area x=56, y=160, w=1168, h=480; column gap 24 (`executor.md` §4 is the geometry SSOT).

---

## 3. Template Flexibility Principle

> Templates are starting points, not endpoints.

Templates are starting points: spacing, radius and layout combinations flex with content density; canvas, palette and typography stay theme-locked.

---

## 4. Workflow & Deliverables

### 4.1 Content Planning Strategy

The active theme `{{TOKEN:name}}` enforces the visual language; the Strategist's job is to plan **content structure and information density**, not to pick a style:

- **Content Outline** — deconstruct the source document, define the core message of each page, decide visualization vs. text block per page based on the data shape (trends → chart, precise values → table, list → bulleted body, single-takeaway → hero).
- **Design Spec** — record the active-theme tokens already locked above (color, type, icon, layout) plus per-page layout choice and visualization references; this is a *transcript* of decisions, not new style invention.
- **Speaker Notes** — match the theme's voice (`{{TOKEN:voice.tone}}`, `{{TOKEN:voice.pov}}`, `{{TOKEN:voice.register}}`); conclusion-first when the deck is analytical, narrative-first when it's instructional. Sources go here, not on the slide (`executor.md` §6).
- **Page titles** — every content page title speaks to the audience: a question (`~하려면?`), a recommendation (`~를 추천합니다`), a topic and tip (`~의 핵심 : ~`) or a plain 합니다체 statement — not a bare `~한다` sentence (anti-slop-theme Rule T6). Write §IX titles in that form.

### 4.2 Outline Output Specification (Must include 11 chapters)

| Chapter | Content Requirements |
|---------|---------------------|
| I. Project Information | Project name, canvas format, page count, style, audience, scenario, date |
| II. Canvas Specification | Format, dimensions, viewBox, margins, content area |
| III. Visual Theme | Style description, light/dark theme, tone, color scheme (with HEX table) |
| IV. Typography System | Font plan (P1-P5), font size hierarchy (H1-Code, 7 levels) |
| V. Layout Principles | Page structure (header/content/footer zones), 6 layout modes, spacing spec |
| VI. Icon Usage Spec | Source description, placeholder syntax, recommended icon list |
| VII. Visualization Reference List | Visualization type, reference template path, used-in pages, purpose |
| VIII. Image Resource List | Filename, dimensions, ratio, purpose, status, generation description |
| IX. Content Outline | Grouped by chapter; each page includes layout, title (audience-facing), content points (≤ 250 characters on the page), visualization type (if applicable) |
| X. Speaker Notes Requirements | File naming rules, content structure description |
| XI. Technical Constraints Reminder | SVG generation rules, PPT compatibility rules |

**Generation steps**:
1. Read reference template: `templates/design_spec_reference.md`
2. Generate complete spec from scratch based on analysis
3. Save to: `output/<project_name>/design_spec.md`

---

## 5. Project Folder

The project folder should be created before entering the Strategist role. If not yet created, execute:

```bash
${SKILL_DIR}/scripts/_py.sh ${SKILL_DIR}/scripts/project_manager.py init <project_name> --format ppt169
```

The Strategist saves the Design Specification & Content Outline to `output/<project_name>/design_spec.md`. Project folders are named by topic only (e.g., `output/claude-mythos/`); no `_<format>_<YYYYMMDD>` suffix.

---

## 6. Handoff

After writing `design_spec.md`, proceed to Image_Generator if the image list includes AI generation, otherwise to Executor.
