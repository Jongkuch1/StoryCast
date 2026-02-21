# StoryCast — Accessible Audio & Video Stories Microsite

An accessible 3-page microsite showcasing audio and video stories with full WCAG 2.1 AA compliance.

## 🎯 Project Overview

StoryCast is a microsite built for an Advanced Frontend course, demonstrating best practices in web accessibility, semantic HTML5, and modern CSS architecture. Every story includes transcripts, captions, and is fully navigable by keyboard and screen readers.

**Student:** Jongkuch Anyar  
**Course:** Advanced Frontend Development  
**Due Date:** February 21, 2026

### Screenshots

![Home Page](assets/screenshots/home-page.png)
*Home page with 6 featured story cards in responsive grid*

![Story Page](assets/screenshots/story-page.png)
*Story detail page with video player, captions, and full transcript*

![About Page](assets/screenshots/about-page.png)
*About page with accessibility statement and features*

---

## 📁 Folder Structure

```text
Project StoryCast/
├── index.html                              # Home page — 2 featured story cards
├── about.html                              # About page — mission + accessibility statement
├── story/
│   ├── ocean-voice.html                    # Video story — The Ocean's Voice
│   ├── power-of-a-voice.html              # Audio story — The Power of a Voice
│   └── urban-rhythms.html                 # Audio story — Urban Rhythms
├── sass/                                   # Sass source files (Dart Sass required)
│   ├── _colors.scss                        # Color tokens (WCAG AA compliant)
│   ├── _typography.scss                    # Typography scale and font stacks
│   ├── _spacing.scss                       # Spacing scale (8px system)
│   ├── _layout.scss                        # Breakpoints and grid settings
│   ├── _components.scss                    # Component styles (BEM + container query)
│   └── main.scss                           # @use imports + @layer declarations
├── css/
│   └── main.css                            # Compiled CSS output (Dart Sass, 653 lines)
├── assets/
│   ├── audio/
│   │   ├── power-of-a-voice.mp3            # Original audio recording (1:15)
│   │   └── power-of-a-voice-captions.vtt  # Synchronized captions for audio (WebVTT)
│   ├── video/
│   │   ├── ocean-voice-captions.vtt        # Synchronized captions for video (WebVTT)
│   │   └── ocean-voice-descriptions.vtt   # Audio descriptions for video (WebVTT)
│   ├── transcripts/
│   │   ├── ocean-voice-transcript.txt      # Downloadable plain-text transcript
│   │   ├── power-of-a-voice-transcript.txt
│   │   └── urban-rhythms-transcript.txt    # Downloadable plain-text transcript
│   └── images/
│       ├── story-ocean.jpg                 # Ocean's Voice cover image
│       └── story-power-of-a-voice.jpg      # Power of a Voice cover image
├── README.md
├── Research-Planning-Document.md           # IA, sitemap, user journeys
├── Documentation.md                        # Full project documentation
└── Research Document (PDF).pdf             # Submitted research & planning document
```

---

## 🗺️ Information Architecture

### Sitemap

```text
StoryCast
│
├── index.html (Home)
│   ├── Hero — welcome + tagline
│   ├── Featured Stories — 2 media cards (CSS Grid)
│   └── Footer — copyright + accessibility link
│
├── story/
│   ├── ocean-voice.html (The Ocean's Voice)
│   │   ├── Story header — title + meta
│   │   ├── Media player — <video> with captions + descriptions tracks
│   │   ├── Full transcript
│   │   ├── Related Stories (<aside>)
│   │   └── Footer
│   │
│   └── power-of-a-voice.html (The Power of a Voice)
│       ├── Story header — title + meta
│       ├── Media player — <audio> with captions track
│       ├── Full transcript
│       ├── Related Stories (<aside>)
│       └── Footer
│
└── about.html (About / Accessibility)
    ├── Mission statement
    ├── Accessibility commitment
    ├── Accessibility features (Content/Technical/Media)
    ├── Continuous improvement section
    ├── Contact card (<address>)
    └── Footer
```

### Content Hierarchy

