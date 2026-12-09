# Portfolio Website — Planning Document

**Author:** Dhruv Dagar  
**Date:** December 2026  
**Status:** Planning Phase — Not Yet Implemented  
**GitHub:** https://github.com/DhruvDagarREAL

---

## A. Product Positioning

### Core Identity Statement
> A technically rigorous, visually distinctive portfolio demonstrating independent engineering capability across AI/ML, computational biology, full-stack development, and systems-level investigation — built by a developer who learns by building, not by following tutorials.

### Dual Audience Strategy

| Audience | What They Need to See | How We Communicate It |
|----------|----------------------|----------------------|
| **Freelance Clients** | Delivery capability, architectural thinking, production-grade code, communication clarity | Case studies with measurable outcomes, clean architecture diagrams, honest tech-stack rationales, clear "What I Build" service categories |
| **University Reviewers** | Intellectual curiosity, research aptitude, self-directed learning, technical depth, experimentation | Research/experiments section with methodology, "Engineering Approach" narrative, transparent AI-assistance attribution, process over outcomes |

### Differentiation Pillars
1. **No template aesthetic** — Every visual decision is intentional, not inherited
2. **Honest authorship** — Explicit about what was built solo, what used AI assistance, what was learned
3. **Technical substance over marketing fluff** — Architecture diagrams, real code snippets, honest limitations
4. **Designed by a builder** — The site itself demonstrates the skills it claims (WebGL, animations, custom SVG, performance)

### Tone & Voice
- **Confident but not boastful** — "Built at 14 for learning" not "Award-winning prodigy"
- **Precise** — Specific technologies, real constraints, actual limitations
- **Curious** — Shows the questions that drove each project
- **Professional** — Clean communication, no emoji-as-icons, no fake metrics

---

## B. Information Architecture

### Sitemap

```
/                                    → Homepage (Hero + Selected Work preview + Research preview)
/work                                → Selected Work index (all projects as cards)
/work/cancerMITE                     → Case study: cancerMITE
/work/bioONE                         → Case study: bioONE
/work/bioinformatics-pipeline        → Case study: bioinformatics-pipeline
/work/[future-project]               → Future case studies (same template)
/research                            → Research & Experiments index
/research/obsidian-reverse-engineering → Deep-dive: Obsidian investigation (private research notice)
/research/physics-experiments        → Interactive physics simulations
/research/ai-ml-experiments          → ML experiments & prototypes
/what-i-build                        → Service/Capability categories
/approach                            → Engineering Approach (philosophy + methodology)
/about                               → About (journey, interests, learning approach)
/contact                             → Contact (GitHub, email placeholder, project enquiry form)
```

---

## C. Visual Design System

### Colour Palette

| Role | Value | Usage |
|------|-------|-------|
| **Background** | `#FAFAF7` (warm off-white) | Page background |
| **Surface** | `#FFFFFF` | Cards, modals, code blocks |
| **Border** | `#E0DCCC` | Subtle separators, card edges |
| **Border Strong** | `#C4BFA0` | Focus rings, active states |
| **Text Primary** | `#1A1A1A` (deep charcoal) | Headings, body text |
| **Text Secondary** | `#4A4A4A` | Meta info, captions, timestamps |
| **Text Muted** | `#888888` | Placeholder, disabled, footnotes |
| **Accent Primary** | `#2D6B4E` (deep forest green) | Primary CTAs, key highlights, link hover |
| **Accent Secondary** | `#B8860B` (dark gold) | Secondary CTAs, warning states, research tags |
| **Accent Tertiary** | `#8B3A3A` (deep burgundy) | Error states, destructive actions |
| **Code Background** | `#F5F2EB` | Inline code, code blocks |
| **Selection** | `rgba(45, 107, 78, 0.15)` | Text selection |

**Dark mode**: Not supported in v1. The warm light theme is intentional and consistent with editorial/research aesthetic.

### Typography

| Element | Font | Size/Weight | Line Height |
|---------|------|-------------|-------------|
| **Display/Headline** | `Space Grotesk` (variable) | 48–72px / 600–700 | 1.1 |
| **H1** | `Space Grotesk` | 36px / 600 | 1.2 |
| **H2** | `Space Grotesk` | 28px / 500 | 1.3 |
| **H3** | `Space Grotesk` | 22px / 500 | 1.4 |
| **Body Large** | `IBM Plex Sans` (variable) | 18px / 400 | 1.7 |
| **Body** | `IBM Plex Sans` | 16px / 400 | 1.7 |
| **Body Small** | `IBM Plex Sans` | 14px / 400 | 1.6 |
| **Caption/Meta** | `IBM Plex Sans` | 13px / 400 | 1.5 |
| **Code/Monospace** | `JetBrains Mono` | 14px / 400 | 1.6 |
| **Pixel Labels** | Custom pixel font (6×6) | 8px / — | — |

