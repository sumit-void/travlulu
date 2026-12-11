# Architecture

Travlulu is a single-file web application. Everything lives in `index.html`.

## Structure

```
index.html
├── <style>        → Custom CSS (animations, glassmorphism, noise texture, glow effects)
├── <body>         → HTML structure (header, filters, grid, modal, scroll-to-top)
└── <script>       → Application logic
    ├── P[]        → Place data array (61 entries)
    ├── State      → Reactive state management (filters, view, visited, wishlist)
    ├── render()   → Main render function (filters + builds card grid)
    ├── modal()    → Detail modal with Maps embed
    └── Events     → Search, filter, scroll handlers
```

## Data Model

Each place in the `P` array:

| Field | Type       | Description              |
|-------|------------|--------------------------|
| `id`  | number     | Unique identifier        |
| `n`   | string     | Place name               |
| `c`   | string     | Category slug            |
| `a`   | string     | Area / locality          |
| `nb`  | string     | Neighborhood             |
| `p`   | 0-3        | Price level              |
| `r`   | number     | Rating (0–5)             |
| `e`   | string     | Emoji icon               |
| `g`   | string[2]  | Gradient hex colors      |
| `d`   | string     | Description              |
| `t`   | string     | Operating hours          |
| `bt`  | string     | Best time to visit       |
| `tp`  | string[]   | Tips                     |
| `co`  | string     | Cost info                |
| `tg`  | string[]   | Tags                     |
| `rv`  | object[]   | Reviews ({t, a, r})      |
| `ad`  | string     | Full address             |

## Persistence

localStorage keys:
- `t4v` — Set of visited place IDs (JSON array)
- `t4w` — Set of wishlisted place IDs (JSON array)

## Dependencies

None. The app uses:
- **Tailwind CSS** via CDN `<script>` tag (runtime utility generation)
- **Google Fonts** via `@import` (DM Serif Display + Inter)
- **Google Maps Embed** via iframe (no API key required)

## Design Decisions

1. **Single file** — No build step, works with `file://`, trivial to deploy anywhere
2. **Short property names** — Keeps the 61-entry data array compact
3. **CSS-only animations** — No animation library; uses `@keyframes`, CSS transitions, and `IntersectionObserver` for scroll-reveal
4. **Gradient glow** — Each card's hover glow color is derived from the place's own gradient, creating visual identity per card
