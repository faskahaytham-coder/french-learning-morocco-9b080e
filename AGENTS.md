# AGENTS.md

## Architecture
- Static single-page site: everything lives in `index.html` (markup, Tailwind config, styles, data and logic).
- No build step. `netlify.toml` publishes the repo root (`publish = "."`).
- Tabs (Accueil, Niveaux & Leçons, Examens & Contrôles, Quiz /20) are `<section class="tab-section">` blocks toggled by `switchTab()`.

## Data
- `LEVELS`, `LESSONS`, `EXAMS`, `QUIZ_BANK` constants inside the main `<script>` hold all content. Add content by appending objects with the same shape.
- Lesson completion is stored per-browser in `localStorage` under `ff_maroc_completed`. There is no backend.

## Conventions
- Content is in French; keep UI copy in French.
- Tailwind via CDN with custom `royal` and `emerald` palettes defined in the inline `tailwind.config`.
- Content strings may contain trusted HTML (rendered via `innerHTML`); user input (search) is escaped before rendering.
