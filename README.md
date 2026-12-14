# Claude Essence

A minimal [Obsidian](https://obsidian.md) theme modeled on the look of the Claude desktop app. Light and dark, no decoration: flat surfaces, a calm sans-serif font, and code that is easy to spot.

![Claude Essence, light and dark](screenshot.png)

> Unofficial. Not affiliated with or endorsed by Anthropic.

## What you get

- **Colors sampled from the Claude desktop app.** Surfaces, text, links, selected text and the syntax highlighting palette in both light and dark mode.
- **Inter, embedded.** No installation needed. Latin and Cyrillic are included, so English, Finnish and Russian notes look the same everywhere.
- **Comfortable reading defaults.** 14 px text, 1.6 line height, 720 px column, a little extra space between paragraphs in Reading view.
- **Code that stands out.** A plate behind inline `code`, outlined fenced blocks with syntax colors.
- **22 task statuses with Lucide icons.** Monochrome, drawn in the text color. `[!]` Important and `[f]` Fire use the accent color, which makes it easy to mark urgent and important tasks (for example, for an Eisenhower matrix).
- **Claude coral accent** for buttons, toggles, checkboxes and focus rings.
- **Minimal chrome.** No divider lines around the title bar and tabs.

## Installation

**From the community directory** (once published): Settings → Appearance → Themes → Manage, search for *Claude Essence*, Install and use.

**Manually:**

1. Download `theme.css` and `manifest.json` from the [latest release](../../releases/latest).
2. Put them in `<your vault>/.obsidian/themes/Claude Essence/`.
3. Settings → Appearance → Themes → select *Claude Essence*.

If links or buttons still show Obsidian's default purple, open Settings → Appearance → Accent color and press the reset button next to it.

## Task statuses

Write the character between the brackets, for example `- [!] Pay the invoice`.

| Syntax | Meaning | Syntax | Meaning |
| :-: | --- | :-: | --- |
| `[ ]` | To-do | `[x]` | Done |
| `[/]` | Incomplete | `[-]` | Canceled |
| `[>]` | Forwarded | `[<]` | Scheduling |
| `[?]` | Question | `[!]` | Important |
| `[*]` | Star | `["]` | Quote |
| `[l]` | Location | `[b]` | Bookmark |
| `[i]` | Information | `[S]` | Savings |
| `[I]` | Idea | `[p]` | Pros |
| `[c]` | Cons | `[f]` | Fire |
| `[k]` | Key | `[w]` | Win |
| `[u]` | Up | `[d]` | Down |

The set and its syntax follow the [Alternative Checkboxes Reference Set](https://github.com/damiankorcz/Alternative-Checkboxes-Reference-Set), which in turn uses the syntax of the [Minimal](https://github.com/kepano/obsidian-minimal) theme.

## Customizing

Obsidian CSS snippets override themes, so personal tweaks do not need to touch `theme.css`. For example, to change the accent:

```css
body {
  --interactive-accent: #3B82F6;
  --text-accent: #3B82F6;
}
```

The text size can also be set in Settings → Appearance → Font size.

## Credits

- **Claude** and its look belong to [Anthropic](https://www.anthropic.com). The colors in this theme were sampled from screenshots of the Claude desktop app; the coral accent is Claude's brand color.
- **[Inter](https://rsms.me/inter/)** by Rasmus Andersson and The Inter Project Authors, [SIL Open Font License 1.1](https://openfontlicense.org).
- **[Lucide](https://lucide.dev)** icons, [ISC License](https://lucide.dev/license).
- **[Alternative Checkboxes Reference Set](https://github.com/damiankorcz/Alternative-Checkboxes-Reference-Set)** by Damian Korcz, Unlicense. The task status block is based on it.

Full license texts for the embedded third-party components are in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

## Made with Claude

All styles in this repository were written by Claude (Anthropic's AI assistant) in a conversation with the author, who chose the direction, supplied the reference screenshots and tested the result in Obsidian.

## License

[MIT](LICENSE) for the original work. Embedded third-party components keep their own licenses, see [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
