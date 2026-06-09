# ☕ Kape for Kitty

Kape is a warm, dark color scheme for **Kitty** terminal emulator, rooted in coffee, earth, and amber tones.

## Installation

### Option 1: Manual Installation

1. Create the configuration directory (usually already exists):
   ```bash
   mkdir -p ~/.config/kitty
   ```

2. Copy the theme configuration:
   ```bash
   cp kape.conf ~/.config/kitty/
   ```

3. Include the theme in your Kitty configuration:
   - Open or create `~/.config/kitty/kitty.conf`
   - Add the following line:
     ```
     include kape.conf
     ```

4. Reload Kitty using `Ctrl+Shift+F5` or restart the application

### Option 2: Using Git (Recommended for Updates)

1. Navigate to your Kitty configuration directory:
   ```bash
   cd ~/.config/kitty
   ```

2. Clone this repository:
   ```bash
   git clone https://github.com/kape-theme/kitty.git
   ```

3. Add to your `~/.config/kitty/kitty.conf`:
   ```
   include kitty/kape.conf
   ```

4. Reload with `Ctrl+Shift+F5`

5. To update in the future:
   ```bash
   cd ~/.config/kitty/kitty
   git pull
   ```

## Color Palette

| Color | Normal | Bright |
|-------|--------|--------|
| Black | `#181616` | `#2e2a2a` |
| Red | `#b53535` | `#c94040` |
| Green | `#b4c76e` | `#cad98a` |
| Yellow | `#e7bb5c` | `#f0cc7a` |
| Blue | `#7b8fd4` | `#9aaae0` |
| Purple | `#b06880` | `#c8889a` |
| Cyan | `#689d8a` | `#89b8a8` |
| White | `#c2c2c2` | `#d4be98` |

See the main [Kape repository](https://github.com/kape-theme/kape) for the complete palette with RGB and HSL values.

## Customization

You can override colors in your `~/.config/kitty/kitty.conf`:

```
include kape.conf

# Override specific colors
color1 #ff0000  # Override red
```

## Troubleshooting

- **Theme not applying**: Make sure `include kape.conf` is in your `kitty.conf` file
- **Need to reload**: Use `Ctrl+Shift+F5` to reload Kitty configuration
- **Legacy Kitty versions**: If you're using an older version, you may need to update Kitty for the theme to work properly

## Contributing

Found an issue or have a suggestion? Open an issue or PR on the [main Kape repository](https://github.com/kape-theme/kape).

## License

MIT © gabiuz
