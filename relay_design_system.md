---
name: "Relay Minimal"
description: "An austere, Swiss-inspired minimal design system for high-trust automation workflows, built on pure gallery surfaces, sharp hairlines, and disciplined neo-grotesque typography."
---

## Overview

Relay Minimal is designed for an automation platform where clarity, speed, and zero visual friction are paramount. The interface strips away decorative chrome, gradients, and heavy containers in favor of generous negative space, crisp 1px hairline boundaries, and a solitary high-contrast action focal point.

- **Personality:** Disciplined, quiet, precise, and trustworthy.
- **Target Audience:** Operations leads, builders, and users enrolling in automated workflows who value speed and clarity over marketing noise.
- **Design Style:** Swiss Minimalism — gallery-white matte surfaces, near-black ink, hairline rules, and strict typographic hierarchy.

## Colors

The palette anchors the viewport on a pure gallery-white and warm-paper neutral ground, pairing dense near-black ink with muted slate-grey secondary labels. Chromatic fill is withheld from decorative surfaces and reserved for the primary action and functional status indicators.

- **Primary:** Deep obsidian (`#000000` in light mode) provides unmistakable hierarchy for primary actions and active focus states.
- **Surfaces:** Pure white (`#FFFFFF`) and subtle neutral steps (`#FDF8F8`, `#F7F3F2`) create flat, shadowless separation.
- **Hairlines:** Neutral-variant outlines (`#C8C5CB`) define input boundaries and structural dividers without visual weight.
- **Status:** Functional green, amber, and red are reserved strictly for validation, confirmation, and error states.

```yaml
colors:
  success: "#15803D"
  on-success: "#FFFFFF"
  warning: "#B45309"
  on-warning: "#FFFFFF"
  light:
    primary: "#000000"
    on-primary: "#FFFFFF"
    primary-container: "#1B1B1E"
    on-primary-container: "#858387"
    secondary: "#5F5E5F"
    on-secondary: "#FFFFFF"
    secondary-container: "#E5E1E3"
    on-secondary-container: "#656465"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    error-container: "#FFDAD6"
    on-error-container: "#93000A"
    background: "#FDF8F8"
    on-background: "#1C1B1C"
    surface: "#FDF8F8"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#F7F3F2"
    surface-container: "#F1EDED"
    surface-container-high: "#EBE7E7"
    surface-container-highest: "#E5E2E1"
    on-surface: "#1C1B1C"
    surface-variant: "#E4E1E7"
    on-surface-variant: "#47464B"
    outline: "#77767B"
    outline-variant: "#C8C5CB"
    inverse-surface: "#313030"
    inverse-on-surface: "#F4F0EF"
  dark:
    primary: "#C8C5CA"
    on-primary: "#303033"
    primary-container: "#18181B"
    on-primary-container: "#828184"
    secondary: "#C9C6C7"
    on-secondary: "#313031"
    secondary-container: "#474648"
    on-secondary-container: "#B7B4B6"
    error: "#FFB4AB"
    on-error: "#690005"
    error-container: "#93000A"
    on-error-container: "#FFDAD6"
    background: "#141313"
    on-background: "#E5E2E1"
    surface: "#141313"
    surface-container-lowest: "#0E0E0E"
    surface-container-low: "#1C1B1C"
    surface-container: "#201F20"
    surface-container-high: "#2B2A2A"
    surface-container-highest: "#353435"
    on-surface: "#E5E2E1"
    surface-variant: "#47464B"
    on-surface-variant: "#C8C5CB"
    outline: "#919095"
    outline-variant: "#47464B"
    inverse-surface: "#E5E2E1"
    inverse-on-surface: "#313030"
```

## Typography

A disciplined three-role typographic system pairs **Albert Sans** for geometric display and section headings with **Reddit Sans** for crisp, legible interface copy and **Source Code Pro** for structured numeric inputs (dates, phone numbers, and automation identifiers) with `tabular-nums`.

```yaml
typography:
  display-md:
    fontFamily: "Albert Sans"
    fontSize: 40px
    fontWeight: 500
    lineHeight: 46px
    letterSpacing: -0.03em
  display-md-mobile:
    fontFamily: "Albert Sans"
    fontSize: 30px
    fontWeight: 500
    lineHeight: 36px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: "Albert Sans"
    fontSize: 28px
    fontWeight: 500
    lineHeight: 34px
    letterSpacing: -0.02em
  headline-md:
    fontFamily: "Albert Sans"
    fontSize: 20px
    fontWeight: 500
    lineHeight: 28px
    letterSpacing: -0.01em
  body-lg:
    fontFamily: "Reddit Sans"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0em
  body-md:
    fontFamily: "Reddit Sans"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0em
  label-lg:
    fontFamily: "Reddit Sans"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 20px
    letterSpacing: 0.01em
  label-md:
    fontFamily: "Reddit Sans"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.02em
  mono-md:
    fontFamily: "Source Code Pro"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0em
  mono-sm:
    fontFamily: "Source Code Pro"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.04em
```

## Layout & Spacing

The layout uses a centered, generous negative-space stage on desktop (`max-w-4xl`, 896px–960px content frame) with a strict 4px/8px spacing scale. Multi-column form rows align horizontally on desktop (`grid-cols-3`) and stack cleanly to a single column below `768px` (`md:`).

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 48px
  page-margin: 32px
```

## Elevation & Depth

All surfaces are strictly flat and shadowless. Hierarchy is conveyed through negative space, typographic scale, and crisp 1px hairline borders (`outline-variant`). Drop shadows, glassmorphism, and glowing blurs are forbidden.

## Shapes

Architectural, restrained corner radii keep the interface crisp. Inputs and structural containers use subtle `6px` (`DEFAULT`) or `8px` (`md`) corners; primary action buttons use either crisp `6px` or full capsule `9999px` radii without mixing styles on the same row.

```yaml
rounded:
  sm: 4px
  DEFAULT: 6px
  md: 8px
  lg: 12px
  full: 9999px
```

## Motion & Micro-interaction

Motion is immediate and mechanical. Focus rings and button hover states respond in `120ms` with no bounce or decorative looping. Respect `prefers-reduced-motion` and animate only `opacity`, `color`, and `transform`.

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
```

## Voice & Content Strategy

- **Tone of voice:** Direct, calm, and factual. No marketing fluff, exclamation marks, or buzzwords ("Seamlessly", "Reimagine", "Elevate").
- **Capitalisation:** Sentence case for headings, labels, and helper text.
- **Button labels:** Clear verb-noun phrases naming the outcome (e.g., `Activate automation`, `Verify details`).
- **Inputs & Formats:** Date of birth uses `MM / DD / YYYY` guidance; phone numbers use standard international or US formatting with tabular numerals.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`
