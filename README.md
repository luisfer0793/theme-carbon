<h1 align="center">Carbon</h1>

<p align="center">
A minimalist dark theme for JetBrains IDEs, rebuilt on top of the Islands UI introduced in 2025.3.
</p>

<p align="center">
  <img src="assets/logo.svg" alt="Carbon" width="700">
</p>

## About

Carbon is a dark theme built around a calm, low-contrast palette on a deep blue-grey background.

It is based on [Carbon](https://github.com/luisfer0793/theme-carbon) by Luis Fernando Jiménez, unmaintained since 2019. This fork keeps the original colours and brings everything else up to date: the theme now inherits from **Islands Dark**, so the editor and tool windows render as rounded islands, the way JetBrains IDEs look by default since 2025.3.

- Islands UI out of the box — no extra plugin, no setting to flip
- **JetBrains Mono** as the default editor and console font
- No italics anywhere in the syntax highlighting

Requires **2025.3 (build 253) or newer**.

## Install

`Settings | Plugins | ⚙ | Install Plugin from Disk…`, pick the zip, restart the IDE, then choose **Carbon** in `Settings | Appearance & Behavior | Appearance | Theme`.

## Build

```bash
gradle buildPlugin        # -> build/distributions/carbon-theme-<version>.zip
gradle runIde             # sandbox IDE with the theme installed
```

A theme is pure resources, so the zip can also be assembled without a JDK:

```bash
./tools/package.sh
```

## Credits

Original theme and colour palette by [Luis Fernando Jiménez](https://github.com/luisfer0793).
