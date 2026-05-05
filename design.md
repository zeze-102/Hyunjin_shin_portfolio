# Portfolio Design System

This document defines the visual language for Hyunjin Shin's portfolio.
All pages should reference this file for consistent styling.

**Last updated**: 2026-05-04 (synced to code)
**Author**: Hyunjin Shin

---

## Philosophy

A minimal, editorial portfolio that lets the work speak.
Quiet typography, generous whitespace, and restrained color —
with subtle warmth from soft gradient blobs and an
occasional accent.

The design borrows from print magazines and contemporary
design agency websites. It avoids decorative effects in
favor of typographic hierarchy and intentional spacing.

---

## Colors

### Foundations

| Token | Value | Usage |
|---|---|---|
| `--bg` | `#ffffff` | Page background |
| `--ink` | `#0a0a0a` | Primary text, headlines |
| `--ink-soft` | `#4a4a4a` | Body text, supporting copy |
| `--ink-mute` | `#999999` | Meta info, tertiary text |
| `--line` | `#e8e8e8` | Borders, dividers |
| `--line-soft` | `#f0f0f0` | Subtle dividers |

### Accent

| Token | Value | Usage |
|---|---|---|
| `--accent` | `#ff4500` | Hover states only |

The accent (vermilion) appears **only on interaction** —
hover, active, and decorative pixel highlights. Never use
for body text or static UI.

**Exception**: Pull quote (`blockquote`) uses `--accent` for the
left border line — treated as a structural emphasis mark, not
an interactive state.

### Background Blobs (Pastel)

| Token | Value | Color |
|---|---|---|
| `--blur-1` | `#d4e4ff` | Soft sky blue |
| `--blur-2` | `#ffe0d0` | Soft peach |
| `--blur-3` | `#e8d4ff` | Soft lavender |

These three colors blur together to form the page's
ambient background atmosphere.

---

## Typography

### Font Families

| Role | Family | Source |
|---|---|---|
| Display (headlines) | **Fraunces** | Google Fonts |
| Sans (body, UI) | **Archivo** | Google Fonts |
| Mono (meta, labels) | **JetBrains Mono** | Google Fonts |

```html
<link href="https://fonts.googleapis.com/css2?
family=Archivo:ital,wght@0,400;0,500;0,600;0,700;0,800;1,400;1,500&
family=Fraunces:ital,opsz,wght@0,9..144,300;0,9..144,400;1,9..144,300;1,9..144,400&
family=JetBrains+Mono:wght@400;500&display=swap" rel="stylesheet">
```

### CSS Variables

```css
--display: 'Archivo', -apple-system, sans-serif;
--serif: 'Fraunces', Georgia, serif;
--mono: 'JetBrains Mono', 'SF Mono', monospace;
```

### Hierarchy

| Use | Family | Size | Weight | Line-height | Letter-spacing |
|---|---|---|---|---|---|
| Hero title | Fraunces | clamp(32px, 5.5vw, 80px) | 300 | 1 | -0.03em |
| Project title | Fraunces | clamp(28px, 4.5vw, 60px) | 300 | 1.1 | -0.03em |
| Section heading | Archivo | 16px | 500 | 1.4 | -0.01em |
| Project item h3 | Archivo | 20px | 600 | 1.3 | -0.02em |
| Footer CTA | Archivo | clamp(20px, 2.4vw, 28px) | 600 | 1.3 | -0.02em |
| Body | Archivo | 15px | 400 | 1.7 | -0.005em |
| Hero intro | Archivo | 15px | 400 | 1.7 | -0.005em |
| Year (timeline) | Archivo | 18px | 600 | — | -0.01em |
| Description | Archivo | 15~16px | 400 | 1.65 | — |
| Meta/labels | JetBrains Mono | 11px | 400 | — | 0.15em |
| Tag | JetBrains Mono | 10px | 400 | — | 0.08em |
| Mini caption | JetBrains Mono | 11px | 400 | — | 0.18em |

### Italic Pattern

Key words within serif headings use italic + muted color
to create a typographic "highlight" without bold or accent
color. The period mark `.` also receives this treatment.

```html
<h1>Hyunjin<br>Shin<span class="light">.</span></h1>
<!-- .light → font-style: italic; color: var(--ink-mute); -->

<h2>Selected work & <em>experience over the years</em>.</h2>
```

---

## Spacing

### System

Multiples of 8 are preferred: 8, 12, 16, 24, 32, 40, 56, 64, 80, 100, 120

### Vertical Rhythm

| Context | Value |
|---|---|
| Section padding (top/bottom) | 80–120px |
| Subsection spacing | 60px |
| Component gap (large) | 40px |
| Component gap (medium) | 24px |
| Component gap (small) | 12–16px |
| Inline gap (tight) | 8px |

### Container

```css
.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 40px;  /* desktop */
}

@media (max-width: 768px) {
  .container { padding: 0 24px; }
}
```

### Body Content (long-form)

```css
.content {
  max-width: 720px;
  line-height: 1.75;
}
```

---

