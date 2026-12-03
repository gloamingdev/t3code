# gloaming for T3 Code

The gloaming color theme for [T3 Code](https://github.com/pingdotgg/t3code).

[About the palette and the other ports](https://github.com/gloamingdev/palette)

## Themes

Each theme carries a dark and a light version, so T3 Code's light, dark and system appearance settings all work.

| Theme | Theme file |
|---|---|
| Gloaming Dawn | [`gloaming-dawn.json`](themes/gloaming-dawn.json) |
| Gloaming Rainbow | [`gloaming-rainbow.json`](themes/gloaming-rainbow.json) |
| Gloaming Entropy | [`gloaming-entropy.json`](themes/gloaming-entropy.json) |

Sidebar rows use VS Code's list selection colors and the send button uses its button color.

## Installation

```sh
git clone https://github.com/gloamingdev/t3code gloaming-t3code
cp gloaming-t3code/themes/*.json ~/.t3/userdata/themes/
```

Then pick "Gloaming Dawn" in T3 Code's theme settings.

Every file in `themes/` is generated from [gloamingdev/palette](https://github.com/gloamingdev/palette). Don't edit them by hand.

## Credits

The colors come from [vscode-rust-themes](https://github.com/dekirisu/vscode-rust-themes) by Dekirisu, released under the MIT license.
