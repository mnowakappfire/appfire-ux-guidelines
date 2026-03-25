# Typography

> Source: [atlassian.design/foundations/typography](https://atlassian.design/foundations/typography)

Typography is Atlassian's system of fonts and text styles. It enhances communication, reinforces brand, and guides users' emotions.

## Typographic principles

- **Optimize for readability** — Help readers understand communications easily and enhance their experience, regardless of abilities.
- **Create visual harmony** — Typography should be consistent and cohesive. Use visual hierarchy and space to simplify complex information.
- **Contextualize for different users** — Tailor for different preferences, operating systems, and applications while keeping in mind how people consume and process information.

## Fonts

- **Brand font:** Charlie Sans (marketing only; requires authentication to download).
- **App fonts:** Atlassian Sans (headings & body) and Atlassian Mono (code). Used for all in-app experiences. Available in TTF format from Atlassian Mosaic.

## Text styles and tokens

Text styles and typography tokens consist of font family, size, and line height. Use heading, body, and code text styles in designs. Typography tokens use **rem units** instead of pixels for accessibility and responsiveness.

### Heading

Use headings for page titles and subheadings. They increase visual hierarchy and help readers scan content. Use heading levels (`h1`–`h6`) in descending sequence; only one `h1` per page; don't skip levels.

| Token | Weight | Font size | Line height |
|---|---|---|---|
| `font.heading.xxlarge` | Bold | 2 rem / 32 px | 2.25 rem / 36 px |
| `font.heading.xlarge` | Bold | 1.75 rem / 28 px | 2 rem / 32 px |
| `font.heading.large` | Bold | 1.5 rem / 24 px | 1.75 rem / 28 px |
| `font.heading.medium` | Bold | 1.25 rem / 20 px | 1.5 rem / 24 px |
| `font.heading.small` | Bold | 1 rem / 16 px | 1.25 rem / 20 px |
| `font.heading.xsmall` | Bold | 0.875 rem / 14 px | 1.25 rem / 20 px |
| `font.heading.xxsmall` | Bold | 0.75 rem / 12 px | 1 rem / 16 px |

**Size guidance:**
- XXL, XL — brand/marketing content
- XL, L — app page titles (forms)
- M — large components (modals)
- S, XS — small components (flags)
- XXS — sparingly; fine print matched with Body S

### Body

Use body text for main content (descriptions, messages, standalone text in components). Includes paragraph spacing for readability.

| Token | Weight | Font size | Line height | Paragraph spacing |
|---|---|---|---|---|
| `font.body.large` | Regular | 1 rem / 16 px | 1.5 rem / 24 px | 1 rem / 16 px |
| `font.body` | Regular | 0.875 rem / 14 px | 1.25 rem / 20 px | 0.75 rem / 12 px |
| `font.body.small` | Regular | 0.75 rem / 12 px | 1 rem / 16 px | 0.5 rem / 8 px |

**Size guidance:**
- L — long-form content (blogs); comfortable reading
- M (default) — components and short content
- S — secondary content, fine print; use sparingly

**Font weights:** Regular (paragraphs), Medium (components, beside icons), Bold (emphasis, use sparingly).

### Metric

Use metric to emphasize certain numbers (percentages, currency, totals, standalone numbers).

| Token | Weight | Font size | Line height |
|---|---|---|---|
| `font.metric.large` | Bold | 1.75 rem / 28 px | 2 rem / 32 px |
| `font.metric.medium` | Bold | 1.5 rem / 24 px | 1.75 rem / 28 px |
| `font.metric.small` | Bold | 1 rem / 16 px | 1.25 rem / 20 px |

### Code

Reserved for representing code in code block components.

| Token | Weight | Font size | Line height |
|---|---|---|---|
| `font.code` | Regular | 12 px | 20 px |

## Sub-pages

- [App typefaces and scale](./product-typefaces-and-scale.md)
- [Applying typography](./applying-typography.md)