**Font Loading**: Self-hosted WOFF2, `font-display: swap`, preload critical weights.

**Type Scale**: Modular scale (ratio 1.25) from 16px base.

### Spacing System

- **Base unit**: 4px
- **Scale**: 4, 8, 12, 16, 24, 32, 48, 64, 96, 128px
- **Layout max-width**: 720px (reading), 1080px (content), 1440px (full-bleed)
- **Grid**: 12-column fluid, 24px gutters desktop, 16px mobile

### Layout Principles

1. **Asymmetric intentionality** — Off-center hero, staggered cards, varied column spans
2. **Generous whitespace** — Not empty space; breathing room for cognition
3. **Fine borders** — 1px `#E0DCCC` separators, not heavy cards
4. **Paper-like subtlety** — Barely-perceptible texture on surfaces (SVG noise filter, 2% opacity)
5. **Consistent rhythm** — Vertical spacing follows 8px baseline grid

### Iconography

- **Primary**: Lucide React (SVG, tree-shaken)
- **Custom decorative**: Hand-drawn SVG illustrations (see Asset Strategy)

---

## D. Homepage Wireframe (Top to Bottom)

```
┌─────────────────────────────────────────────────────────────────┐
│  NAV: [Dhruv Dagar]  Work  Research  Approach  About  Contact  │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  HERO (100vh min, asymmetric layout)                           │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  LEFT (60%):                                             │  │
│  │  "I build" (small caps, accent)                          │  │
│  │  "AI systems, computational tools,                       │  │
│  │   and interactive experiments." (Display, 2 lines)       │  │
│  │                                                          │  │
│  │  [GitHub] [Selected Work]  ← Primary CTAs                │  │
│  │                                                          │  │
│  │  Built at 14. Still learning.                            │  │
│  │  (caption, muted)                                        │  │
│  └──────────────────────────────────────────────────────────┘  │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  RIGHT (40%): Memorable visual element                   │  │
│  │  • Animated SVG: neural net → DNA helix → terminal       │  │
│  │    morphing loop (4s, subtle)                            │  │
│  │  • Or: Interactive pixel-art "desktop" with clickable    │  │
│  │    icons representing project categories                 │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                 │
├─────────────────────────────────────────────────────────────────┤
│  SELECTED WORK (3 featured projects, staggered grid)           │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐             │
│  │ cancerMITE  │  │   bioONE    │  │ bio-pipeline│             │
│  │ [pixel: 🏥] │  │ [pixel: 🧬] │  │ [pixel: ⚙️] │             │
│  │ ML cancer   │  │ 3D WebGL    │  │ Python CLI  │             │
│  │ detection   │  │ molecular   │  │ bioinformatics          │
│  │ DenseNet121 │  │ biophysics  │  │ FASTA/mutation          │
│  │ Grad-CAM    │  │ B-DNA/ATP   │  │ batch processing        │
│  │ [View Case] │  │ [View Case] │  │ [View Case]             │
│  └─────────────┘  └─────────────┘  └─────────────┘             │
│  [View All Work →]                                             │
├─────────────────────────────────────────────────────────────────┤
│  RESEARCH & EXPERIMENTS (2 featured)                           │
│  ┌──────────────────────────┐  ┌──────────────────────────┐    │
│  │ Obsidian Reverse-Eng     │  │ Physics Simulations      │    │
│  │ Ghidra, static analysis  │  │ Canvas/WebGL, custom     │    │
│  │ [Private Research Notice]│  │ physics engines          │    │
│  │ [Read Deep Dive →]       │  │ [Explore Experiments →]  │    │
│  └──────────────────────────┘  └──────────────────────────┘    │
├─────────────────────────────────────────────────────────────────┤
│  WHAT I BUILD (capability categories, icon + label)            │
│  [AI/ML Applications]  [Full-Stack SaaS]  [Scientific Tools]   │
│  [Document Processing] [Systems/Reverse-Eng]                   │
├─────────────────────────────────────────────────────────────────┤
│  ENGINEERING APPROACH (3 principles)                           │
│  1. "Understand before building" — Investigation-first        │
│  2. "Constraints clarify" — Design within real limits         │
│  3. "Ship, observe, iterate" — Production teaches             │
│  [Read Full Approach →]                                        │
├─────────────────────────────────────────────────────────────────┤
│  FOOTER                                                        │

---

## E. Project Case-Study Design

### Standard Case Study Structure (all projects)

```
/work/[project-slug]/
├── Hero
│   ├── Project title + one-line description
│   ├── Status badge: [Personal Project] [Research] [Learning Exercise]
│   ├── Tech stack badges (real, clickable to docs)
│   ├── Links: [GitHub] [Live Demo] [Case Study PDF] (future)
│   └── Hero visual: Architecture diagram OR interactive demo embed
├── Problem & Motivation
│   ├── What problem existed?
│   ├── Why did I care? (personal connection)
│   └── What existed already, and why wasn't it enough?
├── Approach & Architecture
│   ├── High-level architecture diagram (custom SVG)
│   ├── Key technical decisions with rationale
│   ├── Data flow / system boundaries
│   └── Trade-offs considered
├── Implementation Deep-Dive
│   ├── Core algorithms / novel implementations
│   ├── Interesting code snippets (syntax highlighted, <50 lines)
│   ├── Interactive technical diagram (where applicable)
│   └── AI assistance disclosure (honest % breakdown)
├── Challenges & Limitations
│   ├── Technical hurdles overcome
│   ├── Known limitations (honest)
│   ├── What I'd do differently
├── Results & Outcomes
│   ├── Measurable metrics (accuracy, performance, users)
│   ├── Qualitative outcomes (what I learned)
│   ├── Screenshots / demo GIFs (real, not mocked)
├── Future Work
│   ├── Concrete next steps
│   ├── Open questions
└── Footer: Back to Work, Next/Previous project
```

### Project-Specific Adaptations

| Project | Hero Visual | Deep-Dive Focus |
|---------|-------------|-----------------|
| **cancerMITE** | Grad-CAM interactive viewer (WebGL canvas) | Transfer learning pipeline, Grad-CAM implementation, medical ML ethics |
| **bioONE** | Live 3D molecular viewer embed (Three.js) | WebGL biophysics simulation, custom physics engine, educational UX |
| **bioinformatics-pipeline** | Terminal-ascii architecture diagram | FASTA parsing, codon translation, mutation detection algorithm |

### Case Study Data Model (JSON/MDX)

```typescript
interface ProjectCaseStudy {
  slug: string;
  title: string;
  tagline: string;
  status: 'personal' | 'research' | 'learning' | 'production';
  startDate: string; // ISO
  endDate?: string;
  repoUrl: string;
  demoUrl?: string;
  techStack: { category: string; items: string[] }[];
  hero: { type: 'diagram' | 'interactive' | 'image'; src: string; alt: string };
  problem: string;
  motivation: string;

---

## F. Technology Stack

### Recommended Stack

| Layer | Choice | Rationale |
|-------|--------|-----------|
| **Framework** | **Astro** (v5+) | Islands architecture = near-zero JS by default; perfect for content-heavy portfolio; excellent MDX support; fast builds; easy deployment |
| **Language** | **TypeScript** | Type safety for component props, content collections, config |
| **Styling** | **Tailwind CSS v4** + **CSS Custom Properties** | Utility-first for speed; CSS vars for design tokens; minimal runtime; JIT compilation |
| **Animation** | **Motion (Framer Motion v12)** | Best-in-class for React islands; `prefers-reduced-motion` built-in; layout animations; SVG morphing |
| **Icons** | **Lucide React** (tree-shaken) | Consistent, accessible, lightweight |
| **3D/WebGL** | **Three.js** (lazy-loaded) | Only for bioONE embed; code-split to separate chunk |
| **Syntax Highlighting** | **Shiki** (Astro built-in) | Beautiful, no runtime, supports all languages |
| **Content** | **Astro Content Collections** (MDX) | Type-safe frontmatter, validation, rendering |
| **Images** | **Astro Assets** + **Sharp** | Optimized, responsive, AVIF/WebP auto |
| **Deployment** | **Vercel** (or Cloudflare Pages) | Edge functions, preview deployments, analytics |
| **Package Manager** | **pnpm** | Fast, disk-efficient, strict dependencies |

### Why Not Next.js?
- Overkill for content-first site; App Router complexity not needed
- Astro's island model = better default performance
- MDX + Content Collections = purpose-built for case studies
- Simpler mental model, easier maintenance

### Why Not Plain CSS / CSS Modules?
- Tailwind v4 uses native CSS cascade layers + custom properties
- No runtime overhead, same bundle size as hand-written CSS
- Design tokens in one place (`theme.css`), utilities for rapid iteration
- Can always drop to raw CSS for custom animations/SVG work

### Dependency List (Exact)

```json
{
  "dependencies": {
    "astro": "^5.0.0",
    "motion": "^12.0.0",
    "lucide-react": "^0.460.0",
    "three": "^0.170.0",
    "@astrojs/mdx": "^4.0.0",
    "@astrojs/tailwind": "^6.0.0",
    "tailwindcss": "^4.0.0",
    "@tailwindcss/vite": "^4.0.0",
    "shiki": "^1.20.0"

---

## G. Project Structure

```
personal-portfolio/
├── public/
│   ├── fonts/              # Self-hosted WOFF2 (Space Grotesk, IBM Plex Sans, JetBrains Mono)
│   ├── pixel-art/          # 16x16, 32x32 PNG sprites + sprite sheet
│   ├── illustrations/      # Custom SVG spot illustrations
│   ├── textures/           # Paper noise SVG/PNG
│   └── favicon.svg
├── src/
│   ├── assets/             # Imported assets (auto-optimized)
│   ├── components/
│   │   ├── ui/             # Primitive: Button, Card, Badge, Link, CodeBlock, Icon
│   │   ├── layout/         # Header, Footer, Nav, MobileDrawer, SkipLink
│   │   ├── hero/           # HeroVisual (animated SVG), HeroCTA
│   │   ├── work/           # ProjectCard, ProjectGrid, TechBadge, StatusBadge
│   │   ├── research/       # ResearchCard, ResearchGrid
│   │   ├── case-study/     # ArchitectureDiagram, CodeHighlight, AIDisclosure, InteractiveDemo
│   │   ├── animations/     # FadeIn, Stagger, ScrollReveal, MorphingSVG, PixelAnimation
│   │   └── pixel/          # PixelSprite, PixelCharacter, PixelIcon
│   ├── content/
│   │   ├── work/           # MDX case studies (cancerMITE.mdx, bioONE.mdx, bioinformatics-pipeline.mdx)
│   │   ├── research/       # MDX research entries
│   │   └── config.ts       # Content collection schemas
│   ├── data/
│   │   ├── projects.ts     # Project metadata (non-MDX)
│   │   ├── capabilities.ts # What I Build categories
│   │   ├── approach.ts     # Engineering principles
│   │   └── navigation.ts   # Nav items
│   ├── layouts/
│   │   ├── Base.astro      # Root layout, fonts, global styles
│   │   ├── Page.astro      # Standard page wrapper
│   │   └── CaseStudy.astro # Case study specific layout
│   ├── pages/
│   │   ├── index.astro     # Homepage
│   │   ├── work/
│   │   │   ├── index.astro # Work index
│   │   │   └── [slug].astro # Case study dynamic route
│   │   ├── research/
│   │   │   ├── index.astro
│   │   │   └── [slug].astro
│   │   ├── what-i-build.astro
│   │   ├── approach.astro
│   │   ├── about.astro
│   │   └── contact.astro
│   ├── styles/
│   │   ├── global.css      # Tailwind v4 import, CSS custom properties, base styles
│   │   ├── animations.css  # Keyframes, reduced-motion media query
│   │   └── pixel.css       # Pixel art rendering (image-rendering: pixelated)
│   ├── utils/
│   │   ├── motion.ts       # Shared animation variants, reduced-motion helper
│   │   ├── formatting.ts   # Date, tech stack formatting
│   │   └── a11y.ts         # Focus management, skip link helpers
│   └── scripts/            # Client-side only (Three.js lazy load, pixel interactions)
├── astro.config.mjs
├── tailwind.config.mjs     # Minimal - design tokens in CSS
├── tsconfig.json
├── package.json
└── PLAN.md
```

### Component Architecture Principles


---

## H. Animation Specification

| # | Animation | Location | Purpose | Implementation | Duration | Reduced Motion |
|---|-----------|----------|---------|----------------|----------|----------------|
| 1 | **Hero SVG Morph** | Hero (right) | Visual identity, shows range | Three-path SVG morph (neural→DNA→terminal) via Motion `animate` | 4s loop | Pause loop, show static final state |
| 2 | **Staggered Entrance** | Homepage sections | Guide eye, establish hierarchy | `StaggerContainer` + `FadeInUp` variants, `initial`/`animate` | 300ms each, 100ms stagger | Instant `opacity: 1` |
| 3 | **Project Card Hover** | Work cards | Affordance, depth | `whileHover: { y: -4, boxShadow: 'lg' }` + border color shift | 200ms | None (hover only) |
| 4 | **Pixel Character Idle** | Hero / Research cards | Delight, personality | 4-frame sprite loop (breathing), CSS `animation` | 2s loop | `animation-play-state: paused` |
| 5 | **Scroll Reveal** | Case study sections | Progressive disclosure | `ScrollReveal` component using IntersectionObserver + Motion | 400ms | Instant |
| 6 | **Code Block Highlight** | Case study code | Draw attention to key lines | Line-by-line fade-in on scroll into view | 150ms/line | All visible |
| 7 | **Architecture Diagram Build** | Case study architecture | Explain system progressively | SVG path `stroke-dashoffset` reveal per component | 600ms total | Full diagram visible |
| 8 | **Interactive Demo Embed** | cancerMITE/bioONE hero | Show, don't tell | Lazy-loaded Three.js/Canvas, `client:visible` | N/A | Static screenshot fallback |
| 9 | **Nav Link Underline** | Global nav | State clarity | Motion `underline` variant (width 0→100%) | 150ms | Instant |
| 10 | **Mobile Drawer Slide** | Mobile nav | Spatial continuity | `x: -100% → 0` with spring | 300ms | Instant |
| 11 | **Focus Ring Pulse** | All interactive | Accessibility | CSS `@keyframes` pulse on `:focus-visible` | 1.5s | Static ring |
| 12 | **Page Transition** | Between pages | Continuity | Astro View Transitions API (cross-fade 200ms) | 200ms | Instant |

### Shared Motion Config

```typescript
// src/utils/motion.ts
export const easing = [0.2, 0.6, 0.3, 1] as const;
export const duration = { fast: 150, base: 250, slow: 400 };

export const variants = {
  fadeInUp: {
    initial: { opacity: 0, y: 20 },
    animate: { opacity: 1, y: 0 },
    exit: { opacity: 0, y: -10 },
    transition: { duration: duration.base, ease: easing }
  },

---

## I. Asset Strategy

### Custom Assets Required (Must Create)

| Asset | Format | Specifications | Where Used |
|-------|--------|----------------|------------|
| **Hero Morphing SVG** | SVG (3 paths) | 400×400 viewBox, 3 morph targets, single accent stroke | Hero right panel |
| **Spot Illustrations (6)** | SVG | 200×200, single colour (`#2D6B4E`), hand-drawn style | Section dividers, case study headers |
| **Pixel Sprite Sheet** | PNG + JSON | 16×16 frames, 8 characters × 4 frames = 32 sprites | Hero, research cards, loading states |
| **Pixel Characters (8)** | Individual PNG | 16×16 and 32×32 versions | Inline with text, card icons |
| **Architecture Diagrams (3)** | SVG | Custom, annotated, layered for animation | Case study architecture sections |
| **Paper Texture** | SVG filter / PNG | 2% opacity, seamless, 400×400 | Surface backgrounds (subtle) |
| **Favicon Set** | SVG + PNG | 16, 32, 48, 192, 512 | Browser tabs, PWA |

### Pixel Art Specifications

- **Palette**: 4 colours max per sprite (bg + 3)
- **Style**: 16×16, clean edges, readable at 32×32
- **Characters**: 🧬 DNA, 🧠 Neural net, 💻 Terminal, 🔬 Microscope, 🐛 Bug, 📄 Document, ⚡ Physics, 🔒 Lock
- **Animation**: 4-frame idle (breathing), 6-frame action (task-specific)
- **Rendering**: `image-rendering: pixelated` + `image-rendering: crisp-edges`
- **Integration**: React component `<PixelSprite character="dna" size={16} animated />`

### Asset Creation Workflow

1. **Hero SVG**: Figma → SVG export → Motion path morphing setup
2. **Spot Illustrations**: Hand-drawn on iPad/Tablet → Vectorize → Simplify paths
3. **Pixel Art**: Aseprite / Piskel → Export PNG + JSON atlas
4. **Architecture Diagrams**: Excalidraw → SVG → Manual cleanup + animation layers
5. **Optimization**: SVGO for all SVGs, `sharp` for PNGs during build

### Assets NOT Needed (Explicitly Excluded)

- Stock photos
- Generic illustrations
- Icon packs beyond Lucide
- Placeholder images (use coloured blocks with labels instead)

---

## J. Performance & Accessibility

### Performance Targets

| Metric | Target | Strategy |
|--------|--------|----------|
| **LCP** | < 1.8s | Hero image preload, critical CSS inline, font preload |
| **CLS** | < 0.05 | Explicit image dimensions, font `size-adjust`, no layout shifts |
| **TBT** | < 100ms | Zero JS by default, islands lazy-loaded, no heavy libs on main thread |
| **TTI** | < 2.5s | Astro islands, code-split Three.js, deferred non-critical CSS |
| **Bundle (JS)** | < 30KB gzipped | Astro default, Motion only on interactive pages |
| **Lighthouse** | 100/100/100/100 | All above + semantic HTML, meta tags |

### Accessibility Checklist

- [ ] Semantic HTML5 (`<main>`, `<article>`, `<section>`, `<nav>`, `<aside>`)
- [ ] Heading hierarchy (h1 → h2 → h3, never skipped)
- [ ] Skip link (first focusable element)

---

## K. Implementation Roadmap

### Phase 0: Foundation (Week 1)
**Goal**: Running dev environment with design system

- [ ] Initialize Astro + TypeScript + Tailwind v4
- [ ] Configure content collections (work, research)
- [ ] Set up design tokens (CSS custom properties)
- [ ] Add fonts (self-hosted WOFF2)
- [ ] Configure Tailwind with custom theme
- [ ] Set up ESLint + Prettier + TypeScript strict
- [ ] Create Base layout, global styles, reset
- [ ] **Done when**: `pnpm dev` runs, design tokens visible, no errors

### Phase 1: Core Layout & Navigation (Week 1–2)
**Goal**: Complete shell with accessible navigation

- [ ] Header/Nav component (desktop + mobile drawer)
- [ ] Footer component
- [ ] Skip link + focus management
- [ ] Page transition setup (View Transitions API)
- [ ] Responsive breakpoints tested
- [ ] **Done when**: All pages routable, nav works on mobile/desktop, keyboard accessible

### Phase 2: Homepage (Week 2–3)
**Goal**: Distinctive, animated homepage

- [ ] Hero section (asymmetric layout, CTAs)
- [ ] Hero visual: Animated SVG morph (Motion)
- [ ] ProjectCard component + ProjectGrid
- [ ] ResearchCard component + ResearchGrid
- [ ] What I Build section
- [ ] Engineering Approach preview
- [ ] Staggered entrance animations
- [ ] Pixel art integration (idle animations)
- [ ] **Done when**: Homepage matches wireframe, animations smooth, reduced-motion works

### Phase 3: Work Index & Case Studies (Week 3–4)
**Goal**: Production-ready case study system

- [ ] Work index page (all projects)
- [ ] Case study layout (dynamic routing)
- [ ] MDX content for 3 projects (cancerMITE, bioONE, bioinformatics-pipeline)
- [ ] ArchitectureDiagram component (SVG + scroll reveal)
- [ ] CodeHighlight component (Shiki + line reveal)
- [ ] AIDisclosure component (honest breakdown)
- [ ] Interactive demo embeds (lazy-loaded Three.js for bioONE)
- [ ] Grad-CAM viewer component (cancerMITE)
- [ ] **Done when**: All 3 case studies readable, diagrams animate, demos load on demand

### Phase 4: Research Section (Week 4)
**Goal**: Research index + deep-dive pages

- [ ] Research index page
- [ ] Obsidian reverse-engineering page (with private research notice)
- [ ] Physics experiments page
- [ ] AI/ML experiments page
- [ ] **Done when**: Research section navigable, content honest and complete

### Phase 5: Remaining Pages (Week 4–5)
**Goal**: Complete site structure

- [ ] What I Build page (capability categories)
- [ ] Engineering Approach page (full principles)
- [ ] About page (journey, learning philosophy)
- [ ] Contact page (GitHub, email placeholder, form)
- [ ] **Done when**: All sitemap pages exist, consistent design

### Phase 6: Polish & Performance (Week 5–6)
**Goal**: Production-ready quality

- [ ] Performance audit (Lighthouse CI)
- [ ] Accessibility audit (axe, manual testing)

---

## L. Dependency Installation (Exact Commands)

```bash
# 1. Initialize project
pnpm create astro@latest personal-portfolio -- --template minimal --typescript strict --install

# 2. Navigate and install core dependencies
cd personal-portfolio
pnpm add astro@^5.0.0 motion@^12.0.0 lucide-react@^0.460.0 three@^0.170.0
pnpm add -D @types/three@^0.170.0 typescript@^5.6.0 sharp@^0.33.0

# 3. Install Tailwind v4 + Astro integration
pnpm add tailwindcss@^4.0.0 @tailwindcss/vite@^4.0.0 @astrojs/tailwind@^6.0.0

# 4. Install MDX + Shiki (Astro integrations)
pnpm add @astrojs/mdx@^4.0.0

# 5. Verify
pnpm dev
```

### Post-Install Configuration Files

**astro.config.mjs**
```js
import { defineConfig } from 'astro/config';
import mdx from '@astrojs/mdx';
import tailwind from '@astrojs/tailwind';

export default defineConfig({
  integrations: [mdx(), tailwind()],
  vite: {
    plugins: [/* tailwind v4 handled via CSS import */]
  },
  site: 'https://dhruvdagar.dev', // Update with actual domain
  prefetch: true,
});
```

**src/styles/global.css** (Tailwind v4 entry)
```css
@import "tailwindcss";
@import "./animations.css";
@import "./pixel.css";

@theme {
  --color-bg: #FAFAF7;
  --color-surface: #FFFFFF;
  --color-border: #E0DCCC;
  --color-border-strong: #C4BFA0;
  --color-text: #1A1A1A;
  --color-text-secondary: #4A4A4A;
  --color-text-muted: #888888;
  --color-accent: #2D6B4E;
  --color-accent-secondary: #B8860B;
  --color-accent-tertiary: #8B3A3A;
  --color-code-bg: #F5F2EB;
  --color-selection: rgba(45, 107, 78, 0.15);

  --font-display: "Space Grotesk", sans-serif;
  --font-body: "IBM Plex Sans", sans-serif;
  --font-mono: "JetBrains Mono", monospace;

  --easing: cubic-bezier(0.2, 0.6, 0.3, 1);
  --duration-fast: 150ms;
  --duration-base: 250ms;
  --duration-slow: 400ms;
}


---

## M. Missing Information (Needed from You)

| Item | Required? | Details Needed |
|------|-----------|----------------|
| **Additional repositories** | Yes | Any other GitHub repos to feature beyond the 3 analyzed |
| **Project screenshots/GIFs** | Yes | Real captures for each case study (not mocked) |
| **Live demo URLs** | Preferred | cancerMITE (if hosted), bioONE (Vercel URL confirmed), others |
| **Email for contact** | Yes | Professional email or forwarder (can be placeholder initially) |
| **Custom domain** | Preferred | Domain name for deployment config |
| **Obsidian research disclosure scope** | Critical | What *can* be safely shared vs. must remain private |
| **Physics experiment details** | Yes | List of specific experiments with repo links |
| **AI/ML experiment details** | Yes | List with descriptions + repo links |
| **Capability category descriptions** | Yes | 2–3 sentences per "What I Build" category |
| **Engineering approach principles** | Yes | Expand/refine the 3 principles with personal anecdotes |
| **About page content** | Yes | Technical journey narrative, learning philosophy, interests |
| **Pixel art direction approval** | Yes | Review 8 character concepts before production |
| **Spot illustration concepts** | Yes | 6 section themes to illustrate |
| **Favicon/brand mark** | Yes | Any existing mark or new direction |

---

## Critical Design Decisions (Review Required)

1. **Astro vs. Next.js** — Astro chosen for content-first, island architecture. Confirm or justify alternative.

2. **No dark mode** — Intentional for warm editorial aesthetic. Confirm.

3. **Three.js only for bioONE embed** — Heavy lib, code-split. Confirm no other 3D needs.

4. **Pixel art as decorative only** — Not used for critical UI. Confirm.

5. **MDX for case studies** — Enables code snippets, components in content. Confirm.

6. **View Transitions API for page transitions** — Modern, lightweight. Safari support check needed.

7. **Self-hosted fonts** — Performance + privacy. Confirm font licensing (all chosen are SIL OFL).

8. **Contact form** — Static form → Formspree/Netlify Functions/EmailJS? Need decision.

9. **Analytics** — Plausible (paid) vs Umami (self-hosted) vs none. Decide.

10. **RSS/JSON Feed** — For "writing" future. Include in v1 or defer?

---

## Risk Mitigation

| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|
| Scope creep on animations | High | Medium | Strict animation spec; "no new animations after Phase 3" rule |
| Three.js bundle size | Medium | High | Code-split, lazy load, static fallback, `client:visible` only |
| Pixel art creation time | Medium | Medium | Start early; use simple 16×16; defer complex animations |
| Content writing bottleneck | High | High | Draft all MDX content in parallel with Phase 2–3 |
| Obsidian research legal/ethical | Low | Critical | Get explicit written approval on disclosure scope before Phase 4 |
| Performance regression | Medium | High | Lighthouse CI on every PR; budgets in CI |
| Browser compatibility (View Transitions) | Low | Medium | Polyfill or graceful degradation (instant swap) |

---

## Next Steps

1. **Review this plan** — Provide feedback on structure, decisions, missing info
2. **Supply missing information** (Section M) — Can be iterative
3. **Approve pixel art concepts** — I'll prepare 8 character sketches
4. **Confirm tech stack** — Any objections to Astro/Tailwind/Motion?
5. **Phase 0 kickoff** — Once approved, I'll initialize the repository

---

*This plan is a living document. It will be updated as decisions are made during implementation.*
@layer base {
  html { @apply scroll-smooth; }
  body { @apply bg-bg text-text font-body antialiased; }
  ::selection { background-color: var(--color-selection); }
  :focus-visible { @apply outline-none ring-2 ring-border-strong ring-offset-2 ring-offset-bg; }
}

@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
}
```
- [ ] Cross-browser testing (Firefox, Safari, Chrome, Edge)
- [ ] Mobile device testing (iOS Safari, Chrome Android)
- [ ] Image optimization verification
- [ ] Font loading optimization
- [ ] Error pages (404, 500)
- [ ] SEO: meta tags, Open Graph, JSON-LD, sitemap.xml, robots.txt
- [ ] Analytics (privacy-friendly: Plausible or Umami)
- [ ] **Done when**: 100/100/100/100 Lighthouse, zero a11y violations, fast on 3G

### Phase 7: Deployment & Handoff (Week 6)
**Goal**: Live on custom domain

- [ ] Vercel project setup + preview deployments
- [ ] Custom domain configuration
- [ ] Environment variables (email config, analytics)
- [ ] Build verification
- [ ] Documentation: content editing guide, deployment guide
- [ ] **Done when**: Live at domain, edits deploy on push, docs complete
- [ ] Focus visible on all interactive elements (custom ring)
- [ ] Colour contrast: 4.5:1 minimum (WCAG AA)
- [ ] `prefers-reduced-motion` respected globally
- [ ] Alt text for all meaningful images (empty for decorative)
- [ ] ARIA labels for icon-only buttons
- [ ] Keyboard navigation for all custom components
- [ ] Screen reader tested (NVDA/VoiceOver)
- [ ] Language declaration (`lang="en"`)
- [ ] Reduced motion CSS media query disables all non-essential animation

### Responsive Breakpoints

| Breakpoint | Width | Layout Changes |
|------------|-------|----------------|
| Mobile | < 640px | Single column, stacked hero, drawer nav |
| Tablet | 640–1024px | 2-col grids, side-by-side hero |
| Desktop | 1024–1440px | Full layouts, asymmetric hero |
| Wide | > 1440px | Max-width constraints, centered |
  staggerContainer: {
    animate: { transition: { staggerChildren: 0.1 } }
  },
  // ... more
};
```
1. **Astro-first** — Default to `.astro` components (zero JS)
2. **Islands for interactivity** — `client:visible`, `client:idle` only where needed
3. **Composition over inheritance** — Small, single-purpose components
4. **Props typed with TypeScript interfaces** — Shared from `src/data/` or local
5. **No business logic in components** — Data fetched/transformed in page frontmatter
  },
  "devDependencies": {
    "@types/three": "^0.170.0",
    "typescript": "^5.6.0",
    "sharp": "^0.33.0"
  }
}
```
  architecture: { diagram: string; decisions: Decision[] };
  implementation: { highlights: CodeHighlight[]; aiAssistance: AIAssistance };
  challenges: Challenge[];
  limitations: string[];
  results: { metrics: Metric[]; learnings: string[] };
  futureWork: string[];
}
```
│  GitHub  •  Email (placeholder)  •  RSS (future)  •  © 2026   │
└─────────────────────────────────────────────────────────────────┘
```
- **Pixel art**: Custom 16×16 and 32×32 sprites (see Asset Strategy)
- **Never**: Unicode emoji, FontAwesome, generic icon packs

