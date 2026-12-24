---
version: alpha
name: Media Gremlin
description: A punchy, playful, editorial web studio system with oversized typography, bright accent color, and a warm off-white canvas.
colors:
  primary: "#fc1e89"
  secondary: "#0e0e0e"
  tertiary: "#f9e23e"
  neutral: "#f2f1ec"
  surface: "#ffffff"
  on-surface: "#0e0e0e"
  muted: "#cfcfcf"
  ink: "#151213"
  card: "#f1dfe6"
  overlay: "#0e0e0e66"
  error: "#d93b3b"
typography:
  headline-display:
    fontFamily: "Geist Mono"
    fontSize: 135px
    fontWeight: 500
    lineHeight: 162px
    letterSpacing: 0.73344px
  headline-xl:
    fontFamily: "Archivo"
    fontSize: 78px
    fontWeight: 500
    lineHeight: 116.1px
    letterSpacing: -4.725px
  headline-lg:
    fontFamily: "Archivo"
    fontSize: 45px
    fontWeight: 500
    lineHeight: 54px
    letterSpacing: -0.72px
  headline-md:
    fontFamily: "Archivo"
    fontSize: 32px
    fontWeight: 500
    lineHeight: 40px
    letterSpacing: -0.4px
  headline-sm:
    fontFamily: "Archivo"
    fontSize: 24px
    fontWeight: 500
    lineHeight: 32px
    letterSpacing: -0.24px
  body-lg:
    fontFamily: "Geist"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 28px
    letterSpacing: 0px
  body-md:
    fontFamily: "Geist"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 23.25px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Geist"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Geist"
    fontSize: 16px
    fontWeight: 500
    lineHeight: 24px
    letterSpacing: 0px
  label-md:
    fontFamily: "Geist"
    fontSize: 15px
    fontWeight: 500
    lineHeight: 23px
    letterSpacing: 0px
  label-sm:
    fontFamily: "Geist Mono"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.12em
  overline:
    fontFamily: "Geist Mono"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.1em
rounded:
  none: 0px
  sm: 4px
  md: 8px
  lg: 16px
  xl: 28px
  full: 9999px
spacing:
  xs: 8px
  sm: 16px
  md: 28px
  lg: 44px
  xl: 64px
  gutter: 24px
  margin: 56px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-surface}"
    typography: "{typography.label-md}"
    rounded: "{rounded.full}"
    padding: 16px 24px
    height: 50px
  button-primary-hover:
    backgroundColor: "{colors.secondary}"
    textColor: "{colors.surface}"
    typography: "{typography.label-md}"
    rounded: "{rounded.full}"
    padding: 16px 24px
    height: 50px
  button-secondary:
    backgroundColor: "transparent"
    textColor: "{colors.on-surface}"
    typography: "{typography.label-md}"
    rounded: "{rounded.full}"
    padding: 16px 24px
    height: 50px
  button-tertiary:
    backgroundColor: "transparent"
    textColor: "{colors.on-surface}"
    typography: "{typography.label-md}"
    rounded: "{rounded.none}"
    padding: 0px
  card:
    backgroundColor: "{colors.card}"
    textColor: "{colors.on-surface}"
    rounded: "{rounded.xl}"
    padding: 56px
  input:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-surface}"
    typography: "{typography.body-md}"
    rounded: "{rounded.full}"
    padding: 16px 20px
  chip:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-surface}"
    typography: "{typography.label-sm}"
    rounded: "{rounded.full}"
    padding: 8px 12px
  topbar:
    backgroundColor: "{colors.secondary}"
    textColor: "{colors.surface}"
    typography: "{typography.label-sm}"
    height: 36px
  nav-link:
    backgroundColor: "transparent"
    textColor: "{colors.on-surface}"
    typography: "{typography.label-md}"
    padding: 0px
---

# Media Gremlin

## Overview

Media Gremlin feels loud, witty, and highly memorable: a design studio that leads with personality rather than corporate restraint. The visual tone is playful but still polished, with oversized editorial type, bold contrast, and bright accent color used sparingly for emphasis. The layout is spacious and intentionally simple so the typography can dominate the page.

## Colors

