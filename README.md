# Borland Classic Themes

*The colours of 1992. The tools of 2026.*

A collection of themes inspired by the classic Borland Turbo C and Turbo Pascal DOS development environments, using the original 16-colour DOS palette.

## ChatGPT / Codex desktop

| Theme | Background | Foreground | Accent | Status |
| --- | --- | --- | --- | --- |
| [Classic White](chatgpt/classic-white.txt) | `#0000AA` | `#FFFFFF` | `#FFFF55` | User-tested on macOS |
| [Classic Grey](chatgpt/classic-grey.txt) | `#0000AA` | `#AAAAAA` | `#FFFF55` | Pending testing |
| [Classic Yellow](chatgpt/classic-yellow.txt) | `#0000AA` | `#FFFF55` | `#55FFFF` | Pending testing |

### Installation on macOS

1. Open one of the theme files above, select **Raw**, and copy the entire line beginning with `codex-theme-v1:`.
2. Open the ChatGPT / Codex desktop app's **Settings → Appearance**.
3. Select **Dark** and use the theme's **Import** option.
4. Paste the theme string and confirm.

The files target desktop builds exposing the native theme importer. Menu labels and format compatibility may vary by app version.

### Compact Edition (recommended)

For the Classic White v1.1 experience, set the following manually in Appearance if available:

- UI font: Menlo
- Code font: Menlo
- UI font size: 12 px
- Code font size: 12 px
- Contrast: 60
- Translucent windows: off

The theme strings preserve the agreed colour and font-family configuration. Font-size preferences are documented separately; they are not embedded in these import strings. The files are reconstructed from the shared theme definitions, not exported from a live local installation.

## Shared palette

[palettes/dos-16.json](palettes/dos-16.json) is the canonical 16-colour palette for future ports.

## Roadmap

- [x] ChatGPT / Codex desktop — Classic White
- [x] Compact typography recommendations
- [ ] Validate Classic Grey and Classic Yellow on macOS
- [ ] JetBrains editor colour schemes (GoLand, PhpStorm, WebStorm)
- [ ] JetBrains UI theme
- [ ] macOS Terminal, iTerm2 and Ghostty profiles
- [ ] Claude Code and Codex CLI themes
- [ ] Actual application screenshots

Planned integrations are not yet available.

## License

MIT. An independent, unofficial project inspired by the classic Borland IDEs. Not affiliated with Borland, OpenAI, JetBrains or other referenced vendors.
