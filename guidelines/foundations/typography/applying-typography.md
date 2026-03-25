# Applying Typography

> Source: [atlassian.design/foundations/typography/applying-typography](https://atlassian.design/foundations/typography/applying-typography)

Apply text styles and typography tokens effectively in digital experiences. Use the heading component for heading text and the text component for body text in code.

## Token reference table

| Figma text style | Token | Properties |
|---|---|---|
| **Heading** | | |
| Heading / XXL | `font.heading.xxlarge` | |
| Heading / XL | `font.heading.xlarge` | |
| Heading / L | `font.heading.large` | |
| Heading / M | `font.heading.medium` | |
| Heading / S | `font.heading.small` | |
| Heading / XS | `font.heading.xsmall` | |
| Heading / XXS | `font.heading.xxsmall` | |
| **Body** | | |
| Body / L / Regular | `font.body.large` | `font.weight.regular` |
| Body / L / Medium | `font.body.large` | `font.weight.medium` |
| Body / L / Bold | `font.body.large` | `font.weight.bold` |
| Body / M / Regular | `font.body` | `font.weight.regular` |
| Body / M / Medium | `font.body` | `font.weight.medium` |
| Body / M / Bold | `font.body` | `font.weight.bold` |
| Body / S / Regular | `font.body.small` | `font.weight.regular` |
| Body / S / Medium | `font.body.small` | `font.weight.medium` |
| Body / S / Bold | `font.body.small` | `font.weight.bold` |
| **Metric** | | |
| Metric / L | `font.metric.large` | |
| Metric / M | `font.metric.medium` | |
| Metric / S | `font.metric.small` | |
| **Code** | | |
| Code / Regular | `font.code` | |

## Usage guidelines

### Accessibility

- Use responsive text with rem units for different browser sizes.
- Use correct heading levels for accessible hierarchy (h1–h6, descending, no skips).
- Apply text color tokens for minimum contrast.
- Apply correct HTML tag hierarchy for assistive technologies.
- Minimum font size for long-form: 16 px. Smallest available: 12 px — avoid except for fine print.

### Heading

- Write succinct, clear headings.
- Don't write overly long titles.
- Use large headings to draw attention.
- Don't use heading sizes smaller than body text.
- Clearly differentiate heading sizes (2–4 size difference between levels).

### Body

- Use body text for paragraphs, descriptions, and messages.
- In code: separate text components per paragraph, manage spacing with stack component.
- Use body text (not headings) in components; use heavier font weight for contrast.

### Metric

Apply to:
- Standalone numbers (45 %, 100)
- Numbers with units (12 km, 8 hours)
- Currency and totals ($70, Total $550.00)
- Short number + text ("10 % capacity", "3 in review")

Sizes: S for small donuts/tiles, M for medium donuts, L for large donuts.

**Do** — Metric for emphasized numbers; body small for chart keys, legends, axes.
**Don't** — Metric for subtexts, chart titles, or longer statements.

### Font weights

- **Regular** — generic paragraphs.
- **Medium** — components and alongside icons (icon stroke aligns with medium weight).
- **Bold** — emphasis, use sparingly.
- **Semibold** — available but use with caution; fallback fonts lack this weight.

### Links

Use `color.link` tokens for inline links. Follow link styling patterns and provide visual clues.

## Best practices

### All caps

Avoid all caps except for acronyms. Lozenge component is an exception.

### Truncation

Never truncate text. If unavoidable (user-generated content), provide an option to expand and read the full text.

### Line length

Optimal for English: 60–80 characters per line (~10–12 words). Shorter on smaller devices.

### Visual hierarchy

Use different font weights and sizes to communicate importance. Combine text size and color to differentiate primary/secondary content.
