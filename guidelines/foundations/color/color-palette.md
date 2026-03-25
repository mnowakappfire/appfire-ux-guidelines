# Color Palette

> Source: [atlassian.design/foundations/color/color-palette](https://atlassian.design/foundations/color/color-palette)

The color palette is a selection of colors that work together to create consistency in apps.

## The palette

Each hue contains a ramp of 12 swatches numbered from 100 (lightest) to 1000 (darkest), with intermediate steps at 200, 250, 300, 400, 500, 600, 700, 800, and 850.

**Hues:** Lime, Red, Orange, Yellow, Green, Teal, Blue, Purple, Magenta.

### Light mode neutrals

**Solid:** Neutral0 through Neutral1100 (12 steps).
**Alpha:** Neutral100A through Neutral500A (5 transparent steps).

### Dark mode neutrals

**Solid:** DarkNeutral-100 through DarkNeutral1100 (15 steps).
**Alpha:** DarkNeutral-100A through DarkNeutral500A (8 transparent steps).

## Picking colors for dark mode

Neutral colors map directly: Neutral100 ↔ DarkNeutral100.

Saturated colors use symmetry around the midpoint of the ramp. If a button color is 700 in light theme, it becomes 400 in dark theme. If a section message background is 100 in light theme, it becomes 1000 in dark theme. Design tokens handle these conversions automatically.

Symmetry is a good starting point and covers most use cases, but color mapping can be adjusted for specific needs.
