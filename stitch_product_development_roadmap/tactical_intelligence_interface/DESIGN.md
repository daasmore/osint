---
name: Tactical Intelligence Interface
colors:
  surface: '#131313'
  surface-dim: '#131313'
  surface-bright: '#393939'
  surface-container-lowest: '#0e0e0e'
  surface-container-low: '#1c1b1b'
  surface-container: '#20201f'
  surface-container-high: '#2a2a2a'
  surface-container-highest: '#353535'
  on-surface: '#e5e2e1'
  on-surface-variant: '#c3c5d9'
  inverse-surface: '#e5e2e1'
  inverse-on-surface: '#313030'
  outline: '#8d90a2'
  outline-variant: '#434656'
  surface-tint: '#b6c4ff'
  primary: '#b6c4ff'
  on-primary: '#00277e'
  primary-container: '#2160ff'
  on-primary-container: '#f3f3ff'
  inverse-primary: '#004ee6'
  secondary: '#ffb3af'
  on-secondary: '#68000e'
  secondary-container: '#a9001e'
  on-secondary-container: '#ffb3af'
  tertiary: '#4fdf9b'
  on-tertiary: '#003821'
  tertiary-container: '#008052'
  on-tertiary-container: '#d2ffe1'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#dce1ff'
  primary-fixed-dim: '#b6c4ff'
  on-primary-fixed: '#00164f'
  on-primary-fixed-variant: '#003ab1'
  secondary-fixed: '#ffdad7'
  secondary-fixed-dim: '#ffb3af'
  on-secondary-fixed: '#410005'
  on-secondary-fixed-variant: '#930018'
  tertiary-fixed: '#6ffcb5'
  tertiary-fixed-dim: '#4fdf9b'
  on-tertiary-fixed: '#002112'
  on-tertiary-fixed-variant: '#005233'
  background: '#131313'
  on-background: '#e5e2e1'
  surface-variant: '#353535'
  surface-deep: '#0D0D0D'
  surface-base: '#1A1A1A'
  surface-elevated: '#262626'
  border-subtle: '#333333'
  text-muted: '#808080'
  warning-orange: '#FF9F1C'
  info-blue: '#00B4D8'
typography:
  display-lg:
    fontFamily: Hanken Grotesk
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Hanken Grotesk
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  headline-sm:
    fontFamily: Hanken Grotesk
    fontSize: 18px
    fontWeight: '600'
    lineHeight: 24px
  body-lg:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  body-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
  body-sm:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '400'
    lineHeight: 16px
  code-md:
    fontFamily: JetBrains Mono
    fontSize: 13px
    fontWeight: '400'
    lineHeight: 18px
  label-caps:
    fontFamily: Inter
    fontSize: 11px
    fontWeight: '700'
    lineHeight: 16px
    letterSpacing: 0.05em
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  unit: 4px
  container-margin: 24px
  gutter: 16px
  density-compact: 4px
  density-comfortable: 12px
---

## Brand & Style

This design system is engineered for high-stakes Security Operations Center (SOC) environments where speed of cognition and data density are paramount. The aesthetic is **Corporate Modern with a Tactical edge**, utilizing a deep dark-mode foundation to reduce eye strain during long shifts. 

The visual language communicates authority, precision, and urgency. It avoids decorative fluff in favor of utilitarian clarity, employing subtle borders and tonal layering to organize complex threat intelligence. The experience should feel like a high-end command deck—highly organized, responsive, and technical.

**Design Principles:**
- **Information Density:** Prioritize data visibility over white space.
- **Visual Hierarchy:** Use high-contrast accents sparingly to draw attention to critical threats.
- **Technical Rigor:** Every element must feel functional and deliberate.

## Colors

