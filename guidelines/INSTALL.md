# UX Guidelines Kit — Installation Guide

This kit provides UX design system guidelines that work with AI coding assistants (Cursor, Copilot, Codex, etc.). Drop it into any repo to give your AI assistant knowledge of Atlassian Design System foundations, content writing rules, messaging patterns, accessibility standards, and user personas.

## What's included

```
.cursor/rules/
├── ux-foundations.mdc       # Always-on: color tokens, spacing, typography, elevation, a11y
├── ux-content-writing.mdc   # Activated for *.tsx/*.ts: voice, tone, grammar, inclusive language
├── ux-messaging.mdc         # Activated for *.tsx: error/warning/success/info/empty state patterns
├── ux-icons-visuals.mdc     # Activated for *.tsx: icons, illustrations, logos, border, radius
└── ux-personas.mdc          # Always-on: persona catalog, app mapping, when to consult

guidelines/
├── Guidelines.md            # Implementation guide (adapt to your project's stack)
├── INSTALL.md               # This file
├── foundations/             # 29 files — ADS foundations (color, typography, spacing, etc.)
│   ├── README.md
│   ├── accessibility.md
│   ├── spacing.md
│   ├── color/              # Color roles, palette, accents, data-viz, picker swatches
│   ├── typography/          # Typefaces, scale, applying typography
│   ├── iconography.md
│   ├── illustrations.md
│   ├── logos.md
│   ├── elevation.md
│   ├── border.md
│   ├── radius.md
│   └── content/            # Voice & tone, grammar, inclusive writing, date/time
│       └── designing-messages/  # Error, warning, success, info, empty state, feature discovery
└── personas/               # 18 synthetic user personas + app mapping
    ├── README.md
    ├── app-mapping.md
    └── *.md                # One file per persona role
```

## Quick start

### 1. Copy the files

Copy two directories into your repo:

```bash
# From this repo root
cp -r .cursor/rules/ux-*.mdc  <your-repo>/.cursor/rules/
cp -r guidelines/              <your-repo>/guidelines/
```

If your repo already has `.cursor/rules/`, the new `ux-*.mdc` files will sit alongside your existing rules.

### 2. Update your AGENTS.md (optional but recommended)

If your repo has an `AGENTS.md` (or you want to create one), add a reference so non-Cursor AI agents also know about the guidelines:

```markdown
## UX Guidelines

Comprehensive UX guidelines live in `guidelines/`. Cursor rules (`.cursor/rules/ux-*.mdc`) 
contain condensed versions. Consult the full guideline files for depth.

- `guidelines/Guidelines.md` — implementation guide
- `guidelines/foundations/` — ADS foundations (color, spacing, typography, a11y, content, messaging)
- `guidelines/personas/` — 18 user personas with motivations, frustrations, evaluation criteria
```

### 3. Adapt Guidelines.md to your stack

`guidelines/Guidelines.md` is currently written for an **Atlaskit + Tailwind + Vite** stack. If your project uses a different stack, update:

- **Token pipeline section** — how tokens are loaded in your project
- **Component library section** — your component import path
- **Color/spacing code examples** — your project's utility classes or CSS approach
- **Quick reference table** — your project's key file locations

The `foundations/` files are **stack-agnostic** and need no changes.

### 4. Customize personas (optional)

The personas are specific to Appfire apps. To customize for your product:

- Edit `guidelines/personas/app-mapping.md` to map your app(s) to relevant personas
- Remove personas that don't apply to your product
- Add new personas for roles specific to your product

## How it works

### Three layers of context

```
Layer 1: .cursor/rules/ux-*.mdc    → Cursor auto-loads on every interaction
                                       Short, imperative rules
                                       Points agent to Layer 3 for depth

Layer 2: AGENTS.md                  → Most AI agents read on first interaction
                                       Navigation map to guidelines

Layer 3: guidelines/                → Agent reads ON DEMAND when it needs depth
                                       Full ADS foundations + personas
```

### Rule activation

| Rule file | Activation | Scope |
|-----------|-----------|-------|
| `ux-foundations.mdc` | Always | Every file — core visual and a11y rules |
| `ux-personas.mdc` | Always | Every file — persona awareness |
| `ux-content-writing.mdc` | `*.tsx`, `*.jsx`, `*.ts` | Files likely to contain UI text |
| `ux-messaging.mdc` | `*.tsx`, `*.jsx` | Component files with messaging UI |
| `ux-icons-visuals.mdc` | `*.tsx`, `*.jsx` | Component files with visual elements |

### Context budget

Always-on rules (`ux-foundations` + `ux-personas`) total ~80 lines of rules — a small fraction of Cursor's context window. Conditional rules add ~100 lines only when editing relevant files.

## Updating

The foundation guidelines are based on [atlassian.design](https://atlassian.design/foundations). When ADS updates, review and update the corresponding files in `guidelines/foundations/`.

Personas should be reviewed quarterly as product audiences evolve.
