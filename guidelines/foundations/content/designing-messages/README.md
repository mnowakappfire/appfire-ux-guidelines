# Designing Messages

> Source: [atlassian.design/foundations/content/designing-messages](https://atlassian.design/foundations/content/designing-messages)

How to choose the right component, icon, and color for effective messages. Good messaging builds relationships; bad messaging drives people away.

## Message types

- [Information message](./info-messages.md) — additional information to motivate people.
- [Error message](./error-messages.md) — alerts of a problem and informs what to do next.
- [Success message](./success-messages.md) — celebrates success.
- [Warning message](./warning-messages.md) — advanced notice of potential change or data loss.
- [Feature discovery](./feature-discovery.md) — announces a new feature.
- [Empty state](./empty-state.md) — when there is nothing to display in a view.

## Selecting the right component

| Component | Info | Success | Warning | Error | Feature discovery |
|---|---|---|---|---|---|
| Empty state | Yes | | | Yes | Yes |
| Banner | Yes | | Yes | Yes | |
| Flag | Yes | Yes | Yes | Yes | |
| Section message | Yes | | Yes | Yes | |
| Inline message | Yes | Yes | Yes | Yes | |
| Modal dialog | | Yes | | Yes | |
| Benefits modal | | | | | Yes |
| Onboarding / Spotlight | | | | | Yes |

### Component descriptions

- **Empty state** — full-screen or within panels/tables when nothing to display.
- **Banner** — critical system-level messages only; appears at top, shifts content below.
- **Flag** — event-driven overlays at bottom-left for confirmations, alerts, acknowledgments.
- **Section message** — alerts about something in a specific section, appears above affected area.
- **Inline message** — icon + message for required actions or important info; can be expandable.
- **Modal dialog** — layer above page for short-term tasks.
- **Benefits modal** — explains value of significant new features.
- **Onboarding / Spotlight** — focused messages or multi-step tours for new features.

## Appearance (color and icon)

Use the right color role for the situation (yellow = warning, green = success). Follow icon usage guidelines.
