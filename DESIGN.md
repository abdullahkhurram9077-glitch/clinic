---
name: Clinical Precision
colors:
  surface: '#f7f9fb'
  surface-dim: '#d8dadc'
  surface-bright: '#f7f9fb'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f2f4f6'
  surface-container: '#eceef0'
  surface-container-high: '#e6e8ea'
  surface-container-highest: '#e0e3e5'
  on-surface: '#191c1e'
  on-surface-variant: '#424752'
  inverse-surface: '#2d3133'
  inverse-on-surface: '#eff1f3'
  outline: '#727783'
  outline-variant: '#c2c6d4'
  surface-tint: '#005db6'
  primary: '#00478d'
  on-primary: '#ffffff'
  primary-container: '#005eb8'
  on-primary-container: '#c8daff'
  inverse-primary: '#a9c7ff'
  secondary: '#505f76'
  on-secondary: '#ffffff'
  secondary-container: '#d0e1fb'
  on-secondary-container: '#54647a'
  tertiary: '#004c6f'
  on-tertiary: '#ffffff'
  tertiary-container: '#006591'
  on-tertiary-container: '#b5deff'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#d6e3ff'
  primary-fixed-dim: '#a9c7ff'
  on-primary-fixed: '#001b3d'
  on-primary-fixed-variant: '#00468c'
  secondary-fixed: '#d3e4fe'
  secondary-fixed-dim: '#b7c8e1'
  on-secondary-fixed: '#0b1c30'
  on-secondary-fixed-variant: '#38485d'
  tertiary-fixed: '#c9e6ff'
  tertiary-fixed-dim: '#89ceff'
  on-tertiary-fixed: '#001e2f'
  on-tertiary-fixed-variant: '#004c6e'
  background: '#f7f9fb'
  on-background: '#191c1e'
  surface-variant: '#e0e3e5'
typography:
  display-lg:
    fontFamily: Inter
    fontSize: 48px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.3'
    letterSpacing: -0.01em
  headline-lg-mobile:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.3'
  headline-md:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.4'
  headline-sm:
    fontFamily: Inter
    fontSize: 20px
    fontWeight: '600'
    lineHeight: '1.4'
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  body-sm:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '400'
    lineHeight: '1.5'
  label-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '500'
    lineHeight: '1'
    letterSpacing: 0.01em
  label-sm:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '600'
    lineHeight: '1'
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
  sm: 12px
  md: 24px
  lg: 48px
  xl: 80px
  gutter: 24px
  margin-mobile: 16px
  margin-desktop: 64px
---

## Brand & Style
The design system for UroMed CLINIC is anchored in the **Corporate / Modern** aesthetic, prioritizing clarity, hygiene, and patient trust. The interface uses a systematic approach to whitespace and information density, ensuring that medical professionals and patients can navigate complex data without cognitive fatigue. The visual language is intentionally "invisible"—minimizing decorative elements to focus on utility and accessibility. The emotional response should be one of calm, professional reliability, and high-tech medical proficiency.

## Colors
The palette is built on a foundation of "Medical Blue" (#005EB8), a color that evokes stability and institutional trust. 
- **Primary**: Used for key actions, brand identity, and active states.
- **Secondary**: A muted slate blue-grey for secondary navigation and supportive information.
- **Tertiary**: A lighter, more vibrant sky blue used for highlights and informational accents.
- **Neutral**: A clean, cool-toned grey scale. Surfaces utilize a pure white (#FFFFFF) for the primary container background, with #F8FAFC used for page backgrounds to provide subtle contrast.
- **Status**: Success (Emerald 600), Warning (Amber 500), and Error (Rose 600) are used sparingly for clinical alerts and form validation.

## Typography
Inter is selected for its exceptional legibility in both digital displays and data-heavy environments. 
- **Headlines**: Use a semi-bold weight (600) with slight negative letter-spacing to maintain a professional, compact appearance.
- **Body Text**: Optimized for readability with a generous 1.6x line-height. 
- **Data Labels**: Small caps or bold weights are utilized for field labels and table headers to distinguish them from dynamic patient data.
- **Responsive Scaling**: On mobile, primary headlines scale down to 24px to prevent excessive wrapping while maintaining visual hierarchy.

## Layout & Spacing
The layout follows a **Fluid Grid** model with strict adherence to an 8px spatial system.
- **Desktop**: A 12-column grid with 24px gutters and 64px side margins. Content is often contained within an 1140px or 1280px max-width container to ensure readability.
- **Mobile**: A 4-column grid with 16px margins. 
- **Sectioning**: Large vertical gaps (48px to 80px) are used to separate clinical modules, ensuring the UI feels spacious and unhurried. 
- **Data Tables**: Use a condensed horizontal spacing (12px) to maximize information density while maintaining vertical scanability.

## Elevation & Depth
This design system utilizes **Tonal Layers** supplemented by very soft, functional shadows. 
- **Base Level**: Page background in a soft neutral grey (#F8FAFC).
- **Surface Level**: White containers (#FFFFFF) for cards and main modules.
- **Elevation High**: Used for dropdowns and active modal dialogs, utilizing a diffused shadow: `0px 10px 15px -3px rgba(0, 0, 0, 0.05)`.
- **Borders**: To maintain a "clean" medical feel, surfaces are defined more by subtle 1px borders in #E2E8F0 rather than heavy shadows. This creates a flat, organized, and clinical aesthetic.

## Shapes
A **Soft** shape language is applied to bridge the gap between "technical/precise" and "approachable/human." 
- Elements like buttons and input fields use a 0.25rem (4px) radius.
- Cards and large containers use 0.5rem (8px) for a slightly more modern, friendly appearance.
- Icons should follow a consistent stroke-based style (2px weight) with slight rounding on terminals.

## Components
- **Buttons**: Primary buttons are solid Medical Blue with white text. Secondary buttons use a light blue ghost style or a subtle grey border.
- **Medical Data Tables**: Headers are #F1F5F9 with uppercase label-sm typography. Row height is fixed at 48px to ensure touch targets and legibility. Alternating row stripes are not used; instead, use a subtle 1px bottom border.
- **Input Fields**: Borders are #CBD5E1, changing to Primary Blue on focus. Labels are always persistent above the field to ensure clinical accuracy.
- **Chips**: Used for status indicators (e.g., "Confirmed," "Pending"). They use low-saturation background tints of the status colors with high-contrast text.
- **Cards**: Minimalist with 1px border and no shadow. Use for patient summaries, appointment details, and clinical metrics.
- **Appointments Timeline**: A specialized vertical list component with a 2px blue connector line to show historical medical records.