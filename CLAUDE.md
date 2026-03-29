# CLAUDE.md

## Project Overview

**BEER THE YE** is a static single-page web application — a dating/social app UI prototype. The entire application lives in a single `index.html` file (522 lines) with no backend, no build process, and no package manager. The UI is in Thai language and uses a dark-themed, mobile-first design.

## Repository Structure

```
BEER-THE-YE/
├── README.md       # Minimal project description
├── index.html      # Entire application (HTML + CSS + JS)
└── CLAUDE.md       # This file
```

There are no subdirectories, configuration files, or build artifacts. This is intentionally a zero-tooling static prototype.

## Technology Stack

| Technology | Purpose | Source |
|---|---|---|
| HTML5 | Document structure | Inline |
| Tailwind CSS | Utility-first styling | CDN (`cdn.tailwindcss.com`) |
| FontAwesome 6.4.0 | Icon library | CDN (`cdnjs.cloudflare.com`) |
| Google Fonts (Kanit) | Thai typeface | CDN (`fonts.googleapis.com`) |
| Vanilla JavaScript | Interactivity | Inline `<script>` |
| DiceBear Avataaars 7.x | Avatar generation | API (`api.dicebear.com`) |
| Unsplash | Stock photography | Direct image URLs |

**No npm, no bundler, no build step.** All dependencies are loaded via CDN at runtime.

## Architecture & Key Sections in `index.html`

The app uses a tab-based SPA pattern — all views exist in the DOM simultaneously and are toggled via CSS class manipulation (`hidden`/`block`).

### Tailwind Configuration (lines 14–30)

Custom theme extends Tailwind with brand tokens:
- `brand-pink`: `#FF0055` — primary accent color
- `brand-dark`: `#121212` — background
- `brand-gray`: `#1E1E1E` — card/surface color
- `accent-gold`: `#FFD700` — highlights
- Font family: `Kanit` (Thai-optimized sans-serif)

### Custom CSS (lines 32–75)

- Hidden scrollbar utility (`.no-scrollbar`)
- Fade-in animation (`.fade-in`)
- Heart pulse animation (`.heart-pulse`)
- Glass-morphism navbar (`.glass-nav`)

### Views (HTML sections)

| View ID | Purpose | Description |
|---|---|---|
| `view-home` | Home/Feed | Story carousel + social feed posts with like/comment actions |
| `view-match` | Match/Swipe | Tinder-style card swiping with like/pass buttons |
| `view-chat` | Chat | Chat list with online indicators + AI ice-breaker feature |
| `view-profile` | Profile | User profile card with charm score, tags, action grid |
| `view-settings` | Settings | VIP promo, search filters, safety/privacy settings |

### JavaScript Functions (lines 450–519)

| Function | Purpose |
|---|---|
| `switchTab(tabId)` | Hides all views, shows selected view, updates nav highlight, scrolls to top |
| `simulateAction(action)` | Simulates like/pass with toast notification and card fade animation |
| `openChat(name)` | Shows the chat modal overlay |
| `closeChat()` | Hides the chat modal overlay |

### Navigation

5-tab bottom navigation bar with IDs: `btn-home`, `btn-match`, `btn-chat`, `btn-profile`, `btn-settings`. Active tab gets `text-brand-pink`; inactive tabs get `text-gray-500`.

## Development Workflow

### Running Locally

No build step required. Open `index.html` directly in a browser, or use any static file server:

```bash
# Python
python3 -m http.server 8000

# Node.js (npx)
npx serve .
```

### Making Changes

1. Edit `index.html` directly — all HTML, CSS config, and JS are in this single file
2. Refresh the browser to see changes (Tailwind via CDN recompiles on load)
3. No linting, formatting, or test commands are configured

### External Dependencies

All dependencies load from CDNs. An internet connection is required for the app to render correctly. There are no local copies of Tailwind, FontAwesome, or fonts.

## Conventions

- **Single-file architecture**: All markup, styling config, and logic live in `index.html`
- **Tailwind utility classes**: Styling is done via Tailwind utility classes, not custom CSS (custom CSS is minimal and only for animations/effects that Tailwind cannot express)
- **DOM ID pattern**: Views use `view-{tabName}`, nav buttons use `btn-{tabName}`
- **Language**: UI text is in Thai; code identifiers are in English
- **Dark theme**: Background is black (`#000`) with dark gray surfaces; text is white
- **Mobile-first**: Layout is constrained to `max-w-md mx-auto` (mobile viewport width)

## Notes for AI Assistants

- There are **no tests, no linter, no CI/CD** — there is nothing to run after making changes other than visually verifying in a browser
- The project has **no build commands** — do not attempt `npm install`, `npm run build`, etc.
- All images use external URLs (Unsplash, DiceBear) — they will not load offline
- The JavaScript is minimal and imperative; there is no framework, state management, or component system
- When adding new views/tabs, follow the existing pattern: add a `view-{name}` section, a `btn-{name}` nav button, and register the tab ID in the `switchTab` function's section list
