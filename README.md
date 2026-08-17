# Unobvious® — Strategic Design & Brand Experience Website

> *"For the Brands who Refuses to Blend"*  
> The obvious stop for brands ready to evolve. From insight to identity.

---

## 📦 Project Structure

```
unobvious-site/
├── index.html                   # Main entry point & semantic markup
├── package.json                 # Project dependencies & npm scripts
├── README.md                    # Documentation & deployment guide
├── public/
│   ├── fonts/                   # High-end typography (PPPangramSans, PPNeueMontreal)
│   └── images/                  # Brand assets, moodboard photography, SVG logos
└── src/
    ├── main.js                  # Application initialization entrypoint
    ├── styles/
    │   ├── fonts.css            # @font-face declarations
    │   └── main.css             # Design tokens, layout, glassmorphism, animations
    ├── vendor/
    │   ├── gsap.min.js          # GSAP animation engine (offline bundle)
    │   ├── ScrollTrigger.min.js # GSAP ScrollTrigger plugin (offline bundle)
    │   └── lenis.min.js         # Lenis smooth scroll engine (offline bundle)
    └── scripts/
        ├── smooth-scroll.js     # Lenis smooth scroll bound to GSAP ticker
        ├── animations.js        # Lumos preloader, parallax, word-by-word reveals
        ├── curved-marquee.js    # Continuous infinite right-to-left marquee loop
        ├── project-hover.js     # Interactive capabilities hover flair
        └── menu.js              # Mobile fullscreen overlay menu navigation
```

---

## 🚀 Quick Start (Running Locally)

### Option 1: Double-Click or Static Live Server (No Build Tools Required)
All vendor libraries (GSAP, ScrollTrigger, Lenis) and fonts are bundled locally in the repository.
You can run any local HTTP server:

```bash
# Using Python
python -m http.server 3000

# Using Node / npx
npx serve .
# or
npx live-server
```

Then open `http://localhost:3000` in your browser.

---

### Option 2: Using Node.js / Vite

```bash
# 1. Install dependencies
npm install

# 2. Run local dev server
npm run dev

# 3. Build optimized production bundle
npm run build
```

---

## 🌐 Deploying to Production

This project is 100% static HTML, CSS, and Vanilla JavaScript. You can deploy it in seconds to any platform:

### 1. Vercel
```bash
npx vercel
```
Or import the repository directly in the [Vercel Dashboard](https://vercel.com).

### 2. Netlify
```bash
npx netlify deploy --prod --dir=.
```
Or drag-and-drop the project folder into [Netlify Drop](https://app.netlify.com/drop).

### 3. GitHub Pages
Push the repository to GitHub and enable **GitHub Pages** from `Settings > Pages > Source: Root / Branch: main`.

---

## ✨ Features & Technology Stack

- **Lumos Preloader Intro**: Staggered character reveal of `u-n-o-b-v-i-o-u-s` with curtain reveal.
- **Hero Banner (MVP Stage 1)**:
  - Custom SVG brand mark with `mix-blend-difference`.
  - Animated red highlighter brush stroke (`#ff2a4b`) drawing on load.
  - Left-aligned sub-header and high-contrast solid **`Book a FREE Audit`** CTA button redirecting to Google Calendar.
- **Section 2 (Narrative & Strategic Pillars)**:
  - Full-width statement with word-by-word mask reveal on scroll.
  - Animated divider line expanding across the screen.
  - 3 pillars (`End-to-End`, `Built To Adapt`, `Always in`) in a 50/50 two-column layout.
- **Section 3 (Full-Bleed Media Showcase)**:
  - Full-screen parallax agency moodboard photography.
- **Section 4 (Continuous Infinite Marquee)**:
  - Hardware-accelerated GPU infinite track scrolling smoothly from right to left with pause-on-hover.
- **Section 5 (Services Showcase)**:
  - 4 Frosted glassmorphism service cards with backdrop blur, depth lighting, ghosted numerals, and capability lists:
    1. *Influencer Marketing*
    2. *Branding*
    3. *Social Media Marketing*
    4. *Experiential Marketing*
- **Section 6 (Call to Action)**:
  - *"Ready to start ?"* pre-footer invite.
- **Section 7 (Fixed Parallax Footer)**:
  - Unveiled smoothly behind the page content wrapper.
  - Glassmorphic **`Get in Touch`** CTA button, interactive `be@unobvious.site` email, Instagram (`@beunobvious`), and official LinkedIn redirect.

---

© 2025 Unobvious®.
