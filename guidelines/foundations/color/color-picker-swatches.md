# Color Picker Swatches

> Source: [atlassian.design/foundations/color/color-picker-swatches](https://atlassian.design/foundations/color/color-picker-swatches)

Color pickers let users choose colors for elements in their content. Use design tokens to ensure colors work across themes.

## Choosing tokens

### Text color pickers

Two accent shades per text color → 18 text token options. An optional third row using accent icon colors meets contrast for large-scale text (≥ 18 px bold or 24 px).

### Background color pickers

Four accent shades per color → 36 background color options.

### Chart color pickers

Three accent shades per color → 27 chart color options.

## Best practices

### Use tokens appropriate to the picker type

Text tokens for text pickers; background tokens for background pickers.

### Ensure accessible color pairing options

Check how text and background colors will be used together so emphasis levels for accessible pairings are available.

### Avoid yellow

Yellow accent tokens become brown-like when adjusted for contrast. Use orange as an alternative.

### Use theme-agnostic color descriptions

Provide text descriptions via tooltips. Describe shades with emphasis levels (subtlest → boldest) rather than "light"/"dark", which become inaccurate across themes. Use "default" for inverse or default surface options.
