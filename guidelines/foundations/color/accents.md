# Accents

> Source: [atlassian.design/foundations/color/accents](https://atlassian.design/foundations/color/accents)

Accent colors help differentiate interface elements such as sticky notes, color pickers, and project icons. They don't communicate any specific meaning, unlike success, warning, or other color roles.

Use accent colors where users choose a color for their content (color pickers) or in experiences where color helps categorize content.

## Color options

10 accent colors: blue, teal, green, lime, yellow, purple, magenta, red, orange, gray.

## Applying accent colors

Each accent has dedicated design tokens for backgrounds, text, borders, and icons. If the color could be swapped for another without changing the experience or meaning, it belongs as an accent.

**Do** — Use accent tokens when color is interchangeable.
**Don't** — Use accent tokens when the color has semantic meaning (information, warning, success).

## Emphasis levels

### Background accent tokens

Four levels: subtlest → subtler → subtle → bolder.

### Text accent tokens

Two levels: default, bolder.

### Icon accent tokens

Two levels: default, bolder.

## Accessibility

When pairing accent text/icon colors against backgrounds:

- Default or bolder accent text/icons with **subtlest** and **subtler** accent backgrounds
- Bolder accent text/icons with **subtle** accent backgrounds
- Inverse text/icons with **bolder** accent backgrounds

## Best practices

### Avoid yellow

Yellow can appear like brown when adjusted for contrast. Consider orange as an alternative.

### Use borders for subtle background contrast

Pair subtler accent backgrounds with accent borders when 3:1 contrast is required. Bolder accent backgrounds meet requirements on their own.

### Avoid mixing accent colors

Pair foreground and background elements from the same color family for visual harmony.

**Do** — Same-color foreground/background pairings.
**Don't** — Mixed accent backgrounds with different-colored foreground elements.
