<div align="center">
<h1>Svelte Theme for Visual Studio Code</h1>

[![Version](https://img.shields.io/github/package-json/v/enBonnet/svelte-theme-vscode?color=ff3c00&style=for-the-badge&label=VS%20Marketplace)](https://marketplace.visualstudio.com/items?itemName=enbonnet.svelte-theme)
[![Open VSX Version](https://img.shields.io/static/v1?label=Open%20VSX&message=Download&color=ff3c00&style=for-the-badge&logo=open-vsx)](https://open-vsx.org/extension/enBonnet/svelte-theme)
[![Downloads](https://img.shields.io/visual-studio-marketplace/d/enbonnet.svelte-theme?color=ff3c00&style=for-the-badge&label=Downloads)](https://marketplace.visualstudio.com/items?itemName=enbonnet.svelte-theme)

<img src="https://github.com/enBonnet/svelte-theme-vscode/blob/main/images/icon.png?raw=true" alt="Svelte Theme" width="200">
</div>

## Table of Contents

- [Features](#features)
- [Preview](#preview)
- [Color Palette](#color-palette)
- [UI Variants](#ui-variants)
- [ANSI Terminal Colors](#ansi-terminal-colors)
- [Supported Languages](#supported-languages)
- [Installation](#installation)
- [Using the Theme](#using-the-theme)
- [Recommended Settings](#recommended-settings)
- [Development](#development)
- [Contributing](#contributing)
- [Credits](#credits)
- [License](#license)

## Features

- **Two Variants** — A high-contrast dark theme and a clean light theme, both driven by the signature Svelte Orange (`#ff3c00`) accent
- **Semantic Highlighting** — Full semantic token support with explicit TextMate scoping rules for 25+ languages
- **High Contrast, Low Fatigue** — Pure black (`#000000`) backgrounds with carefully balanced foreground colors designed to reduce eye strain during long sessions
- **Rich Terminal Colors** — All 16 ANSI terminal colors are hand-picked for readability and consistency with the editor palette
- **Bracket Pair Colorization** — Six distinct bracket highlight colors for painless deep nesting

## Preview

### Dark Theme
<div align="center">
<img src="https://github.com/enBonnet/svelte-theme-vscode/blob/main/images/screenshots/dark.png?raw=true" alt="Svelte Theme Dark" width="600">
</div>

### Light Theme
<div align="center">
<img src="https://github.com/enBonnet/svelte-theme-vscode/blob/main/images/screenshots/light.png?raw=true" alt="Svelte Theme Light" width="600">
</div>

## Color Palette

This theme uses a Svelte-inspired color palette built around the iconic Svelte Orange:

| Role | Color | Hex | Preview |
|------|-------|-----|---------|
| Background | Pure Black | `#000000` | ![#000000](https://placehold.co/20x20/000000/000000) |
| Foreground | White | `#ffffff` | ![#ffffff](https://placehold.co/20x20/ffffff/ffffff) |
| Selection | Dark Gray | `#262626` | ![#262626](https://placehold.co/20x20/262626/262626) |
| Comments | Gray | `#808080` | ![#808080](https://placehold.co/20x20/808080/808080) |
| Cyan | Light Gray | `#d4d4d4` | ![#d4d4d4](https://placehold.co/20x20/d4d4d4/d4d4d4) |
| Green | Svelte Orange | `#ff3c00` | ![#ff3c00](https://placehold.co/20x20/ff3c00/ff3c00) |
| Orange | Svelte Orange | `#ff3c00` | ![#ff3c00](https://placehold.co/20x20/ff3c00/ff3c00) |
| Pink | Svelte Lighter | `#ff7a4d` | ![#ff7a4d](https://placehold.co/20x20/ff7a4d/ff7a4d) |
| Purple | Svelte Orange | `#ff3c00` | ![#ff3c00](https://placehold.co/20x20/ff3c00/ff3c00) |
| Red | Svelte Orange | `#ff3c00` | ![#ff3c00](https://placehold.co/20x20/ff3c00/ff3c00) |
| Yellow | Contrast Gold | `#ffcc00` | ![#ffcc00](https://placehold.co/20x20/ffcc00/ffcc00) |

## UI Variants

Background layer colors across the editor interface:

| Variable | Hex | Purpose |
|----------|-----|---------|
| BGDarker | `#000000` | Deepest background |
| BGDark | `#050505` | Dark panels, sidebars |
| BG | `#000000` | Main editor background |
| BGLight | `#1a1a1a` | Mid-tone background |
| BGLighter | `#2a2a2a` | Hover states, highlights |

## ANSI Terminal Colors

The terminal colors are balanced for both vibrant accents and readability:

| ANSI | Name | Normal | Bright |
|------|------|--------|--------|
| 0 / 8 | Black | `#000000` | `#808080` |
| 1 / 9 | Red | `#ff3c00` | `#ff5e26` |
| 2 / 10 | Green | `#32cd32` | `#4ee44e` |
| 3 / 11 | Yellow | `#ffd700` | `#ffeb3b` |
| 4 / 12 | Blue | `#1e90ff` | `#42a5f5` |
| 5 / 13 | Magenta | `#ff69b4` | `#ff80ab` |
| 6 / 14 | Cyan | `#00ced1` | `#4dd0e1` |
| 7 / 15 | White | `#ffffff` | `#ffffff` |

## Supported Languages

Each language below has explicit TextMate scoping rules. Additional languages are covered by general-purpose scoping.

| Language | Scoping Rules |
|----------|---------------|
| C | `storage.type.c` |
| C# | `keyword.type.cs`, `storage.type.cs` |
| CSS | `meta.selector`, `punctuation.separator.list.comma.css` |
| CoffeeScript | `meta.variable.assignment.destructured.object.coffee` |
| Go | `source.go storage.type` |
| GraphQL | `meta.selectionset.graphql`, `entity.name.fragment.graphql`, `punctuation.colon.graphql` |
| Groovy | `meta.method.groovy`, `source.groovy storage.type` |
| Haskell | `storage.type.haskell`, `meta.preprocessor.haskell` |
| Java | `meta.method-call.java`, `source.java storage.type`, `keyword.operator.dereference.java` |
| JavaScript | `variable.other.constant.js`, `punctuation.section.embedded.begin.jsx` |
| JSX | `punctuation.section.embedded.begin.jsx`, `punctuation.section.embedded.end.jsx` |
| Lua | `support.function.any-method.lua` |
| Makefile | `punctuation.definition.variable.makefile`, `meta.scope.prerequisites.makefile` |
| Objective-C | `storage.type.objc`, `meta.protocol-list.objc`, `meta.return-type.objc` |
| OCaml | `storage.type.ocaml` |
| Perl | `constant.other.key.perl` |
| PHP | `meta.function-call.php`, `storage.type.php`, `punctuation.terminator.expression.php` |
| PowerShell | `source.powershell entity.other.attribute-name` |
| Python | `string.quoted.docstring.multi.python` |
| Ruby | `constant.other.symbol.hashkey.ruby`, `variable.other.readwrite.instance.ruby` |
| Rust | `storage.class.std.rust`, `storage.type.core.rust` |
| SCSS | `meta.attribute-selector.scss`, `meta.at-rule.function variable`, `meta.at-rule.mixin variable` |
| Shell | `meta.scope.for-loop.shell`, `source.shell variable.other` |
| Swift | `keyword.expressions-and-types.swift`, `keyword.primitive-datatypes.swift`, `storage.type.attribute.swift` |
| TOML | `entity.name.section.toml`, `variable.other.key.toml`, `meta.group.toml` |
| TypeScript | `variable.other.constant.ts`, `punctuation.section.embedded.begin.tsx` |
| TSX | `punctuation.section.embedded.begin.tsx`, `punctuation.section.embedded.end.tsx` |
| YAML | `entity.name.tag.yaml`, `variable.other.alias.yaml`, `punctuation.separator.key-value.mapping.yaml` |

General-purpose scoping (e.g. `keyword`, `string`, `comment`, `variable`, `entity.name.function`) covers all other languages.

## Installation

### VS Code Marketplace
[![VS Code Marketplace](https://img.shields.io/visual-studio-marketplace/v/enbonnet.svelte-theme?style=for-the-badge&label=VS%20Code%20Marketplace&color=ff3c00)](https://marketplace.visualstudio.com/items?itemName=enbonnet.svelte-theme)

### Open VSX Registry
[![Open VSX Registry](https://img.shields.io/open-vsx/v/enBonnet/svelte-theme?style=for-the-badge&label=Open%20VSX%20Registry&color=ff3c00)](https://open-vsx.org/extension/enBonnet/svelte-theme)

## Using the Theme

1. Open the Command Palette (`Ctrl+Shift+P` or `Cmd+Shift+P`)
2. Type "Preferences: Color Theme" and press Enter
3. Search for "Svelte"
4. Select either "Svelte" or "Svelte Light" from the list

## Recommended Settings

For the best experience, add these to your `settings.json`:

```json
{
  "workbench.colorTheme": "Svelte",
  "editor.fontFamily": "'Victor Mono', Monaco, Menlo, 'Courier New', monospace",
  "editor.fontSize": 16,
  "editor.lineHeight": 1.5,
  "editor.fontWeight": "600",
  "editor.wordWrap": "on"
}
```

## Development

### Prerequisites

- [Node.js](https://nodejs.org/) (v18+)
- [pnpm](https://pnpm.io/)

### Setup

```bash
pnpm install       # Install dependencies
pnpm run build     # Build the theme
pnpm run package   # Package the extension
```

### Project Structure

```
.
├── src/
│   └── svelte.yml         # Theme source (YAML)
├── theme/
│   ├── svelte.json        # Generated dark theme
│   └── svelte-light.json  # Generated light theme
├── scripts/
│   ├── build.js           # Build script
│   ├── generate.js        # YAML → JSON generator
│   └── lint.js            # Theme linter
├── docs/
│   ├── index.html         # Landing page
│   ├── languages.html     # Language scoping reference
│   └── css/style.css
└── images/
    ├── icon.png
    └── screenshots/
```

## Contributing

Contributions are welcome! If you find an issue or have a suggestion:

1. Open an [issue](https://github.com/enbonnet/svelte-theme-vscode/issues)
2. Submit a pull request
3. Share your feedback

## Credits

- Inspired by the iconic aesthetic of **Svelte**
- Based on the [Dracula Theme](https://draculatheme.com/) schema, with colors adapted for the Svelte aesthetic
- Special thanks to the VS Code community for their amazing theming support

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

---

<div align="center">
Made with 🔥 by <a href="https://enbonnet.com">Ender Bonnet</a>
</div>
