---
name: Element Explorer
colors:
  surface: '#0c1324'
  surface-dim: '#0c1324'
  surface-bright: '#33394c'
  surface-container-lowest: '#070d1f'
  surface-container-low: '#151b2d'
  surface-container: '#191f31'
  surface-container-high: '#23293c'
  surface-container-highest: '#2e3447'
  on-surface: '#dce1fb'
  on-surface-variant: '#cbc3d8'
  inverse-surface: '#dce1fb'
  inverse-on-surface: '#2a3043'
  outline: '#958da1'
  outline-variant: '#4a4455'
  surface-tint: '#d0bcff'
  primary: '#d0bcff'
  on-primary: '#3c0091'
  primary-container: '#5e0ed7'
  on-primary-container: '#cab4ff'
  inverse-primary: '#6f30e8'
  secondary: '#5de6ff'
  on-secondary: '#00363e'
  secondary-container: '#00cbe6'
  on-secondary-container: '#00515d'
  tertiary: '#adc6ff'
  on-tertiary: '#002e6a'
  tertiary-container: '#004aa2'
  on-tertiary-container: '#a2bfff'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#e9ddff'
  primary-fixed-dim: '#d0bcff'
  on-primary-fixed: '#23005c'
  on-primary-fixed-variant: '#5600ca'
  secondary-fixed: '#a2eeff'
  secondary-fixed-dim: '#2fd9f4'
  on-secondary-fixed: '#001f25'
  on-secondary-fixed-variant: '#004e5a'
  tertiary-fixed: '#d8e2ff'
  tertiary-fixed-dim: '#adc6ff'
  on-tertiary-fixed: '#001a42'
  on-tertiary-fixed-variant: '#004395'
  background: '#0c1324'
  on-background: '#dce1fb'
  surface-variant: '#2e3447'
typography:
  hero-lg:
    fontFamily: Inter
    fontSize: 48px
    fontWeight: '800'
    lineHeight: '1.1'
    letterSpacing: 0.05em
  headline-lg:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: '700'
    lineHeight: '1.2'
  headline-lg-mobile:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '700'
    lineHeight: '1.2'
  label-caps:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '600'
    lineHeight: 16px
    letterSpacing: 0.1em
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  element-symbol:
    fontFamily: Inter
    fontSize: 20px
    fontWeight: '700'
    lineHeight: '1'
    letterSpacing: -0.02em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  unit: 4px
  gutter: 24px
  margin-mobile: 16px
  margin-desktop: 64px
  max-width: 1440px
---

## Brand & Style
The design system is engineered for "Element Explorer," a futuristic science-learning platform targeting curious students aged 13–15. The brand personality is **Visionary, Kinetic, and Exploratory**, aiming to transform the study of chemistry into an immersive digital voyage. 

The visual style is a sophisticated blend of **Glassmorphism and Sci-Fi Futurism**. It utilizes deep, abyssal backgrounds to allow high-vibrancy neon accents and glowing orbital paths to pop, creating a sense of infinite space. UI elements should feel like holographic projections—translucent, layered, and charged with energy. The emotional response is one of discovery and precision, making complex data feel accessible through a professional yet high-energy interface.

## Colors
The palette is rooted in a "Deep Space" #020617 foundation, providing maximum contrast for the functional color system. The primary accent is a Deep Purple, used for core branding and high-level interaction states.

**Functional Category Mapping:**
Color is the primary information carrier in this design system. Each chemical group is assigned a distinct high-chroma hue. These should be used for element tiles, data visualizations, and category headers to provide immediate visual categorization.

**Glow States:**
All interactive elements should utilize a "Neon Glow" effect. This is achieved by using the base color with a 0.4 to 0.6 opacity shadow with a wide blur (15px-25px), simulating a light-emitting surface.

## Typography
The typography uses **Inter** exclusively to maintain a systematic, technical feel. To differentiate hierarchy, the design system relies on extreme weight variance and letter-spacing.

- **Hero Elements:** Use bold weights and uppercase transformations to denote major sections or "Discovery" headers.
- **Labels:** To evoke a cockpit or laboratory interface, labels must use `letter-spacing: widest` (0.1em) and uppercase.
- **Readability:** Body text remains clean and accessible to ensure complex scientific descriptions are legible for the 13–15 age group.

## Layout & Spacing
The layout follows a **Fluid Grid** model with a "Center-Out" focus, mimicking orbital mechanics. 

- **Desktop:** A 12-column grid with wide margins to allow for "floating" peripheral UI elements. 
- **Mobile:** A single-column flow with a persistent Bottom Navigation bar for ergonomic "thumb-zone" access.
- **The Periodic Table:** This is the core interface component. It uses a custom CSS Grid (18 columns) that reflows into a scrollable horizontal deck or a categorized list on mobile devices.

Spacing should be generous to avoid visual clutter, using multiples of 4px to maintain a strict technical rhythm.

## Elevation & Depth
Depth is created through **Glassmorphism** rather than traditional drop shadows.

1.  **Base Layer:** The solid #020617 background.
2.  **Middle Layer (Cards/Tiles):** Semi-transparent surfaces (white or primary color at 5–10% opacity) with a `backdrop-filter: blur(12px)`.
3.  **Accent Layer (Interactive):** Elements feature a 1px "inner glow" border (white at 20% opacity) and a subtle outer neon glow in the element's category color.
4.  **Orbital Paths:** Thin, 1px dashed or solid lines at 10% opacity that connect related data points, creating a sense of 3D structural depth.

## Shapes
The shape language is **Techno-Organic**. While the containers are generally rounded to feel approachable for students, the geometry is strictly defined.

- **Standard Elements:** Use `rounded-lg` (16px) for cards and main UI blocks.
- **Floating Tiles:** Small element tiles use a more pronounced `rounded-xl` to feel like touchable, physical objects.
- **Circular Motifs:** The logo and specific "Atomic View" visualizations are perfectly circular, representing orbital shells and electrons.

## Components
- **Atom Logo:** A central nucleus (Primary Color) with three intersecting elliptical orbital paths containing "electron" nodes.
- **Floating Element Tiles:** Glassmorphic squares containing the atomic number (top-left), Symbol (center), and Name (bottom). The border color matches the chemical category.
- **Interactive Periodic Table:** A grid where hovering over a tile triggers a "Power-Up" effect—increasing the tile size and intensifying its neon glow.
- **Bottom Navigation:** A frosted-glass bar with blurred background. Icons use "Electric Blue" when active.
- **Glass Cards:** Primary content containers with a 1px top-left light source highlight and a subtle 10% opacity background fill.
- **Data Inputs:** Dark fields with a simple bottom-border that glows "Cyan" when focused.