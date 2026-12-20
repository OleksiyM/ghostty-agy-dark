# AGY Dark for Ghostty

Ghostty color themes inspired by the built-in **Dark** palette of **Google Antigravity CLI (`agy`)**.

While `agy` can import Ghostty themes via `/theme import`, its own built-in `dark` scheme lives inside the binary and doesn't export back to Ghostty — nor does it set a terminal background color. This repo adapts that Google Material Dark palette into a balanced 16-color Ghostty theme, with crisp bright ANSI slots tuned so prompts, `git` output, and statuslines stay vibrant rather than washed out.

## Variants

Both themes share the exact same 16-color ANSI palette, foreground, and selection colors — only the background depth differs:

| Variant | Background | Vibe |
| --- | --- | --- |
| **`agy-dark-adwaita`** *(default pick)* | `#1c1c1f` | Soft graphite matching GNOME Adwaita Dark. Gentler on the eyes for long sessions and blends cleanly with GTK/GNOME window chrome. |
| **`agy-dark-cursor`** | `#141414` | Deep neutral charcoal matching Cursor Dark. Higher contrast that makes the Material accents pop. |

### `agy-dark-adwaita` (`#1c1c1f`)

![agy-dark-adwaita preview](screenshots/agy-dark-adwaita.png)

### `agy-dark-cursor` (`#141414`)

![agy-dark-cursor preview](screenshots/agy-dark-cursor.png)

## Installation

### Quick install (curl)

Download both themes into Ghostty's user themes directory (`~/.config/ghostty/themes/`):

```bash
mkdir -p ~/.config/ghostty/themes
curl -fsSL https://raw.githubusercontent.com/OleksiyM/ghostty-agy-dark/main/themes/agy-dark-adwaita \
  -o ~/.config/ghostty/themes/agy-dark-adwaita
curl -fsSL https://raw.githubusercontent.com/OleksiyM/ghostty-agy-dark/main/themes/agy-dark-cursor \
  -o ~/.config/ghostty/themes/agy-dark-cursor
```

Or clone the repo and copy `themes/*` into `~/.config/ghostty/themes/`.

### Enable in Ghostty

Add one of the themes to your Ghostty config (`~/.config/ghostty/config.ghostty` or `~/.config/ghostty/config`):

```ini
theme = agy-dark-adwaita
```

*(or `theme = agy-dark-cursor` for the deeper `#141414` background)*

Reload Ghostty's config with **`Ctrl+Shift+,`** (Linux) or **`Cmd+Shift+,`** (macOS). You can also preview both themes live with `ghostty +list-themes`.

## Palette

| Role | Color |
| --- | --- |
| Background (`adwaita` / `cursor`) | `#1c1c1f` / `#141414` |
| Foreground | `#e8eaed` |
| Cursor | `#e8eaed` |
| Selection | `#3c4043` |
| Black (`0` / `8`) | `#282a2d` / `#80868b` |
| Red (`1` / `9`) | `#ea4335` / `#ff6b6b` |
| Green (`2` / `10`) | `#34a853` / `#4cd97b` |
| Yellow (`3` / `11`) | `#fbbc04` / `#fdd663` |
| Blue (`4` / `12`) | `#4285f4` / `#669df6` |
| Magenta (`5` / `13`) | `#af5cf7` / `#c58af9` |
| Cyan (`6` / `14`) | `#24c1e0` / `#4fd1e8` |
| White (`7` / `15`) | `#bdc1c6` / `#e8eaed` |

## Tip for Antigravity CLI (`agy`)

Pair either theme in Ghostty with `agy`'s built-in `/theme dark` (TrueColor UI + matching 16-color ANSI statusline) or `/theme terminal` so the whole shell and CLI feel like one environment.

## Also available for

- **[foot](https://github.com/OleksiyM/foot-agy-dark)** — lightweight Wayland terminal port (`OleksiyM/foot-agy-dark`).

## License

[MIT](LICENSE)
