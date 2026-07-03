---
name: Modern Clarity
colors:
  surface: '#fcf8f8'
  surface-dim: '#ddd9d9'
  surface-bright: '#fcf8f8'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f6f3f2'
  surface-container: '#f1edec'
  surface-container-high: '#ebe7e7'
  surface-container-highest: '#e5e2e1'
  on-surface: '#1c1b1b'
  on-surface-variant: '#444748'
  inverse-surface: '#313030'
  inverse-on-surface: '#f4f0ef'
  outline: '#747878'
  outline-variant: '#c4c7c8'
  surface-tint: '#c00011'
  primary: '#c00011'
  on-primary: '#ffffff'
  primary-container: '#ffffff'
  on-primary-container: '#e42625'
  inverse-primary: '#ffb4ab'
  secondary: '#5945cb'
  on-secondary: '#ffffff'
  secondary-container: '#7260e5'
  on-secondary-container: '#fffbff'
  tertiary: '#5d5f5f'
  on-tertiary: '#ffffff'
  tertiary-container: '#ffffff'
  on-tertiary-container: '#747676'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffdad6'
  primary-fixed-dim: '#ffb4ab'
  on-primary-fixed: '#410002'
  on-primary-fixed-variant: '#93000a'
  secondary-fixed: '#e5deff'
  secondary-fixed-dim: '#c7bfff'
  on-secondary-fixed: '#180065'
  on-secondary-fixed-variant: '#432bb5'
  tertiary-fixed: '#e2e2e2'
  tertiary-fixed-dim: '#c6c6c7'
  on-tertiary-fixed: '#1a1c1c'
  on-tertiary-fixed-variant: '#454747'
  background: '#fcf8f8'
  on-background: '#1c1b1b'
  surface-variant: '#e5e2e1'
typography:
  headline-lg:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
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
  label-md:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  base: 8px
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 32px
  gutter: 16px
  margin: 24px
---

# Design System: Modern Clarity

## Brand & Style
The brand identity has shifted from a warm, organic palette to a high-energy, modern professional aesthetic. The personality is bold, decisive, and efficient. By utilizing a "Corporate Modern" style with a high-contrast edge, the UI evokes a sense of urgency and precision. 

The focus is on clean lines and a strong visual hierarchy that prioritizes action and clarity. This design system is built for power users who value speed and reliability, moving away from the previous earthy tones toward a more digital-native, vibrant experience.

## Colors
The color palette is anchored by a high-visibility Primary Red (#e22424), used for key actions and brand presence. This is contrasted against a deep Secondary Indigo (#452eb7) which provides a sophisticated professional balance.

- **Primary:** #e22424 — Used for call-to-action buttons, active states, and critical highlights.
- **Secondary:** #452eb7 — Used for secondary actions, navigation elements, and accentuating hierarchy.
- **Neutral:** Built on a grayscale derived from the pure white seed (#ffffff), ensuring maximum legibility and a crisp, clinical environment.
- **Backgrounds:** Primarily white or extremely light gray to maintain a high-contrast, modern feel.

## Typography
The system utilizes **Inter** across all roles to ensure maximum readability and a neutral, functional tone. 

- **Headlines:** Set in Inter with tight letter-spacing and bold weights to command attention.
- **Body:** Inter Regular provides a clean, rhythmic reading experience.
- **Labels:** Inter Medium, often used in uppercase for metadata or small UI labels, provides distinct functional clarity.

The scale is optimized for digital screens, favoring a slightly tighter line height for headlines to maintain a compact, high-information-density aesthetic.

## Layout & Spacing
The layout follows a fluid 8px grid system. This ensures that all components, padding, and margins are multiples of a base unit, creating a predictable visual rhythm.

- **Grid:** A 12-column fluid grid for desktop, collapsing to 4 columns for mobile.
- **Gutters:** Standardized at 16px to maintain separation without wasting screen real estate.
- **Margins:** A minimum of 24px on desktop screens to provide breathing room at the edges.

## Elevation & Depth
Depth is conveyed through **Tonal Layers** and subtle, low-opacity shadows. Rather than heavy skeuomorphism, the system uses "Elevation through Surface":
- **Level 0:** Base background.
- **Level 1:** Cards and containers using a subtle 1px border or an extremely soft ambient shadow (4px blur, 5% opacity).
- **Level 2:** Modals and dropdowns, utilizing a more pronounced shadow (12px blur, 10% opacity) to signify interaction layers.

## Shapes
The shape language is "Soft" and professional. By utilizing a consistent `0.25rem` (4px) base radius, the UI maintains a structured and disciplined appearance while avoiding the harshness of sharp corners.

- **Small Components:** Buttons and inputs use a 4px radius.
- **Large Components:** Cards and containers use an 8px (rounded-lg) radius to feel approachable yet formal.

## Components
- **Buttons:** Bold primary red backgrounds with white text. High-contrast hover states (darkening the red).
- **Inputs:** Clean 1px borders in neutral tones, moving to a secondary indigo focus ring.
- **Cards:** White backgrounds with a subtle gray border and 8px rounded corners.
- **Chips:** Utilizing secondary indigo backgrounds with white text for high visibility in filtering and categorization.
- **Checkboxes/Radios:** Small, sharp 4px radius with primary red fills when selected.