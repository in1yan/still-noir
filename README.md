# Still Noir

A quiet, monochrome dark theme for [Omarchy](https://omarchy.org/) — pure black backgrounds, warm-gray accents, and soft off-white foregrounds. Built for Omarchy.

## Preview

![Still Noir preview](preview.png)

<details>
<summary>WebP preview (1200×675)</summary>

![Still Noir WebP preview](still-noir.webp)

</details>

### Palette

| Role | Color |
|------|-------|
| Background | `#000000` |
| Lighter background | `#1a1a1a` |
| Foreground | `#eeeeee` |
| Accent | `#7d7d7d` |
| Selection | `#1a1a1a` |
| Muted | `#686163` |

The full 16-color terminal palette lives in [`colors.toml`](colors.toml).

## Installation

### Option 1: Install with Omarchy (recommended)

```bash
omarchy theme install https://github.com/in1yan/still-noir.git
```

Then apply it:

```bash
omarchy theme set still-noir
```

> When installed from a git repo, Omarchy keeps the backgrounds, icons, and images, and regenerates the config files (`*.lua`, terminal configs, `vscode.json`) from `colors.toml`.

### Option 2: Manual clone

Place the theme in your user theme directory:

```bash
git clone https://github.com/in1yan/still-noir.git ~/.config/omarchy/themes/still-noir
omarchy theme set still-noir
```

## Usage

```bash
omarchy theme list            # See available themes
omarchy theme current         # Show the active theme
omarchy theme set still-noir  # Apply this theme
omarchy theme bg next         # Cycle through the bundled backgrounds
omarchy theme bg set <path>   # Use any image or video as the background
```

Extra backgrounds for this theme can be added to `~/.config/omarchy/backgrounds/still-noir/`.

## Contents

- `colors.toml` — theme colors (source of truth for generated configs)
- `backgrounds/` — bundled wallpapers
- `icons.theme` — icon theme
- `preview.png`, `still-noir.webp` — preview images

