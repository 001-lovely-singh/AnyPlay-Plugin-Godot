# 🎮 Any Play – Godot Plugins

Two small companion apps for **[Any Play](https://001-lovely-singh.github.io/)** that let you play **Godot 3 and Godot 4 games** on your Android phone – straight from a game folder or straight from a `.zip` / `.pck` file, with on-screen touch controls.

> These plugins are **not standalone apps**. You open a Godot game inside Any Play, and Any Play hands it over to the matching plugin.

## 📥 Downloads

| Plugin | For games made with | Min. Android | Download |
|---|---|---|---|
| **Godot 3 Plugin** | Godot 3.x | 4.4 | [AnyPlay-Godot3-Plugin.apk](https://github.com/YOUR_GITHUB_USERNAME/AnyPlay-Plugin-Godot/releases/download/v1.0/AnyPlay-Godot3-Plugin.apk) |
| **Godot 4 Plugin** | Godot 4.x | 5.0 | [AnyPlay-Godot4-Plugin.apk](https://github.com/YOUR_GITHUB_USERNAME/AnyPlay-Plugin-Godot/releases/download/v1.0/AnyPlay-Godot4-Plugin.apk) |

Godot 3 and Godot 4 are different engine versions, so install the plugin that matches your game (or both, they can be installed side by side).

All releases: [Releases page](https://github.com/YOUR_GITHUB_USERNAME/AnyPlay-Plugin-Godot/releases)

## 📦 Technologies

- `Godot 3.x` (Godot 3 plugin)
- `Godot 4.x` (Godot 4 plugin)
- `Java`
- `Kotlin`
- `GDScript`
- `Gradle`

## 🦄 Features

- **Play from a folder** : point Any Play at an exported Godot game folder and it runs in place.
- **Play straight from a `.zip` / `.pck`** : no extracting first.
- **On-screen gamepad & keyboard** : a D-pad and buttons plus a full keyboard overlay, in the same look as Any Play.
- **Editable layout** : move, resize, recolor, copy or delete buttons, and add your own. Your layout is saved per game on your device.
- **No ads, no account, no tracking** : the plugins are just game players.

## 🎯 How It Works

1. You open a Godot game in Any Play.
2. Any Play starts the matching plugin and tells it where the game is (a folder, a `.zip` or a `.pck`).
3. The plugin checks it has file access, then starts the Godot engine and runs the game from there.

## ⚠️ Limitations

- Only **exported** games work (a `.pck`, or a zip made from an export). A raw Godot project (source) will not run.
- A game must be run by a plugin with the same engine major version (Godot 3 game → Godot 3 plugin, Godot 4 game → Godot 4 plugin).
- Games that depend on Windows-only libraries (DLLs, GDNative, GDExtension) will not work on Android.
- Games that only support a physical gamepad may not respond to the on-screen keyboard buttons.
- Save files created with `user://` are stored in the plugin's app storage on Android.

## 🚀 Installing

1. Download the APK you need from the table above.
2. Open it. If Android asks, allow **"Install from unknown sources"** for your browser or file manager.
3. Install it.
4. Open a Godot game from **Any Play** – it will start the plugin for you.
5. The first time, the plugin asks for **"All files access"**. It needs this to read the game you chose. Allow it and come back.

> ⚠️ **Play Protect / "unknown app" warning:** Android shows this for any app installed outside the Play Store. It does not mean something is wrong.

## 🔒 Privacy

The plugins don't collect, store or send personal information, don't show ads, and have no account or analytics. They need file access only to read your game. Full details are in the Privacy Policy on the [Any Play website](https://001-lovely-singh.github.io/).

## 📄 Licenses

These plugins are built on **[Godot Engine](https://godotengine.org/)**, which is free software under the MIT license, and contain third-party components under their own licenses.

- License of the Godot 3 plugin: [`GODOT-3-LICENSE.txt`](GODOT-3-LICENSE.txt)
- License of the Godot 4 plugin: [`GODOT-4-LICENSE.txt`](GODOT-4-LICENSE.txt)
- Source code of Godot: [github.com/godotengine/godot](https://github.com/godotengine/godot)
- Third-party licenses: [godotengine.org/license](https://godotengine.org/license/)

The games you play with these plugins belong to their own creators and have their own licenses.

Any Play and these plugins are independent projects. They are **not affiliated with or endorsed by** the Godot Engine project.

## 📬 Contact

[Join the Discord](https://discord.gg/Y9Yjsn5yDP)
