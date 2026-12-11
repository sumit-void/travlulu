# Travlulu — Mumbai Places Explorer

A curated guide to 61 hand-picked places across Mumbai — restaurants, hidden galleries, legendary bars, secret parks, and unique experiences. Built as a single-page web app with no backend, no build step, and zero dependencies beyond a CDN.

**[Live Demo →](https://sumit-void.github.io/travlulu)**

---

## Features

- **61 Curated Places** — Each with ratings, reviews, timings, tips, pricing, and address
- **Smart Filtering** — Filter by category (8 types), area (14 neighborhoods), price level, and visit status
- **Full-Text Search** — Search by name, area, description, or tags
- **Sort Options** — Top rated, alphabetical, price (low/high), or shuffle
- **Grid & List Views** — Toggle between card grid with bento layout and compact list view
- **Visited & Wishlist Tracking** — Mark places as visited or save to wishlist, persisted in localStorage
- **Google Maps Integration** — Embedded dark-mode map in every detail modal + direct Maps links
- **Random Picker** — Animated slot-machine style random place selector
- **Responsive Design** — Mobile-first with bottom sheet modals, desktop with centered scale-in modals
- **Keyboard Shortcuts** — `/` to focus search, `Esc` to close modals

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Markup | Semantic HTML5 |
| Styling | Tailwind CSS (CDN) + Custom CSS |
| Typography | DM Serif Display + Inter (Google Fonts) |
| Logic | Vanilla JavaScript (ES6+) |
| Storage | localStorage |
| Maps | Google Maps Embed (no API key) |
| Hosting | GitHub Pages |

**No frameworks. No build tools. No node_modules. One file.**

## Design

- Warm editorial aesthetic — charcoal base with amber/gold accents
- Noise texture overlay for tactile depth
- Card hover glow matching each place's color scheme
- Staggered scroll-reveal animations with spring-curve easing
- Bento-style grid — featured first card spans two columns
- Glassmorphic search bar and sticky navigation
- Category-colored info pills and status badges

## Project Structure

```
travlulu/
├── index.html    # Entire application (HTML + CSS + JS)
└── README.md
```

## Run Locally

No install needed. Just open the file:

```bash
# Clone
git clone https://github.com/sumit-void/travlulu.git
cd travlulu

# Open
open index.html
# or on Windows
start index.html
```

Or serve it:

```bash
npx serve .
```

## Data

All 61 places are embedded in the app as a JavaScript array. Each place includes:

- Name, category, area, neighborhood
- Rating (out of 5) and price level (Free / ₹ / ₹₹ / ₹₹₹)
- Description, timings, best time to visit
- Tips, cost estimate, tags
- User reviews with ratings
- Address for Google Maps linking

Categories: Parks · Eats · Cafes · Galleries · Museums · Bars · Shops · Experiences

## License

MIT — see [LICENSE](LICENSE)
