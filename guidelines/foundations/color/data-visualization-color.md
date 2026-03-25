# Data Visualization Color

> Source: [atlassian.design/foundations/color/data-visualization-color](https://atlassian.design/foundations/color/data-visualization-color)

Color supports comprehension of charts and other data visualizations. Appropriate use of color is critical in making a data visualization successful.

## Applying color

Use chart color tokens for lines, bars, or other UI representing data. For chart interface elements (axes, text), use border and text tokens:

| Element | Token |
|---|---|
| Title | `color.text` |
| Tick label | `color.text.subtle` |
| Threshold / reference line | `color.chart.neutral` |
| Legend | `color.text` |
| Gridline | `color.border` |
| Mark | `color.chart.brand` |

## Types of chart colors

### Single-color charts

Use `color.chart.brand` as the default. If data represents status or severity, use the appropriate status/severity token. To highlight one piece, use `color.chart.neutral` for less important data.

**Do** — Single color by default; add more only when differentiating data categories.
**Don't** — Multiple colors without a communication purpose.

### Categorical

Use when differentiating two or more unrelated data categories. Follow the numbered sequence (`color.chart.categorical.1` through `.8`) to ensure visual distinction across color deficiencies.

**Do** — Limit to 5–6 colors; group additional categories.
**Don't** — More than 5–6 colors hinders comprehension.

### Status and severity

Established color associations for status (in progress, at risk) and severity (high priority). Tokens: `color.chart.success`, `.warning`, `.danger`, `.information`, `.discovery`, `.neutral` — each with a `.bold` variant for more extreme values.

Status/severity colors may be hard for users with color deficiencies to tell apart; include other visual indicators or consider categorical colors.

### Custom charts

Generic chart color tokens in every hue with three emphasis levels. Useful for experiences where users choose their own colors, or for custom categorical schemes (though predefined categorical tokens are preferred).

## Interacting with chart data

Use chart hovered tokens for hover/selection feedback, or fade non-interacted data with `opacity.disabled`.

## Accessibility

Chart colors meet WCAG AA 3:1 contrast against elevation surfaces (WCAG 1.4.11).

### Apply border or space between adjacent colors

Chart colors don't pass 3:1 against each other. Use space or border (`color.border.inverse`) between data elements.

### Don't place text on chart colors

Chart colors don't support 4.5:1 text contrast. Place text next to elements instead.

### Don't rely on color alone

Incorporate shapes, line texture, patterns, or direct labels. Provide data in alternative formats (tables, text descriptions).
