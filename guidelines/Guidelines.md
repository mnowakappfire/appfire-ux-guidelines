# Design System Guidelines

## Overview

This document covers the design rules for the Appfire Atlaskit Prototype Kit — a vibe design sandbox for UX Designers and PMs building Atlassian ecosystem applications. All screens should follow these standards for brand consistency with the Atlassian Design System (ADS).

> **Use Atlaskit for all UI components.**
> Import through `src/app/core/atlassian.ts`. Do not create custom UI libraries.

---

## Architecture

### Token pipeline

1. `@atlaskit/tokens` injects `--ds-*` CSS variables on `<html>` at runtime (see `bootstrapAtlassianTheme.ts`).
2. `src/styles/ds-token-bridge.css` maps short aliases (`--text-color`, `--border-base`, `--space-300`, etc.) to the official `--ds-*` variables.
3. `src/styles/theme.css` wires those aliases into a Tailwind `@theme` block so you can write utility classes like `text-text-subtle`, `bg-background`, `border-border-input`.
4. Layout-only variables (`--layout-*`) and the base typography layer also live in `theme.css`.
5. `src/styles/fonts.css` loads Atlassian Sans via `@font-face`.

### Dark mode

Dark mode is controlled by `data-color-mode="dark"` on the `<html>` element, set automatically by `@atlaskit/tokens`. All `--ds-*` variables switch values — no extra work needed. The Tailwind `dark` variant is configured to match this attribute.

---

## Typography

### Font family

All text uses **Atlassian Sans** (`--ds-font-family-body`). It is applied automatically via `fonts.css` and the base `body` styles. Do not override it.

### Heading and body tokens

Atlaskit provides composite `font` tokens that set size, line-height, weight, and family in one declaration:

| Token | Typical use |
|-------|-------------|
| `--ds-font-heading-xxlarge` | H1 — 32px/36px Bold |
| `--ds-font-heading-xlarge` | H2 (large) — 28px/32px Bold |
| `--ds-font-heading-large` | H2 — 24px/28px Bold |
| `--ds-font-heading-medium` | H3 — 20px/24px Bold |
| `--ds-font-heading-small` | H4 — 16px/20px Bold |
| `--ds-font-heading-xsmall` | H5 — 14px/20px Bold |
| `--ds-font-heading-xxsmall` | H6 — 12px/16px Bold |
| `--ds-font-body` | Body text — 14px |
| `--ds-font-body-small` | Labels, captions — 11px |

### How to use

In TSX inline styles:

```tsx
<h2 style={{ font: "var(--ds-font-heading-large)" }}>Section title</h2>
<p style={{ font: "var(--ds-font-body)" }}>Body copy</p>
```

With Tailwind utility classes defined in `theme.css`:

```tsx
<h2 className="font-heading-large">Section title</h2>
<span className="font-heading-xxsmall">Overline</span>
```

### Typography rules

- Let the base styles in `theme.css` handle `h1`–`h6`, `p`, and `label` automatically.
- Use `font: var(--ds-font-*)` for inline overrides — it sets size, weight, and line-height together.
- Do not use raw Tailwind font-size classes (`text-2xl`, `text-lg`) or font-weight classes (`font-bold`) unless you have a specific reason. Atlaskit tokens are the source of truth.

---

## Color System

### Semantic text colors

Tailwind utility classes are available for all Atlassian text tokens:

**Base:**
- `text-text` — primary text
- `text-text-subtle` — secondary text (navigation, labels)
- `text-text-subtlest` — tertiary text (metadata, placeholders)
- `text-text-inverse` — text on bold/dark backgrounds
- `text-text-disabled` — disabled text
- `text-text-selected` — selected text

**Semantic:**
- `text-text-brand` — brand emphasis
- `text-text-danger` — errors, destructive actions
- `text-text-warning` — warnings
- `text-text-success` — success messages
- `text-text-discovery` — new features
- `text-text-information` — informational

