# UI/UX Engineering Doctrine (Agent Core)

> **Synced from:** [`tuannx/designer-skills/DOCTRINE.md`](https://github.com/tuannx/designer-skills/blob/main/DOCTRINE.md) (commit `f608fc0`).

> **Purpose:** Machine-actionable, conflict-free UI/UX rules distilled from `tuannx/designer-skills` ([`doctrine-audit/scores.json`](https://github.com/tuannx/designer-skills/blob/main/doctrine-audit/scores.json)). Load this file as the **always-on core** for any UI generation, refactor, or review task. Load task-scoped modules under `https://github.com/tuannx/designer-skills/blob/main/doctrine/` only when the task touches that surface.
>
> **Source basis:** 7 `T0` skills (`critique-color`, `critique-typography`, `motion-system`, `critique-affordance`, `doherty-threshold`, `localization-design`, `readable-measure`) + 3 promoted `T1`/`T2` skills (`fitts-law`, `form-design`, `accessibility-audit` enriched with WCAG 2.2 AA criteria).

---

## 0. Precedence & Conflict Resolution

When two rules compete, apply the higher-priority tier unconditionally:

1. **P0 — Hard Safety & Accessibility Gates** (WCAG 2.2 AA contrast, target size, keyboard/focus, reduced motion, non-color-only meaning, state integrity)
2. **P1 — System Tokens & Localization Mechanics** (design tokens, logical CSS properties, RTL readiness, type/spacing/motion token scales)
3. **P2 — Perceptual & Motor Laws** (Fitts, Doherty, proximity, common region, figure-ground, similarity, continuity, closure)
4. **P3 — Cognitive & Interaction Laws** (Hick, Miller, Jakob, Tesler, serial position, Zeigarnik, Peak-End)
5. **P4 — Component & Flow Defaults** (forms, search, navigation, loading, error handling, native platform conventions)
6. **P5 — Aesthetic Preference** (brand mood, visual style, decorative flair — **never** overrides P0–P4)

### Canonical Constants (Reconciled Across Upstream Conflicts)

| Conflict | Upstream Divergence | Doctrine Standard (Single Source of Truth) |
| --- | --- | --- |
| Stagger sequence cap | `motion-system`: `500ms` vs `animation-principles`: `700ms` | **`<= 500ms`** total stagger sequence (`30–50ms` per step); single interactive UI transition `<= 400ms` |
| Loading indicator start | `doherty-threshold`: *"never under 400ms"* vs `loading-states`: `100ms–1s` skeleton | **`0–100ms`**: instant feedback, no loader · **`100–400ms`**: subtle pending cue only if avoiding flicker (no full spinner flash) · **`400ms–3s`**: skeleton/spinner · **`> 3s`**: determinate progress + status; **`> 10s`**: ETA/background + cancel |
| Icon naming pattern | `naming-convention`: `icon-[name]-[size]` vs `icon-system`: `icon-[category]-[name]-[variant]` | **`icon-[category]-[name]-[variant]`** (categories: `action`, `navigation`, `content`, `communication`, `social`, `status`, `file`, `device`) |

---

## 1. Core `MUST` Gate Suites (Always-On)

Every UI change must satisfy G1–G10. Each rule has a stable ID so agents and reviews can cite exact violations.

### G1 · Color & Contrast (`critique-color` + `color-system` + `dark-mode-design`)

- **G1.1 `MUST`** Body text contrast `>= 4.5:1` against its effective background (`>= 7:1` when AAA is required).
- **G1.2 `MUST`** Large text (`>= 18px` regular, `>= 14px` bold) contrast `>= 3:1`.
- **G1.3 `MUST`** Interactive UI components, control borders, focus rings, and graphical cues contrast `>= 3:1` against adjacent surfaces.
- **G1.4 `MUST`** Never use color as the sole indicator of state (error, success, warning, active, required, chart series). Always pair with an icon, label, shape, underline, or pattern.
- **G1.5 `MUST`** Reference semantic/system color tokens, never one-off raw hex values inside components. Keep interactive colors visually distinct from non-interactive colors.
- **G1.6 `MUST`** In dark mode: do not blindly invert light colors. Use elevated dark surfaces (lighter shades per elevation tier, e.g., `#121212` base → lighter Surface 1/2/3), desaturate bright brand colors `10–20%`, use off-white body text (e.g., `#E0E0E0` rather than pure `#FFFFFF`), respect `prefers-color-scheme`, and provide a manual override where mode switching is offered.
- **G1.7 `MUST`** Survive common color vision deficiencies (deuteranopia, protanopia) and Windows High Contrast / `forced-colors` mode. Never allow placeholder text (e.g., low-opacity gray) to become unreadable.

### G2 · Typography & Readable Measure (`critique-typography` + `readable-measure` + `typography-scale`)

- **G2.1 `MUST`** Use only defined type-scale tokens (`>= 1.25×` step ratio across hierarchy levels). No arbitrary `1–2px` scale drift or hardcoded `font-size` values.
- **G2.2 `MUST`** Enforce minimum body font size: `>= 16px` (`1rem`) on desktop and reading views; never below `14px` on compact mobile UI. For Arabic/Hebrew scripts, use `>= 16px`.
- **G2.3 `MUST`** Match `line-height` to role: headings `1.1–1.3`, body `1.4–1.6` (long-form up to `1.75`). Never apply body line-height to display text or tight heading line-height to paragraphs.
- **G2.4 `MUST`** Constrain prose/body line length to **`45–75` characters per line** (ideal `66`; apply `max-width: 65ch` on reading containers). Context targets: docs/articles `55–70`, UI body `45–65`, captions/helpers `40–60`, callouts `30–45`. Set `max-width` on text containers independently on tablet/desktop and per column in multi-column layouts.
- **G2.5 `MUST`** Restrict regular active font sizes (`4–5`) and active weight levels per screen (avoid `> 2` competing bold/weight treatments that dilute contrast). Apply intentional tracking (`-0.02em` large headings, `0` body, `+0.05em` uppercase captions).
- **G2.6 `MUST`** Keep alignment and semantic styles consistent (all card titles identical, all form labels identical). Avoid randomly mixing centered headings over left-aligned body copy.

### G3 · Motion & Reduced Motion (`motion-system` + `animation-principles`)

- **G3.1 `MUST`** Define and use a small named token set (`4–6` durations + semantic easing curves) as CSS custom properties:
  - Durations: `50ms` (`instant`: toggle/tick) · `100ms` (`fast`: tooltip/chip) · `200ms` (`normal`: dropdown/focus) · `300ms` (`moderate`: modal/panel) · `400ms` (`slow`: page transition) · `600ms` (`deliberate`: high-emphasis reveal).
  - Easings: `ease-standard: cubic-bezier(0.2, 0, 0, 1)` · `ease-decelerate: cubic-bezier(0, 0, 0.2, 1)` (enter) · `ease-accelerate: cubic-bezier(0.3, 0, 1, 0.3)` (exit) · `ease-spring: cubic-bezier(0.34, 1.56, 0.64, 1)` (tactile) · `ease-linear: linear` (loops/progress/shimmer only).
- **G3.2 `MUST`** Handle `@media (prefers-reduced-motion: reduce)` globally at `:root` (not ad hoc per component): override motion duration tokens to `0ms` or `1ms`, disable slide/scale/rotate, substitute instant change or simple opacity fade, and **preserve** essential state indicators (spinners, progress bars).
- **G3.3 `MUST`** Choreograph grouped elements with `30–50ms` stagger, leading with the most important element, consistent entry/exit direction, and **`<= 500ms` total sequence duration**.
- **G3.4 `MUST`** Keep animations interruptible and animate compositor-friendly properties (`transform`, `opacity`) rather than layout-thrashing properties. Never animate without communicating a state change or relationship.

### G4 · Affordance & Interactive States (`critique-affordance`)

- **G4.1 `MUST`** Every interactive control must look clearly distinct from static content via color, shape, underline, or elevation. Eliminate both false affordances (static items looking clickable) and missing affordances (clickable items looking static).
- **G4.2 `MUST`** Render visually distinct states for `default`, `hover`, `active`, `focus`, `disabled`, and `selected` (plus `loading`/`error` where applicable). Disabled states must not rely on color fade alone.
- **G4.3 `MUST`** Never suppress focus rings (`outline: none`) without a high-contrast (`>= 3:1`) replacement `:focus-visible` indicator.
- **G4.4 `MUST`** Exactly **one dominant primary CTA** per view (filled/solid primary style). Secondary actions use outline/ghost/text variants; destructive actions are visually separated from constructive ones. Labels must be specific verbs (`Save changes`, not `OK` or `Submit`).
- **G4.5 `MUST`** Never hide essential actions (edit, delete, share) solely behind hover or tooltips that touch/keyboard users cannot discover. Every empty state must be actionable and show the next step.

### G5 · Target Size, Spacing & Reach (`fitts-law` — Promoted + WCAG 2.5.8)

- **G5.1 `MUST`** Minimum interactive hit area (measured by clickable box, not glyph size):
  - Touch interfaces: **`>= 44×44pt`** (iOS HIG) / **`>= 48×48dp`** (Material Design) / **`>= 44×44px`** (mobile web).
  - Pointer interfaces: **`>= 24×24px`** floor (WCAG 2.2 SC 2.5.8 AA), larger for frequent/primary actions.
- **G5.2 `MUST`** Expand undersized icons (e.g., `16px` or `20px` icon) via padding or pseudo-element hit box rather than distorting visual icon size.
- **G5.3 `MUST`** Adjacent small targets (`< 44px` on touch, or near the `24px` pointer floor) must maintain clear non-overlapping spacing (`>= 8px` target gap) so undersized hit boxes never clip neighboring controls (WCAG 2.5.8 spacing exception supplement).
- **G5.4 `MUST`** Place related actions adjacent to the content they affect; place primary mobile navigation/actions inside bottom thumb reach; keep destructive actions smaller and separated from primary confirm buttons to prevent mis-taps.
- **G5.5 `SHOULD`** Exploit screen edges and corners as infinite targets for persistent desktop chrome. Never apply Fitts's Law in isolation to create bloated CTAs that break hierarchy.

### G6 · Perceived Response & Loading Timing (`doherty-threshold` + `loading-states` — Reconciled)

- **G6.1 `MUST`** Keep direct interactions (toggles, tabs, switches, dropdowns) and view transitions under **`400ms`** perceived latency.
- **G6.2 `MUST`** Render visual press/active feedback within **`100ms`** of user input, regardless of backend completion time. Show initial autocomplete suggestions within **`300ms`**.
- **G6.3 `MUST`** Match feedback to the wait duration (canonical reconciled tiers):
  - **`0–100ms`**: instant result — **no** spinner/skeleton.
  - **`100–400ms`**: suppress jarring spinner flashes; allow only subtle pending cue (e.g., opacity change or delayed indicator reveal).
  - **`400ms–3s`**: skeleton matching real content layout (preferred) or unobtrusive indeterminate spinner.
  - **`3s–10s`**: determinate progress indicator/bar (or clear step status if indeterminate).
  - **`> 10s`**: detailed progress, time estimate, cancel/back control, and background option where feasible.
- **G6.4 `MUST`** Never show a blank screen while loading. Prevent cumulative layout shifts when content arrives, preserve scroll position on refresh, avoid competing loaders in the same region, and roll back optimistic UI cleanly if the request fails.

### G7 · Forms, Input & Validation (`form-design` — Promoted + WCAG 3.3.x Supplement)

- **G7.1 `MUST`** Default to a **single-column** layout with **top-aligned persistent labels** in sentence case (never ALL CAPS). **Never** use placeholder text as the only label.
- **G7.2 `MUST`** Match input type and width to data: `<= 5` mutually exclusive options → visible radio buttons; `6+` options → select/combobox; structured dates → date picker or segmented inputs (never raw freeform text); passwords → show/hide toggle; phone/card → formatted/masked input with appropriate `autocomplete` (WCAG 1.3.5 supplement).
- **G7.3 `MUST`** Mark **optional** fields when most fields are required (or vice versa consistently). Always display character counters when limits exist, not only near the limit.
- **G7.4 `MUST`** Validate inline **on blur** (not on every keystroke). Place field errors directly below the field explaining **what went wrong + how to fix it** (e.g., *"Email address must include @"*, not *"Invalid email"*). Preserve all user input on failure.
- **G7.5 `MUST`** Wire accessibility explicitly: `<label for>` (or `aria-label`), `aria-describedby` linking helpers/errors, logical focus order matching visual order, keyboard-focusable top error summary on multi-error submit linking to each field, and non-color-only required/error markers (WCAG 3.3.1 / 3.3.3 / 3.3.4 supplement).
- **G7.6 `MUST`** Multi-step forms show meaningful step progress, preserve data on back navigation, auto-save long drafts, confirm before discarding partial input, and add a review step for high-stakes actions (payments, legal, medical).

### G8 · Localization, Text Expansion & RTL (`localization-design`)

- **G8.1 `MUST`** Use CSS **logical properties** (`margin-inline-start`, `padding-block-end`, `inset-inline-start`, `border-inline-start`, `text-align: start`) instead of physical `left`/`right` properties. Name spacing/layout tokens semantically (`start`/`end`), never directionally (`left`/`right`).
- **G8.2 `MUST`** Never fix container widths/heights to English string lengths. Use `min-width` and flexible wrapping; verify navigation and button layouts at **`130%` text length** (proxies: German `+20–35%`, French `+15–25%`, Finnish `+30–40%`). Truncate only as a last resort with full text accessible via expand/tooltip.
- **G8.3 `MUST`** Under `dir="rtl"`: flip content flow, sidebars/nav, and directional icons (arrows, chevrons, back). **Do not** mirror logos, brand marks, clocks, numerals, math notation, or generic photos.
- **G8.4 `MUST`** Format dates, times, numbers, and currencies via locale-aware APIs (`Intl.DateTimeFormat`, `Intl.NumberFormat`). Never hardcode `MM/DD/YYYY` or currency symbol placement.
- **G8.5 `MUST`** Use genuine font weights (never fake-bold/fake-italic) and fallback stacks for non-Latin scripts (Arabic/Hebrew `>= 16px`, CJK line-height/measure adjusted, Indic ligatures verified). Avoid culturally loaded hand gestures or un-localized civic icons.

### G9 · WCAG 2.2 AA Verification Gate (`accessibility-audit` — Enriched)

*(Supplemented with exact WCAG 2.2 AA criteria because upstream `accessibility-audit/SKILL.md` lacked numeric thresholds.)*

- **G9.1 `MUST` Perceivable:** Text alternatives for non-text content (`SC 1.1.1`), captions/transcripts (`SC 1.2.2`), semantic HTML landmarks/headings (`SC 1.3.1`), contrast `4.5:1` / `3:1` (`SC 1.4.3`, `SC 1.4.11`), non-color-only meaning (`SC 1.4.1`), clean reflow at **`320px` CSS width / `400%` zoom** with no horizontal scrolling (`SC 1.4.10`), and **`200%` text resize** without clipping (`SC 1.4.4`).
- **G9.2 `MUST` Operable:** Full keyboard operability with zero keyboard traps (`SC 2.1.1`, `SC 2.1.2`), skip-navigation link (`SC 2.4.1`), logical focus order (`SC 2.4.3`), visible high-contrast focus not obscured by sticky chrome (`SC 2.4.7`, `SC 2.4.11`), single-pointer alternatives to drag/multipoint gestures (`SC 2.5.1`, `SC 2.5.7`), target size `>= 24×24px` pointer / `>= 44×44px` touch (`SC 2.5.8`), and no flashing `> 3/s` (`SC 2.3.1`).
- **G9.3 `MUST` Understandable:** Declared `<html lang>` (`SC 3.1.1`), predictable focus/input behavior (`SC 3.2.1`, `SC 3.2.2`), identified errors with fix suggestions (`SC 3.3.1`, `SC 3.3.3`), and confirmation/undo/reversible steps for legal/financial/destructive actions (`SC 3.3.4`).
- **G9.4 `MUST` Robust:** Native HTML controls before custom ARIA; valid roles/states/names (`SC 4.1.2`); live status announcements via `role="status"` / `aria-live` without stealing focus (`SC 4.1.3`).
- **G9.5 `MUST`** Audit both static and interactive states (focus, hover, error, modal/drawer open, empty, loading). Record every issue with: `location`, `WCAG SC`, `severity`, `impact`, `remediation`, and `code fix`.

### G10 · State Integrity & Recovery (`state-machine` + `error-handling-ux` Key Invariants)

- **G10.1 `MUST`** Model multi-state UI as explicit finite states (`idle | loading | success | error`, etc.) — **impossible states must be unrepresentable** (never `loading` AND `error` simultaneously).
- **G10.2 `MUST`** Every state must have a defined exit transition (no dead ends). Every error path provides recovery (retry, undo, back, or alternative path) and preserves user input.
- **G10.3 `MUST`** Error messages follow **`What happened` + `Why` (if helpful) + `What to do next`** in blame-free human language. Never ship vague messages (*"Something went wrong"*, raw stack traces, or bare error codes).

---

## 2. Conditional Doctrine Modules (Load On Demand)

Load only the module matching your task to keep agent context lean:

| Task / Trigger | Load Module | Included Skills |
| --- | --- | --- |
| Building/updating palettes, dark mode, type/spacing/grid/icon tokens, naming | [`./doctrine/foundations.md`](https://github.com/tuannx/designer-skills/blob/main/doctrine/foundations.md) | `color-system`, `dark-mode-design`, `typography-scale`, `spacing-system`, `layout-grid`, `icon-system`, `design-token`, `naming-convention`, `theming-system` |
| Forms, async flows, errors, feedback, nav, search, IA | [`./doctrine/state-and-flows.md`](https://github.com/tuannx/designer-skills/blob/main/doctrine/state-and-flows.md) | `state-machine`, `loading-states`, `error-handling-ux`, `feedback-patterns`, `navigation-patterns`, `search-ux`, `information-architecture`, `ux-writing` |
| Native mobile (iOS/Android), layout composition, Gestalt & hierarchy | [`./doctrine/native-and-laws.md`](https://github.com/tuannx/designer-skills/blob/main/doctrine/native-and-laws.md) | `platform-conventions`, 6 Gestalt laws, `visual-hierarchy`, `von-restorff-effect`, `hicks-law`, `millers-law`, `jakobs-law`, `teslers-law`, `serial-position-effect`, `zeigarnik-effect` |
| PR review, pre-ship QA, heuristic audit, token/debt audit, handoff | [`./doctrine/review-and-qa.md`](https://github.com/tuannx/designer-skills/blob/main/doctrine/review-and-qa.md) | `design-qa-checklist`, `heuristic-evaluation`, `design-debt-audit`, `design-token-audit`, `critique-visual-hierarchy`, `critique-composition`, `critique-information-density`, `handoff-spec` |
| Evaluating agent compliance against adversarial trap cases | [`./doctrine/EVALS.md`](https://github.com/tuannx/designer-skills/blob/main/doctrine/EVALS.md) | 12 trap cases (`Must contain` / `Must not`) covering G1–G10 & canonical conflicts |

---

## 3. Unified Verification Output Schema

When reviewing, auditing, or critiquing any UI screen/component/diff, output one ranked report using this schema (reconciles `visual-critique` `pass/minor/major` with `heuristic-evaluation` `0–4` and `accessibility-audit` severity tiers):

| Gate Rating | Heuristic Severity | Accessibility Tier | Release Action |
| --- | :---: | --- | --- |
| `blocker` | `4` (Catastrophe) | `Critical` | **Block ship** — fix before merge |
| `major issue` | `3` (Major) | `Major` | **Fix now** — severe usability/WCAG failure |
| `minor issue` | `1–2` (Cosmetic/Minor) | `Minor` | **Fix or track** — friction/consistency issue |
| `pass` | `0` (No issue) | `Enhancement` (opt) | No defect found |

For every finding, emit:
1. **Observation** — neutral, factual state (selector, token, measured ratio/px/ms, or screenshot region)
2. **Violation & Rule ID** — exact rule (`G1.1`, `SC 1.4.3`, etc.) and why it breaks user tasks
3. **Fix** — concrete code/token/copy change with target value (e.g., `color: var(--text-secondary)` achieving `5.2:1`, `min-height: 44px`)

---

## 4. Universal "Never Do" Checklist

- Never remove focus outlines (`outline: none`) without a `>= 3:1` `:focus-visible` ring.
- Never convey state, validation, active nav, or chart series through color alone.
- Never use placeholder text as a field's only label, or validate forms aggressively on every keystroke.
- Never hide row/card actions solely behind hover states on screens reachable by touch or keyboard.
- Never emit raw hardcoded hex/font-size/spacing values when a semantic token exists.
- Never use physical `margin-left` / `padding-right` / `text-align: left` in reusable UI components.
- Never ship a blank loading screen, a flashing spinner for `< 400ms` actions, or an error that wipes user input.
- Never nest containers beyond two levels when proximity/whitespace can carry grouping (`law-of-common-region`).
- Never leave placeholder copy (`lorem ipsum`) or un-localized date strings in production UI.
- Never ship more than one visually dominant primary filled CTA competing in the same viewport/section.
- Never treat an automated a11y pass (`~30–40%` coverage) as full WCAG compliance — always inspect keyboard flow, focus visibility, zoom/reflow, and states.

---

## 5. Out of Scope for Runtime Coding Doctrine

Skills ranked `T3`–`T4` in [`doctrine-audit/scores.json`](https://github.com/tuannx/designer-skills/blob/main/doctrine-audit/scores.json) (workshops, sprints, stakeholder maps, career case studies, presentation decks, diary study logistics, north-star vision) are intentionally excluded from runtime agent rules. Keep them as human-in-the-loop reference playbooks inside the plugin folders when facilitating discovery or org alignment.
