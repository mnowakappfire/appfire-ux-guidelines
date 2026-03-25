# Border

> Source: [atlassian.design/foundations/border](https://atlassian.design/foundations/border)

Define boundaries, separate components, and add visual emphasis with border tokens. Borders use a combination of width and color tokens — width controls prominence, color provides meaning.

## Border width tokens

| Token | Suitable for | Value |
|---|---|---|
| `border.width` | Default width for all standard component borders and dividers | 1 px |
| `border.width.selected` | Selected elements (active tab, chosen item) | 2 px |
| `border.width.focused` | Focus ring on interactive elements | 2 px |

### Default border width

`border.width` establishes baseline thickness for components that need a subtle defining outline.

### Selected states

`border.width.selected` highlights a user's choice from a group (active tab, chosen list item).

### Focus ring

`border.width.focused` defines focus ring thickness for keyboard navigation. Shows which element is active and interactable.

## Color and width pairing

Always pair the right width token with the right color token for consistency:

- **Selected:** `border.width.selected` + `color.border.selected`
- **Focused:** `border.width.focused` + `color.border.focused`

### Focus state standards

- **Code:** Use the Focusable component to wrap interactive elements.
- **Design:** Use the Focus Ring component from the Figma library.

Consider contrast with accent colors — pair subtle backgrounds with accent borders to meet 3:1 contrast.