| Page | H1 | H2 Sections | H3 Elements |
| ------ | ---- | ----------- | ----------- |
| index.html | Welcome to StoryCast | Featured Stories | 2 × story card titles |
| ocean-voice.html | The Ocean's Voice | Full Transcript, Related Stories | 1 × related card title |
| power-of-a-voice.html | The Power of a Voice | Full Transcript, Related Stories | 2 × related card titles |
| about.html | About StoryCast | Our Mission, Accessibility Commitment, Accessibility Features, Continuous Improvement, Contact Us | Content/Technical/Media Player features |

---

## ♿ Accessibility Checklist

### WCAG 2.1 AA Compliance

- [x] **Color Contrast**: All text meets 4.5:1 minimum contrast ratio
- [x] **Semantic HTML**: Proper use of landmarks (`header`, `nav`, `main`, `article`, `section`, `aside`, `footer`)
- [x] **Heading Hierarchy**: Logical heading structure with no skipped levels
- [x] **Keyboard Navigation**: All interactive elements accessible via keyboard
- [x] **Focus Indicators**: Visible `focus-visible` states on all interactive elements (3px outline)
- [x] **Skip Links**: Skip-to-content link present on all pages
- [x] **Alt Text**: Descriptive alternative text for all images
- [x] **Media Accessibility**:
  - [x] `<video>` includes English captions `<track>` (default enabled)
  - [x] `<video>` includes audio descriptions `<track>`
  - [x] `<audio>` includes captions `<track>`
  - [x] Full inline text transcripts on every story page
  - [x] Downloadable plain-text transcripts
  - [x] No autoplay on any media element
  - [x] Native HTML5 controls (no custom JavaScript player)
- [x] **ARIA**: Used only when necessary (`aria-current="page"`, `aria-label` on all media players)
- [x] **Responsive Design**: Mobile-first, tested across screen widths
- [x] **Reduced Motion**: Respects `prefers-reduced-motion` preference
- [x] **Link Purpose**: Descriptive link text (no "click here")

### Technical Implementation

- [x] **Semantic HTML5**: `header`, `nav`, `main`, `article`, `section`, `aside`, `footer`, `figure`, `figcaption`, `address`
- [x] **`<video>` + `<audio>` + `<track>`**: All three media elements implemented — `<video>` with 2 `<track>` elements (captions + descriptions) on ocean-voice.html; `<audio>` with `<track>` (captions) on power-of-a-voice.html
- [x] **CSS Grid**: Featured stories grid (1→2 columns responsive), about page feature cards (1→3 columns)
- [x] **Flexbox**: Navigation, header, card components, pill tags
- [x] **Container Queries**: `.card` uses `container-type: inline-size` — layout adapts at 400px container width
- [x] **Sass Architecture**: 5 partials (`_colors`, `_typography`, `_spacing`, `_layout`, `_components`) + `main.scss`
- [x] **`@use` Module System**: Dart Sass module system throughout (no `@import`)
- [x] **BEM Naming**: `.card`, `.card__media`, `.card__content`, `.story__header`, `.media-player`, etc.
- [x] **Cascade Layers**: `@layer reset, base, layout, components, utilities`
- [x] **No Frameworks**: Pure HTML5, Sass, no JavaScript

---

## 🚀 How to Run Locally

### Prerequisites

⚠️ This project uses Sass `@use` / `@forward` (Module System), which requires **Dart Sass**.

**Install Dart Sass** via npm:

```bash
npm install -g sass
```

### Compile Sass

Watch mode (recompiles automatically on save):

```bash
sass sass/main.scss css/main.css --watch
```

Single compilation:

```bash
sass sass/main.scss css/main.css
```

### View the Site

**Option 1:** Open `index.html` directly in a browser

**Option 2:** Start a local HTTP server (recommended — required for VTT caption files to load correctly):

```bash
python3 -m http.server 3000
```

Then open `http://localhost:3000`

---

## 🎨 Design System

![Color Palette](assets/screenshots/color-palette.png)
*WCAG AA compliant color system*

### Color Palette (WCAG AA Compliant)

