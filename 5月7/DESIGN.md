---
name: Warm Modern Korean
colors:
  surface: '#fff8f6'
  surface-dim: '#f1d4ca'
  surface-bright: '#fff8f6'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#fff1ec'
  surface-container: '#ffe9e2'
  surface-container-high: '#ffe2d8'
  surface-container-highest: '#fadcd2'
  on-surface: '#271812'
  on-surface-variant: '#4f4446'
  inverse-surface: '#3e2c26'
  inverse-on-surface: '#ffede7'
  outline: '#817476'
  outline-variant: '#d3c3c5'
  surface-tint: '#78555e'
  primary: '#78555e'
  on-primary: '#ffffff'
  primary-container: '#ffd1dc'
  on-primary-container: '#7a5761'
  inverse-primary: '#e7bbc6'
  secondary: '#77574d'
  on-secondary: '#ffffff'
  secondary-container: '#fed3c7'
  on-secondary-container: '#795950'
  tertiary: '#7a5642'
  on-tertiary: '#ffffff'
  tertiary-container: '#ffd4bd'
  on-tertiary-container: '#7d5944'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffd9e2'
  primary-fixed-dim: '#e7bbc6'
  on-primary-fixed: '#2d141c'
  on-primary-fixed-variant: '#5e3e47'
  secondary-fixed: '#ffdbd0'
  secondary-fixed-dim: '#e7bdb1'
  on-secondary-fixed: '#2c160e'
  on-secondary-fixed-variant: '#5d4037'
  tertiary-fixed: '#ffdbc9'
  tertiary-fixed-dim: '#ebbda4'
  on-tertiary-fixed: '#2e1506'
  on-tertiary-fixed-variant: '#5f3f2c'
  background: '#fff8f6'
  on-background: '#271812'
  surface-variant: '#fadcd2'
typography:
  h1:
    fontFamily: Plus Jakarta Sans
    fontSize: 40px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  h2:
    fontFamily: Plus Jakarta Sans
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.3'
  h3:
    fontFamily: Plus Jakarta Sans
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.4'
  body-lg:
    fontFamily: Be Vietnam Pro
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Be Vietnam Pro
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-caps:
    fontFamily: Be Vietnam Pro
    fontSize: 12px
    fontWeight: '700'
    lineHeight: '1'
    letterSpacing: 0.05em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  unit: 8px
  xs: 4px
  sm: 12px
  md: 24px
  lg: 48px
  xl: 80px
  gutter: 16px
  container-max: 1200px
---

## Brand & Style
This design system captures the comfort of a home-cooked meal while maintaining a contemporary, upscale aesthetic. The brand personality is cheerful, nurturing, and approachable, aimed at food enthusiasts who appreciate both tradition and modern presentation. 

The style is a blend of **Soft Minimalism** and **Tactile Modernism**. It prioritizes high-quality whitespace to create a sense of calm, using soft edges and a warm palette to differentiate itself from the typical high-energy, industrial look of many street-food brands. The UI should feel like a soft linen tablecloth: clean, intentional, and inviting.

## Colors
The palette is centered on a high-contrast relationship between a "Strawberry Milk" accent and a "Cocoa Bean" text color, set against a "Clotted Cream" background. 

- **Background (#FFF9F0):** Use this for all primary surfaces. It is softer on the eyes than pure white and reinforces the "warm" brand attribute.
- **Primary/Accent (#FFD1DC):** Reserved for interactive elements, highlights, and primary calls to action. It should be used generously but thoughtfully to maintain its impact.
- **Text (#5D4037):** Used for all body copy and headings. This deep brown offers better readability and a softer feel than pure black.
- **Tertiary (#E8BAA1):** A muted terracotta used for subtle borders or secondary illustrations to add depth without competing with the primary pink.

## Typography
The system uses **Plus Jakarta Sans** for headlines to provide a friendly, rounded geometric feel that aligns with the "soft edges" requirement. For all functional text and Traditional Chinese support, **Noto Sans TC** (matched to the weight and size of **Be Vietnam Pro**) ensures maximum readability across bilingual menus.

- **Hierarchy:** Use large, bold headlines in Dark Brown to anchor the page.
- **Body:** Keep line heights generous (1.6) to ensure the text feels breezy and uncrowded.
- **Captions:** Use the label-caps style for category headers or small metadata to add a touch of modern editorial flair.

## Layout & Spacing
The layout follows a **Fixed Grid** system for desktop (12 columns) and a fluid 2-column system for mobile. 

- **Rhythm:** Utilize a base 8px scale. 
- **Whitespace:** Emphasize "LG" and "XL" spacing between sections to prevent the UI from feeling "cluttered," mimicking the presentation of a gourmet plate.
- **Margins:** Use 24px side margins on mobile to ensure the soft-edged components have room to breathe against the screen edge.

## Elevation & Depth
Depth is achieved through **Tonal Layers** and **Ambient Shadows** rather than harsh outlines.

- **Surfaces:** Use a slightly lighter or darker tint of the beige background to define different functional areas.
- **Shadows:** Shadows should be extremely soft, using a high blur radius (20px+) and low opacity (5-8%). The shadow color should be tinted with the Primary Pink or Dark Brown—never pure grey—to keep the interface feeling warm.
- **Interaction:** Upon hover, elements should lift slightly (y-offset increases) rather than changing color significantly, maintaining a tactile, physical feel.

## Shapes
The shape language is defined by "The Perfect Circle" and organic curves. 

- **Components:** Standard buttons and cards use a 1rem (16px) radius to feel friendly and safe. 
- **Images:** Food photography should always feature rounded corners or be placed in circular frames to echo the shape of tteokbokki and traditional Korean ceramic bowls.
- **Accents:** Small decorative blobs or squiggles in the Primary Pink can be used sparingly in the background to reinforce the "Run!" (energy) aspect of the brand name.

## Components
- **Buttons:** Large, pill-shaped or highly rounded. The Primary button is Pink with Dark Brown text. Secondary buttons use a Dark Brown outline (1.5px) with no fill.
- **Cards:** Background should be white or a 5% opacity tint of the primary pink. No borders; use ambient shadows to define the edges.
- **Input Fields:** Soft beige backgrounds with a bottom-only border in Dark Brown for a clean, "stationery" look.
- **Chips/Tags:** Use for dietary requirements (e.g., "Spicy," "Vegan"). These should be small, pill-shaped, and use the Tertiary color with white text.
- **Menu Items:** List items should feature high-quality imagery on the left, followed by the H3 title and Body-MD description, with the price highlighted in the Primary Pink.
- **Interactive Micro-animations:** Buttons should have a "squishy" feel when pressed, momentarily scaling down to 95% to provide tactile feedback.