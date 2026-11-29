# Contributing

Thanks for helping. This repository is small on purpose: one JSON file of tokens and a script that turns it into CSS, TypeScript and a reference page.

## How it works

1. Edit `tokens/tokens.json`. Colour keys are the CSS variable names without the leading `--`.
2. Run `npm run build`. It rewrites `dist/` and `docs/index.html`.
3. Run `npm test`. It checks that dark and light define the same tokens, that every token reaches the CSS, that body text meets WCAG AA, and that scales ascend.
4. Commit the source **and** the regenerated files. CI runs `npm run check` and fails if they are out of date.

Never edit files in `dist/` or `docs/` by hand.

## What we accept

- Fixes to values that fail contrast or look wrong.
- New tokens that both themes define.
- Better documentation and examples.

## What we may decline

- Renaming tokens that people already use. Renames are breaking changes and need a major version.
- Brand assets. Files in `brand/` are not open for contribution.

By contributing you agree your work is licensed under the Apache License 2.0, as in `LICENSE`.
