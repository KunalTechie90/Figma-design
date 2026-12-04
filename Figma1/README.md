# Rayan Adlrdard — Front-end Developer Portfolio (Figma Design 1)

A static, pixel-accurate HTML5 and CSS3 conversion of a Figma developer portfolio design, featuring a hero showcase, project grid, recommendations carousel, contact section, and multi-column footer.

## Features & Sections

- **Header & Navigation**: Fixed-height (`152px` desktop) navigation bar with brand logo (`assets/logo.png`) and primary links (`Home`, `Skills`, `Education`, `Projects`, `Recommendations`, `Contact`).
- **Hero Section**: Two-column hero (`630px` height) with decorative geometric SVG/CSS shapes, headline (`I’m Rayan Adlrdard / Front-end Developer`), intro copy, `HIRE ME` CTA badge, and developer coding illustration (`assets/hero-illustration.svg`).
- **Projects Section**: Responsive card grid showcasing 6 portfolio cards (`How to make Flyer Design`) with preview thumbnails (`assets/project-1.png` – `project-4.png`, `project-6.png`) and technology stack chips (`Typescript`, `ReactJs`, `NextJs`, `CSS`, `HTML`, `MongoDB`).
- **Recommendations Section**: Horizontal card strip (`Amazing work!`, `Great Quality!`) with 5-star ratings, edge fade masks, reviewer profiles (`Tiana Philips`, `James Gouse`, `Talan Westervelt`), and navigation indicator dots (`assets/navs-dots.svg`).
- **Contact Section**: Two-column layout pairing the `Leave ME your info` form layout (`Your Full Name`, `Your Email`, `Subject`, `Your Message`, `Send message`) with three `Contact information` cards (location, email/messaging, and phone/support numbers).
- **Footer**: Partner logos row (`assets/partner-1.png` – `partner-4.png`), rating badges, `quick Links`, `Portfolio` links, social icons (LinkedIn, Instagram, Facebook), and copyright bar.

## Tech Stack & Design Tokens

- **Stack**: Pure HTML5 + CSS3 (no build tools or external CSS/JS frameworks)
- **Typography**: [`Inter`](https://fonts.google.com/specimen/Inter) (`400`, `500`, `600`, `700`) via Google Fonts
- **Key Colors**:
  - Page background: `#f0f0f6`
  - Surface / Cards: `#ffffff`
  - Accent: `#ffb400`
  - Primary text: `#2b2b2b` / `#000000`
  - Muted text: `#767676`
- **Responsive Breakpoints**: Desktop (`1440px` max container), plus `@media` rules at `1360px`, `1080px`, and `768px`.

## Project Structure

```text
Figma1/
├── index.html          # Semantic page structure
├── style.css           # Layout, design tokens, and responsive rules
├── Logo.svg            # Source brand logo
├── Home Page.png       # Design reference image
└── assets/             # Local PNG and SVG icons, illustrations, avatars, and thumbnails
```

## Getting Started

Open `index.html` directly in a browser, or serve the folder locally:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.
