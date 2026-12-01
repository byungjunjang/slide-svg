# /slide 파이프라인 — Step 4–6 상세 절차

> 이 파일은 `/slide` 파이프라인의 Step 4 (Strategist) · Step 5 (Image_Generator) · Step 6 (Executor) 상세 절차 본문이다.
> SKILL.md는 해당 스텝 진입 시 이 파일의 해당 섹션을 반드시 먼저 로드한다.

---

### Step 4: Strategist Phase — Dual-Mode

🚧 **GATE**: Step 3 complete; active-theme template pack copied.

#### Step 4.0: Mode Detection (run first)

Check whether `/slide-plan` has already produced a plan:

```bash
test -f <project_path>/slide_plan.json && echo "PLAN_EXISTS" || echo "NO_PLAN"
```

| Result | Mode | Behavior |
|---|---|---|
| `PLAN_EXISTS` | **Plan-Consuming** | The plan is the SSOT for content / structure. Strategist's job is to *transcribe* the plan + active-theme tokens into `design_spec.md`. Skip Eight Confirmations except for a one-screen active-theme lock confirmation. |
| `NO_PLAN` | **Standalone** | Run the Eight Confirmations flow documented below. |

**Auto-trigger — if `NO_PLAN` BUT any of the following holds, switch to Plan-Consuming by invoking `/slide-plan` first:**

1. User specified slide count and it is **≥ 10**
2. User provided source files (xlsx / md / pdf / docx / pptx) anywhere in the project's `inputs/` or in conversation
3. User brief contains an **attitude/expectation keyword** — `계획` / `철저` / `상세` / `꼼꼼` / `체계` / `완벽` / `정성` / `신중` / `제대로` / `완성도` / `퀄리티` / `고품질` / `thorough` / `detailed` / `comprehensive` / `polished` / `careful` / `deep`
4. The deck is a **lecture, executive report, or sales deck** (`강의` / `수업` / `임원 보고` / `경영진 보고` / `보고서` / `세일즈` / `제품 소개` / `lecture` / `executive` / `sales pitch`)

**Insert request** — the user wants slides to put into a lecture deck they already have (`강의안에 넣을`, `강의 덱에 넣을`, `끼워 넣을`, `한 장짜리`, `슬라이드 한 장`): make body pages only — no cover, agenda or ending — one page unless the user names a count, and export with `--gslides` (Step 7.3). Trigger 4 does not fire for an insert request: it means a whole lecture deck. Triggers 1–3 still apply, and a plan then uses the insert arc (`slide-plan/SKILL.md` Step 3).

When auto-triggered, announce in one line and invoke `/slide-plan` before resuming Step 4. Explicit bypass keywords (`simple로`, `plan 없이`, `빠르게`, `간단히`, `quick`) suppress the trigger and force Standalone (record the choice with `<project_path>/.standalone`). This list is the single SSOT for plan auto-entry; `CLAUDE.md`, `AGENTS.md`, `slide/SKILL.md`, and `slide-plan/SKILL.md` restate it.

> **Why dual-mode?** Quick decks (< 10 slides, no source files, no quality keyword, not a lecture / executive / sales deck) work fine with Standalone. Systematic decks benefit from `/slide-plan` running first. `verify_deck.py` enforces the same 10-slide floor: a deck of ≥ 10 pages without `slide_plan.json` fails unless `.standalone` exists.

#### Step 4.1: Plan-Consuming Mode

If a plan exists:

1. **Validate the plan first.** Re-run the plan validator to catch any post-edit drift:
   ```bash
   .claude/skills/slide/scripts/_py.sh .claude/skills/slide-plan/scripts/validate_plan.py <project_path>/slide_plan.json
   ```
   Hard errors abort `/slide`; the user must fix them via `/slide-plan` before proceeding.