**Accent (10 hues, each with base + bolder):**
`text-text-accent-red`, `text-text-accent-orange`, `text-text-accent-yellow`, `text-text-accent-lime`, `text-text-accent-green`, `text-text-accent-teal`, `text-text-accent-blue`, `text-text-accent-purple`, `text-text-accent-magenta`, `text-text-accent-gray`

```tsx
<p className="text-text">Primary body text</p>
<p className="text-text-subtle">Secondary information</p>
<span className="text-text-danger">Error message</span>
<span className="text-text-accent-green">Completed</span>
```

### Link colors

- `text-link` — default link color
- `text-link-pressed` — active/pressed state
- `text-link-visited` — visited link

Native `<a>` tags are styled automatically via the base layer. For programmatic links, use the `Link` component from `@/app/core/atlassian`.

### Icon colors

Match icon token names to their context:

- `text-icon` — default icon color
- `text-icon-subtle`, `text-icon-inverse`, `text-icon-disabled`, `text-icon-selected`
- `text-icon-brand`, `text-icon-danger`, `text-icon-warning`, `text-icon-success`, `text-icon-discovery`, `text-icon-information`
- Accent variants: `text-icon-accent-red` through `text-icon-accent-gray`

### Border colors

- `border-border-base` — default borders
- `border-border-bold` — stronger borders
- `border-border-input` — input field borders
- `border-border-focused` — focus rings
- `border-border-selected` — selected items
- Semantic: `border-border-brand`, `border-border-danger`, `border-border-warning`, `border-border-success`, `border-border-discovery`, `border-border-information`
- Accent: `border-border-accent-red` through `border-border-accent-gray`

### Background colors

Accent backgrounds follow the pattern `bg-bg-accent-{color}-{level}` where level is `subtlest`, `subtler`, `subtle`, or `bolder`:

```tsx
<div className="bg-bg-accent-blue-subtlest">Info banner</div>
<div className="bg-bg-accent-green-subtle">Success highlight</div>
```

Surface tokens for elevation:
- `bg-surface` — default surface
- `bg-surface-raised` / `bg-surface-overlay` — elevated elements
- `bg-surface-sunken` — recessed areas

### Color rules

- **Never** use hex (`#fff`), `rgb()`, or arbitrary Tailwind color values.
- **Always** use the token-backed Tailwind utilities listed above.
- Colors adapt automatically between light and dark modes — no extra work needed.

---

## Icons

### Atlaskit icons

Import icons from `@atlaskit/icon/core/`:

```tsx
import HomeIcon from "@atlaskit/icon/core/home";
import SearchIcon from "@atlaskit/icon/core/search";

<HomeIcon label="Home" />
```

All standard UI icons are available through this path. Re-export them in `atlassian.ts` for consistency.

### Custom SVGs

Only use custom SVGs for brand-specific assets (product logos, etc.). Keep fills on `currentColor` and color them with icon token utilities.

---

## Component Library

### Available components

All components are imported from `@/app/core/atlassian`. Currently available:

**Form & UI primitives:**
Button, Textfield, Textarea, Checkbox, Select, Form + Field, ModalDialog, EmptyState, Tooltip, Badge, Code, Link, Icon

**Navigation:**
Root, TopNav (Start / Middle / End), SideNav (Header / Content / Footer), SideNavToggleButton, Main, AppSwitcher, CustomLogo, Search, CreateButton, Help, Notifications, Settings, Profile

**Side nav items:**
ButtonMenuItem, MenuSection, MenuSectionHeading, MenuList, Divider

**Logos:**
JiraIcon, JiraLogo, AtlassianIcon, AtlassianLogo, ConfluenceIcon, ConfluenceLogo

### Using components

```tsx
import { Button, Textfield, EmptyState } from "@/app/core/atlassian";

<Button appearance="primary">Primary Action</Button>
<Button appearance="subtle">Secondary Action</Button>
<Button appearance="danger">Delete</Button>
```

### Adding a new component

1. Install: `npm install @atlaskit/<component>`
2. Re-export in `src/app/core/atlassian.ts`
3. Import from `@/app/core/atlassian` in your code

### Component rules

