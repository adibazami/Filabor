# Filabor
A simple and lightweight file manager 
# Disclaimer
This is the first app I’ve created that I’ve published on GitHub, so there may be a lot of bugs and features that aren’t quite polished or up to the standards of a file manager.
# Filabor

An Android file manager and utility app built with Kotlin and Jetpack Compose, developed by **adibazami**.

## Features

* **File & Media Management**
  * Category browsing for Images, Videos, Music, Documents, and Apps with 64 KB buffered copy, move, delete, rename, text editing, and ZIP compression/extraction
  * Switchable layouts—List, Compact, 2-Column Grid, 3-Column Grid, and Gallery—with thumbnails for images, video frames, music artwork, and APK icons
  * Dual-tab mode with horizontal swipe switching and adjustable category bar position
* **Themes & Liquid Glass**
  * Liquid Glass surfaces using an AGSL runtime shader with multi-layer fallback, tilt response, custom glass wallpaper, and intensity controls
  * Eight theme categories—Basic, Color, Catppuccin, Classics, Night Mode, Metro, Glass, and AI (Gemini, Claude, ChatGPT)—across Light, Dark, and AMOLED modes
  * Built-in fonts, custom `.ttf`/`.otf` loading, and 31-language support
* **Root & Shizuku**
  * Superuser (`su`) and Shizuku status checks, shell console, and access to restricted folders such as `Android/data` and `Android/obb` via `/data/media/0`
* **Utilities & Filabor Capt**
  * Calculator, 118-element Periodic Table, Physics & Converter (formula calculator, physics notes, and unit converter), GPS & Compass, Weather & Humidity, toggleable Prayer & Iftar Times, Multi-Calendar (Gregorian, Hijri, Javanese, Chinese, Saka/Reiwa/JDN), and Contacts
  * **Filabor Capt**: class schedules (timeline and weekly), tasks and exams, bag packing checklist, daily uniform and class duty lists, Pomodoro timer, and weekly study analytics
  * Trash (`.FilaborTrash`), quick notes with `.txt` export, Google Photos actions, local Wi-Fi server and FTP/remote profiles, and RAM/cache cleanup

## Structure

* `MainActivity.kt` — file browser, theme and layout handling, and main screen
* `LiquidGlassExpressive.kt` — Liquid Glass rendering, tilt sensor, and tool dock
* `FilaborTools.kt` & `FilaborMoreTools.kt` — calculator, periodic table, physics/converter, GPS, weather, prayer/iftar times, calendars, and contacts
* `FilaborCapt.kt` — schedules, tasks, packing list, Pomodoro timer, and analytics
* `FilaborExtensions.kt` — Root/Shizuku, Trash, quick notes, Google Photos, remote/FTP, RAM/cache cleaner, and Credits/Donate

## Building

1. Open the project in Android Studio and let Gradle sync.
2. Update `versionCode` and `versionName` in `app/build.gradle.kts` when cutting a new build.
3. Build an APK or signed App Bundle via **Build → Build Bundle(s) / APK(s)** or **Build → Generate Signed App Bundle / APK...**.
4. Install on your device and grant **All files access** to browse storage.

## Author

**adibazami**
