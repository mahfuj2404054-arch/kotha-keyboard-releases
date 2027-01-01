# Kotha Keyboard (কথা কিবোর্ড) — Releases

This is a **release-only** repository for **Kotha Keyboard** APK builds and the in-app auto-update feed (`version.json`). No source code is hosted here.

## Latest Release
- **Version:** `v2.3.1` (`versionCode 9`)
- **Download:** [Releases Page](https://github.com/mahfuj2404054-arch/kotha-keyboard-releases/releases/latest)
- **Engine:** 100% offline Bangla (`bn.tzf`) + English (`en-ru-uk.tzf`) + Auto Language ID (`tinylid.bin`) + Silero VAD + `tinypar`

## Key Features
- **Gboard Material 3 UI:** flat borderless keys, pill `?123` / `Enter`, crisp vector icons (`Shift`, `Backspace`, `Globe`, `Enter`, `☺/,`), single 45dp toolbar with 4-square Quick Tools drawer, inline 3-column `|`-divided suggestions, and circular mic button
- **Full Emoji Picker:** 1,923 latest Unicode Emoji 18.0 emojis (including Emoji 16.0, 17.0 & 18.0) across 10 category tabs (Recent, Smileys, People, Animals, Food, Travel, Activities, Objects, Symbols, Flags with 🇧🇩 first) with fast `RecyclerView` scrolling & Bangla/English keyword search
- 100% offline Bangla & English voice typing with automatic language detection
- **Personal Memory Engine** (words, bigram/trigram next-word predictions, repeated sentences, word→emoji links — auto-paused in password/OTP fields)
- Voice commands, Bangla number & currency formatting, custom context biasing
- Full bilingual UI (`বাংলা` / `English`) with instant live switcher
- Bangla Native, Avro Phonetic with suggestions, English QWERTY, Auto Numpad
- Multi-item Clipboard with Pin, Text Shortcuts, Swipe-to-Delete, One-Handed Mode
- Automatic daily update notification + in-app APK download & install

## How to Publish a Future Update
1. Build a new APK with a higher `versionCode` (signed with the **same keystore**).
2. Upload the APK to a new GitHub Release tag (e.g. `v2.2.0`).
3. Update `version.json` (`versionCode`, `versionName`, `apkUrl`, `changelogBn`, `changelogEn`).
Users will automatically receive a notification and update button inside the app!