2. **Read the plan + active-theme references**:
   ```
   Read <project_path>/slide_plan.json
   Read references/strategist.md          (active-theme lock — palette / type / icon / voice)
   Read templates/layouts/<theme>/DESIGN.md (preset's layout-family vocabulary)
   ```

   **Plan fingerprint** — after reading the plan, print each slide's fingerprint in the format below; this is the checklist that B-plan-fidelity later checks against:
   ```
   slide #N:
     family   = <recommended_layout_family>
     role     = <slide_role>
     core     = <core_message>
     why_here = <why_here>
     chart    = <chart_strategy>: <chart_takeaway>  (if any)
     table    = <table_strategy>: <table_takeaway>  (if any)
     evidence = <evidence_sources or content_constraints.evidence_to_use>
   ```

3. **Render `design_spec.md` as a transcription** of plan + theme:
   - Section IX (Content Outline) is generated 1:1 from `slide_plan.slides[]`. For each slide write: working_title, recommended_layout_family, content_blocks, chart_strategy + chart_takeaway, evidence_to_use.
   - Sections II–VIII (canvas / palette / type / layout principles / icon / chart references / image list) are auto-filled from `theme-active.json` + plan's `design_dependency`.
   - Sections X–XI (speaker notes + technical constraints) follow the boilerplate.

4. ⛔ **BLOCKING — Active-Theme Confirmation (one screen)**:
   Present a compact lock summary to the user:
   ```markdown
   ## ✅ Active-theme lock — {{display_name}}
   - Canvas: 1280×720 (locked across themes)
   - Palette: monochrome + single accent {{accent}}
   - Font chain: {{font-chain}}
   - Icon library: {{icon-pack-default}}
   - Voice: {{voice.tone}} / {{voice.pov}} / {{voice.register}}
   - Plan slides: {{N}} (deck_type: {{deck_type}})

   이 락 아래에서 plan 그대로 진행할까요? (y/N — 'N'이면 /slide-plan으로 돌아가 plan을 수정)
   ```
   Wait for explicit confirmation, unless the request carries a skip trigger (**Confirmation skip** below). (Eight Confirmations items b, c, h are absorbed by the plan; items a, d, e, f, g are theme-locked and shown as confirmations, not choices.)

5. After confirmation, output `<project_path>/design_spec.md` and proceed to Step 4.5.

#### Step 4.2: Standalone Mode

If no plan exists, run the Eight Confirmations flow:

First, read the role definition:
```
Read references/strategist.md
```

> ⚠️ **Mandatory gate in `strategist.md`**: Before writing `design_spec.md`, Strategist MUST Read `templates/design_spec_reference.md` and produce the spec following its full I–XI section structure. See `strategist.md` Section 1 for the explicit gate rule.

**Must complete the Eight Confirmations** (full template structure in `templates/design_spec_reference.md`):

⛔ **BLOCKING**: The Eight Confirmations MUST be presented to the user as a bundled set of recommendations, and you MUST **wait for the user to confirm or modify** before outputting the Design Specification & Content Outline — unless the request carries a skip trigger (**Confirmation skip** below). This is the only BLOCKING confirmation in Standalone mode. Once confirmed, all subsequent script execution and slide generation should proceed fully automatically.

1. Canvas format
2. Page count range
3. Target audience
4. Style objective
5. Color scheme
6. Icon usage approach
7. Typography plan
8. Image usage approach

If the user has provided images, run the analysis script **before outputting the design spec**; it writes `<project_path>/image_analysis.csv`:
```bash
${SKILL_DIR}/scripts/_py.sh ${SKILL_DIR}/scripts/analyze_images.py <project_path>/images
```

> **Image handling rule**: Layout facts (pixel size, aspect ratio, placement math) come from `image_analysis.csv` or the Design Specification's Image Resource List — not from eyeballing the files. Open an image with Read to check its **content**: when what it shows decides the layout, when verifying each generated image in Step 5 (as `/codex-image` Step 6 does), and when reviewing rendered output in Step 7.