- **Primary (#fc1e89):** A saturated hot pink used for the brand’s signature accent moments, small status dots, and high-attention calls to action.
- **Secondary / On-surface (#0e0e0e):** A near-black ink color used for headlines, navigation, button text, and the strongest visual anchors.
- **Tertiary (#f9e23e):** A bright yellow used as a secondary accent, especially in logo details and small decorative cues.
- **Neutral / Background (#f2f1ec):** A warm off-white canvas that softens the contrast and gives the layout a slightly vintage, tactile feel.
- **Surface (#ffffff):** Reserved for the cleanest UI moments when content needs to separate clearly from the warm page background.
- **Muted (#cfcfcf):** A light gray supporting tone for subtle marks and less prominent details.
- **Card (#f1dfe6):** A soft pink-tinted surface used for elevated panels such as the cookie dialog, keeping the UI friendly without competing with the hero.
- **Overlay (#0e0e0e66):** A translucent dark border/shadow tone that adds definition without heavy visual weight.
- **Error (#d93b3b):** A practical utility red for validation or destructive states, though it should stay visually subordinate to the brand pink.

## Typography

The system combines three distinct voices: Geist Mono for the huge headline treatment, Archivo for display subheads, and Geist for body and UI text. Headlines are heavy, compressed, and tightly tracked for maximum impact; the main hero specifically relies on the bold, monospaced feel of `headline-display` to create a poster-like presence. Archivo’s `headline-xl`, `headline-lg`, and related levels provide sharp, editorial hierarchy for section headings. Geist is used for readable paragraphs, navigation, and buttons, with medium-weight labels giving the interface a clean but friendly tone. Uppercase, spaced-out microcopy appears in utility areas such as the top bar and location line, so `overline` and `label-sm` should preserve that restrained, technical rhythm.

## Layout

The layout is a spacious, fixed-max-width composition centered in the viewport, with generous horizontal gutters and large vertical breathing room. The hero grid is intentionally simple: a compact top utility bar, a nav row, a small intro line, and then a massive typographic block that spans most of the width. Spacing follows a loose but consistent rhythm built on 8px, 16px, 28px, 44px, and 64px increments, with larger jumps reserved for section separation and the hero. Cards and overlays use substantial internal padding, especially the 56px card inset used for the cookie panel. Overall, the system favors openness over density, with content aligned cleanly and left edges doing most of the structural work.

## Elevation & Depth

Depth is subtle and mostly reserved for the cookie card and other floating panels. The page itself stays largely flat, relying on contrast, border outlines, and surface color shifts rather than heavy shadows. The main card treatment uses a soft shadow and a warm tinted background to lift it from the canvas without feeling disconnected. Thin borders and tonal separation are preferred over glossy or layered effects, keeping the system crisp and lightweight.

## Shapes

The shape language is soft and rounded, especially for interactive elements. Pills are the dominant form for buttons and small controls, using `rounded.full` to create a friendly, modern feel. Panels and cards use a larger but still contained radius (`rounded.xl`) so they feel cushioned rather than severe. There is very little sharp geometry outside the typography, which helps the site feel approachable despite the bold headlines.

## Components

Buttons are the primary interactive signature of the system. Use `button-primary` for high-priority actions; it should be pill-shaped, medium-weight, and compact at 50px tall with 16px by 24px padding. `button-primary-hover` can swap to the dark ink surface for stronger contrast and a more assertive hover state. `button-secondary` is visually similar but should remain neutral and restrained, while `button-tertiary` is text-only and best used for subtle actions like preference management.

Cards should use the `card` treatment: warm tinted background, `rounded.xl`, generous 56px padding, and a soft shadow for separation. Keep card content simple and highly legible; the style works best for consent notices, callouts, and small info modules.

Inputs should stay calm and approachable, with pill radii and comfortable internal padding. Avoid hard outlines unless necessary for accessibility; the system’s preferred structure is soft shape, dark text, and clear spacing. If borders are used, they should be thin and understated.

Chips and decorative badges should be tiny, high-saturation accents that reinforce the brand without overwhelming the layout. Use `chip` sparingly for status markers or playful labels. Navigation links should remain understated and text-led, with only the active item receiving a small pink indicator or similar minimal cue.

The top bar is a distinct system strip: dark background, white text, compact height, and condensed microcopy. It should feel like a utility layer rather than a content section.

## Do's and Don'ts

- Do let oversized typography be the hero of the page.
- Do keep the background warm and neutral so the pink accent has maximum impact.
- Do use pill shapes for primary actions and small controls.
- Do keep shadows soft and limited to floating overlays or cards.
- Don't introduce complex gradients, loud illustrations, or decorative clutter.
- Don't use many bright accent colors at once; reserve pink and yellow for intentional highlights.
- Don't make buttons bulky or square; the brand relies on soft, rounded interaction states.
- Don't crowd the layout; leave generous whitespace around headlines and nav elements.