- Always import from `@/app/core/atlassian` — never directly from `@atlaskit/*` in page code.
- Do not recreate components that exist in Atlaskit.
- Use component props (`appearance`, `size`, etc.) rather than custom CSS overrides.

---

## Spacing & Layout

### Spacing scale

Use `--ds-space-*` tokens for all spacing. Available values:

| Token | Value |
|-------|-------|
| `--ds-space-025` | 2px |
| `--ds-space-050` | 4px |
| `--ds-space-075` | 6px |
| `--ds-space-100` | 8px |
| `--ds-space-150` | 12px |
| `--ds-space-200` | 16px |
| `--ds-space-250` | 20px |
| `--ds-space-300` | 24px |
| `--ds-space-400` | 32px |
| `--ds-space-500` | 40px |

In TSX inline styles:

```tsx
<div style={{ padding: "var(--ds-space-300)", gap: "var(--ds-space-200)" }}>
```

With Tailwind arbitrary values:

```tsx
<div className="p-[length:var(--ds-space-300)] gap-[length:var(--ds-space-200)]">
```

### Border radius

Token-backed radius values are available as Tailwind utilities:

- `rounded-sm` — `calc(var(--radius) - 1px)`
- `rounded-md` — `var(--radius)` (maps to `--ds-radius-small`)
- `rounded-lg` — `var(--radius-button)` (maps to `--ds-radius-small`)
- `rounded-xl` — `calc(var(--radius-button) + 2px)`

### Elevation

- `shadow-elevation-sm` — raised shadow (maps to `--ds-shadow-raised`)

---

## Best Practices

### Do

- Use Atlaskit components via `@/app/core/atlassian`
- Use `--ds-*` tokens for all design decisions
- Let base typography styles handle defaults
- Test in both light and dark modes
- Run `npm run build` after changes

### Do not

- Hardcode colors (`bg-[#1868DB]`)
- Use non-token Tailwind scales (`text-2xl`, `font-bold`) without reason
- Recreate components that exist in Atlaskit
- Use fonts other than Atlassian Sans
- Import UI from anywhere other than `@/app/core/atlassian`
- Install third-party UI libraries (MUI, Radix, etc.)

---

## Composition Examples

### Card-style container

```tsx
<div
  className="rounded-lg border border-border-base bg-surface-raised"
  style={{ padding: "var(--ds-space-300)" }}
>
  <h2 style={{ font: "var(--ds-font-heading-large)" }}>Section heading</h2>
  <p className="text-text-subtle" style={{ marginTop: "var(--ds-space-100)" }}>
    Description text using design tokens.
  </p>
  <Button appearance="primary" style={{ marginTop: "var(--ds-space-200)" }}>
    Learn more
  </Button>
</div>
```

### Form with Atlaskit

```tsx
<Form onSubmit={(data) => console.log(data)}>
  {({ formProps, submitting }) => (
    <form {...formProps}>
      <Field label="Email" name="email" isRequired>
        {({ fieldProps }) => (
          <Textfield {...fieldProps} placeholder="you@example.com" />
        )}
      </Field>
      <Field label="Accept terms" name="agree" defaultValue={false}>
        {({ fieldProps }) => <Checkbox {...fieldProps} />}
      </Field>
      <Button type="submit" appearance="primary" isDisabled={submitting}>
        Submit
      </Button>
    </form>
  )}
</Form>
```

---

## Quick Reference

### File locations

| File | Purpose |
|------|---------|
| `src/app/core/atlassian.ts` | Component imports |
| `src/styles/ds-token-bridge.css` | Token aliases (`--ds-*` → short names) |
| `src/styles/theme.css` | Tailwind `@theme`, layout vars, base typography |
| `src/styles/fonts.css` | Font-face declarations |
| `src/styles/index.css` | CSS load order |

### Key variables

```css
/* Typography */
var(--ds-font-heading-xxlarge)  /* 32px Bold */
var(--ds-font-heading-large)    /* 24px Bold */
var(--ds-font-body)             /* 14px Regular */
var(--ds-font-body-small)       /* 11px Regular */

/* Spacing */
var(--ds-space-100)  /* 8px */
var(--ds-space-200)  /* 16px */
var(--ds-space-300)  /* 24px */

/* Radius */
var(--ds-radius-small)  /* default element radius */
```

