---
name: "ProEngLab Obsidian Lab (DeepMind Gemma Edition)"
description: "Tactile true-obsidian glass design system inspired by Google DeepMind's Gemma page: velvety #05060A surfaces, prismatic sapphire/periwinkle/lavender light veils, borderless stippled dot-matrix SVG artwork, pointer-tracked specular sheen, airy weight-400 typography, and whisper-quiet floating pill controls."
---

## Overview

ProEngLab Obsidian Lab pairs a deep neutral obsidian canvas (`#05060A`) with Google DeepMind's refined light-and-glass craftsmanship: zero nested boxes, borderless stippled dot-matrix focal artwork floating directly on velvety `32px` obsidian glass cards, soft prismatic sapphire/periwinkle/violet ambient glows, pointer-tracked liquid-glass sheen, and weightless `Plus Jakarta Sans` typography. Every original text block and destination link from `proenglab.com` is preserved verbatim.

## Colors

```yaml
colors:
  canvas: "#05060A"
  glass-card: "linear-gradient(180deg, rgba(22, 26, 36, 0.62) 0%, rgba(12, 14, 21, 0.80) 100%)"
  glass-dock: "rgba(18, 21, 30, 0.72)"
  text-primary: "#F5F7FB"
  text-secondary: "#BCC6D6"
  text-muted: "#98A4B8"
  sapphire: "#4285F4"
  periwinkle: "#8AB4F8"
  ice: "#D2E3FC"
  violet-whisper: "#C58AF9"
  live: "#34D399"
  border-hairline: "rgba(255, 255, 255, 0.08)"
  border-subtle: "rgba(255, 255, 255, 0.12)"
  border-hover: "rgba(138, 180, 248, 0.34)"
```

## Typography

- **Display:** `Plus Jakarta Sans` weight `400` (`-0.04em` tracking), porcelain-to-ice vertical gradient on `h1`.
- **Two-line Gemma section header:** `Selected work` (`#F5F7FB`, weight `400`) stacked over `Current products and works in progress.` (`#98A4B8`, weight `400`).
- **Body:** `Inter` (`16px`, `1.62` line-height).
- **Badges & Telemetry:** `JetBrains Mono` (`0.67rem–0.74rem`).

## Tactile Surfaces & Layout

- **Pointer-Tracked Specular Sheen:** `.tactile` surfaces follow pointer coordinates (`--mx`, `--my`) with a soft radial sapphire-lavender gloss (`opacity: 0 -> 1` on hover), disabled for coarse pointers and `prefers-reduced-motion: reduce`.
- **Borderless Floating Art:** All SVG illustrations float directly on the card glass without inner bordered boxes, lit by blurred `.card-glow` radial blooms.
- **Floating Glass Pill Dock:** Sticky centered capsule (`backdrop-filter: blur(24px) saturate(160%)`) with `#F5F7FB` active pill (`scrollY < 160` pins `Overview`).
- **Grid:** `12-col` featured `OmniModel AI` card (`0.78fr / 1.22fr` split with single-row 5-pill bar at `1440px`), `6/6` paired `TempTwin` & `MechKit` cards, full-width `Research` spotlight, generous `clamp(72px, 9vw, 120px)` section rhythm.
- **Accessibility:** WCAG AA >= 4.5:1 across text and controls, `>= 40px` mobile link/CTA touch targets, `:focus-visible` outlines, `aria-pressed`, `aria-live="polite"`, full `prefers-reduced-motion` compliance.
