# Atreides — Obsidian Theme

A dark-first and light-capable Obsidian theme built to the House Atreides & Caladan
Imperial Charter aesthetic from [Langscape](https://github.com/KeylimeVI/Langscape).
It is completely offline: no `@import`, no remote fonts, and no network assets.

![Atreides dark mode in Obsidian](screenshot.png)

- **Dark mode — "House Atreides":** near-obsidian charcoal (`#050607`), elevated slate
  surfaces (`#0a0b0c` / `#0f1112`), deep pine-teal (`#1a3129` / `#234237`), burnished
  champagne gold (`#c4b08b` / `#e4d7bc`), warm ivory ink (`#e5ded0` / `#d3cec3`), muted
  stone (`#9fa4a0`), and gold hairline borders.
- **Light mode — "Caladan":** parchment (`#f3efe6` / `#faf7f0` / `#ece6d9`), pine-teal
  (`#1d4538`), antique gold (`#876d3f` / `#a68852`), and ink (`#141716` / `#252b28`).

![Caladan light mode in Obsidian](screenshot-light.png)

## Installation

### Obsidian Community Themes

1. Open **Settings → Appearance → Themes → Manage**.
2. Search for **Atreides** and click **Install and use**.
3. Switch between Obsidian's **Dark** and **Light** base color schemes to use
   **House Atreides** (dark) or **Caladan** (light).

### Manual Installation

1. Create the theme folder in your vault if it does not exist:

   ```text
   <vault>/.obsidian/themes/Atreides/
   ```

2. Download `manifest.json` and `theme.css` from the latest release into that folder.
3. Open **Settings → Appearance → Themes**, reload if needed, and select **Atreides**.

## Typefaces

The theme prefers **Marcellus** for display headings, **Inter** for interface and body
text, and **IBM Plex Mono** for registers, labels, and code. If those fonts are not
installed locally, it falls back cleanly to Georgia, system sans-serif, and system
monospace. Nothing is downloaded at runtime.

## Langscape Compatibility

Atreides is designed to pair seamlessly with the [Langscape](https://github.com/KeylimeVI/Langscape)
Obsidian plugin:

- Never overrides `font-family` on `.langscape-font` or `.langscape-note-font`, nor
  Langscape's `disableHeaderBold` option.
- Styles syntax trees, interlinear glosses, Lexurgy, LASH, and Phonstats surfaces with
  matching charter cards, tables, chips, buttons, and gold hairlines.

## License

MIT — see [LICENSE](LICENSE).
