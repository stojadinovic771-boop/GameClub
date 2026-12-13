# GameClub 1.2.0

Project page: https://github.com/stojadinovic771-boop/GameClub

## Download

**`GameClub_Setup.exe`** (attached below). Run it — it installs over the old version, and your settings, covers and play stats are kept.
GameClub isn't code-signed: if SmartScreen warns you, choose *More info* → *Run anyway*.

## What's new

- **Controls page in Settings:** every controller button and keyboard key in one table, plus the shortcuts that work outside GameClub. Switch pages with LT / RT and scroll with the D-pad. Controller buttons follow your button style (Xbox, PlayStation or Nintendo).
- **Controller status moved to the bottom bar:** *Connected* / *Disconnected* with battery %, on the right side. The top bar now shows only the clock and the tabs.
- **Cleaner bottom bar:** the F1 hint was removed — F1 still opens the full help.

## Known limits

- Windows only.
- Unsigned: Defender or SmartScreen may warn on first run.
- UAC prompts and the sign-in screen need a keyboard or mouse.

## License

Free for personal and noncommercial use — [PolyForm Noncommercial 1.0.0](LICENSE.md).

---

# GameClub 1.1.0

## What's new

- **One top bar:** clock on the left, tabs in the middle, controller status on the right — *Connected* / *Disconnected* with battery %.
- **Games with a launch screen** (*Halo: Campaign Evolved*, *RoboCop: Rogue City*) no longer bring GameClub back while they load or switch to full screen.
- **Controller mouse on game launchers:** a game's own launcher window that isn't full screen (e.g. *Shadow of the Tomb Raider*) can be used with the pad.

## Removed

- **Controller on UAC & Sign-in.** It needed a task running as SYSTEM from boot, which Microsoft Defender flagged (`Behavior:Win32/Persistence.A!ml`). The old task is removed automatically the first time 1.1.0 starts.

---

# GameClub 1.0.0

The first public release — a controller-first game launcher for Windows 10 / 11.

- Apps, PC Games and Emulation tabs filled from a folder of shortcuts, with SteamGridDB covers.
- Categories rail (VIEW): categories from subfolders, Emulation systems detected automatically, or set by hand.
- Game menu for emulators: hold VIEW + START to resume or close an emulated game.
- Desktop mouse and on-screen keyboard (VIEW + X).
- Bluetooth pairing without a keyboard for controllers, and headphone pairing with automatic sound switching.
- Hidden mouse pointer over full-screen games while you use the pad.
- Xbox / PlayStation / Nintendo button styles, accent colours, wallpaper background.