**Output**: `<project_path>/design_spec.md`

#### Confirmation skip (both modes)

When the user's request hands the confirmation over in words — `알아서`, `확인 없이`, `묻지 말고` — the Step 4 confirmation does not wait:

1. Print the confirmation block (active-theme lock or Eight Confirmations) with the recommended values, as usual.
2. Treat the recommended values as confirmed and continue.
3. Record the skip: `"confirmation": "auto (<trigger word>)"` on the Step 4 stage in `pipeline_status.json` (`project_manager.py stage <project_path> strategist done --confirmation "auto (<trigger word>)"`), and a `| **Confirmation** | auto — "<trigger word>" |` row in `design_spec.md` §I.

Without a trigger word the confirmation waits as described above. A trigger word changes only this confirmation, not the plan's own review (already auto-proceed) or any choice the user stated.

#### Step 4.5: Quality Floor Verification (both modes)

Before leaving Step 4, perform a self-check against Layer 1 quality rules. This is the "common quality floor" both modes must meet:

| Rule | Self-check |
|---|---|
| **R2** (chart/table needs takeaway) | Every chart slide in design_spec.md §IX has a takeaway sentence next to the chart spec. Every table slide has a verdict / takeaway row. |
| **R3** (length pressure) | If slide count > 20, document split / merge / defer candidates in §IX or in `slide_plan.json` `ordering_notes`. |
| **R4** (no lazy repetition) | No 3+ consecutive slides use the same layout family without a written justification. Min 3 distinct layout families in the deck. |
| **R6 density** | Every content slide in §IX carries a dominant visual as evidence plus its supporting context and takeaway (`anti-slop-core.md` Rule 21 — density means a dominant visual, not dense text or stacked cards). B-density checks a floor once the SVGs exist. |

If any check fails, fix `design_spec.md` (Standalone) or roll back to `/slide-plan` (Plan-Consuming) and re-validate. **Plan-Consuming mode users:** `validate_plan.py` already enforced this — re-running it after any post-plan hand edit is recommended:
```bash
.claude/skills/slide/scripts/_py.sh .claude/skills/slide-plan/scripts/validate_plan.py <project_path>/slide_plan.json
```

The B-* scripts (B-density, B-chrome, B-r2-simple, B-family-diversity-simple, B-plan-count, B-plan-fidelity) read `svg_output/`, so they run in the Step 6 deck sweep, not here.

**✅ Checkpoint** — confirmation done, `design_spec.md` written, self-check above passed → auto-proceed to Image_Generator (if AI images are pending) or Executor.

---

### Step 5: Image_Generator Phase (Conditional)

🚧 **GATE**: Step 4 complete; Design Specification & Content Outline generated and user confirmed.

> **Trigger condition**: Image approach includes "AI generation". If not triggered, skip directly to Step 6 (Step 6 GATE must still be satisfied).

Read `references/image-generator.md`

> 🔒 **Host backend lock**: AI images are generated only through the sanctioned backend for the current host. Claude Code uses the vendored `/codex-image` skill. Codex uses its built-in `imagegen` skill / built-in `image_gen` tool. Never use nanobanana2, Gemini, DALL·E, Midjourney, Stable Diffusion, FLUX, Imagen, Qwen, Zhipu, or any unrelated MCP image tool. If the sanctioned backend is unavailable, halt — do NOT substitute another generator.

