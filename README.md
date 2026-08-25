<h1 align="center">Carbon Theme</h1>

<p align="center">
A minimalist dark theme for JetBrains IDEs, rebuilt on top of the
<b>Islands</b> UI introduced in 2025.3.
</p>

---

## What this fork changes

This is a fork of [luisfer0793/theme-carbon](https://github.com/luisfer0793/theme-carbon),
which has been unmaintained since 2019. The Carbon palette is untouched; everything
around it was brought up to date:

- **Islands UI out of the box.** The theme declares `"parentTheme": "Islands Dark"`, so the
  editor and tool windows are rendered as rounded islands on a lighter window background —
  no extra plugin and no `Appearance` toggle required.
- **JetBrains Mono by default** for both the editor and the console, ligatures on.
- **Zero italics.** Every italic and bold-italic font style was removed from the color
  scheme, including the ones Carbon used to inherit silently from its parent scheme
  (`Darcula`) — comments, static members, inlined debugger values, TODOs and friends.
- **New UI keys.** Main toolbar, project tabs, tool window stripes, run widget, terminal,
  inline banners and popups are colored explicitly instead of falling back to defaults.
- **Modern build.** Migrated from the old `.iml`/DevKit layout to the
  [IntelliJ Platform Gradle Plugin 2.x](https://plugins.jetbrains.com/docs/intellij/tools-intellij-platform-gradle-plugin.html),
  with resources under `src/main/resources`.

Requires **2025.3 (build 253) or newer**. There is no upper version bound.

## Install

**From a zip** — download or build `Carbon-<version>.zip`, then
`Settings | Plugins | ⚙ | Install Plugin from Disk…` and restart the IDE.
Pick the theme in `Settings | Appearance & Behavior | Appearance | Theme`.

## Build

With Gradle (also builds a Marketplace-ready distribution and can run the plugin verifier):

```bash
gradle buildPlugin        # -> build/distributions/carbon-theme-<version>.zip
gradle runIde             # sandbox IDE with the theme installed
gradle verifyPlugin       # compatibility check against recommended IDEs
```

Without a JDK — a theme plugin is pure resources, so the zip can be assembled directly:

```bash
./tools/package.sh        # -> build/distributions/Carbon-<version>.zip
```

## Layout

| Path | Purpose |
| --- | --- |
| `src/main/resources/META-INF/plugin.xml` | Plugin descriptor |
| `src/main/resources/themes/Carbon.theme.json` | UI colors, Islands settings, icon palette |
| `src/main/resources/themes/Carbon.xml` | Editor color scheme, fonts |
| `gradle.properties` | Plugin version and target platform |

The plugin version lives in `gradle.properties` and is mirrored in `plugin.xml`; keep the
two in sync when releasing.

## Credits

Original theme by [Luis Fernando Jiménez](https://github.com/luisfer0793).
