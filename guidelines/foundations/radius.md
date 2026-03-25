# Radius

> Source: [atlassian.design/foundations/radius](https://atlassian.design/foundations/radius)

Radius tokens standardize corner roundness, ensuring consistency and cohesion across apps.

## Radius tokens

| Token | Suitable for | Value |
|---|---|---|
| `radius.xsmall` | Small details: badges, checkboxes, avatar labels, keyboard shortcuts | 2 px |
| `radius.small` | Supporting elements: labels, lozenges, timestamps, tags, dates, tooltips, compact buttons | 4 px |
| `radius.medium` | Interactive elements: buttons, inputs, text areas, selects, nav items, smart links | 6 px |
| `radius.large` | Containment: cards, in-page containers, floating UI, dropdown menus | 8 px |
| `radius.xlarge` | Large page elements: full-page containers, modals, Kanban columns, tables | 12 px |
| `radius.xxlarge` | Video player containers | 16 px |
| `radius.full` | Circular elements: avatars, names, user-related UI, emoji reactions | 999 px |
| `radius.tile` | Tile component system only | Calculated 25 % |

## Focus state

The focus ring must align visually with the component it surrounds:

- **Offset:** 2 px from component bounding box.
- **Radius value:** component radius + 2 px.

### Implementation

- **Code:** Interactive design system components get focus rings automatically. For custom components, use the Focusable component (offset and radius calculated automatically).
- **Design:** Use dedicated focus radius tokens:

| Element token | Focus token | Focus value |
|---|---|---|
| `radius.xsmall` | `radius.focus.xsmall` | 4 px |
| `radius.small` | `radius.focus.small` | 6 px |
| `radius.medium` | `radius.focus.medium` | 8 px |
| `radius.large` | `radius.focus.large` | 10 px |
| `radius.xlarge` | `radius.focus.xlarge` | 14 px |
| `radius.xxlarge` | `radius.focus.xxlarge` | 18 px |
