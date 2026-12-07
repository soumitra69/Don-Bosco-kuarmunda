---
version: alpha
name: Don Bosco SkillVentions
description: A high-energy, mission-driven event system with dark cinematic imagery and bright evangelical accent colors.
colors:
  primary: "#0F3D2E"
  primary-strong: "#0B1210"
  secondary: "#F36B21"
  tertiary: "#F7C430"
  neutral: "#FFFFFF"
  surface: "#EAF6EF"
  background: "#0B1210"
  on-surface: "#0F3D2E"
  on-background: "#FFFFFF"
  muted: "#1F7A4D29"
  border: "#1F7A4D29"
  error: "#D64545"
typography:
  headline-display:
    fontFamily: Poppins
    fontSize: 50px
    fontWeight: 800
    lineHeight: 60px
    letterSpacing: -1.512px
    fontFeature: "kern"
  headline-lg:
    fontFamily: Poppins
    fontSize: 38px
    fontWeight: 800
    lineHeight: 51.84px
    letterSpacing: -1.296px
  headline-md:
    fontFamily: Poppins
    fontSize: 28px
    fontWeight: 800
    lineHeight: 34px
  headline-sm:
    fontFamily: Poppins
    fontSize: 21px
    fontWeight: 600
    lineHeight: 25px
  body-lg:
    fontFamily: Poppins
    fontSize: 18px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: 0.8px
  body-md:
    fontFamily: Poppins
    fontSize: 16px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 1.568px
  body-sm:
    fontFamily: Poppins
    fontSize: 14px
    fontWeight: 400
    lineHeight: 21px
  label-lg:
    fontFamily: Poppins
    fontSize: 15px
    fontWeight: 700
    lineHeight: 22px
  label-md:
    fontFamily: Poppins
    fontSize: 14px
    fontWeight: 700
    lineHeight: 20px
  label-sm:
    fontFamily: Poppins
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.08em
  overline:
    fontFamily: Poppins
    fontSize: 12px
    fontWeight: 700
    lineHeight: 16px
    letterSpacing: 0.12em
  nav-link:
    fontFamily: Poppins
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
  button:
    fontFamily: Poppins
    fontSize: 14px
    fontWeight: 700
    lineHeight: 20px
rounded:
  none: 0px
  sm: 4px
  md: 8px
  lg: 16px
  xl: 24px
  full: 9999px
spacing:
  xs: 2px
  sm: 10px
  md: 18px
  lg: 26px
  xl: 80px
  gutter: 24px
  section: 64px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.neutral}"
    typography: "{typography.label-md}"
    rounded: "{rounded.full}"
    padding: "10px 22px"
    height: "46px"
  button-secondary:
    backgroundColor: "transparent"
    textColor: "{colors.secondary}"
    typography: "{typography.label-md}"
    rounded: "{rounded.full}"
    padding: "10px 22px"
    height: "46px"
  button-link:
    backgroundColor: "transparent"
    textColor: "{colors.neutral}"
    typography: "{typography.nav-link}"
    rounded: "{rounded.none}"
    padding: "0px"
  card:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-surface}"
    rounded: "{rounded.lg}"
    padding: "16px 18px"
  nav-item:
    backgroundColor: "transparent"
    textColor: "{colors.neutral}"
    typography: "{typography.nav-link}"
    rounded: "{rounded.none}"
    padding: "0px"
  promo-badge:
    backgroundColor: "{colors.secondary}"
    textColor: "{colors.neutral}"
    typography: "{typography.overline}"
    rounded: "{rounded.full}"
    padding: "4px 10px"
  hero-panel:
    backgroundColor: "#FFFFFFCC"
    textColor: "{colors.on-surface}"
    rounded: "{rounded.lg}"
    padding: "18px 18px"
---

# Don Bosco SkillVentions

## Overview
This system feels energetic, youth-focused, and mission-led, combining a dark cinematic backdrop with bold, high-contrast call-to-action accents. It is designed for an event or institutional audience that needs to feel credible, welcoming, and active rather than minimal or austere. The overall tone is spacious in the hero, but dense in information-rich navigation and promotional strips.

