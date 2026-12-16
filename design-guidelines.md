# ReWear Design Guidelines

## Color usage
| Token | Hex | Recommended use |
|---|---|---|
| Forest Green | `#245C45` | Primary buttons, active navigation, key brand elements |
| Sage Green | `#8EAF91` | Secondary accents, chips, subtle highlights |
| Cream | `#F4F0E6` | Promotional panels and warm section backgrounds |
| White | `#FFFFFF` | Main screen and card surfaces |
| Charcoal | `#252A26` | Main text and icons |
| Sand | `#D9B98C` | Small decorative accents |
| Muted Text | `#737A74` | Secondary labels and supporting text |
| Border | `#E5E8E3` | Dividers, outlines, input borders |

Use strong contrast for all essential text. Do not place small white text on Sage Green without checking contrast.

## Typography
- Display: Poppins SemiBold, 32/40
- H1: Poppins SemiBold, 24/32
- H2: Poppins SemiBold, 20/28
- H3: Poppins SemiBold, 16/24
- Body: Inter Regular, 14/20
- Small body: Inter Regular, 12/16
- Buttons: Inter SemiBold, 14/20
- Caption: Inter Regular, 11/14

Sizes are in px; line-height is also in px.

## Layout and spacing
Use the spacing scale: 4, 8, 12, 16, 20, 24, 32, 40, 48 px.
Use 16 px as the default screen-side padding. Keep product grids aligned and maintain consistent gaps.

## Shape and elevation
- Small radius: 8 px
- Medium radius: 12 px
- Large radius: 16 px
- Extra-large radius: 24 px
- Pill: 999 px
- Card shadow: `0 2px 10px rgba(37, 42, 38, 0.08)`

## Interaction states
Every interactive component should have default, pressed, disabled, and (where applicable) selected/error states. Provide visible focus states in interactive prototypes.

## Accessibility
- Maintain readable text contrast.
- Do not communicate product condition or order status through color alone; include text labels.
- Use touch targets of at least 44 × 44 px.
- Give icon-only buttons accessible names in the implementation/handoff.