1. Extract all images with status "pending generation" from the design spec
2. Generate prompt document → `<project_path>/images/image_prompts.md`. Every prompt MUST embed the active theme's Deck Style Anchor (§🔒 of `image-generator.md`) as prefix, and the negative list as `Avoid: ...` suffix in the prompt body.
3. Generate images one slot at a time — serial; before the next slot, confirm the file exists and open it with Read to check it against the prompt. To rerun a slot that shows a painted checkerboard or misses the prompt, delete the rejected PNG first — `/codex-image` never overwrites an existing file:

   - **Claude Code host**: invoke `/codex-image --out <project_path>/images --filename <slot_name>` with the slot prompt, so it writes `<project_path>/images/<slot_name>.png`.
   - **Codex host**: use the default `imagegen` skill, call the built-in `image_gen` tool for the slot prompt, then move/copy the selected generated file from Codex's default generated-images location into `<project_path>/images/<slot_name>.png`. Do not assume `/codex-image` CLI flags such as `--size`, `--quality`, `--out`, or `--filename` exist in Codex.

   Size guidance:
   - Hero / full-bleed 16:9 slot → request a wide landscape image; SVG `preserveAspectRatio="xMidYMid slice"` may crop to 1280×720.
   - Inline card 1:1 → request a square image.
   - Portrait card 3:4 → request a portrait image.

   See `references/image-generator.md` for the full host-specific recipe. If the sanctioned backend fails or is unavailable, keep `images/image_prompts.md`, halt, and report the exact blocker. Do not silently skip slots.

**✅ Checkpoint** — `images/image_prompts.md` exists and every pending slot has its `images/<slot_name>.png` → proceed to Step 6.

---

### Step 5b: SVG 일러스트 (요청한 덱만)

🚧 **GATE**: Step 4 완료. 사용자가 일러스트·삽화를 요청했고 §h 에서 **E** 와 스타일 1개가 확정됐다. 아니면 이 절을 건너뛴다.

`.claude/skills/illustration-mengto/SKILL.md` 를 읽는다. 그리는 규칙은 그 스킬이 정하고, 이 절은 슬라이드에 넣는 방법만 정한다.

1. **실행 환경 확인** — Node, `playwright-core`, Chrome 이 필요하다. 확정한 스타일 폴더에서 예시 1장을 렌더해 본다: `node scripts/render.mjs examples/<아무 예시>.svg <임시>.png` (Windows 는 `CHROME_PATH` 지정). 실패하면 멈추고 빠진 것을 보고한다. 다른 생성기로 대신하지 않는다.
2. **스타일은 덱에 하나** — `design_spec.md` 에 적힌 스타일만 쓴다. 다른 스타일의 STYLE.md 는 읽지 않는다.
3. **장수** — 사용자가 수를 말하지 않으면 덱당 최대 3장. 1장에 2~7분, 토큰 13만~18만이 든다.
4. **슬롯마다 정하는 것** — 장면 한 줄(누가 무엇을 하는가), 크기, 파일 이름 `images/<slot_name>.svg`.
   - 본문 슬라이드: 스팟 삽화 `viewBox="0 0 480 360"`. 글과 나란히 놓는다.
   - 표지·간지: 16:9 삽화 `viewBox="0 0 480 270"` (스킬 색인의 「16:9 삽화」 절). 본문에는 쓰지 않는다.
   - 삽화 안에 문장을 넣지 않는다. 글은 슬라이드가 맡는다.
5. **그리기** — 슬롯당 1장. 일반 sub-agent 를 쓸 수 있으면 슬롯당 1개를 동시에 띄운다. 삽화는 덱 문맥이 필요 없으므로 「메인 에이전트 단독 SVG 생성」 규칙의 예외다(슬라이드 페이지 SVG 는 예외가 아니다). 넘기는 것: 스킬 경로, 스타일 이름, 장면 한 줄, viewBox, 출력 경로, "lint 를 통과시키고 PNG 를 열어 확인한다". sub-agent 가 없으면 직렬로 그린다.
6. **PNG 로 바꾼다** — 스타일 폴더에서
   - 스팟: `node scripts/render.mjs <project_path>/images/<slot_name>.svg <project_path>/images/<slot_name>.png --scale 4` (1920×1440)
   - 16:9: 같은 명령에 `--zoom 0,0,480,270` 을 더한다 (1920×1080)
   - PNG 를 Read 로 열어 깨진 곳이 없는지 본다. SVG 원본은 `images/` 에 남긴다.
