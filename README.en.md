[简体中文](README.md) · English

# Slate Minimal (`community.slate`)

For Iris v0.0.43, use release 0.1.4 (API `0.0.3`). If already installed from GitHub, check for updates in Settings → Plugins to keep your existing data.

A cool-gray, sharp-cornered minimal dark theme for [Iris](https://github.com/Alpenl/iris). It goes well with Iris's frameless window and floating controls. Inspired by the Zed editor; unofficial, unaffiliated with Zed Industries, and contains no Zed code, icons, or font assets.

## What's Included

- Cool-gray dark surface palette with muted blue accents (`#74ADE8`).
- Sharp-cornered controls (`corner_radius: 0`, while avatars and status dots stay circular).
- Subtle yet visible dividers respecting Iris's host contrast guardrails.
- System UI font + `IBM Plex Mono` (bundled in Iris), with no custom icon overrides.
- Goes well with a frameless window and floating controls. These are Iris settings, and the theme doesn't change them. When you watch media on its own with the sidebar closed, the top bar and controls hide automatically; the top bar stays visible on the home screen and while the sidebar is open.
- Fully compatible with Iris's two-page sidebar (`Playlist / Browse`) using existing theme tokens (`sidebar_bg`, `window_bg`, `selected`, `hover`, `card_bg`, `line`, `scrim`, `accent`, `row_height: 24`) — no extra theme keys required.

## Notes

- macOS outer window frame corner radius is controlled by macOS itself and cannot be overridden to square corners by a theme.

## Permissions

| Permission | Purpose |
| --- | --- |
| `ui_theme` | Register the declarative `Slate 极简` color palette, font pairing, and metrics (`row_height: 24`). Purely declarative (`entry: null`, no Wasm code executed). |

## Installation & Usage

1. Open **Iris → Settings → Plugins → Discover → Manual Install → GitHub Repository…** and enter `iris-plugins/iris-plugin-slate`, **or** download `community.slate.irisplugin` from **Releases** and install via **Local Package…**.
2. Confirm the single `ui_theme` permission in the review dialog.
   *(Note: the package digest shown in Iris's review dialog is computed over archive entries and differs from the outer `.irisplugin` file SHA-256 listed in `SHA256SUMS`; release notes list both.)*
3. Select **Slate 极简** in **Settings → Appearance → Theme & Fonts**. For the floating layout, choose **Frameless** and **Floating** under **Settings → Appearance → Window & Controls**.

## Compatibility & Verified Platforms

- **Iris v0.0.43** · Protocol 2 / ABI 2 · API `0.0.3`.
- **macOS**: Verified on 2026-12-06 against Iris `acc2737` (install, activation, Floating auto-hide/reveal, sidebar toggle, narrow window, 1.35× UI scale, fullscreen roundtrip, restart persistence, and Reset Appearance).
- **Windows**: Verified on 2026-12-11 against Iris `v0.0.29` (`5a7951d`, Windows x64, 175% DPI) via `scripts/plugin-ui-harness.py` (`slate-minimal` theme activation, 165/165 matrix sweep with 0 color/contrast/overlap errors, `row_height: 24` single-line list alignment, and `reset_appearance`).

## Local Packaging & Tests

Requires Python 3.10+:

```bash
python3 -B package.py --manifest-only-check
python3 -B package.py --versioned-copy
python3 -B -m unittest discover -s tests -v
```

Outputs are written to `dist/` (`community.slate.irisplugin`, `community.slate-v<version>.irisplugin`, and `SHA256SUMS`).

## License

Dual-licensed under `MIT OR Apache-2.0`.
