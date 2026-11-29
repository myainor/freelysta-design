# Freelysta design tokens

[![CI](https://github.com/myainor/freelysta-design/actions/workflows/ci.yml/badge.svg)](https://github.com/myainor/freelysta-design/actions/workflows/ci.yml)
[![License: Apache 2.0](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE)

The colours, type, spacing, radius, shadow and motion values behind the [Freelysta](https://freelysta.com) website and apps, as CSS variables and a React Native theme. One JSON file is the source; a short script generates both.

It has a dark theme (the default) and a warm "paper" light theme, plus the small set of values for Freelysta's hand-drawn doodle style.

**Browse them: open [`docs/index.html`](docs/index.html)** (every colour with its dark and light value, the type scale, spacing, radius, shadows and the doodle bubble).

## What's in it

| | |
| --- | --- |
| `tokens/tokens.json` | The source of truth. |
| `dist/freelysta-tokens.css` | CSS custom properties for the web. |
| `dist/theme.ts` | Typed constants for React Native and TypeScript. |
| `dist/tokens.json` | The tokens, for any other tool. |
| `docs/index.html` | A self-contained reference page, generated from the tokens. |
| `brand/` | The Freelysta mark and mascot. **Not open source.** See [Licence](#licence). |

## Use it on the web

```bash
npm install @freelysta/design-tokens
```

```css
@import "@freelysta/design-tokens/css";

.card {
  background: var(--bg-card);
  color: var(--text-primary);
  border: 1px solid var(--border-default);
  border-radius: var(--radius-lg);
  box-shadow: var(--shadow-card);
}
```

```html
<html data-theme="dark"> <!-- or "light" -->
```

Dark is the default. Setting `data-theme="light"` on any ancestor switches the subtree.

Or copy `dist/freelysta-tokens.css` into your project; it has no dependencies.

## Use it in React Native

```ts
import {Colors, Spacing, Radius, FontSize, Doodle} from '@freelysta/design-tokens/theme';

const c = Colors.dark;            // or Colors.light

const card = {
  backgroundColor: c.bgCard,
  borderColor: c.borderDefault,
  borderRadius: Radius.lg,
  padding: Spacing.md,
};
```

Colour names are the CSS names in camelCase (`--bg-card` becomes `bgCard`). `Spacing` has aliases (`xs` to `5xl`); `Space` has the numeric steps the CSS uses in px (`--space-4` is `Space[4]`, 16).

## Token groups

- **Colour**: backgrounds, borders, text, accent, status (success, warning, danger, info), table headers and overlay, per theme.
- **Gradient**: the accent gradient, per theme.
- **Shadow**: six elevations, per theme (CSS only).
- **Type**: four families and a size scale from 10px to 40px.
- **Space**: a 4px-based scale.
- **Radius**: `sm` 6 to `2xl` 20, plus `full`.
- **Motion**: `--transition-fast`, `-base`, `-slow` and `-bounce` (duration plus easing). In TypeScript, `Duration` is in milliseconds.
- **Blur** and **layout**: blur radii and a few layout sizes such as max width and header height (CSS only).
- **Doodle**: the ink and paper colours, outline width, off-square corner radii and the small tilt used for the speech bubble and cards.

## Fonts

No font files are included. The sans stack names **Hanken Grotesk**, falling back to Inter and then the system font; the mono stack names JetBrains Mono. Both are under the SIL Open Font License, so you can use them freely, but you have to load them yourself. The Freelysta mobile app uses a different typeface that is not part of this package.

## Accessibility

`npm test` checks that primary and secondary text meet WCAG AA (4.5:1) on the primary, secondary and surface backgrounds in both themes, and that the accent and status colours reach 3:1 on the page background (the minimum for large text and UI elements).

One known limit: in the light theme, `status-warning` (`#D97706`) is 2.87:1 on `bg-primary`. Use it for icons and badges with a dark label, not for text on the page.

## Develop

```bash
npm run build   # regenerate dist/ and docs/
npm test        # contrast and consistency checks
npm run check   # fail if the generated files are stale (CI runs this)
```

See [CONTRIBUTING.md](CONTRIBUTING.md).

## Licence

- **Code and tokens**: [Apache License 2.0](LICENSE).
- **`brand/`** (the Freelysta mark, app icon and mascot): not open source. You can show them unmodified to refer to Freelysta; you can't use them as your own branding or change them. See [`brand/LICENSE.md`](brand/LICENSE.md) and [`TRADEMARK.md`](TRADEMARK.md).

The `brand/` licence is a plain-language notice, not legal advice.
