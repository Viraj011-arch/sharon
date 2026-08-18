---
name: Midnight Gala Narrative
colors:
  surface: '#061133'
  surface-dim: '#061133'
  surface-bright: '#2e375b'
  surface-container-lowest: '#020b2e'
  surface-container-low: '#0f193b'
  surface-container: '#141d3f'
  surface-container-high: '#1e284a'
  surface-container-highest: '#293356'
  on-surface: '#dce1ff'
  on-surface-variant: '#c6c6ce'
  inverse-surface: '#dce1ff'
  inverse-on-surface: '#252f51'
  outline: '#909098'
  outline-variant: '#46464d'
  surface-tint: '#bfc5e4'
  primary: '#bfc5e4'
  on-primary: '#292f48'
  primary-container: '#0a1128'
  on-primary-container: '#767c99'
  inverse-primary: '#575d78'
  secondary: '#e9c349'
  on-secondary: '#3c2f00'
  secondary-container: '#af8d11'
  on-secondary-container: '#342800'
  tertiary: '#ccc6ba'
  on-tertiary: '#333028'
  tertiary-container: '#14120b'
  on-tertiary-container: '#827d72'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#dce1ff'
  primary-fixed-dim: '#bfc5e4'
  on-primary-fixed: '#141a32'
  on-primary-fixed-variant: '#3f465f'
  secondary-fixed: '#ffe088'
  secondary-fixed-dim: '#e9c349'
  on-secondary-fixed: '#241a00'
  on-secondary-fixed-variant: '#574500'
  tertiary-fixed: '#e8e2d5'
  tertiary-fixed-dim: '#ccc6ba'
  on-tertiary-fixed: '#1e1b14'
  on-tertiary-fixed-variant: '#4a463d'
  background: '#061133'
  on-background: '#dce1ff'
  surface-variant: '#293356'
typography:
  display-lg:
    fontFamily: Playfair Display
    fontSize: 64px
    fontWeight: '700'
    lineHeight: 72px
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Playfair Display
    fontSize: 40px
    fontWeight: '700'
    lineHeight: 48px
  headline-md:
    fontFamily: Playfair Display
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
  headline-sm:
    fontFamily: Playfair Display
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-caps:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '600'
    lineHeight: 16px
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
  section-gap-desktop: 120px
  section-gap-mobile: 64px
  gutter: 24px
  margin-desktop: 80px
  margin-mobile: 20px
---

## Brand & Style

The design system is centered on the concept of "Cinematic Reflection"—a digital experience that mimics the weight and prestige of a premium physical scrapbook or a high-end gala invitation. It targets users celebrating significant milestones who value sentimentality, legacy, and elegance.

The visual style is a blend of **Minimalism** and **Tactile/Skeuomorphic** elements. While the layout remains clean and spacious to allow memories to breathe, the interactive elements carry a subtle physical weight. We use "Depth-First" layering where content feels like it is placed on a heavy cardstock surface. The emotional response is one of warmth, nostalgia, and quiet luxury.

## Colors

This design system utilizes a sophisticated dark mode palette to create a "theatrical" environment where content is spotlighted.

- **Primary (Midnight Navy):** Used for the deep background, providing a sense of infinite space and importance.
- **Secondary (Champagne Gold):** Used sparingly for high-emphasis call-to-actions, iconography, and decorative flourishes to denote "celebration."
- **Tertiary (Warm White/Cream):** Used for primary text and high-contrast surfaces to ensure legibility while maintaining a soft, paper-like warmth.
- **Neutral (Deep Indigo):** Used for surface-level containers and strokes to provide subtle separation without breaking the dark immersion.

## Typography

The typographic hierarchy establishes a rhythm between "The Narrative" (Headings) and "The Detail" (Body). 

- **Playfair Display** is the voice of the occasion. Use it for titles, quotes, and milestone years. It should always be set with generous line heights to feel airy and editorial.
- **Inter** provides a functional, modern counterpoint. It ensures that longer stories and metadata remain highly legible against the dark background. 
- **Label-caps** should be used for dates, categories, and small metadata, always in Champagne Gold to act as "jewelry" for the text.

## Layout & Spacing

This design system uses a **Fixed Grid** model for desktop to maintain a centered, cinematic focus, while transitioning to a fluid model for mobile.

- **Desktop (1440px):** 12-column grid with a 1120px max-width container. 
- **Gaps:** Use intentionally large vertical spacing (`section-gap-desktop`) to separate different life chapters or "eras" in the memory lane.
- **Alignment:** Headlines should be center-aligned for high-level "moments" and left-aligned for detailed storytelling layouts.
- **Rhythm:** Every spacing value must be a multiple of the 8px base unit to ensure visual harmony.

## Elevation & Depth

To achieve the "Premium Scrapbook" feel, elevation is handled through **Tonal Layers** combined with **Ambient Shadows**.

1. **Base Layer:** Midnight Navy (#0A1128).
2. **Surface Layer:** Deep Indigo (#121C3E). These are cards or containers holding photos.
3. **Elevated Layer:** These use subtle Champagne-tinted shadows (Opacity: 15%, Blur: 20px) to make elements like "Featured Memories" feel like they are floating slightly above the page.
4. **Glassmorphism:** Use a 20px backdrop blur on navigation bars and overlays to maintain the depth of the background while providing a functional interface layer.

## Shapes

The shape language is "Soft Professional." We avoid sharp edges to keep the experience feeling warm and approachable, but we avoid heavy rounding (pill shapes) to maintain the "editorial" and "formal" aesthetic.

- **Small elements (Buttons/Inputs):** 4px corner radius.
- **Large elements (Photo Cards/Containers):** 8px corner radius.
- **Image Treatment:** Photos should always have a 1px inner border of 10% Champagne Gold to simulate the edge of a physical photograph.

## Components

- **Buttons:** Primary buttons use a solid Champagne Gold background with Midnight Navy text. Secondary buttons are "Ghost" style with a 1px Champagne Gold border.
- **Memory Cards:** High-contrast containers with 8px radius. Include a dedicated area for "Date Labels" using the `label-caps` style.
- **Timeline Indicator:** A vertical 1px line in 20% Champagne Gold, with nodes featuring a soft outer glow.
- **Inputs:** Dark fills (#070C1D) with 1px Deep Indigo borders. Focus states should transition the border to solid Champagne Gold.
- **Chips:** Used for "Tags" or "Years," these should be small, outlined elements with `label-caps` typography.
- **Interactive Flourish:** Hover states on images should include a slight scale-up (1.02x) and a brightening of the Champagne Gold border to mimic a spotlight effect.