The palette is anchored by `surface-deep` (#0D0D0D) to create a void-like background that makes data "pop." 

- **Primary Blue:** Used for interactive elements, primary actions, and branding.
- **Secondary Red (#F5454B):** Reserved exclusively for high-severity threats, alerts, and destructive actions.
- **Tertiary Green (#26C281):** Indicates "Clean" or "Safe" status in file analysis.
- **Neutral Grays:** Used for structural borders and secondary text to maintain a low-noise environment.

Avoid using pure white for body text; use a slightly dimmed gray to prevent "halation" effects on dark backgrounds, reserving pure white only for headlines and critical labels.

## Typography

This design system uses a tri-font strategy to balance readability and technicality:
- **Hanken Grotesk** provides a sharp, contemporary feel for headings and brand elements.
- **Inter** handles the bulk of the interface text, chosen for its exceptional legibility in dense UI layouts.
- **JetBrains Mono** is utilized for all technical data, including IP addresses, file hashes (MD5/SHA256), logs, and code snippets. This ensures that characters like `0` and `O` or `1` and `l` are easily distinguishable.

**Scaling:** On mobile devices, `display-lg` should scale down to 24px to ensure dashboard headers remain visible without excessive scrolling.

## Layout & Spacing

The layout follows a **12-column fluid grid** for dashboard views, allowing widgets to reflow based on analyst screen size (typically ultra-wide monitors). 

A **4px base unit** governs all spacing. For SOC analysts, a "Compact" spacing model is preferred to maximize the amount of information visible "above the fold." 

- **Sidebar:** Fixed at 240px for navigation, collapsible to 64px (icon-only) to maximize workspace.
- **Panels:** Use consistent 16px padding for standard containers, but reduce to 8px for data tables and log viewers.
- **Breakpoints:** 
  - Mobile: < 768px (Single column, hidden sidebar)
  - Tablet: 768px - 1280px (Condensed grid)
  - Desktop: 1281px+ (Full dashboard capability)

## Elevation & Depth

In a dark tactical UI, shadows are less effective than tonal shifts. Depth is created through **Tonal Layering** and **Subtle Outlines**:

1.  **Level 0 (Background):** `surface-deep` (#0D0D0D).
2.  **Level 1 (Cards/Panels):** `surface-base` (#1A1A1A) with a 1px border of `border-subtle`.
3.  **Level 2 (Modals/Popovers):** `surface-elevated` (#262626) with a soft 15% black outer shadow and a subtle 1px light-gray top-inner-border to simulate a highlight.

**Glassmorphism:** Use sparingly for floating action bars or navigation overlays with a 12px backdrop blur and 40% opacity on the surface color.

## Shapes

The shape language is **Soft (0.25rem)**. This provides a professional, "tooled" look that feels engineered rather than organic.

- **Standard Elements:** 4px border radius (Buttons, Input fields, Chips).
- **Large Containers:** 8px border radius (Cards, Dashboard widgets).
- **Interactive States:** Use sharp transitions—avoid "bouncy" animations. Focus on instant feedback.

## Components

- **Buttons:** 
  - *Primary:* Solid `primary_color_hex` with white text. 
  - *Ghost:* 1px border of `text-muted` with no fill; becomes solid on hover.
  - *Danger:* Solid `secondary_color_hex` for "Isolate Host" or "Delete" actions.
- **Data Tables:** High-density. Rows should be 32px-40px in height. Use zebra striping (subtle shift in background color) to help the eye track across long rows of technical data.
- **Status Chips:** Use a "dot" indicator + text. For example, a green dot for "Clean," a red dot for "Malicious," and a yellow dot for "Suspicious."
- **Input Fields:** Dark backgrounds (#0D0D0D) with 1px `border-subtle`. On focus, the border should glow with a subtle `primary_color_hex` shadow.
- **Threat Meters:** Use segmented bars rather than smooth gradients to indicate "Threat Score" (0-100), reinforcing the digital, tactical nature of the system.
- **Graph Nodes:** Use distinct icons for different entity types (IP, Domain, File, Email) with connecting lines that animate the flow of data during an investigation.