## Layout

- **Container**: 1200px max
- **Body content**: 720px max
- **Grid**: 12-column on desktop
- **Breakpoint**: 768px (mobile/tablet)

---

## Components

### Hero Title

Two-line serif headline with italic emphasis on key word
or punctuation.

```html
<h1>Hyunjin<br>Shin<span class="light">.</span></h1>
```

```css
.hero h1 {
  font-family: var(--serif);
  font-size: clamp(32px, 5.5vw, 80px);
  font-weight: 300;
  line-height: 1;
  letter-spacing: -0.03em;
  font-variation-settings: "opsz" 144;
}
.hero h1 .light {
  font-style: italic;
  font-weight: 300;
  color: var(--ink-mute);
}
```

### Section Header

Compact, label-led structure: number on left, brief title
on right. Acts as a quiet section divider rather than a
dominant heading.

```html
<div class="section-head">
  <div class="num">— 01 / Career</div>
  <h2>Selected work & <em>experience over the years</em>.</h2>
</div>
```

```css
.section-head {
  display: grid;
  grid-template-columns: 200px 1fr;
  gap: 60px;
  align-items: baseline;
  padding: 80px 0 48px;
}
.section-head h2 {
  font-size: 16px;
  font-weight: 500;
  letter-spacing: -0.01em;
}
.section-head h2 em {
  font-family: var(--serif);
  font-style: italic;
  font-weight: 400;
  color: var(--ink-mute);
}
```

### Timeline Item

Vertical line with circular marker. Each item links to a
detailed project page.

```html
<a href="projects/01-ai-3d-space.html" class="item">
  <div class="item-grid">
    <div class="item-year"><strong>2025</strong></div>
    <div class="item-content">
      <h3>Project title <em>highlight</em></h3>
      <p class="company">Role at Company</p>
      <p class="desc">Short description...</p>
      <div class="tags">
        <span class="tag">Tag 1</span>
        <span class="tag">Tag 2</span>
      </div>
    </div>
  </div>
</a>
```

**Marker**: 11px circle, 1px border `--ink`. On hover →
fills `--accent`, scales 1.3x.

**Vertical line**: 1px wide, `--line` color, with a
progress overlay that fills `--ink` as page scrolls.

### Tag (Pill)

```css
.tag {
  font-family: var(--mono);
  font-size: 10px;
  text-transform: uppercase;
  letter-spacing: 0.08em;
  padding: 5px 12px;
  border: 1px solid var(--line);
  border-radius: 100px;
  color: var(--ink-soft);
  background: rgba(255,255,255,0.6);
}
```

### Link Button

```css
.link {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  padding: 11px 18px;
  border: 1px solid var(--line);
  border-radius: 100px;
  font-family: var(--mono);
  font-size: 11px;
  text-transform: uppercase;
  letter-spacing: 0.08em;
  background: rgba(255,255,255,0.7);
  backdrop-filter: blur(8px);
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
}
.link:hover {
  background: var(--ink);
  color: var(--bg);
  border-color: var(--ink);
  transform: translateY(-2px);
}
```

### Project Detail Header

```html
<div class="num">— 01 / 2025</div>
<h1>Designing trust in <em>AI 3D Space</em></h1>
<p class="subtitle">Generative AI for 3D home appliance
visualization at LGE.com</p>
```

```css
h1 {
  font-family: var(--serif);
  font-size: clamp(28px, 4.5vw, 60px);
  font-weight: 300;
  line-height: 1.1;
  letter-spacing: -0.03em;
}
h1 em {
  font-style: italic;
  font-weight: 300;
  color: var(--ink-mute);
}
```

### Pull Quote

```html
<blockquote>
  How do you design an experience that builds enough
  confidence, even on top of imperfect technology?
</blockquote>
```

```css
blockquote {
  font-family: var(--serif);
  font-style: italic;
  font-size: clamp(18px, 2vw, 24px);
  font-weight: 300;
  line-height: 1.5;
  border-left: 2px solid var(--accent);  /* exception: structural use of accent */
  padding-left: 28px;
  margin: 48px 0;
  color: var(--ink);
}
```

---

## Background Texture

### Blurred Gradient Blobs

Three pastel circles, blurred and faintly visible, positioned
around the page to create soft atmosphere.

```css
.blob {
  position: fixed;
  border-radius: 50%;
  filter: blur(100px);
  opacity: 0.55;
  pointer-events: none;
  z-index: 0;
}
.blob-1 {
  width: 520px; height: 520px;
  background: var(--blur-1);
  top: -120px; right: -150px;
}
/* etc. */
```

Each blob has subtle parallax on scroll
(speed: 0.04 ~ 0.12).

### Pixel Row

Decorative horizontal divider between sections.

- 4×4px squares, 4px gap
- Mixed opacity: 0.15 (default), 0.4 (every 3rd), 0.7 (every 7th)
- Every 13th pixel uses `--accent`

---

## Patterns

### Number-led Sections

Sections lead with a numbered label in monospace,
creating an editorial/magazine rhythm.