## Colors
- **Primary (#0F3D2E):** A deep church-green used for core brand surfaces, supportive text treatments, and grounded interactive states. It gives the interface an institutional, trustworthy base.
- **Secondary (#F36B21):** A vivid orange accent used for the most important actions, emphasis labels, and energetic brand moments like the donate button and badges. It is the signature attention color.
- **Tertiary (#F7C430):** A warm golden highlight useful for promotional emphasis and optimistic event energy. It pairs well with the orange without competing with it.
- **Background (#0B1210):** A near-black forest tone that supports the cinematic hero treatment and makes white type and bright accents pop strongly.
- **Surface (#EAF6EF):** A soft pale green card and panel background that feels fresh, charitable, and readable against the darker surroundings.
- **Neutral (#FFFFFF):** Pure white for primary text on dark imagery, navigation, and button labels where maximum clarity is needed.
- **Border / Muted (#1F7A4D29):** A translucent green-tinted rule and outline color used for subtle structure without heavy visual noise.
- **Error (#D64545):** Reserved for validation and system feedback; it is not prominent in the screenshot, so it should remain restrained.

## Typography
Poppins is the defining typeface across the system, with very heavy headlines and clearly spaced UI text. The display hierarchy leans on 800-weight headings with tight negative tracking, creating a bold event-poster feel, while body and label styles stay in the 600–700 range for legibility over photography. Uppercase or tracked microcopy appears in badges and promo labels, where `overline` uses extra letter spacing to reinforce the formal event-announcement tone.

## Layout
The layout mixes a full-bleed hero image with stacked top navigation and a narrow announcement strip, creating a layered, editorial structure. Content is left-aligned in the hero with generous breathing room around the main title panel, while the navigation compresses into a single row for efficiency. Spacing follows a clear rhythm based on 2px, 10px, 18px, 26px, and 80px increments, with larger vertical gaps reserved for section breaks and the hero zone.

## Elevation & Depth
Depth is achieved mostly through contrast, overlays, and tonal layering rather than large floating shadows. The hero image is darkened with a vignette-like overlay so white text and bright accents stay readable, while the translucent title panel uses a light glass effect to separate copy from the background. Borders are subtle and shadows are minimal, so the interface feels more cinematic and grounded than material or elevated.

## Shapes
The shape language is soft and friendly, with rounded pills for primary actions and modest rounded rectangles for panels and cards. Interactive elements favor `rounded.full` for an approachable, modern event look, while containers like cards and hero panels use `rounded.lg` to stay structured without feeling boxy. Overall, the system reads as welcoming and community-oriented rather than sharp or technical.

## Components
Buttons are highly expressive and should remain compact, pill-shaped, and bold. Use `button-primary` for the most important actions like Donate and registration; it should stay filled in `colors.primary` with white text, strong weight, and a 46px height. Use `button-secondary` for alternate calls to action; it keeps the same pill geometry but becomes transparent with orange text and border. `button-link` is reserved for inline navigation and utility actions, with no fill or border and minimal padding.

Cards and panels should use the soft `colors.surface` background with subtle borders and `rounded.lg`, matching the light overlay panel seen in the hero. Keep card padding around 16–18px to preserve clarity without feeling bulky. For featured hero callouts, `hero-panel` may use a translucent white background to float over imagery while still feeling connected to the page.

Navigation items should be restrained and text-led, using `nav-item` with no fill and white text over dark imagery. The top announcement/promo strip should use compact label styling, small spacing, and high contrast so event details remain scannable. Promo badges use `promo-badge` in orange with uppercase or tracked text to signal urgency and event branding.

Inputs are not strongly represented in the screenshot, but when used they should follow the same visual language: dark or pale surfaces, clear borders, and rounded corners that match the rest of the system. Avoid heavy outlines or sharp corners. Form controls should feel clean, accessible, and secondary to the content and calls to action.

## Do's and Don'ts
- Do use `Poppins` with very bold headlines and tight tracking for hero messaging.
- Do keep primary CTAs pill-shaped, compact, and high contrast.
- Do use orange sparingly as the strongest accent so it retains urgency.
- Do layer dark imagery with overlays to preserve text readability.
- Don't introduce sharp-cornered buttons or cards that break the friendly shape language.
- Don't overuse shadows; rely on contrast, tint, and borders for depth.
- Don't turn navigation into loud buttons; keep it text-first and lightweight.
- Don't dilute the palette with extra accent hues beyond the established green, orange, gold, and white system.