7. **슬라이드에는 PNG 를 넣는다** — `<image href="../images/<slot_name>.png" x=".." y=".." width=".." height=".." preserveAspectRatio="xMidYMid meet"/>`. 상자 비율은 그림과 같게 한다(4:3 또는 16:9). 삽화 SVG 를 페이지 SVG 안에 풀어 넣지 않는다 — 삽화는 `clipPath`·`pattern`·`mask`·`filter`·`matrix()` 를 쓰고 변환기는 이를 도형으로 바꾸지 못한다. PPTX 안에서 삽화는 그림 1개다.
8. **색은 고치지 않는다** — 삽화는 스타일의 팔레트를 그대로 쓴다. 테마 액센트로 hex 를 바꾸지 않는다(스타일 규칙과 lint 가 깨진다). 테마와의 어울림은 §h 의 스타일 추천으로 맞춘다. PNG 는 `--strict-theme` 색 검사 대상이 아니다.

**✅ Checkpoint** — 슬롯마다 `images/<slot_name>.svg` 와 `images/<slot_name>.png` 가 있고 PNG 를 눈으로 확인했다 → Step 6.

---

### Step 6: Executor Phase

🚧 **GATE**: Step 4 (and Step 5 if triggered) complete; Step 4.5 quality floor verified; all prerequisite deliverables are ready.

Read the single executor role definition:
```
Read references/executor.md
```

> The active theme is a single visual language — there is only one executor.

**Plan-Consuming mode reminder** — if `slide_plan.json` exists at `<project_path>/slide_plan.json`, Executor MUST treat it as the per-slide source of truth: each slide's `recommended_layout_family`, `chart_strategy`, `content_blocks[]`, and `evidence_to_use` drive page construction. `design_spec.md` §IX is the formatted transcription; `slide_plan.json` is the SSOT. If the two disagree (e.g., user hand-edited only one), trust `slide_plan.json` and surface the inconsistency to the user before continuing. In Standalone mode (no plan), `design_spec.md` §IX is itself the SSOT.

