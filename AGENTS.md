# AGENTS.md — Repository Engineering Contract

## UI/UX Doctrine

For any UI, CSS, HTML, component, layout, or copy change, read and follow [`docs/ui-ux-doctrine.md`](docs/ui-ux-doctrine.md) (`G1–G10` always-on core).

- **Precedence:** `P0` WCAG 2.2 AA & safety gates > `P1` system tokens & logical CSS > `P2` perceptual/motor laws > `P3` cognitive laws > `P4` component/flow defaults > `P5` aesthetic preference.
- **Canonical standards:** stagger sequences `<= 500ms` · loading cues `0–100ms` instant / `100–400ms` no flashing spinner / `400ms–3s` skeleton or spinner / `> 3s` determinate progress · icons `icon-[category]-[name]-[variant]`.
- **Hard gates:** `>= 4.5:1` body / `>= 3:1` large & UI contrast, non-color-only state, `:focus-visible` ring (`>= 3:1`), global `prefers-reduced-motion: reduce`, `>= 44×44px` touch / `>= 24×24px` pointer targets, `45–75ch` prose measure, explicit `<label>` + `aria-describedby` + on-blur inline validation, logical CSS (`inline-start`/`inline-end`), exhaustive finite UI states.
- **Task modules & evals:** load on demand from `tuannx/designer-skills` (`doctrine/foundations.md`, `doctrine/state-and-flows.md`, `doctrine/native-and-laws.md`, `doctrine/review-and-qa.md`, `doctrine/EVALS.md`).
