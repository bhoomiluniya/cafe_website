---
name: Brew and Bloom
colors:
  surface: '#fff8f5'
  surface-dim: '#e2d8d4'
  surface-bright: '#fff8f5'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#fcf2ed'
  surface-container: '#f6ece7'
  surface-container-high: '#f0e6e2'
  surface-container-highest: '#eae1dc'
  on-surface: '#1f1b18'
  on-surface-variant: '#50443d'
  inverse-surface: '#342f2d'
  inverse-on-surface: '#f9efea'
  outline: '#82746c'
  outline-variant: '#d5c3b9'
  surface-tint: '#7d5638'
  primary: '#502f15'
  on-primary: '#ffffff'
  primary-container: '#6a4529'
  on-primary-container: '#e8b491'
  inverse-primary: '#f0bc98'
  secondary: '#715a46'
  on-secondary: '#ffffff'
  secondary-container: '#fcddc3'
  on-secondary-container: '#77604c'
  tertiary: '#0b3d44'
  on-tertiary: '#ffffff'
  tertiary-container: '#28545b'
  on-tertiary-container: '#9ac7cf'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffdcc5'
  primary-fixed-dim: '#f0bc98'
  on-primary-fixed: '#2f1401'
  on-primary-fixed-variant: '#623e23'
  secondary-fixed: '#fcddc3'
  secondary-fixed-dim: '#dfc1a9'
  on-secondary-fixed: '#281809'
  on-secondary-fixed-variant: '#574330'
  tertiary-fixed: '#bdeaf3'
  tertiary-fixed-dim: '#a2ced6'
  on-tertiary-fixed: '#001f24'
  on-tertiary-fixed-variant: '#204d54'
  background: '#fff8f5'
  on-background: '#1f1b18'
  surface-variant: '#eae1dc'
typography:
  display-lg:
    fontFamily: Literata
    fontSize: 48px
    fontWeight: '600'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Literata
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Literata
    fontSize: 24px
    fontWeight: '500'
    lineHeight: '1.3'
  body-lg:
    fontFamily: DM Sans
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: DM Sans
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.5'
  label-caps:
    fontFamily: DM Sans
    fontSize: 12px
    fontWeight: '700'
    lineHeight: '1.0'
    letterSpacing: 0.1em
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  base: 8px
  section-gap: 80px
  container-max: 1120px
  gutter: 24px
  margin-mobile: 20px
---

## Brand & Style

This design system is built for a contemporary cafe that bridges the gap between artisanal coffee culture and botanical serenity. The brand personality is grounded, sophisticated, yet deeply welcoming. The target audience includes urban professionals seeking a "third space" and creative hobbyists who appreciate intentionality.

The design style is **Warm Minimalism**. It focuses on heavy whitespace to provide mental clarity, paired with a tactile warmth that avoids the sterility of traditional minimalism. The aesthetic relies on high-quality typography and a restricted, organic color palette to evoke a sense of calm and "slow living."

## Colors

The palette is rooted in earth tones to reinforce the "Brew and Bloom" narrative.
- **Primary (#6a4529):** A rich coffee brown used for core branding, primary actions, and high-level headings.
- **Background (#ede9e5):** A warm, parchment-like off-white that reduces eye strain and provides a cozy foundation.
- **Secondary (#9e846e):** A muted taupe for borders, secondary text, and decorative elements.
- **Accent (#a3b18a):** A desaturated sage green, used sparingly to represent the "Bloom" aspect of the brand (e.g., active states or success icons).

## Typography

The typography strategy balances the "Brew" (sturdy, reliable) with the "Bloom" (elegant, organic).
- **Headlines:** Literata provides a scholarly yet warm serif feel. Large display titles should use tighter letter spacing to feel more editorial.
- **Body:** DM Sans offers a clean, low-contrast geometric structure that ensures legibility for menus and descriptions.
- **Labels:** Small labels and overlines should be set in uppercase DM Sans with generous letter spacing to provide a structured, architectural feel.

## Layout & Spacing

The layout follows a **Fixed Grid** philosophy on desktop to maintain an editorial, magazine-like feel, centering the content with generous margins. 

- **Desktop:** A 12-column grid with a 1120px max-width. Vertically, sections are separated by large 80px gaps to allow the design to "breathe."
- **Mobile:** A 4-column fluid grid. The vertical rhythm shifts to a 40px gap between major sections.
- **Whitespace:** Use whitespace aggressively. Elements should never feel crowded; prioritize "negative space" as a functional design element to evoke the quiet atmosphere of the cafe.

## Elevation & Depth

This design system avoids heavy shadows in favor of **Tonal Layering** and **Fine Outlines**.
- **Surface Tiers:** Use subtle shifts in color (from Background to Surface) to indicate depth rather than shadows.
- **Borders:** Use 1px solid borders in the Secondary color at 20% opacity for cards and containers.
- **Interactive Depth:** When an element is hovered, use a very soft, diffused ambient shadow (color: Primary, opacity: 5%, blur: 20px) to simulate a gentle lift.

## Shapes

The shape language is **Soft (0.25rem)**. This provides a subtle "human" touch to the geometric layout without becoming overly playful or bubbly.
- **Large Components:** Event cards and featured image containers should use `rounded-lg` (0.5rem) to feel approachable.
- **Buttons:** Keep buttons at the standard `rounded` (0.25rem) to maintain a sense of precision and professional craft.

## Components

- **Buttons:** Primary buttons use the Primary coffee brown with white text. Ghost buttons use a 1px border of the Primary color. All buttons use 16px horizontal padding and 12px vertical padding.
- **Cards:** Event cards use the Surface color with a 1px soft border. The image should be at the top, followed by a Literata headline and a DM Sans date label.
- **Input Fields:** Minimalist design with only a bottom border (1px) that thickens to 2px when focused. No background fill.
- **Lists:** Menu items should be presented as a simple list with the item name in Primary brown and the price aligned to the right, separated by a light dotted leader line.
- **Chips:** Used for dietary tags (e.g., "Vegan," "GF"). These are small, uppercase labels with a light Sage Green background and dark text.