**Design Parameter Confirmation (Mandatory)**: Before generating the first SVG, the Executor MUST review and output key design parameters from the Design Specification (canvas 1280×720 — permanently locked — plus the active theme's accent, font chain, and body baseline; the rendered values live in `executor.md` §2 / `design-system.md`) to ensure active-theme lock adherence. See `executor.md` §2 for the exact confirmation block.

> ⚠️ **Main-agent only rule**: SVG generation in Step 6 MUST remain with the current main agent because page design depends on full upstream context (source content, design spec, template mapping, image decisions, and cross-page consistency). Do NOT delegate any slide SVG generation to general sub-agents. The one exception is the opt-in parallel path below: a `fork` sub-agent inherits this whole context.
> ⚠️ **Generation rhythm rule**: After confirming the global design parameters, the Executor MUST generate pages sequentially, one page at a time, while staying in the same continuous main-agent context. Do NOT split Step 6 into grouped page batches such as 5 pages per batch. On the opt-in parallel path below: two anchors in order, then one page per fork — never several pages per fork.

**Visual Construction Phase**:
- Generate SVG pages sequentially, one page at a time, in one continuous pass → `<project_path>/svg_output/` — or, when the user asked for it, by the parallel path below.

**Parallel authoring (opt-in: only when the user's request asks for it — `병렬로`, `parallel` — your Agent tool offers `subagent_type: "fork"`, and the deck has 6+ pages)**: without that request, stay on the sequential path. A fork inherits this whole context — references, `slide_plan.json`, `design_spec.md`, the layout shells and the anchor pages you wrote — so the main-agent rule's context reason does not apply to it. Never hand a page to any other sub-agent type. Every fork carries this context. In the 2026-11-19 benchmark (12–16-page decks) the path cut page authoring by 42–54% but the whole run by only 15–19%, at about 1.4× the tokens, and forks that cannot see each other's pages placed a recurring block differently from page to page. Hosts without `fork` (Codex, claude.ai) use the sequential path even when asked.
1. **Anchors (you, in order)**: write the cover and one representative body page — the first page that carries the standard title bar. Run the page check on both and fix them as on the sequential path.
2. **Fan-out**: start one fork per remaining page — all of them in one message, up to 16. A fork's time is its own page's thinking and writing, so starting them together shortens the fan-out to about the slowest page. Past 16 pages, start the next page whenever a fork reports; if your host returns only after every fork in the message has finished, send the rest as the next wave. If several pages share a recurring block (a name row, a legend), add its place to each fork prompt so the pages agree. Fork prompt (fill the brackets; keep it this short):
   > Fork for page <NN> only. Write `svg_output/<NN>_<name>.svg` from `slide_plan.json` slide <NN> (plan mode) or `design_spec.md` §IX page <NN> (Standalone), with the anchor pages' chrome — the title bar, plus any chrome the user asked for — and grid. Nothing else: no number pill, section label, `.gm` line, page number or source line. Compose this page's own visual from its plan entry (layout family, content blocks); do not copy an anchor's composition. Write the title in the anchors' voice, speaking to the audience; add a bottom conclusion only if the page needs one. Follow every Step 6 rule you already hold. Then run `.claude/skills/slide/scripts/_py.sh .claude/skills/slide/scripts/svg_quality_checker.py <project_path>/svg_output/<file> --all-warnings` and fix every error and every safe-area / text-overlap / text-crossed-by-a-stroke WARN; then render the page once (`.claude/skills/slide/scripts/_py.sh .claude/skills/slide/scripts/render_page.py <project_path>/svg_output/<file>`), Read the PNG and fix visible defects. Change no other project file — no plan, spec, notes or other page (scratch files go outside the project); if the page needs a plan change, stop and report it. Reply with the file name and the checker summary.
3. **Merge (you)**: when every page exists, run the deck sweep below — its `chrome:` lines flag a page that drifted from the anchors' headline or title bar, its primitive-diversity line flags lazy repetition, and its B-* checks — and fix what they report. Finish yourself any page whose fork failed, stopped for a plan change, or left an error. Then write the speaker notes (Logic Construction Phase).

**Logic Construction Phase**:
- Generate speaker notes → `<project_path>/notes/total.md` — after the deck sweep below, so the notes follow the polished page text.

**Deck sweep (before Step 7)** — run the checker once on the whole directory; it adds deck-level checks a single page cannot show:
```bash
${SKILL_DIR}/scripts/_py.sh ${SKILL_DIR}/scripts/svg_quality_checker.py <project_path>/svg_output --all-warnings
```
Fix every error, then settle every `[WARN] deck:` line. A `terms:` line names one term written several ways across pages — spacing (`DS부문` / `DS 부문`), source labels (`출처:` / `자료:`), or percentage-point notation (`%p` / `pp`): pick one form and apply it deck-wide.

Then run the B-* checks (the Step 4.5 quality floor, measured on the SVGs). A page's role comes from `slide_plan.json` `page_family` (plan mode) or, without a plan, from a role word in its file name — `cover` / `chapter` / `section` / `ending` / `closing` / `appendix` or `표지` / `간지` / `챕터` / `섹션` / `마무리` / `엔딩` / `감사` / `부록` (`01_표지.svg`, `04_간지_시장_구조.svg`). Content pages need the density floor and get the chrome and text check; the others do not.

**B-density (both modes):**
```bash
${SKILL_DIR}/scripts/_py.sh - "<project_path>" "${SKILL_DIR}/scripts" <<'PY'
import sys
from pathlib import Path
sys.path.insert(0, sys.argv[2])
import verify_deck
fails = verify_deck.density_failures(Path(sys.argv[1]).resolve())
print('B-density FAIL:', fails) if fails else print('B-density: PASS')
PY
```

A content page with fewer than 30 SVG elements fails. It counts elements, not lines, so markup style does not change the verdict. The count is a floor that flags a thin page, not a target. A FAIL means the page is missing its dominant visual or supporting context — add that block; do not split elements or pad markup to raise the count.

**B-chrome (both modes):**
```bash
${SKILL_DIR}/scripts/_py.sh - "<project_path>" "${SKILL_DIR}/scripts" <<'PY'
import sys
from pathlib import Path
sys.path.insert(0, sys.argv[2])
import verify_deck
warnings = verify_deck.chrome_warnings(Path(sys.argv[1]).resolve())
print("\n".join(warnings) or "B-chrome: PASS")
PY
```

A `chrome:` line names a section label, `.gm`-style line or page number left on a content page — delete it unless the user asked for it. A `text:` line names a content page over 250 characters (spaces excluded) — cut it to the core.

**B-r2-simple + B-family-diversity-simple (Standalone mode hardening — plan 부재 시에도 활성):**
```bash
${SKILL_DIR}/scripts/_py.sh - "<project_path>" "${SKILL_DIR}/scripts" <<'PY'
import re,glob,json,sys
from pathlib import Path
sys.path.insert(0, sys.argv[2])
import verify_deck
project = Path(sys.argv[1] if len(sys.argv)>1 else '.').resolve()
plan_files = list(project.glob('slide_plan.json'))
if plan_files:
    print('B-r2-simple: SKIP (plan-mode 활성)')
    print('B-family-diversity-simple: SKIP (plan-mode 활성)')
else:
    svgs = sorted(project.glob('svg_output/*.svg'))
    # B-r2-simple: chart/dense visual 가진 SVG 옆에 takeaway 텍스트 (≥30자 텍스트 노드) 있어야 함
    r2_fails = []
    for f in svgs:
        txt = f.read_text(encoding='utf-8')
        has_visual = bool(re.search(r'<polyline|<line[^>]*data-(role|series)|<g[^>]*chart|<text[^>]*tbl-', txt))
        text_nodes = re.findall(r'<text[^>]*>([^<]+)</text>', txt)
        has_takeaway = any(len(t.strip()) >= 30 for t in text_nodes)
        if has_visual and not has_takeaway:
            r2_fails.append(f'{f.name}: visual but no takeaway text (≥30 chars)')
    print('B-r2-simple FAIL:', r2_fails) if r2_fails else print('B-r2-simple: PASS')
    # B-family-diversity-simple: ≥6 SVG 데크는 distinct filename slug ≥ 3
    if len(svgs) >= 6:
        slugs = set()
        for f in svgs:
            m = re.match(r'\d+[-_]([^\W\d_]+)', f.stem)
            if m: slugs.add(m.group(1))
        if len(slugs) < 3:
            print(f'B-family-diversity-simple FAIL: only {len(slugs)} distinct SVG slugs in {len(svgs)} files — possible lazy repetition')
        else:
            print(f'B-family-diversity-simple: PASS ({len(slugs)} distinct slugs)')
    else:
        print('B-family-diversity-simple: SKIP (< 6 slides)')
PY
```

**B-plan-count + B-plan-fidelity (plan-consuming mode only; auto-SKIPs in Standalone):**
```bash
${SKILL_DIR}/scripts/_py.sh - "<project_path>" <<'PY'
import re,glob,json,sys
from pathlib import Path
project = Path(sys.argv[1] if len(sys.argv)>1 else '.').resolve()
plan_files = list(project.glob('slide_plan.json'))
if not plan_files:
    print('B-plan-count: SKIP (standalone mode)')
    print('B-plan-fidelity: SKIP (standalone mode)')
else:
    data = json.loads(plan_files[0].read_text())
    plan_slides = data.get('slides', [])
    svg_files = sorted(project.glob('svg_output/*.svg'))
    # B-plan-count: 슬라이드 수 일치
    if len(plan_slides) != len(svg_files):
        print(f'B-plan-count FAIL: plan={len(plan_slides)} vs SVG={len(svg_files)}')
    else:
        print(f'B-plan-count: PASS ({len(plan_slides)})')
    # B-plan-fidelity: 슬라이드별 core_message 키워드가 SVG <text> 안에 존재 (heuristic)
    fails = []
    stopwords = {'있다','없다','한다','하는','되는','된다','대한','위한','수','것','이','그','저','등','및','또는',
                 'that','this','with','from','have','will','they','your','their','about'}
    for s in plan_slides:
        n = s.get('slide_number')
        matching = [f for f in svg_files if re.search(rf'(^|[^0-9])0*{n}([^0-9]|$)', f.stem)]
        if not matching:
            fails.append(f'slide #{n}: no matching SVG'); continue
        svg = matching[0].read_text()
        # Extract <text> content for keyword check
        text_content = ' '.join(re.findall(r'<text[^>]*>(.*?)</text>', svg, re.DOTALL))
        core = s.get('core_message', '')
        keywords = set(re.findall(r'[가-힣]{2,}|[A-Za-z]{4,}', core)) - stopwords
        if not keywords:
            continue
        if not any(k in text_content for k in keywords):
            fails.append(f'slide #{n}: core_message keywords {sorted(keywords)[:5]} NOT in SVG text')
    print('B-plan-fidelity FAIL:', fails) if fails else print('B-plan-fidelity: PASS')
PY
```

On a plan deck, check each page's numbers against its `figures[]` (verify_deck repeats this as a WARN):
```bash
${SKILL_DIR}/scripts/_py.sh - "<project_path>" "${SKILL_DIR}/scripts" <<'PY'
import sys
from pathlib import Path
sys.path.insert(0, sys.argv[2])
import verify_deck
warnings = verify_deck.figure_warnings(Path(sys.argv[1]).resolve())
print("\n".join(warnings) or "B-figures: PASS")
PY
```
Fix each line: add the missing figure to the plan (kind + basis) or drop the number; add the missing `계산` / `전망` / `가정` / `보강` tag next to the number; replace an internal path or plan id with a readable source in the speaker notes. Years, dates, counters (`4분기`, `3단계`), identifiers (`HBM4`, `1Q25`), axis ticks and the page number are not figures.

Then read the deck's message line — one `NN | title | conclusion` row per page:
```bash
${SKILL_DIR}/scripts/_py.sh ${SKILL_DIR}/scripts/svg_quality_checker.py <project_path>/svg_output --outline
```
Read it once as the audience would and fix, one row per issue: two pages making the same point, a missing link between neighbours, an order that breaks the argument, a bottom conclusion that restates its title.

Last, polish the copy with the number guard:
```bash
${SKILL_DIR}/scripts/_py.sh ${SKILL_DIR}/scripts/svg_copy.py extract <project_path> -o <project_path>/copy_lines.json
```
Read every line and write an edits file — a JSON list of `{"page": "07", "old": "<exact line>", "new": "<line>"}` — only for lines that read better after the edit: concise, natural Korean, one term and one sentence ending style deck-wide, the active theme's voice (`anti-slop-theme.md`). Leave numbers, units and Latin words as they are. Then apply it:
```bash
${SKILL_DIR}/scripts/_py.sh ${SKILL_DIR}/scripts/svg_copy.py apply <project_path> <edits.json>
```
The script refuses an edit that changes a number, a number+unit pair or a Latin word, or whose old line is not exactly one text node on its page (a line split over styled runs is edited by hand), and lists each refusal. It writes `<project_path>/copy_polish.json`. Re-run the page check on every page it changed.

**✅ Checkpoint** — all SVGs are in `svg_output/`, the deck sweep is settled, and `notes/total.md` is written → proceed directly to Step 7 post-processing.

