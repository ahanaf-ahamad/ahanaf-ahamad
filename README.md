# Ahanaf Ahamad — Developer Portfolio

<div align="center">

**Full-stack developer portfolio with cinematic scroll storytelling, 3D-style motion, pixel morphing, kinetic typography, and a red-on-black visual system.**

[![React](https://img.shields.io/badge/React-18-ef4444?style=for-the-badge&logo=react&logoColor=white)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-991b1b?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Vite](https://img.shields.io/badge/Vite-6-ef4444?style=for-the-badge&logo=vite&logoColor=white)](https://vite.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-111111?style=for-the-badge&logo=tailwindcss&logoColor=ef4444)](https://tailwindcss.com/)
[![License](https://img.shields.io/badge/License-MIT-111111?style=for-the-badge)](LICENSE)

</div>

---

## Portfolio

| | |
|---|---|
| **Name** | Ahanaf Ahamad |
| **Role** | Full-Stack Developer & Aspiring AI Engineer |
| **Location** | Dhaka, Bangladesh |
| **Email** | [ahanafahamad2012@gmail.com](mailto:ahanafahamad2012@gmail.com) |
| **GitHub** | [github.com/ahanaf-ahamad](https://github.com/ahanaf-ahamad) |
| **Availability** | Open to full-time roles |

---

## Experience Highlights

- Building responsive, accessible interfaces with **React**, **TypeScript**, **JavaScript**, and **Tailwind CSS**
- Creating server-side applications and APIs with **Node.js** and **Express**
- Developing browser automation workflows with **Cheerio**, **Puppeteer**, and **Playwright**
- Building polished interaction and motion systems with **GSAP** and **Swiper**
- Exploring Python, intelligent automation, and AI-powered application experiences
- Applying performance, responsive layout, reduced-motion, and semantic HTML practices

---

## Visual System

The interface uses a restrained **charcoal, near-black, and signal-red** palette.

| Token | Purpose | Value |
|---|---|---|
| Canvas | Main background | `#090909` / dark OKLCH |
| Surface | Cards and elevated elements | `#111111`–`#2A0808` |
| Accent | Primary actions and highlights | `#EF4444` |
| Deep red | Gradients and secondary emphasis | `#7F1D1D` |
| Copy | Main text | `#FFFFFF` |
| Muted copy | Secondary text | Soft gray / red-gray |

The visual direction combines editorial typography, crimson lighting, minimal geometry, and cinematic framing.

---

## 3D and Animation Architecture

The experience is an original, dependency-light motion composition built in React and CSS.

### Scroll scenes

1. **Pixel introduction**
   - A pixel paper-plane animation enters from the left
   - Icon slots spring into position
   - Character slots morph from pixel icons into headline letters
   - Eight visual cards rise into a balanced opening composition

2. **Interactive scatter stage**
   - The hero headline exits smoothly
   - Cards disperse across the viewport
   - Collision-aware positioning keeps key text areas clear
   - A new two-line headline appears with staggered word reveals

3. **Rotating card fan**
   - Cards gather into an animated fan
   - Scroll progress controls fan position and rotation
   - Circular wrapping allows cards to pass from edge to edge

4. **Red-sky device dive**
   - The inline device chip expands into a full-screen composition
   - The device tilts in 3D using perspective transforms
   - A screen-region zoom creates a cinematic dive
   - The scene eases to black for the next chapter

5. **Kinetic text sequence**
   - Long-form copy moves horizontally through a pinned stage
   - Individual characters tumble into alignment
   - Letters respond to scroll position and arrival distance
   - Color words, stickers, icons, and decorative marks provide rhythm

6. **Skill cards**
   - Skill cards rise from the black stage
   - Perspective and rotation create a tactile stack
   - Earlier cards exit to make room for later cards

### Motion engineering

- `requestAnimationFrame` drives scroll-rendered scene state
- Scroll progress is eased and lerped for fluid movement
- `ResizeObserver` recalculates layout for viewport changes
- `IntersectionObserver` pauses work outside the viewport
- `transform`, `opacity`, `filter`, and `clip` are used for composed motion
- No WebGL dependency is required for the main visual experience
- Reduced-motion preferences replace animations with stable states

### Components referenced for interaction patterns

Implementation patterns were informed by established React and motion ecosystem conventions:

- [React documentation](https://react.dev/)
- [WAI-ARIA patterns](https://www.w3.org/WAI/ARIA/apg/)
- [MDN Intersection Observer](https://developer.mozilla.org/en-US/docs/Web/API/Intersection_Observer_API)
- [MDN Resize Observer](https://developer.mozilla.org/en-US/docs/Web/API/ResizeObserver)
- [MDN prefers-reduced-motion](https://developer.mozilla.org/en-US/docs/Web/CSS/@media/prefers-reduced-motion)
- [GSAP](https://gsap.com/) — advanced motion and timeline patterns
- [Swiper](https://swiperjs.com/) — touch-friendly carousel interaction patterns
- [react-three-fiber](https://docs.pmnd.rs/react-three-fiber/getting-started/introduction) — optional path for future WebGL scenes
- [Drei](https://github.com/pmndrs/drei) — optional reusable 3D primitives

---

## Navigation

The navigation includes:

- **Home** — animated introduction
- **Work** — kinetic work statement
- **Skills** — animated skill cards
- **GitHub** — opens `https://github.com/ahanaf-ahamad` in a new tab
- **Say hello** — opens the configured email address

On mobile, text in the GitHub button is reduced to a GitHub icon while all interactions remain available.

---

## Technology

| Area | Technology |
|---|---|
| Framework | React 18 |
| Language | TypeScript 5 |
| Build tool | Vite 6 |
| Styling | Tailwind CSS 4 + scoped component CSS |
| Scroll motion | Native JavaScript animation loop |
| Responsiveness | CSS grid, flexbox, clamp(), ResizeObserver |
| Accessibility | Semantic sections, aria labels, reduced-motion support |

No UI component library or 3D/WebGL dependency is bundled in the core experience.

---

## Project Structure

```text
.
├── public/
│   ├── favicon.ico or favicon.svg
│   └── project-*.webp
├── src/
│   ├── App.tsx
│   ├── main.tsx
│   ├── index.css
│   └── components/
│       └── ui/
│           └── glyph-fan-motion-template.tsx
├── index.html
├── package.json
├── vite.config.ts
└── README.md
```

---

## Getting Started

### Requirements

- Node.js 20 or newer
- npm 10 or newer

### Installation

```bash
npm install
```

### Development

```bash
npm run dev
```

Open `http://localhost:5173`.

### Type checking

```bash
npm run typecheck
```

### Production build

```bash
npm run build
```

The optimized static deployment is generated in `dist/`.

### Production preview

```bash
npm run preview -- --host 0.0.0.0 --port 4173
```

Open `http://localhost:4173`.

---

## Configuration

The portfolio is configured in `src/App.tsx`:

```tsx
import GlyphFanMotionTemplate from "@/components/ui/glyph-fan-motion-template"

export default function Portfolio() {
  return (
    <GlyphFanMotionTemplate
      name="Ahanaf Ahamad"
      headline="Full-Stack Developer"
      email="ahanafahamad2012@gmail.com"
      githubUrl="https://github.com/ahanaf-ahamad"
    />
  )
}
```

### Component properties

| Property | Default | Description |
|---|---|---|
| `name` | `"Ahanaf Ahamad"` | Name used across the portfolio |
| `headline` | `"Full-Stack Developer"` | Pixel-morphing hero headline |
| `email` | `""` | Email used by the “Say hello” action |
| `githubUrl` | GitHub profile URL | Destination for the GitHub navigation button |
| `height` | `"100svh"` | Height of one pinned scene |
| `playIntro` | `true` | Enables the initial loading animation |
| `assetBase` | Hosted template asset folder | Base URL for card, device, and glossy icon assets |
| `className` | `""` | Optional additional root class |
| `style` | `undefined` | Optional root style overrides |

---

## Adding Project Images

Use project screenshots rather than personal photos for the eight fan cards.

Recommended image specification:

| Setting | Recommendation |
|---|---|
| Format | WebP |
| Aspect ratio | 3:4 |
| Dimensions | 900 × 1200 px or 1200 × 1600 px |
| File size | 150–350 KB when possible |
| Content | Clear screenshot with a strong focal area |
| Text | Avoid tiny interface text near the outer edge |

Replace or add files under the active `assetBase` using:

```text
card-stairs.webp
card-moon.webp
card-tree.webp
card-fold.webp
card-field.webp
card-window.webp
card-spiral.webp
card-dusk.webp
```

To use local assets, place files in `public/portfolio/` and set:

```tsx
<GlyphFanMotionTemplate
  assetBase="/portfolio"
  // ...
/>
```

The same folder should contain `device.webp` and the `icon-*.webp` files.

---

## Metadata

Update the following in `index.html`:

- Page title
- Meta description
- Author
- Theme color
- Open Graph title
- Open Graph description
- Favicon

Before publishing, add a social preview image and a canonical URL.

---

## Performance Checklist

- Convert raster assets to WebP or AVIF
- Keep project cards below approximately 300 KB
- Use explicit image width and height attributes
- Run only one pinned animation loop when the portfolio is visible
- Avoid large, uncompressed PNGs
- Use system fonts or limit custom font weights
- Test low-powered mobile devices
- Check LCP, INP, CLS, and total JavaScript size
- Test the production build—not only the development server

---

## Accessibility Checklist

- Every meaningful image has descriptive alternative text
- Navigation labels describe their destination
- Motion respects `prefers-reduced-motion`
- The page remains keyboard navigable
- Interactive links have a visible hover and focus state
- External links use `target="_blank"` with `rel="noreferrer"`
- Heading hierarchy remains meaningful
- Color combinations maintain sufficient text contrast

---

## Deployment

The project produces a static `dist/` directory and can be deployed to:

- GitHub Pages
- Cloudflare Pages
- Netlify
- Vercel
- Any static hosting service

For repository sub-path deployments, configure Vite’s `base` option in `vite.config.ts`.

---

## License

MIT License. See [LICENSE](LICENSE).

---

<div align="center">

Built with care by **Ahanaf Ahamad**.

[GitHub](https://github.com/ahanaf-ahamad) · [Email](mailto:ahanafahamad2012@gmail.com)

</div>
