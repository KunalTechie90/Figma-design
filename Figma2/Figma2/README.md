# Wanderlust — Welcome to Dream Travel (Figma Design 2)

A responsive static HTML5 and CSS3 landing page converted from the **Wonderlust** Figma design, built to match the exact Figma viewport geometry for Mobile (`390px`) and Tablet (`768px`) alongside a 4-column Desktop (`1280px+`) layout.

## Features & Sections

- **Header**: Fixed `80px` frosted-glass header (`rgba(255, 255, 255, 0.9)` with `backdrop-filter: blur(6px)`) featuring the `Wanderlust` brand logo, desktop/tablet navigation (`Home`, `About`, `Destinations`, `Book Now`), and mobile hamburger icon (`assets/menu.svg`).
- **Hero Section**: Full-width sunset beach background (`assets/hero-bg.png`) with a top-to-bottom gradient overlay fading into `#f8f9fa`, centered headline (`WELCOME TO DREAM TRAVEL`), subtitle copy, and `Book Now` badge with arrow icon (`assets/arrow-right.svg`).
- **Featured Destinations**: Responsive CSS Grid (`1` column on mobile, `2` columns on tablet, `4` columns on desktop) showcasing four destination cards with `4:3` imagery and pricing pills:
  - **Maldives** — `From $1,299` (`assets/maldives.png`)
  - **Swiss Alps** — `From $899` (`assets/swiss-alps.png`)
  - **Safari Adventure** — `From $2,499` (`assets/safari.png`)
  - **Tokyo City** — `From $1,599` (`assets/tokyo.png`)
- **About Us**: Centered narrative card (`max-width: 896px`) on `#f3f4f5` surface with subtle border, soft shadow, and a blurred `#cde5ff` decorative accent blob.
- **Footer**: Three-column layout on tablet/desktop (stacked on mobile) with the `Wanderlust` brand mark, legal/support links (`Privacy Policy`, `Terms of Service`, `Contact Us`, `FAQ`), copyright notice, and `Back to Top` anchor with `assets/arrow-up.svg`.

## Tech Stack & Design Tokens

- **Stack**: Pure HTML5 + CSS3 (static layout with no JavaScript or hover animations)
- **Typography**: [`Plus Jakarta Sans`](https://fonts.google.com/specimen/Plus+Jakarta+Sans) (`400`, `600`, `700`, `800`) via Google Fonts
- **Key Colors**:
  - Page background: `#f8f9fa` / `#f3f4f5` (About section)
  - Primary / Dark: `#0077b6` / `#005d90`
  - Navy headings: `#023e8a`
  - Accent gold / text: `#e9c46a` / `#773e00`
  - Body text: `#404850`

## Viewport Dimensions

| Viewport | Breakpoint | Hero Height | Grid Columns | Horizontal Padding |
| --- | --- | --- | --- | --- |
| **Mobile** | `< 768px` (target `390px`) | `780px` | 1 column | `16px` |
| **Tablet** | `768px – 1279px` | `1536px` | 2 columns | `80px` |
| **Desktop** | `>= 1280px` (`1536px` max container) | `900px` | 4 columns | `80px` |

## Project Structure

```text
Figma2/
├── index.html          # Semantic HTML5 page structure
├── styles.css          # Design tokens, exact viewport dimensions, and responsive CSS
└── assets/             # Local PNG images and SVG icons
    ├── arrow-right.svg
    ├── arrow-up.svg
    ├── hero-bg.png
    ├── maldives.png
    ├── menu.svg
    ├── safari.png
    ├── swiss-alps.png
    └── tokyo.png
```

## Getting Started

Open `index.html` directly in a browser, or serve the folder locally:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.
