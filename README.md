# Joystick AntiMicroX setup (Yafizham)

Backup of the AntiMicroX 3.6.2 joystick setup for Windows, final mapping of 26 December 2026, plus the shortcut-recall practice trainer.

**Practice trainer (GitHub Pages):** https://ham144.github.io/joystick-antimicrox-setup/

The trainer shows a keyboard shortcut and asks which joystick button does it (Mode 1), or shows a joystick combo and asks which shortcut it is (Mode 2). It uses PlayStation button names only.

## Contents

| File | What it is |
|---|---|
| `profiles/yafizham-default.amgp` | Default AntiMicroX profile (△ = Windows voice typing, Win+H) |
| `profiles/yafizham-grokbot.amgp` | Profile auto-loaded while Grok Bot is focused (△ = Grok Bot voice typing, Ctrl+D held) |
| `profiles/antimicrox_settings.ini` | AntiMicroX settings: default profile and the Grok Bot auto-profile rule |
| `index.html` | Practice trainer (same file as the laptop copy `latihan-joystick.html`) |

## Controller

DragonRise PC TWIN SHOCK ("USB Joystick"). Keep the controller's **Analog** button **ON**. With Analog off, scrolling and the D-pad behave wrongly.

## Mapping (PlayStation names)

### Base, and while holding R1 (boost)

| Joystick | Result | Notes |
|---|---|---|
| Left stick | Move mouse cursor | Hold R1 for fast boost |
| Right stick up / down | Scroll | Slow, smooth scroll for reading (speed 7, Windows 1 line per notch); hold R1 for fast scroll (speed 60) |
| Right stick left / right | Not assigned | |
| × | Left click | Hold = drag; double-tap = select word |
| L3 | Left click | |
| R3 | Right click | |
| ○ | Ctrl+Backspace | Delete word; hold repeats |
| □ | Enter | |
| △ | Win+H / Ctrl+D | Win+H Windows voice typing in other apps; Ctrl+D held = voice typing in Grok Bot |
| Select | Ctrl+K | |
| Start | Esc | |
| L1 | Shift (held) | L1 + □ = Shift+Enter |
| D-pad up / down | Up arrow / Down arrow | Menu / list navigation; hold repeats |
| D-pad left / right | Ctrl+Alt+Shift+Tab / Ctrl+Alt+Tab | Sticky running-apps switcher: stays open, step with D-pad, confirm with □, cancel with Start |
| R1 | Boost | Faster cursor and scroll while held |

### Hold L2 (Ctrl layer)

| Joystick | Result |
|---|---|
| L2 + □ | Copy (Ctrl+C) |
| L2 + △ | Paste (Ctrl+V) |
| L2 + ○ | Close tab (Ctrl+W) |
| L2 + × | Select all (Ctrl+A) |
| L2 + L1 | Partial screenshot (Win+Shift+S) |
| L2 + D-pad up | Ctrl+K |
| L2 + D-pad down | Undo (Ctrl+Z) |
| L2 + D-pad left / right | Left arrow / Right arrow |

### Hold R2 (Alt layer)

| Joystick | Result |
|---|---|
| R2 | Alt (held) |
| R2 + D-pad left / right | Shift+Tab / Tab |
| R2 + D-pad up / down | Up arrow / Down arrow |

## Restore on Windows

1. Install **AntiMicroX 3.6.2**.
2. Close AntiMicroX.
3. Copy `profiles/yafizham-default.amgp` and `profiles/yafizham-grokbot.amgp` to `C:\Users\User\Documents\AntiMicroX\`.
4. Copy `profiles/antimicrox_settings.ini` to `C:\Users\User\AppData\Local\antimicrox\antimicrox_settings.ini`.
   - The settings file points to `C:/Users/User/Documents/AntiMicroX/...`. If the Windows user name is different, edit those paths.
5. Set Windows mouse wheel scrolling to **1 line per notch**: Settings → Bluetooth & devices → Mouse → "Lines to scroll at a time" = 1. Equivalent registry value: `HKEY_CURRENT_USER\Control Panel\Desktop`, `WheelScrollLines` = `1`. Sign out and back in (or restart) if scrolling does not change.
6. Start AntiMicroX and check that `yafizham-default` is loaded. Grok Bot switches to `yafizham-grokbot` automatically while it is focused.
7. Optional: put a shortcut to AntiMicroX in the Startup folder (`Win+R`, type `shell:startup`) so it starts after a restart.
8. Make sure the controller's Analog button is ON.
