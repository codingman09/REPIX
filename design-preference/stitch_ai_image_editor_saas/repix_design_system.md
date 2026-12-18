---
name: "REPIX Studio Design System"
description: "A crisp, studio-grade SaaS design system pairing a dark precision sidebar with a clean neutral workspace, crimson primary actions, and slate-teal accents."
---

## Overview

REPIX is an AI-powered image editing SaaS platform built for creators, e-commerce sellers, marketers, and web developers. The interface balances the calm, uncluttered precision of Linear and Framer with the immediate visual clarity of PhotoRoom.

The design pairs a dark, focused navigation rail (`#131114`) with a bright, neutral editing canvas (`#F9F9FA` and `#FFFFFF`) so user photography and image previews remain the true focal point. Hierarchy is driven by crisp hairline borders, disciplined spacing, and a single distinctive Crimson Studio primary action color (`#96092C` / `#B82942`) supported by Slate Teal (`#146875`) for secondary highlights and technical metadata.

### Do's and Don'ts
- **Do** keep the workspace canvas neutral and spacious so uploaded images and before/after previews command attention.
- **Do** use `tabular-nums` and the `mono` font role for pixel dimensions, file sizes, compression percentages, and credit counts.
- **Don't** use decorative gradients, rainbow KPI cards, glowing blobs, or heavy drop shadows.
- **Don't** nest bordered cards more than two levels deep.

## Colors

The palette pairs neutral studio surfaces with a decisive Crimson primary (`#96092C` for accessible light-mode fills with white text, `#B82942` for containers) and a cool Slate Teal secondary (`#146875`) for technical indicators, format badges, and secondary states. The persistent left navigation sidebar uses dedicated dark studio tokens (`sidebar`, `sidebar-surface`, `on-sidebar`) regardless of main canvas polarity.

```yaml
colors:
  sidebar: "#131114"
  on-sidebar: "#F5F5F7"
  sidebar-surface: "#1E1B20"
  sidebar-muted: "#A19CA6"
  sidebar-border: "#2D2930"
  success: "#15803D"
  on-success: "#FFFFFF"
  success-container: "#DCFCE7"
  on-success-container: "#14532D"
  warning: "#B45309"
  on-warning: "#FFFFFF"
  warning-container: "#FEF3C7"
  on-warning-container: "#78350F"
  light:
    primary: "#96092C"
    on-primary: "#FFFFFF"
    primary-container: "#FFEDEC"
    on-primary-container: "#67001A"
    secondary: "#146875"
    on-secondary: "#FFFFFF"
    secondary-container: "#D5F7FF"
    on-secondary-container: "#00363F"
    tertiary: "#005442"
    on-tertiary: "#FFFFFF"
    tertiary-container: "#BAFFE6"
    on-tertiary-container: "#00382B"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    error-container: "#FFDAD6"
    on-error-container: "#93000A"
    background: "#F9F9FA"
    on-background: "#1D1B1E"
    surface: "#FFFFFF"
    surface-dim: "#E4E4E8"
    surface-bright: "#FFFFFF"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#F4F4F6"
    surface-container: "#ECECEF"
    surface-container-high: "#E4E4E8"
    surface-container-highest: "#DCDCE2"
    on-surface: "#1D1B1E"
    surface-variant: "#F0EBEE"
    on-surface-variant: "#594142"
    outline: "#716E75"
    outline-variant: "#E2E1E6"
    inverse-surface: "#1D1B1E"
    inverse-on-surface: "#F5F5F7"
    inverse-primary: "#FFB2B6"
  dark:
    primary: "#FFB2B6"
    on-primary: "#67001A"
    primary-container: "#B82942"
    on-primary-container: "#FFD4D5"
    secondary: "#8BD1E1"
    on-secondary: "#00363F"
    secondary-container: "#005E6B"
    on-secondary-container: "#8ED5E4"
    tertiary: "#80D7BB"
    on-tertiary: "#00382B"
    tertiary-container: "#006F58"
    on-tertiary-container: "#97EFD1"
    error: "#FFB4AB"
    on-error: "#690005"
    error-container: "#93000A"
    on-error-container: "#FFDAD6"
    background: "#151316"
    on-background: "#E7E1E5"
    surface: "#1D1B1E"
    surface-dim: "#151316"
    surface-bright: "#3B383C"
    surface-container-lowest: "#0F0D10"
    surface-container-low: "#1D1B1E"
    surface-container: "#211F22"
    surface-container-high: "#2C292C"
    surface-container-highest: "#373437"
    on-surface: "#E7E1E5"
    surface-variant: "#322F33"
    on-surface-variant: "#CBC5C9"
    outline: "#948F93"
    outline-variant: "#3A363C"
    inverse-surface: "#E7E1E5"
    inverse-on-surface: "#1D1B1E"
    inverse-primary: "#96092C"
```

