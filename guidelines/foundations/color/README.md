# Color

> Source: [atlassian.design/foundations/color](https://atlassian.design/foundations/color)

Color distinguishes our brand and reinforces consistent experiences across apps.

## Color anatomy

### Saturated colors

Saturated colors infuse meaning, highlight UI, or create associations with similar colored UI.

### Neutral colors

Neutral colors apply to most backgrounds, text, and shapes. They don't typically have a meaning associated with them, though they can imply things like disabled states. There is a separate color ramp for light neutrals and dark neutrals.

### Alpha colors

Alpha colors have varying levels of transparency. Transparency helps UI adapt to different background colors and elevations.

## Applying color with design tokens

For most Atlassian app experiences, colors are applied using design tokens. Rather than choosing a shade or value, you choose a design token. All color design tokens start with the word `color`, followed by the property (`background`, `border`, `icon`), then optional modifiers for color role, emphasis level, and interaction state.

## Color roles

| Role | Description |
|---|---|
| `neutral` | Default text and secondary UI elements (secondary buttons, navigation). |
| `brand` | Primary actions or elements that communicate the Atlassian brand. |
| `information` | Informative UI, or UI that communicates something is in progress. |
| `success` | Favorable outcomes such as success messages. |
| `warning` | Caution to prevent mistakes or errors. |
| `danger` | Danger or serious error states. |
| `discovery` | Something new, such as onboarding or new feature information. |
| `accent` | Colors with no specific meaning. Any accent color can be swapped for another without changing the experience. Hues: gray, red, green, blue, yellow, orange, teal, purple, magenta, lime. |
| `inverse` | UI elements on bold emphasis backgrounds. |
| `input` | Form fields (design system form fields already have tokens applied). |

**Do** — Use the right color role for the situation.
**Don't** — Use an accent when the color has semantic meaning.

## Emphasis levels

Emphasis determines the contrast against the default surface. Ranges from subtlest to boldest. Bolder colors have more contrast and draw more attention.

### Inverse tokens on bold backgrounds

Inverse tokens are designed to show on bold backgrounds. For bold warning backgrounds (yellow), use special `warning.inverse` tokens to pass WCAG AA contrast.

## Interaction states

Use hovered, pressed, selected, focused, or disabled tokens for visual state changes. There are no dedicated hovered/pressed tokens for icons; use a subtle neutral background instead.

## Accessibility

WCAG AA standard contrast ratios:

- **3:1** — Any UI essential to understanding the experience; text 24 px or larger (WCAG 1.4.11)
- **4.5:1** — Text smaller than 24 px (WCAG 1.4.3)

## Designing in dark mode

Design tokens support light and dark themes. Each token maps to a different value per theme. Using tokens means colors switch automatically.

## Sub-pages

- [Color palette](./color-palette.md)
- [Accents](./accents.md)
- [Data visualization color](./data-visualization-color.md)
- [Color picker swatches](./color-picker-swatches.md)
