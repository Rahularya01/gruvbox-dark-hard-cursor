# Gruvbox Dark Hard (Cursor Optimized)

Gruvbox Dark Hard using official [morhetz/gruvbox](https://github.com/morhetz/gruvbox) colors, structured like GitHub Dark Default for better Cursor performance.

## Why

Some themes define `selection.background`, which can cause Cursor renderer lag ([forum report](https://forum.cursor.com/t/cursor-helper-renderer-high-cpu-usage-ui-lags/163901)). This theme omits that key and keeps a lean token rule set (~49 rules, same shape as GitHub Theme).

## Install

### From VSIX (Cursor / VS Code)

1. Download `gruvbox-dark-hard-*.vsix` from [Releases](https://github.com/Rahularya01/gruvbox-dark-hard-cursor/releases)
2. Install:

```bash
cursor --install-extension gruvbox-dark-hard-*.vsix
# or
code --install-extension gruvbox-dark-hard-*.vsix
```

Or in the editor: **Extensions: Install from VSIX…**

### From this repo

```bash
git clone https://github.com/Rahularya01/gruvbox-dark-hard-cursor.git
cd gruvbox-dark-hard-cursor
npx @vscode/vsce package
cursor --install-extension gruvbox-dark-hard-*.vsix
```

Then set color theme to **Gruvbox Dark Hard**.

## Palette

Official Dark Hard colors (`dark0_hard` = `#1d2021`, bright accents, neutral terminal ANSI).
