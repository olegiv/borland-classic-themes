# Borland Classic Themes

*The colours of 1992. The tools of 2026.*

A collection of themes inspired by the classic Borland Turbo C and Turbo Pascal DOS development environments, using the original 16-colour DOS palette as a foundation, with an additional Silver variant tuned for modern displays.

## ChatGPT / Codex desktop

| Theme | Background | Foreground | Accent | Status |
| --- | --- | --- | --- | --- |
| [**Classic Silver**](chatgpt/classic-silver.txt) — **Recommended** | `#0000AA` | `#DDDDDD` | `#FFFF55` | Visually tested on macOS |
| [Classic White](chatgpt/classic-white.txt) | `#0000AA` | `#FFFFFF` | `#FFFF55` | Visually tested on macOS |
| [Classic Grey](chatgpt/classic-grey.txt) | `#0000AA` | `#AAAAAA` | `#FFFF55` | Visually tested on macOS |
| [Classic Yellow](chatgpt/classic-yellow.txt) | `#0000AA` | `#FFFF55` | `#55FFFF` | Visually tested on macOS |

### Choosing a theme

- **Classic Silver (recommended):** softer than pure white while retaining good readability. Its foreground (`#DDDDDD`) intentionally extends the original DOS palette.
- **Classic White:** maximum text clarity using authentic DOS colours.
- **Classic Yellow:** distinctive yellow-on-blue retro appearance, with cyan accents.
- **Classic Grey:** authentic DOS light grey; secondary UI text may appear too dim.

All four variants have been installed and visually evaluated on the project owner's macOS desktop app. This is a visual usability check, not a formal accessibility or cross-platform certification.

### Installation on macOS

1. Open one of the theme files above, select **Raw**, and copy the entire line beginning with `codex-theme-v1:`.
2. Open the ChatGPT / Codex desktop app's **Settings → Appearance**.
3. Select **Dark** and use the theme's **Import** option.
4. Paste the theme string and confirm.

The files target desktop builds exposing the native theme importer. Menu labels and format compatibility may vary by app version.

### Compact Edition (recommended)

For the recommended compact experience with any of the four themes, set the following manually in Appearance if available:

- UI font: Menlo
- Code font: Menlo
- UI font size: 12 px
- Code font size: 12 px
- Contrast: 60
- Translucent windows: off

The theme strings preserve the agreed colour and font-family configuration. Font-size preferences are documented separately; they are not embedded in these import strings. The files are reconstructed from the shared theme definitions, not exported from a live local installation.

## Shared palette

[palettes/dos-16.json](palettes/dos-16.json) is the canonical 16-colour palette for future ports. Classic Silver uses `#DDDDDD` as a documented extension; the original palette remains unchanged.

## Roadmap

- [x] ChatGPT / Codex desktop — Classic White
- [x] Compact typography recommendations
- [x] Validate Classic Grey and Classic Yellow visually on macOS
- [x] Add and visually evaluate Classic Silver on macOS
- [ ] JetBrains editor colour schemes (GoLand, PhpStorm, WebStorm)
- [ ] JetBrains UI theme
- [ ] macOS Terminal, iTerm2 and Ghostty profiles
- [ ] Claude Code and Codex CLI themes
- [ ] Publish clean demonstration screenshots (without private conversation or project details)

Planned integrations are not yet available.

## License

MIT. An independent, unofficial project inspired by the classic Borland IDEs. Not affiliated with Borland, OpenAI, JetBrains or other referenced vendors.
