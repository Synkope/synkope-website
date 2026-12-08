# Synkope Design System

The Synkope visual system — tokens, components and usage rules — lives in this repo alongside the site it powers.

## Files

| File                       | Role                                                                             |
| -------------------------- | -------------------------------------------------------------------------------- |
| `css/tokens.css`           | Single source of truth for color, type, spacing, radius, shadow, motion          |
| `css/components.css`       | Reusable component styles (`.s-btn`, `.s-card`, `.s-team`, `.s-form`, `.s-list`) |
| `css/style.css`            | Existing page-level styles; continues to work via token aliases in `tokens.css`  |
| `design-system/index.html` | Living documentation — see the system rendered in browser (not deployed)         |

Load order in any page:

```html
<link rel="stylesheet" href="css/tokens.css" />
<link rel="stylesheet" href="css/components.css" />
<link rel="stylesheet" href="css/style.css" />
```

## Tokens at a glance

**Brand colors**

- `--s-primary` `#EB8822` — brand orange; fills, borders, decoration. **Not for text** (2.6:1 on white)
- `--s-primary-strong` `#C2650F` — orange for large headings (≥24px) and focus rings (4.1:1)
- `--s-primary-ink` `#A85400` — orange for normal-size text and behind white text, e.g. buttons (5.3:1)
- `--s-secondary` `#1D5F81` — blue; body text, anchors
- Cream neutrals `--s-cream-1..4` — warm page backgrounds and section washes

**Typography**

- Headings — Inter 600
- Body — Open Sans 400 / 600

**Shape**

- Radius — `6 / 8 / 12 / 15` px
- Shadow — `soft / hover / nav / btn` (two-layer, warm)
- Spacing — 4 / 8 / 16 / 24 / 40 / 64 / 80 / 120

Open `design-system/index.html` in a browser for the full specimen.

## Conventions

- New code should use `--s-*` tokens and `.s-*` classes.
- Page-level classes in `style.css` (`.hero`, `.section-header`, `.team-info`, ...) use the legacy variable names (`--primary-color`, ...), which `tokens.css` aliases to `--s-*` tokens.
- Introduce a new token before hard-coding any color, radius, shadow or spacing value.
- Text must meet WCAG AA: 4.5:1 for normal text, 3:1 for large text and focus indicators.
- Motion: anything that moves on scroll or hover must be disabled under `prefers-reduced-motion: reduce`.

## Extending

Adding a new component:

1. Check `design-system/index.html` — is it really new, or a variant of `.s-card`?
2. Add the component class to `components.css`, composed from tokens.
3. Add a demo section to `design-system/index.html`. Its tokens are inlined in a `<style>` block: keep them in sync with `css/tokens.css`.
4. Update this README if it introduces a new primitive.

## Versioning

The system is versioned with the site. Breaking token changes should be called out in the PR description.
