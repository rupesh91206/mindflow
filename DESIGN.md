# Design Brief: Mindflow Landing Page

## Direction
Premium, calm, trustworthy productivity platform combining time-blocking with ambient AI. Focus on clarity, refined typography, generous whitespace, and intentional depth.

## Tone
Tranquil intelligence—sophisticated, non-intrusive, focused. Conveys professional focus without chaos or aggressive energy.

## Color Palette (OKLCH)
| Token | Light | Dark | Usage |
|-------|-------|------|-------|
| Primary | `0.52 0.18 263` | `0.68 0.14 263` | Trust, focus, UI elements |
| Accent | `0.72 0.15 60` | `0.78 0.13 60` | CTAs, highlights, interactive moments |
| Secondary | `0.62 0.06 265` | `0.5 0.08 265` | Neutral anchor, never dominant |
| Muted | `0.82 0.03 268` | `0.28 0.03 265` | UI chrome, borders, disabled |
| Background | `0.99 0.01 265` | `0.12 0.02 260` | Page canvas |
| Foreground | `0.15 0.05 260` | `0.93 0.02 265` | Text, dark surfaces |
| Card | `0.97 0.02 265` | `0.16 0.03 262` | Elevated containers |
| Destructive | `0.55 0.22 25` | `0.65 0.19 22` | Alerts, errors |

## Typography
- **Display**: General Sans (geometric, modern, approachable)
- **Body**: Lora (proven legibility, calm companion)
- **Mono**: Geist Mono (edge cases, code)
- **Scale**: 12px → 16px → 20px → 28px → 36px → 48px

## Structural Zones
| Zone | Background | Treatment | Border |
|------|-----------|-----------|--------|
| Header | `card` | Sticky, elevated shadow | `border-b` |
| Hero | `background` + gradient | Centered layout, ambient depth | None |
| Feature Sections | Alternating `card` / `muted/5` | Clean cards with hover lift | Subtle border |
| Footer | `card` | Elevated, distinct separation | `border-t` |

## Shape Language
- **Border-radius**: 0.625rem (12px)—refined, intentional
- **Shadows**: `shadow-subtle` (UI), `shadow-elevated` (hover, hero)
- **Spacing**: 1rem base grid; 2rem sections; 3rem hero/footer

## Motion
- **Scroll triggers**: fade-in, fade-in-up (0.6s ease-out)
- **Count-up metrics**: 1.2s ease-out
- **Hover states**: lift on cards (shadow-elevated), underline accent on links
- **Transitions**: All smooth (`cubic-bezier(0.4, 0, 0.2, 1)`)
- **Choreography**: Staggered entrance on hero (headline → subheadline → CTA)

## Differentiation
- **Hero gradient**: Deep indigo-to-slate (conscious choice, not default blue)
- **Gold accent sparingly**: Only on CTAs and key moments (not spray-painted)
- **Ambient depth**: Layered cards with subtle elevation, no garish glows
- **Micro-interactions**: Count-up metrics, smooth accordions, thoughtful button states
- **Dark mode first**: Supports calm, premium aesthetic

## Component Patterns
- **Buttons**: Primary (solid indigo), Secondary (outline), Ghost (text-only)
- **Cards**: Hover lift (shadow-elevated), subtle border
- **Forms**: Clean inputs, no floating labels; accent ring on focus
- **Testimonials**: Clean quote cards, avatar + name + title
- **Metrics**: Large numbers with count-up animation, supporting text

## Constraints
- **No neon or glow effects**
- **No bouncy animations**
- **No scattered, unchoreographed motion**
- **Color usage**: Primary + accent only; secondary fills gaps