### Illustration Language

- **Technical diagrams**: Clean, minimal, annotation-friendly (Mermaid-style but custom SVG)
- **Pixel art**: 16×16 characters/objects representing concepts (DNA helix, neural net, terminal, beaker, bug)
- **Spot illustrations**: One per major section, hand-drawn SVG, single accent colour
- **Animated SVGs**: Morphing paths, stroke-dasharray reveals, subtle loops

### Animation Language

| Principle | Implementation |
|-----------|----------------|
| **Purposeful** | Every animation communicates state, hierarchy, or delight |
| **Coordinated** | Shared easing (`cubic-bezier(0.2, 0.6, 0.3, 1)`), staggered entrances |
| **Respectful** | `prefers-reduced-motion` → instant transitions, no auto-play |
| **Performant** | Transform/opacity only, `will-change` scoped, GPU layers minimal |
| **Subtle** | 150–300ms typical, no bounce/elastic unless deliberate |

### Content Hierarchy (Homepage)

1. **Hero** — Identity, one-sentence value prop, primary CTAs (GitHub, Selected Work), single memorable visual
2. **Selected Work (3 featured)** — Project cards with: problem, approach, tech, outcome, link to case study
3. **Research & Experiments (2–3 featured)** — Cards linking to research index
4. **What I Build** — 4–5 capability categories with brief descriptions
5. **Engineering Approach Preview** — 3 principles with "Read more" link
6. **Footer** — GitHub, email placeholder, RSS/feed link (future), minimal copyright

### Navigation Principles
- **Persistent minimal nav**: Logo/name (links home), Work, Research, Approach, About, Contact
- **No hamburger on desktop** — All items visible
- **Mobile**: Collapsible drawer with same items
- **Active state** — Clear visual indication of current section
- **Keyboard accessible** — Full focus management