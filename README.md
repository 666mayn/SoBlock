# SoBlock Deluxe

**v1.0.0, Monolith Build**

A retro-flavored falling-block puzzle game with CRT filters, combo
chains, and an unlockable skin vault. This is the **first game ever
built in Monolith**, made by **MaynGames / 666mayn**.

## About the game

Stack the falling pieces, clear lines, and chase a high score on a
15 x 17 board that speeds up as you level.

- **Two difficulties:** Easy and Hard, each with its own speed curve.
- **Combos:** chain line clears for escalating combo sounds and bonuses.
- **Block Vault:** unlock "MO" skins as you play.
  - *Common:* Original Mo
  - *Rare:* unlocked by single-run score (10K, 50K, 100K, 1M), such as
    Neon Pulse, Chromewave, Voidglass, and Supernova
  - *Legendary:* unlocked by lifetime lines cleared (150, 1,500,
    3,000, 10,000), such as Ember, Glacier, Stormforge, and Eternal
- **CRT filters:** multiple retro screen effects, adjustable in settings.
- **Controls:** keyboard, mouse, and gamepad support with rebindable keys.
- **High scores and leaderboard.**
- **Custom music:** drop `.mp3` or `.ogg` files into the `music/` folder
  and the game picks them up automatically.
  *Warning: don't add single tracks longer than 9 minutes, or the game
  may crash.*
- **Discord Rich Presence** support.

## Running it

**Windows:** run `SoBlockSetup.exe`, or extract the build and run `SoBlock.exe`
(keep the `.dll` files next to it).

**Linux:**
1. Install [LÖVE](https://love2d.org) **12.0** (the same version the game was built with).
2. Keep `SoBlock.love` and the `music/` folder together in one folder.
3. Run `love SoBlock.love`.

If you use an AppImage build: `chmod +x SoBlock-x86_64.AppImage`, then run it.
If it won't start, install `libfuse2` or run it with `--appimage-extract-and-run`.
Discord Rich Presence is Windows-only and is skipped automatically on Linux.

## Built with

Made in **Monolith** by **MaynGames / 666mayn**. The build bundles the
LÖVE runtime and other third-party libraries, which stay under their own
licenses.

## License

Source is available for **educational purposes only**. You may play,
read, and learn from it, but you may **not reshare, redistribute, or sell**
it or any derivative. See [LICENSE](LICENSE) for the full terms.

---

© 2026 MaynGames (666mayn)
