---
name: Cyber Intelligence Interface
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
  on-surface-variant: '#c8c5cb'
  inverse-surface: '#e5e2e1'
  inverse-on-surface: '#313030'
  outline: '#919095'
  outline-variant: '#47464b'
  surface-tint: '#c8c5cc'
  primary: '#c8c5cc'
  on-primary: '#303035'
  primary-container: '#26262b'
  on-primary-container: '#8e8d93'
  inverse-primary: '#5e5e63'
  secondary: '#ffb3af'
  on-secondary: '#68000e'
  secondary-container: '#a9001e'
  on-secondary-container: '#ffb3af'
  tertiary: '#d0c5bb'
  on-tertiary: '#362f29'
  tertiary-container: '#2b251f'
  on-tertiary-container: '#958b83'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#e4e1e8'
  primary-fixed-dim: '#c8c5cc'
  on-primary-fixed: '#1b1b20'
  on-primary-fixed-variant: '#47464c'
  secondary-fixed: '#ffdad7'
  secondary-fixed-dim: '#ffb3af'
  on-secondary-fixed: '#410005'
  on-secondary-fixed-variant: '#930018'
  tertiary-fixed: '#ece0d7'
  tertiary-fixed-dim: '#d0c5bb'
  on-tertiary-fixed: '#201b15'
  on-tertiary-fixed-variant: '#4d453f'
  background: '#131313'
  on-background: '#e5e2e1'
  surface-variant: '#353535'
  malicious: '#F5454B'
  suspicious: '#FFAB00'
  safe: '#36B37E'
  info: '#00B8D9'
  text-primary: '#FFFFFF'
  text-secondary: '#A6A6A6'
  surface-elevated: '#2E2E33'
typography:
  display-lg:
    fontFamily: Hanken Grotesk
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Hanken Grotesk
    fontSize: 20px
    fontWeight: '600'
    lineHeight: 28px
  title-sm:
    fontFamily: Hanken Grotesk
    fontSize: 16px
    fontWeight: '600'
    lineHeight: 24px
  body-md:
    fontFamily: Hanken Grotesk
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
  body-sm:
    fontFamily: Hanken Grotesk
    fontSize: 12px
    fontWeight: '400'
    lineHeight: 18px
  label-code:
    fontFamily: JetBrains Mono
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
  label-caps:
    fontFamily: Hanken Grotesk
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
  row-height-dense: 32px
  row-height-standard: 48px
---

## Brand & Style

The design system is engineered for high-stakes Security Operations Center (SOC) environments. It prioritizes information density, rapid scanning, and cognitive clarity. The brand personality is clinical, authoritative, and precise—evoking a "mission control" aesthetic that feels both futuristic and grounded in technical utility.

The visual style is **High-Contrast Modern**, utilizing a deep midnight palette to reduce eye strain during long shifts while employing vibrant, status-driven accents to highlight critical data. The aesthetic avoids decorative flourishes, favoring a "form follows function" approach that utilizes subtle borders and tonal layering to organize complex datasets without adding visual noise.

## Colors

The palette is anchored in a dark-mode-first architecture. The primary background (`#1A1A1A`) provides a neutral stage for data, while the secondary surface color (`#26262B`) defines logical groupings and containers. 

The status-driven palette is the most critical element of the system:
- **Malicious Red (#F5454B):** Used exclusively for high-priority threats and destructive actions.
- **Warning Yellow (#FFAB00):** Signals potential risks or items requiring investigation.
- **Safe Green (#36B37E):** Indicates clean files, resolved issues, or healthy system states.
- **Info Blue (#00B8D9):** Used for neutral observations, metadata, and non-critical system updates.

Text is primarily white or high-purity grey to maintain a high contrast ratio against the dark backgrounds, ensuring legibility of small-print technical strings.

## Typography

This design system utilizes **Hanken Grotesk** for its exceptional legibility and modern, technical feel. To support the data-dense requirements of cyber intelligence, **JetBrains Mono** is introduced for technical labels, hashes, IP addresses, and code snippets, providing the necessary character distinction (e.g., 0 vs O, 1 vs l) required for forensic analysis.

Typography is structured to maximize scanning speed. Headlines are kept compact, while a robust set of small-scale labels (11px-12px) handles metadata and status badges. Tracking is slightly increased for all-caps labels to maintain clarity at small sizes.

## Layout & Spacing

The layout follows a **4px grid system** to enable the extreme density required for dashboarding and log analysis. A 12-column fluid grid is used for primary dashboard layouts, but interior data views (such as threat reports) often utilize a fixed sidebar/fluid content model.

Spacing is intentionally tight. Gutters are kept at 16px to allow more data columns to fit on screen. Content should be grouped using logical hierarchy: 4px-8px for related elements (labels and inputs), 16px-24px for distinct sections. High-density data tables should use 32px row heights to maximize visible records per viewport.

## Elevation & Depth

In this design system, depth is communicated through **Tonal Layering** rather than traditional shadows. This maintains the "flat" professional aesthetic while clearly defining hierarchy.

- **Base Layer:** `#1A1A1A` (The main application background).
- **Surface Layer:** `#26262B` (Used for cards, sidebars, and header bars).
- **Overlay Layer:** `#2E2E33` (Used for modals, tooltips, and floating menus).

Borders are the primary tool for separation. Use a subtle 1px border (`#333338`) on cards and containers. For interactive elements like "Malicious" indicators, a slight outer glow (2px blur) using the status color can be used to draw immediate attention, but ambient shadows should be avoided for standard UI components.

## Shapes

To reinforce the professional and technical nature of the tool, shapes are kept sharp or minimally rounded. 

- **Containers & Cards:** 4px radius (`rounded-sm`) to provide just enough softness to distinguish from legacy software without losing the modern edge.
- **Buttons & Inputs:** 4px radius.
- **Status Badges:** 2px radius or sharp corners to emphasize a "label" or "tag" appearance.
- **Graphs & Nodes:** Use sharp-angled lines and circular nodes for relationship mapping (e.g., threat actor graphs).

## Components

### Buttons
Primary buttons use the secondary color (#F5454B) for critical actions or a neutral high-contrast white for standard actions. Secondary buttons use an outlined style with a 1px border. All buttons should have a height of 32px (Small) or 40px (Standard).

### Status Chips
Chips are the primary vehicle for threat classification. They must use high-saturation backgrounds (Red, Yellow, Green) with white text. Use JetBrains Mono for the text within these chips to underscore the technical nature of the classification.

### Data Tables
Tables are the heart of the interface. They should feature:
- Sticky headers with a distinct background color.
- Zebra stripping using a very subtle contrast shift.
- Hover states that highlight the entire row in `#2E2E33`.
- No vertical borders; use horizontal dividers only.

### Input Fields
Fields should be dark-themed with a subtle border. On focus, the border should change to a neutral white or the primary brand color. Labels are always positioned above the input in `label-caps` style.

### Cards
Cards are used to group related metrics or summary data. They should be border-only or have a slightly lighter background than the base. Avoid shadows; use a 1px `#333338` border for definition.