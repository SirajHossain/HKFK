---
name: Kindness & Growth
colors:
  surface: '#f8f9ff'
  surface-dim: '#cbdbf5'
  surface-bright: '#f8f9ff'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#eff4ff'
  surface-container: '#e5eeff'
  surface-container-high: '#dce9ff'
  surface-container-highest: '#d3e4fe'
  on-surface: '#0b1c30'
  on-surface-variant: '#434750'
  inverse-surface: '#213145'
  inverse-on-surface: '#eaf1ff'
  outline: '#737781'
  outline-variant: '#c3c6d1'
  surface-tint: '#395e9b'
  primary: '#002d62'
  on-primary: '#ffffff'
  primary-container: '#1a4480'
  on-primary-container: '#8fb3f6'
  inverse-primary: '#abc7ff'
  secondary: '#006d42'
  on-secondary: '#ffffff'
  secondary-container: '#9af6be'
  on-secondary-container: '#087347'
  tertiary: '#452900'
  on-tertiary: '#ffffff'
  tertiary-container: '#633d00'
  on-tertiary-container: '#f8a00f'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#d7e2ff'
  primary-fixed-dim: '#abc7ff'
  on-primary-fixed: '#001b3f'
  on-primary-fixed-variant: '#1d4682'
  secondary-fixed: '#9af6be'
  secondary-fixed-dim: '#7ed9a3'
  on-secondary-fixed: '#002110'
  on-secondary-fixed-variant: '#005230'
  tertiary-fixed: '#ffddb8'
  tertiary-fixed-dim: '#ffb95f'
  on-tertiary-fixed: '#2a1700'
  on-tertiary-fixed-variant: '#653e00'
  background: '#f8f9ff'
  on-background: '#0b1c30'
  surface-variant: '#d3e4fe'
typography:
  display-lg:
    fontFamily: Montserrat
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Montserrat
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
    letterSpacing: -0.01em
  headline-md:
    fontFamily: Montserrat
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
  headline-md-mobile:
    fontFamily: Montserrat
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  title-lg:
    fontFamily: Montserrat
    fontSize: 20px
    fontWeight: '600'
    lineHeight: 28px
  body-lg:
    fontFamily: Source Serif 4
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 30px
  body-md:
    fontFamily: Source Serif 4
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 26px
  label-md:
    fontFamily: Montserrat
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 20px
    letterSpacing: 0.05em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  base: 8px
  container-max: 1280px
  gutter: 24px
  margin-mobile: 16px
  margin-desktop: 48px
  stack-sm: 12px
  stack-md: 24px
  stack-lg: 64px
---

## Brand & Style

The design system is built on the pillars of compassion, local community impact, and institutional trust. It is designed for the Human Kind Foundation to bridge the gap between grassroots activism in Kolkata and global philanthropic standards. 

The visual style follows a **Modern Humanist** approach. It avoids the coldness of corporate SaaS by utilizing warm color temperature and organic shapes, while maintaining the rigor of a professional non-profit through structured typography and generous whitespace. The emotional response should be one of "reliable hope"—the feeling that a problem is being addressed by capable, empathetic hands. High-quality photography of real community members should be the primary visual driver, framed by the design system’s clean, unobtrusive UI elements.

## Colors

The color palette is anchored by **Empathy Blue**, a deep, stable primary color that evokes the reliability of an established foundation. 

- **Primary (Empathy Blue):** Used for navigation, headers, and primary branding to establish trust.
- **Secondary (Growth Green):** A soft, natural green used to represent hope, progress, and the foundation's environmental or community health initiatives.
- **Tertiary (Warm Amber):** Reserved specifically for high-priority Call-to-Actions, such as "Donate Now" or "Volunteer," providing a warm contrast that draws the eye without appearing aggressive.
- **Neutrals:** A range of soft grays and off-whites (Warm White) to ensure long-form stories remain legible and the interface feels airy.

## Typography

This design system employs a pairing of a confident sans-serif with a literary serif to balance modernity with tradition.

- **Headlines (Montserrat):** Bold and geometric. The high x-height and open apertures make it feel welcoming yet authoritative. Use for all major section headings and call-outs.
- **Body (Source Serif 4):** Chosen for its exceptional legibility in long-form storytelling. The serif style adds a layer of "editorial" prestige, making the foundation’s impact reports and stories feel like significant, curated content.
- **Labels (Montserrat):** Small-caps or heavy weights are used for utility text, navigation items, and button labels to provide clear hierarchy against the serif body text.

## Layout & Spacing

The layout philosophy follows a **Fluid Content Grid** with exaggerated vertical rhythms to promote focus.

- **Desktop:** A 12-column grid with a maximum container width of 1280px. Large 64px vertical stacks separate major thematic blocks (e.g., Hero to Mission Statement).
- **Mobile:** A 4-column grid with 16px side margins. Padding within cards and story blocks should remain generous (24px) to avoid a cramped feeling.
- **Whitespace:** Prioritize "Negative Space as a Feature." Impact stories should be centered with wide margins to create a reading experience that feels calm and respectful of the subject matter.

## Elevation & Depth

To maintain a "warm" and "human" feel, this design system avoids harsh, heavy shadows.

- **Tonal Layering:** Depth is primarily created through subtle color shifts. The main background is a very soft off-white, while "Surface Containers" (cards, donation forms) are pure white.
- **Soft Ambient Shadows:** When elevation is required (e.g., for hovering over an impact card), use highly diffused shadows with a slight tint of the primary blue (`rgba(26, 68, 128, 0.08)`). This keeps the UI feeling light and "lifted" rather than heavy.
- **Flat Overlays:** For mobile navigation or modals, use a soft backdrop blur (12px) to keep the user grounded in their previous context.

## Shapes

The shape language is consistently **Rounded**, reflecting the approachable nature of the foundation.

- **Standard Elements:** Buttons, input fields, and tags use a `0.5rem` (8px) radius.
- **Containers:** Large cards and featured image blocks use `1rem` (16px) to soften the visual impact of photography.
- **Interactive Elements:** Small UI indicators like "Progress Bars" for fundraising goals should use fully rounded (pill-shaped) end caps to feel friendly and complete.

## Components

### Buttons
- **Primary Action (Donation):** Use the Tertiary (Amber) color with Montserrat Bold. High contrast against the blue navigation is mandatory.
- **Secondary Action:** Ghost buttons with Primary Blue outlines and 2px border width.

### Cards (Impact Stories)
- Cards should feature a top-aligned image with a `1rem` corner radius. 
- Content inside cards uses Body-MD (Serif) for the description to maintain the "story" feel.
- Include a subtle "Growth Green" tag for the category (e.g., "Education," "Health").

### Progress Indicators
- For fundraising, use a thick 8px track. 
- The background track should be a light tint of the Primary Blue, with the indicator in Growth Green to symbolize progress.

### Inputs & Forms
- Input fields use a light gray stroke that thickens and turns Primary Blue on focus.
- Labels are always positioned above the field in Montserrat Label-MD style for maximum clarity.

### Success States
- All successful donation or contact submissions should be framed in a Growth Green container with an icon to reinforce the positive impact of the user's action.