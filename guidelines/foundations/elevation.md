# Elevation

> Source: [atlassian.design/foundations/elevation](https://atlassian.design/foundations/elevation)

Elevations are the layered surfaces that form the foundation of the UI. They create a blank canvas where text, icons, backgrounds, and borders are placed. Most elevations consist of surfaces and shadows that give the impression of lift or depth.

## Types of elevations

### 1. Sunken

Lowest elevation. Creates a backdrop (well) where other content sits (e.g. Kanban board columns). Only use on the default surface level — never on raised or overlay.

**`elevation.surface.sunken`** vs **`color.background.neutral`**:
- `sunken` — opaque, darkens in both modes; use as a backdrop to group content.
- `background.neutral` — transparent, darkens in light / lightens in dark mode; adapts to different elevations.

### 2. Default

Baseline flat surface with no visual lift (e.g. Confluence page). Use `elevation.surface` as the starting point. For flat cards, pair with a border.

### 3. Raised

Slightly higher than default. Reserved for movable cards (Jira, Trello). Always pair `elevation.surface.raised` with `elevation.shadow.raised`.

**Do** — Use raised intentionally; limit to one section or focal point.
**Don't** — Raised creates visual noise; don't use when a border or whitespace would suffice.

### 4. Overlay

Highest elevation. For UI that sits over another UI: modals, dialogs, dropdown menus, floating toolbars, floating buttons. Always pair `elevation.surface.overlay` with `elevation.shadow.overlay`. Overlays can stack.

### 5. Overflow (special)

Shadow indicating scrolled content outside a view. Use `elevation.shadow.overflow.spread` + `elevation.shadow.overflow.perimeter` if box shadows are not feasible.

## Dark theme

Shadows are harder to see in dark mode. Higher surfaces are lighter. Raised and overlay still use shadows for added depth.

## Interaction states

### Hovered and pressed

Use hovered and pressed elevation tokens for surface color changes. Alternative: transition between elevation levels on hover/press (default → overlay on hover, default → raised on press). Use sparingly; avoid for very small UI.

**Don't** combine elevation transitions and hovered/pressed tokens — use one or the other.

### Dragged

Use overlay elevation for dragged UI; return to original elevation after move.

### Scrolled

Apply a border or overflow shadow at the content cutoff. Border is the default approach; overflow shadows for very small UI or tables with cell borders.

## Best practices

- **Follow surface + shadow pairings** — raised surface + raised shadow; overlay surface + overlay shadow.
- **Replace surfaces with background colors** only when needed; follow interaction state guidance for color tokens.
- **Avoid excessive raised and overlay** — shadows create busy UI if not intentional.
- **Check contrast ratios** — accessible in light mode ≠ accessible in dark mode.

## Z-index

| Z-index | Example | Elevation |
|---|---|---|
| 100 | — | — |
| 200 | Atlassian navigation | Default |
| 300 | Inline dialog | Overlay |
| 400 | Popup | Overlay |
| 500 | Blanket | — |
| 510 | Modal | Overlay |
| 600 | Flag | Overlay |
| 700 | Spotlight | Overlay |
| 800 | Tooltip | — |
