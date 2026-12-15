---
name: brand
description: Apply the Starfen brand and its Liquid Aurora design direction, covering names, tagline, logo files, the README cover, brand colors, and the feel of the interface (aurora light, liquid glass, the Agent Island, spring motion). Use when designing or building any Starfen UI, page, or generated app, choosing colors or motion, adding a logo or README header, or writing product names.
---

# Starfen brand

This skill fixes a few things and leaves the rest open. Design boldly inside it.

## Fixed

### Names
- **Starfen** is the product; **Starfen Labs** is the organization.
- Category: **Open Agent Environment (OAE)**.
- Tagline: **Where intelligence lives freely.**

### Mark
The logo files live in `starfen-labs/.github` under `assets/brand/`, with a guide in that folder's README. Link to them, and copy them only when a build needs local files, such as app icons. Never redraw or recolor the mark.

Base URL: `https://github.com/starfen-labs/.github/raw/main/assets/brand/`
- `logo/starfen.svg`: the primary mark, on a transparent background.
- `logo/starfen-white-bg.svg`: the mark on a white square, for avatars and app icons.
- `logo/starfen-black.svg` and `logo/starfen-white.svg`: single-color versions for light and dark backgrounds.
- PNGs are in `logo/png/<variant>-<size>.png` and favicons in `favicon/`.

### Colors
Take the values from [assets/tokens.css](assets/tokens.css).

| Color | Means |
| --- | --- |
| Aurora Green | Go: the primary action, success, progress |
| Glacier | Links, focus, file paths |
| Polar Violet | Thinking, selection |
| Solar Pink | A second agent, emphasis |
| Ember, Flare | Warning, danger |
| Void, Night, Dusk | The sky behind everything |
| Lavender to Sage | The mark only |

Night is the default look. A day variant uses the same colors on a bright sky.

## Direction: Liquid Aurora

- **The aurora is the light source.** A living sky sits behind the interface. Color comes from its light, not from painted fills.
- **The interface is liquid glass.** Surfaces float over the sky. They blur and bend what is behind them, and they have thickness: a bright rim and a soft inner glow.
- **Agents live on the Island.** One capsule, in the spirit of a Dynamic Island, shows what an agent is doing. It stretches as the work changes, splits when a second agent starts, and merges back.
- **Motion is physical.** Use springs, never linear easing. Things stretch, overshoot, and settle, and pressed controls shrink.
- **Type is the system's**, with large, tight titles.

## Open

Everything else is yours: layout, components, effects, how the glass and the sky are made, and ideas nobody has tried. Don't copy earlier Starfen screens. Go further than they did.

## Keep it usable

- Keep text at 4.5:1 contrast or better. Put long text on a panel, not straight on the aurora.
- Honor "reduce motion": hold the sky still and drop the springs.
- On Apple platforms, prefer the system's own glass, fonts, and springs.

## README cover

```html
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/starfen-labs/.github/raw/main/assets/brand/banner/starfen-banner-dark.svg">
  <img alt="Starfen — Open Agent Environment. Where intelligence lives freely." src="https://github.com/starfen-labs/.github/raw/main/assets/brand/banner/starfen-banner-light.svg" width="100%">
</picture>
```

## Social preview

GitHub has no file-based setting for it. Ask a maintainer to upload `social/starfen-social-preview.png` (1280×640) under Settings → General → Social preview.
