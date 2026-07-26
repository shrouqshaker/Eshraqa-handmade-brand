---
name: Eshraqa Narrative
colors:
  surface: '#fff8f5'
  surface-dim: '#e1d8d4'
  surface-bright: '#fff8f5'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#fbf2ed'
  surface-container: '#f5ece7'
  surface-container-high: '#efe6e2'
  surface-container-highest: '#e9e1dc'
  on-surface: '#1e1b18'
  on-surface-variant: '#4d4635'
  inverse-surface: '#34302c'
  inverse-on-surface: '#f8efea'
  outline: '#7f7663'
  outline-variant: '#d0c5af'
  surface-tint: '#735c00'
  primary: '#735c00'
  on-primary: '#ffffff'
  primary-container: '#d4af37'
  on-primary-container: '#554300'
  inverse-primary: '#e9c349'
  secondary: '#56642b'
  on-secondary: '#ffffff'
  secondary-container: '#d6e7a1'
  on-secondary-container: '#5a682f'
  tertiary: '#60603e'
  on-tertiary: '#ffffff'
  tertiary-container: '#b6b58c'
  on-tertiary-container: '#474727'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffe088'
  primary-fixed-dim: '#e9c349'
  on-primary-fixed: '#241a00'
  on-primary-fixed-variant: '#574500'
  secondary-fixed: '#d9eaa3'
  secondary-fixed-dim: '#bdce89'
  on-secondary-fixed: '#161f00'
  on-secondary-fixed-variant: '#3e4c16'
  tertiary-fixed: '#e6e5b9'
  tertiary-fixed-dim: '#cac99f'
  on-tertiary-fixed: '#1d1d03'
  on-tertiary-fixed-variant: '#484828'
  background: '#fff8f5'
  on-background: '#1e1b18'
  surface-variant: '#e9e1dc'
typography:
  display-lg:
    fontFamily: Playfair Display
    fontSize: 48px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Playfair Display
    fontSize: 36px
    fontWeight: '700'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Playfair Display
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.3'
  headline-sm:
    fontFamily: Playfair Display
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.4'
  body-lg:
    fontFamily: DM Sans
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: DM Sans
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-sm:
    fontFamily: DM Sans
    fontSize: 12px
    fontWeight: '700'
    lineHeight: '1'
    letterSpacing: 0.1em
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  container-max: 1280px
  gutter: 1.5rem
  section-padding-desktop: 5rem
  section-padding-mobile: 2.5rem
  spacer-xs: 0.25rem
  spacer-sm: 0.5rem
  spacer-md: 1rem
  spacer-lg: 2rem
  spacer-xl: 4rem
---

## Brand & Style

The brand personality is rooted in the concept of "Artisanal Heritage." It targets a discerning audience that values slow luxury, craftsmanship, and organic beauty. The UI should evoke a sense of calm, exclusivity, and tactile quality.

This design system utilizes a **Minimalist-Luxury** style. It focuses on expansive whitespace (cream), refined typography, and subtle organic textures. By combining the precision of modern layout with the warmth of an artisanal palette, the interface feels like a high-end gallery rather than a digital storefront. High-quality imagery of handmade details should drive the visual narrative, supported by clean, unobtrusive UI elements.

## Colors

The palette is inspired by natural materials and precious metals:
- **Primary (Gold - #D4AF37):** Used for highlights, call-to-actions, and key brand moments. It represents excellence and the "glow" of handmade work.
- **Secondary (Sage Green - #8A9A5B):** Used for supporting elements, success states, and categories. It provides a grounding, organic contrast to the gold.
- **Background (Cream - #FFFDD0):** The primary canvas. It is softer than pure white, reducing eye strain and enhancing the "handcrafted paper" feel.
- **Neutral (Charcoal - #2D2926):** Used for body text and deep borders to ensure high legibility and a sophisticated anchor for the lighter colors.

## Typography

Typography in this design system creates a dialogue between the "hand" and the "machine." 

**Playfair Display** is used for headings to provide an editorial, high-contrast serif look that feels literary and premium. **DM Sans** provides a clean, geometric counterpoint for body text and functional labels, ensuring the interface remains accessible and modern. 

For high-end appeal, use wide letter-spacing on uppercase labels and tight kerning on large display headlines. Maintain generous line heights in body copy to reinforce the feeling of "breathable" luxury.

## Layout & Spacing

This design system follows a **Fixed-Width Centered Grid** for desktop to mimic the layout of a luxury catalog, and a **Fluid Grid** for mobile.

- **Desktop (1200px+):** 12-column grid with 24px gutters. Use large vertical section padding (80px+) to separate distinct narratives or product categories.
- **Tablet (768px - 1199px):** 8-column grid with 24px gutters.
- **Mobile (Under 768px):** 4-column grid with 16px gutters and 16px side margins.

Alignment should be primarily asymmetrical or center-aligned for hero sections to emphasize the artistic nature of the brand. Avoid dense clusters of information; if an element feels crowded, increase the spacer-xl between components.

## Elevation & Depth

Depth is achieved through **Tonal Layering** and **Soft Ambient Shadows**. We avoid heavy dropshadows to maintain a "flat but tactile" look.

- **Level 1 (Base):** Cream background.
- **Level 2 (Cards/Surface):** White or slightly lighter cream surfaces with a very soft, diffused shadow (Blur 15px, Opacity 5%, Color: Sage Green mixed with Black).
- **Level 3 (Interactive):** Elements that are hovered should lift slightly using a more pronounced but still soft shadow.

Outlines are preferred over heavy shadows for form fields and secondary buttons. Use a 1px solid border in Sage Green or a muted Gold to define boundaries without adding visual weight.

## Shapes

The shape language is **Soft (0.25rem)**. While the brand is luxury, "Sharp" corners can feel too aggressive or corporate. A slight rounding of 4px provides a human, approachable touch that echoes the softened edges of handmade ceramics or textiles. 

- **Small elements (Buttons, Inputs):** 4px border radius.
- **Medium elements (Cards, Modals):** 8px border radius.
- **Large elements (Hero sections, Containers):** 12px border radius.

Images should never be fully rounded (pills) unless they are small avatars; rectangular frames with soft corners preserve the editorial feel.

## Components

### Buttons
- **Primary:** Solid Gold background with Charcoal text. 4px radius. No shadow.
- **Secondary:** Transparent background with a 1px Sage Green border and Sage Green text.
- **Tertiary/Text:** Gold text, bold, with a 1px underline that appears on hover.

### Input Fields
- Background should be white or a 5% darker tint of the Cream background.
- 1px border in a muted Sage Green.
- Labels use the `label-sm` uppercase style for a professional, "spec-sheet" look.

### Cards
- Minimalist approach: No border. Use a soft Level 2 shadow or a subtle 1px border in a color just 10% darker than the background.
- Product images in cards should have a consistent aspect ratio (usually 4:5 for luxury fashion/goods).

### Lists & Navigation
- Navigation links use `label-sm` with generous horizontal padding (1.5rem).
- Selection indicators (active state) should be a simple 2px Gold line centered under the text.

### Additional Components: "The Artisan Badge"
A specific component for this design system is the "Artisan Badge"—a circular or wax-seal inspired element using the Gold palette, used to highlight "Limited Edition" or "Hand-carved" statuses.