# Spacing

> Source: [atlassian.design/foundations/spacing](https://atlassian.design/foundations/spacing)

A spacing system simplifies the creation of page layouts and UI. Consistent and intentional use of spacing creates a more harmonious experience for the end user and lays a foundation for responsive design and customisable UI density.

## 8-pixel base unit

The spacing system is built around a **base unit of 8 pixels**. This base unit determines the spacing scale and ensures visual consistency across apps.

## Scale

Each spacing value is a multiple of the base unit and ranges from 0 px to 80 px.

## Space tokens

The base unit is `space.100`. Every space token is a multiple of this base unit; the number suffix represents the percentage of the base unit. For example, `space.200` is 200 % of the base unit = 16 px.

| Token | Multiplier | REM | Pixels |
|---|---|---|---|
| `space.0` | 0× | 0 rem | 0 px |
| `space.025` | 0.25× | 0.125 rem | 2 px |
| `space.050` | 0.5× | 0.25 rem | 4 px |
| `space.075` | 0.75× | 0.375 rem | 6 px |
| `space.100` | 1× | 0.5 rem | 8 px |
| `space.150` | 1.5× | 0.75 rem | 12 px |
| `space.200` | 2× | 1 rem | 16 px |
| `space.250` | 2.5× | 1.25 rem | 20 px |
| `space.300` | 3× | 1.5 rem | 24 px |
| `space.400` | 4× | 2 rem | 32 px |
| `space.500` | 5× | 2.5 rem | 40 px |
| `space.600` | 6× | 3 rem | 48 px |
| `space.800` | 8× | 4 rem | 64 px |
| `space.1000` | 10× | 5 rem | 80 px |

### Negative values

Negative tokens from `space.negative.025` to `space.negative.400` (−2 px to −32 px) are available in code. These are useful for breaking out of a container's padding or overlapping elements. Before reaching for negative tokens, prefer the Bleed primitive.

## Spacing usage ranges

### Small values — 0 px to 8 px (`space.0`–`space.100`)

Use for small and compact UI:

- Gap between small icons and text
- Container padding of small components (badges, icon buttons, table cells)
- Gap between repeating elements (button groups)
- Padding within input components
- Vertical spacing between elements in a card (title/description, description/actions)
- Gap between trigger and elevated element (dropdown button → menu)

### Medium values — 12 px to 24 px (`space.150`–`space.300`)

Use for larger and less dense UI:

- Container padding of larger components (buttons)
- Space between avatar/large icon and content (section messages)
- Vertical spacing between elements in cards
- Spacing between items in less densely packed or larger components

### Large values — 32 px to 80 px (`space.400`–`space.1000`)

Use for the largest UI and layout elements:

- Space between content on the page (spacing between top of page and header)
- Alignment within larger pieces of content (alignment of content in Flag)

## Layout guidelines

### Group by similarity

Use consistent spacing around elements to convey their semantic relationship. A table or list of items should be spaced consistently to create the sense of a cohesive unit.

### Group by proximity

Place more related objects closer together and less related objects further apart. Elements that are part of the same flow or user action should be placed close together.

### Create order and hierarchy

Use scale and whitespace to rank elements and influence the order in which users view them. Larger elements draw focus; varying whitespace groups or separates elements.

### Introduce visual rhythm

Patterns of alternating elements and white space create visual rhythm. Consistent spacing between elements creates a predictable rhythm; varying spacing creates points of attention and contrast.

### Use optical adjustment

The visual weight of an element affects the size and spacing required to create balance. Use the spacing scale and visual intuition to make minor corrections that create visual harmony.
