<p align="center"><img src="https://raw.githubusercontent.com/manndevani/LiveWallpaper/main/docs/images/logo.png" alt="livewall icon" width="72"></p>

<h1 align="center">Roadmap</h1>

<p align="center">
  What just arrived in livewall, and what's coming. There are no dates: things ship when they are ready and tested.<br>
  Have an idea? <a href="https://github.com/manndevani/LiveWallpaper/issues/new">Open an issue</a>. Several features started there.
</p>

<p align="center">
  <a href="https://github.com/manndevani/LiveWallpaper/releases/latest"><img alt="Latest version" src="https://img.shields.io/github/v/release/manndevani/LiveWallpaper?label=latest&style=for-the-badge"></a>
  <img alt="Free forever" src="https://img.shields.io/badge/free-forever-2a78d6?style=for-the-badge">
</p>

## ✅ Just released

| Version | What it does |
|---|---|
| **0.9.1** · No Wallpaper Engine needed | Scenes play with livewall's own versions of every file they take from Wallpaper Engine. livewall never reads Wallpaper Engine's folder, even when it is installed. |
| **0.9.0** · Closer to Wallpaper Engine | Scenes play without Wallpaper Engine installed. Puppets' arms and legs reach for their targets as in Wallpaper Engine, particle effects inside other effects get the right settings, and text has the right line spacing. |
| **0.8.0** · Wallpaper Engine scenes | Plays scenes from the Steam Workshop with livewall's own player (Windows only). Of 62 Workshop scenes tested, 48 look the same as in Wallpaper Engine (or as close as Wallpaper Engine is to itself). Settings is easier to read: one font, plain words, brighter grey text and a Scenes tab. |
| **0.7.0** · Easier for everyone | Settings works with the keyboard and with Narrator and other screen readers, follows Windows' high-contrast themes and text size, can undo removing a wallpaper, and shows its version. If livewall ever stops unexpectedly, it starts the wallpaper again and offers to report it. |
| **0.6.0** · Change wallpaper | livewall moves on to the next wallpaper by itself: every 5 minutes up to once a day, or each time you sign in, in order or shuffled. It waits while the wallpaper is paused. *Next wallpaper* in the tray menu moves on right away. |

## 🛠️ Next

- **Scenes use about half the memory:** 60–140 MB once a scene has settled, instead of up to 390 MB. Already done, in the next version.
- Making more Workshop scenes look exactly as in Wallpaper Engine. [Tell us](https://github.com/manndevani/LiveWallpaper/issues/new) about one that looks different: Settings → *Scene options* → **Report it**.

## 🗺️ Later

| Feature | What it means for you |
|---|---|
| 🍎 **macOS and Android** | Both are planned and will reuse the same built-in wallpapers. |
| 📱 **iPhone and iPad** | iOS doesn't allow live wallpapers, so the plan is to export a wallpaper as a video or Live Photo. |
| 🖥️ **Change wallpaper for each screen** | Today rotation changes the wallpaper shown on all screens, but not a screen that has its own. |
| 🔒 **Lock screen picture follows Change wallpaper** | Today it stays on the wallpaper it was set to. |
| 🎨 **Easier sharing to the Community gallery** | A simple form instead of a pull request. |
| 🛡️ **Code signing** | So Windows stops showing the "Windows protected your PC" warning. We'll apply again once the project is better known. |

## 🚫 Won't be added

| What | Why |
|---|---|
| 🔇 **Sound** | Wallpapers stay silent by design. |
| 🧩 **Running programs that come with a wallpaper** | This keeps your PC safe, so Wallpaper Engine's *application* wallpapers (which are programs) can't be shown. Its scenes can: livewall draws them itself. |
| 🪶 **Anything that costs more while you aren't looking** | Pausing when nobody can see it is the whole point. |