---

## Prompting (AI-first workflow)

When prompting an AI agent, be explicit about which tokens and components to use:

> "Create a settings page using Atlaskit `Textfield`, `Select`, and `Button` components. Import from `@/app/core/atlassian`. Use `--ds-space-*` tokens for spacing and `text-text-subtle` for secondary labels."

> "Build a dashboard card grid with `EmptyState` for empty sections. Use `bg-surface-raised` for cards and `shadow-elevation-sm` for depth. Follow the token system in `theme.css`."

---

## Content & UX Writing

All user-facing text must follow the Atlassian voice and content guidelines.

### Voice and tone

Bold, optimistic, practical with a wink. Tone adapts to context: inform when confused, empower when learning, encourage when uncertain, delight when successful, satisfy when stressed.

Full reference: [Voice and tone](./foundations/content/voice-tone.md)

### Grammar and style

Sentence case everywhere. Active voice. Contractions. Oxford comma. US English. No "e.g.", "i.e.", "etc." in UI. Imperative verbs for CTAs ("Save", "Create") — never "OK" or "Done".

Full reference: [Language and grammar](./foundations/content/language-and-grammar.md)

### Inclusive language

Person-first language. They/them when pronouns unknown. No idioms, metaphors, or jargon. Descriptive links. Thoughtful form design.

Full reference: [Inclusive writing](./foundations/content/inclusive-writing.md)

### Message patterns

Choose the right component and tone for each message type:

| Type | When | Key rule |
|------|------|----------|
| Error | After a failed action | Say what went wrong + how to fix. No "sorry". Use "we" not "you". |
| Warning | Before a risky action | Explain consequences + alternatives. Don't alarm. |
| Success | After completing a task | Confirm what happened. Avoid "successfully". |
| Info | Additional context needed | Get to the point, then get out of the way. |
| Empty state | Nothing to display | Describe state or next action. Opportunity for "wink". |
| Feature discovery | New or updated feature | Communicate benefits, not just features. |

Full reference: [Designing messages](./foundations/content/designing-messages/)

---

## Accessibility

Accessible apps work for everyone. ADS components ship with built-in a11y, but you must review patterns, content, and interactions.

- **Contrast:** 4.5:1 for text < 24 px; 3:1 for large text and UI graphics.
- **Color:** Never rely on color alone to convey meaning.
- **Semantic HTML:** Use `header`, `nav`, `main`, `footer` — not `div`/`span` where semantic elements exist.
- **Focus:** All interactive elements must be keyboard-reachable with visible focus indicators.
- **Motion:** Respect `prefers-reduced-motion`.
- **Labels:** Visible, accessible labels. Clear, concise alt text. Transcripts for video.

Full reference: [Accessibility](./foundations/accessibility.md)

---

## User Personas

This repo includes 18 synthetic personas representing real users of Appfire apps. Use them to validate design decisions against actual user concerns.

### How to use

1. Check [App-to-Persona Mapping](./personas/app-mapping.md) to find which personas use the app you're building for.
2. Read the relevant persona files to understand their motivations, frustrations, and evaluation criteria.
3. Adapt information architecture, language depth, and priorities accordingly.

### Key design implications

- **Business User** — low technical tolerance: minimize jargon, steps, cognitive load.
- **Software Engineer** — low friction tolerance: every unnecessary click costs adoption.
- **Change Manager / Security** — demand enforced workflows: no optional steps, no bypass paths.
- **Executives (CIO, CTO, CPO)** — care about outcomes and risk, not features.
- **Project Manager / PMO** — need predictability: show status, risk, dependencies clearly.

Full catalog: [Personas](./personas/README.md)

---

## Atlassian Design Foundations

For the full Atlassian Design System foundation guidelines (spacing, color, typography, iconography, elevation, border, radius, illustrations, logos, accessibility, content), see [guidelines/foundations/](./foundations/).

---

**Remember**: consistency over creativity. Use existing components and tokens rather than creating custom solutions.
