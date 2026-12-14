---
name: "BlueHorizon Weather"
description: "A single-mode, deep-blue meteorological dashboard and city landmark guide built for clarity, atmospheric depth, and search-engine precision."
---

## Overview

BlueHorizon Weather is a public, login-free meteorological dashboard and city discovery platform designed around a single, cohesive deep-blue aesthetic. Inspired by nocturnal nautical instruments and modern atmospheric telemetry, the interface pairs deep midnight-navy surfaces with crisp sky-cyan accents and warm solar-amber highlights for UV, sunshine, and landmark ratings. There is no light/dark mode switcher; every page—Home, About, and Contact—maintains a unified deep-blue visual identity engineered for high legibility, effortless scanning, and uninterrupted ad-slot integration.

## Colors

The palette uses deep midnight-navy surface tiers (`#000D27` through `#243455`) to create atmospheric depth without harsh pure-black contrast. Sky-cyan (`#8ED5FF` / `#38BDF8`) drives primary actions, active hourly indicators, and precipitation telemetry, while warm solar-amber (`#FFC42F`) highlights sun states and Google Maps-style star ratings.

```yaml
colors:
  primary: "#8ED5FF"
  on-primary: "#00354A"
  primary-container: "#38BDF8"
  on-primary-container: "#004965"
  secondary: "#A4C9FF"
  on-secondary: "#00315D"
  secondary-container: "#0267B8"
  on-secondary-container: "#D6E5FF"
  tertiary: "#FFC42F"
  on-tertiary: "#402D00"
  tertiary-container: "#E1A800"
  on-tertiary-container: "#584000"
  error: "#FFB4AB"
  on-error: "#690005"
  error-container: "#93000A"
  on-error-container: "#FFDAD6"
  background: "#001231"
  on-background: "#D8E2FF"
  surface: "#001231"
  surface-dim: "#001231"
  surface-bright: "#283959"
  surface-container-lowest: "#000D27"
  surface-container-low: "#071B3A"
  surface-container: "#0C1F3E"
  surface-container-high: "#182A49"
  surface-container-highest: "#243455"
  on-surface: "#D8E2FF"
  surface-variant: "#304671"
  on-surface-variant: "#B0C6F9"
  outline: "#7B91C0"
  outline-variant: "#304671"
  inverse-surface: "#D8E2FF"
  inverse-on-surface: "#1F3050"
  inverse-primary: "#00668A"
  shadow: "#000000"
  scrim: "#000000"
```

## Typography

**Alata** brings geometric clarity to city names, temperature readouts, and section headings. **Instrument Sans** handles all interface copy, forecast summaries, landmark descriptions, and FAQ answers with high legibility at small sizes. **Red Hat Mono** is reserved for tabular meteorological telemetry, coordinates, timestamps, and structured metrics.

```yaml
typography:
  display-lg:
    fontFamily: "Alata"
    fontSize: 56px
    fontWeight: 400
    lineHeight: 62px
    letterSpacing: -1.0px
  display-lg-mobile:
    fontFamily: "Alata"
    fontSize: 32px
    fontWeight: 400
    lineHeight: 38px
    letterSpacing: -0.5px
  headline-lg:
    fontFamily: "Alata"
    fontSize: 36px
    fontWeight: 400
    lineHeight: 44px
    letterSpacing: -0.5px
  headline-lg-mobile:
    fontFamily: "Alata"
    fontSize: 28px
    fontWeight: 400
    lineHeight: 34px
    letterSpacing: -0.25px
  headline-md:
    fontFamily: "Alata"
    fontSize: 24px
    fontWeight: 400
    lineHeight: 30px
    letterSpacing: 0px
  headline-sm:
    fontFamily: "Alata"
    fontSize: 20px
    fontWeight: 400
    lineHeight: 26px
    letterSpacing: 0px
  title-md:
    fontFamily: "Instrument Sans"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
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
    lineHeight: 21px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Instrument Sans"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0.1px
  label-md:
    fontFamily: "Instrument Sans"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.2px
  label-sm:
    fontFamily: "Instrument Sans"
    fontSize: 11px
    fontWeight: 500
    lineHeight: 14px
    letterSpacing: 0.3px
  mono-md:
    fontFamily: "Red Hat Mono"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 20px
    letterSpacing: 0px
  mono-sm:
    fontFamily: "Red Hat Mono"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 16px
    letterSpacing: 0px
```

## Layout & Spacing

The application uses a **Responsive Max-Width Grid** (max 1280px on desktop, fluid single-column on mobile) with a strict 4px/8px spacing scale. Primary forecast telemetry and hourly/5-day modules sit in a balanced main column alongside dedicated, non-intrusive ad slots (top leaderboard and sidebar rectangle) that remain structurally intact on the homepage.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 48px
  page-margin: 24px
```

## Elevation & Depth

Hierarchy is achieved through **Tonal Layering** combined with crisp **Low-Contrast Outlines** (`outline-variant` at `#304671`). Base canvas sits at `surface` (`#001231`), primary dashboard cards sit at `surface-container` (`#0C1F3E`), interactive nested tiles (hourly pills, metric tiles, FAQ items) step up to `surface-container-high` (`#182A49`), and active/focused states rise to `surface-container-highest` (`#243455`). No heavy drop shadows or blur-heavy glassmorphism are used.

## Shapes

Cards, forecast panels, and landmark cards use generous `md` (12px) to `lg` (16px) corners for approachable precision, while search inputs, pills, and action buttons use `md` (12px) or `full` (9999px) pill geometry.

```yaml
rounded:
  sm: 6px
  DEFAULT: 10px
  md: 12px
  lg: 16px
  xl: 24px
  full: 9999px
```

## Motion & Micro-interaction

Transitions are crisp and purposeful: hover and focus states respond in 120ms, while accordion disclosures and city-switch updates settle smoothly in 220ms using an ease-out deceleration curve. Animations target `opacity`, `transform`, and color tokens only, respecting `prefers-reduced-motion`.

```yaml
motion:
  state-change:
    duration: 120ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 220ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
```

## Voice & Content Strategy

Copy is clear, meteorological, and concise. Headings use Title Case for page titles and Sentence case for card subtitles and FAQ questions. Metric units default to Celsius (`°C`), km/h for wind, `%` for humidity, and `mm` / `%` for precipitation, with `tabular-nums` on all numeric readouts. Landmark cards present factual ratings, review counts, and concise historical context without marketing fluff.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Accordion** → `@components/accordion.html` — `accordion-single`, `accordion-group`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`