| Token | Value | Usage | Contrast |
| ------- | ------- | ------- | ---------- |
| `$color-primary` | `#0066cc` | Links, CTAs | 4.5:1 ✓ |
| `$color-primary-dark` | `#004a99` | Hover states | 7.1:1 ✓ |
| `$color-secondary` | `#2d5a3d` | Accents | 7.8:1 ✓ |
| `$color-text-primary` | `#1a1a1a` | Body text | 16.1:1 ✓ |
| `$color-text-secondary` | `#4a4a4a` | Meta text | 9.7:1 ✓ |
| `$color-focus` | `#ff6b35` | Focus outline | High visibility |

### Typography

- **Font stack**: System fonts (`-apple-system`, `BlinkMacSystemFont`, `Segoe UI`, `Roboto`)
- **Base size**: 16px (1rem)
- **Line height**: 1.6 (body) / 1.2 (headings)
- **Scale**: H1 40px · H2 32px · H3 24px · H4 20px

### Spacing Scale (8px base)

`xs` 8px · `sm` 16px · `md` 24px · `lg` 32px · `xl` 48px · `2xl` 64px · `3xl` 96px

### Breakpoints (Mobile-First)

`sm` 576px · `md` 768px · `lg` 992px · `xl` 1200px

---

## 🧪 Testing

### Screen Readers

- NVDA (Windows)
- JAWS (Windows)
- VoiceOver (macOS / iOS)

### Keyboard Navigation

- Tab through all interactive elements
- Verify visible focus indicators
- Test skip link functionality
- Confirm media controls are keyboard-operable

### Automated Tools

- [axe DevTools](https://www.deque.com/axe/devtools/)
- [WAVE Browser Extension](https://wave.webaim.org/)
- Lighthouse Accessibility Audit

### Manual Checks

- WebAIM Contrast Checker for all color pairs
- Zoom to 200% — text remains readable
- Test across viewport widths (320px → 1440px)
- Verify captions display correctly

---

## 📦 Deliverables

### Research & Planning

- ✅ Sitemap (in README.md and Research-Planning-Document.md)
- ✅ User journey maps (visually impaired + general user)
- ✅ [High-fidelity mockups (Figma)](https://www.figma.com/design/QW3h3sRWH7VkW6QPu1Gqsq/High-fidelity-mockups?node-id=0-1&p=f&t=sPvF8zAYRJbGJ8fI-0)

### Code Repository

- ✅ `/index.html` - Home page with 2 story cards
- ✅ `/story/ocean-voice.html` - Video story with `<video>` + 2 `<track>` elements
- ✅ `/story/power-of-a-voice.html` - Audio story with `<audio>` + `<track>` element
- ✅ `/story/urban-rhythms.html` - Audio story with full inline transcript
- ✅ `/about.html` - About/accessibility page
- ✅ `/sass/` - 5 partials + main.scss
- ✅ `/css/main.css` - Compiled CSS (653 lines, Dart Sass)
- ✅ `/assets/audio/power-of-a-voice.mp3` - Original 1:15 recording
- ✅ `/assets/audio/power-of-a-voice-captions.vtt` - Audio captions (WebVTT)
- ✅ `/assets/video/ocean-voice-captions.vtt` - Video captions (WebVTT)
- ✅ `/assets/video/ocean-voice-descriptions.vtt` - Audio descriptions (WebVTT)
- ✅ `/assets/transcripts/` - Plain-text transcripts for both stories
- ✅ `/assets/images/` - Cover images for both stories

### Documentation

- ✅ README.md - Project overview and setup
- ✅ Research-Planning-Document.md - IA and user journeys
- ✅ Documentation.md - Full accessibility checklist
- ✅ `Research Document (PDF).pdf` - Submitted research, IA, mockups, and user journeys

---

## 🔗 Resources

- [WCAG 2.1 Guidelines](https://www.w3.org/WAI/WCAG21/quickref/)
- [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/)
- [MDN Accessibility](https://developer.mozilla.org/en-US/docs/Web/Accessibility)
- [WebVTT Format](https://developer.mozilla.org/en-US/docs/Web/API/WebVTT_API)
- [Sass Module System](https://sass-lang.com/documentation/modules/)
- [CSS Cascade Layers](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Styling_basics/Cascade_layers)
- [CSS Container Queries](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_containment/Container_queries)

---

## 📄 License

Educational project — Advanced Frontend course, February 2026.