## Typography

**Plus Jakarta Sans** anchors headlines and metric figures with geometric clarity. **Instrument Sans** handles all UI body copy, navigation labels, and form controls for high legibility at small sizes. **Source Code Pro** is reserved for technical image specs (pixel dimensions, file sizes, format tags, and credit counters).

```yaml
typography:
  display-lg:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 44px
    fontWeight: 700
    lineHeight: 52px
    letterSpacing: -0.8px
  display-lg-mobile:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 30px
    fontWeight: 700
    lineHeight: 36px
    letterSpacing: -0.5px
  headline-lg:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: -0.4px
  headline-md:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 22px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: -0.3px
  headline-sm:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: -0.2px
  title-md:
    fontFamily: "Instrument Sans"
    fontSize: 15px
    fontWeight: 600
    lineHeight: 22px
    letterSpacing: -0.1px
  body-lg:
    fontFamily: "Instrument Sans"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-md:
    fontFamily: "Instrument Sans"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Instrument Sans"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 18px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Instrument Sans"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0px
  label-md:
    fontFamily: "Instrument Sans"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.1px
  label-sm:
    fontFamily: "Instrument Sans"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 14px
    letterSpacing: 0.2px
  mono-md:
    fontFamily: "Source Code Pro"
    fontSize: 13px
    fontWeight: 500
    lineHeight: 18px
    letterSpacing: 0px
  mono-sm:
    fontFamily: "Source Code Pro"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0px
```

## Layout & Spacing

The application uses a persistent `240px` dark left sidebar paired with a fluid main workspace (`max-w-7xl` inner container) on desktop (`>=1024px`), collapsing the sidebar into a slide-over drawer on tablet (`768px`) and mobile (`390px`). A strict `4px` base grid governs all spacing, keeping component padding (`12px`–`16px`) distinct from section gaps (`24px`–`32px`).

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 12px
  gutter-lg: 16px
  gutter-xl: 24px
  section: 32px
  page-margin: 24px
```

## Elevation & Depth

Hierarchy relies on **low-contrast hairline outlines** (`1px solid outline-variant`) and subtle **tonal surface steps** (`background` `#F9F9FA` -> `surface` `#FFFFFF` -> `surface-container-low` `#F4F4F6`) rather than heavy drop shadows. Interactive modals and floating menus may use a tight, low-opacity neutral shadow to separate from the editing canvas.

## Shapes

Crisp, modern geometry with `8px` default radius for buttons and inputs, `12px` for cards and workspace panels, and `9999px` pill badges for plan tiers, status tags, and format indicators.

```yaml
rounded:
  sm: 6px
  DEFAULT: 8px
  md: 12px
  lg: 16px
  xl: 20px
  full: 9999px
```

## Motion & Micro-interaction

Motion is immediate and purposeful: hover and focus transitions complete in `120ms`, while drawers and modals enter in `200ms` with smooth deceleration. Nothing loops or bounces purely for decoration, and `prefers-reduced-motion` is respected across all transitions.

```yaml
motion:
  state-change:
    duration: 120ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 200ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 150ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

- **Tone of voice:** Direct, capable, and calm. Speaks in clear outcomes ("Remove Background", "Save 64% · 142 KB") rather than marketing hype.
- **Capitalisation:** Sentence case for headings, descriptions, and empty states; title case for tool names in navigation ("AI Background Remover", "Image Resizer").
- **Button and action labels:** Action-oriented verb + object ("Upload Image", "Remove Background", "Download PNG", "Upgrade to Premium").
- **Numbers, dates, and units:** Use `tabular-nums` for all metrics, `KB`/`MB` for file sizes, `×` for pixel dimensions (`1080 × 1080`), and concise relative or short date stamps (`Today, 2:14 PM`, `Dec 15`).

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Table** → `@components/table.html` — `table-standard`, `table-interactive`, `table-selectable`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`
