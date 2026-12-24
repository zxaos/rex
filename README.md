<h3 align="center">
	<img src="https://raw.githubusercontent.com/catppuccin/catppuccin/main/assets/logos/exports/1544x1544_circle.png" width="100" alt="Logo"/><br/>
	<img src="https://raw.githubusercontent.com/catppuccin/catppuccin/main/assets/misc/transparent.png" height="30" width="0px"/>
	Catppuccin for <a href="https://www.superlogical.com/rex">Rex</a>
	<img src="https://raw.githubusercontent.com/catppuccin/catppuccin/main/assets/misc/transparent.png" height="30" width="0px"/>
</h3>

<p align="center">
	<a href="https://github.com/catppuccin/rex/stargazers"><img src="https://img.shields.io/github/stars/catppuccin/rex?colorA=363a4f&colorB=b7bdf8&style=for-the-badge"></a>
	<a href="https://github.com/catppuccin/rex/issues"><img src="https://img.shields.io/github/issues/catppuccin/rex?colorA=363a4f&colorB=f5a97f&style=for-the-badge"></a>
	<a href="https://github.com/catppuccin/rex/contributors"><img src="https://img.shields.io/github/contributors/catppuccin/rex?colorA=363a4f&colorB=a6da95&style=for-the-badge"></a>
</p>

A port of Catppuccin's soothing pastel themes for the Rex terminal.

<p align="center">
	<img src="assets/preview.webp"/>
</p>

## Previews

<details>
<summary>🌻 Latte</summary>
<img src="assets/latte.webp"/>
</details>
<details>
<summary>🪴 Frappé</summary>
<img src="assets/frappe.webp"/>
</details>
<details>
<summary>🌺 Macchiato</summary>
<img src="assets/macchiato.webp"/>
</details>
<details>
<summary>🌿 Mocha</summary>
<img src="assets/mocha.webp"/>
</details>

## Usage

1. Download the file for your flavor(s) from [themes](./themes).
2. Do one of the following in Rex:
   - Open **Settings > Theme** and click **Import**
   - Run **Import Theme File** from the command palette, and choose the file.
   - With remote control enabled, run `rex do client.theme.import path="/full/path/to/your-flavor"`

Latte will automatically register as a light theme, the others as dark.

## Differences from base catppuccin

- The themes set `palette-generate` and `palette-harmonious` (like Rex's built-in themes), so colors 16–255 are automatically generated based on the other colors in the theme. The **Use extended theme palette** switch in the settings controls this behavior.

## Building

The themes are generated from [`rex.tera`](./rex.tera) with [whiskers](https://github.com/catppuccin/whiskers) (via [mise](https://mise.jdx.dev/)):

```sh
mise install
mise exec -- whiskers rex.tera
```

## 💝 Thanks to

- [zxaos](https://github.com/zxaos)

&nbsp;

<p align="center">
	<img src="https://raw.githubusercontent.com/catppuccin/catppuccin/main/assets/footers/gray0_ctp_on_line.svg?sanitize=true" />
</p>

<p align="center">
	Copyright &copy; 2021-present <a href="https://github.com/catppuccin" target="_blank">Catppuccin Org</a>
</p>

<p align="center">
	<a href="https://github.com/catppuccin/catppuccin/blob/main/LICENSE"><img src="https://img.shields.io/static/v1.svg?style=for-the-badge&label=License&message=MIT&logoColor=d9e0ee&colorA=363a4f&colorB=b7bdf8"/></a>
</p>
