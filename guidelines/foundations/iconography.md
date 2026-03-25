# Iconography

> Source: [atlassian.design/foundations/iconography](https://atlassian.design/foundations/iconography)

Icons are visual representations of commands, features, directories, or common actions. Atlassian's iconography uses rounded corners and curves to align with typography and rounded UI, while square end terminals add boldness.

## Principles

- **Design for universal understanding** — Use widely recognized symbols and established visual metaphors. Avoid specific cultural or language aspects.
- **Balance simplicity and detail** — Simple enough for quick recognition, yet detailed enough to convey meaning at small sizes.
- **Maintain visual harmony** — Consistent size, shape, and style across the entire set.
- **Use icons intentionally** — Icons aid comprehension and navigation but can add clutter when used poorly. Use text labels to support icons wherever possible.

## Visual style

1.5 px stroke width; rounded corners paired with sharp interior corners; square line caps.

### Simplicity and metaphor

Use existing icons before creating new ones. Simplified shapes with minimum detail. Use metaphors with clear, established associations.

### Perspective and angles

Shapes should appear straight on or at a 90° profile. No diagonal perspectives or 3D shapes — these are hard to discern, especially for people with cognitive disabilities.

### Sizes

| Size | Dimensions | Usage |
|---|---|---|
| **Medium (16 px)** | 16 × 16 px | Default; balances with body text and app density |
| **Small (12 px)** | 12 × 12 px | Sparingly: chevrons in buttons/dropdowns, field validation, small elements (tags, badges), app affiliation, secondary actions |

For larger decorative icons, use icon tiles (icon on colored background, multiple sizes, accessible pairings).

### Shapes

Consistent shapes ensure cohesion. Each shape is designed for optical scale and balance. Reuse existing shapes where they match the metaphor.

### Corners and curves

- Curved external edges for friendliness.
- Sharp internal edges for clarity.

### End caps

Square end points (style "none"), not rounded. Ensures alignment with pixel edges and prevents blurry results.

### Color

Icons use design tokens: icon-specific color tokens or text color tokens when matching icon and text color. Both token types are designed for sufficient contrast against backgrounds and surfaces.
