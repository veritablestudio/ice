<p align="center">
  <br />
  <img src=".github/logo.png" alt="ice" height="78" />
  <br />
  <br />
</p>

# ice

Icy blue themes for the editor, the terminal and the browser.

| App | Theme |
| --- | --- |
| VS Code | Ice Light, Ice Dark |
| Ghostty | Ice Light |
| Firefox | Ice Dark |

One soft surface across every panel, faint borders, and a little neon blue.

## Install

Clone the repo first, then run each command from its root.

### VS Code

```sh
cd vscode
npx @vscode/vsce package
code --install-extension ice-by-veritable-1.0.0.vsix
```

Then pick **Ice Light** or **Ice Dark** from `Preferences: Color Theme`.

### Ghostty

```sh
mkdir -p ~/.config/ghostty/themes
cp "ghostty/Ice Light" ~/.config/ghostty/themes/
```

Add this to your Ghostty config and reload it:

```
theme = Ice Light
```

### Firefox

1. Open `about:debugging#/runtime/this-firefox`.
2. Click **Load Temporary Add-on** and pick `firefox/dark/manifest.json`.

Firefox removes temporary add-ons when it restarts.

## Palette

### Light

| Role | Color |
| --- | --- |
| Surface | `#F3F7FE` |
| Popups | `#FBFDFF` |
| Borders | `#DDE7F7` |
| Selected item | `#CDDFF8` |
| Text | `#14234A` |
| Quiet text | `#4A6296` |
| Comments | `#6A7EA8` |
| Keywords | `#1D4ED8` |
| Functions | `#0A6CAD` |
| Types | `#7350C4` |
| Strings | `#0A7871` |
| Numbers | `#A9511A` |
| Neon | `#4D8BFF` |

### Dark

| Role | Color |
| --- | --- |
| Surface | `#0C1632` |
| Address bar, popups | `#121F42` |
| Borders | `#1D2C56` |
| Selected tab | `#1B2B57` |
| Text | `#DCE8FC` |
| Quiet text | `#8FA6D3` |
| Comments | `#6B82B5` |
| Keywords | `#4D8BFF` |
| Functions | `#7CCBF5` |
| Types | `#B7A1F5` |
| Strings | `#6FD3C0` |
| Numbers | `#F0AE7A` |
| Neon | `#4D8BFF` |

## License

MIT
