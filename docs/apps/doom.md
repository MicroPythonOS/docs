# Doom

Doom (the shareware episode, *Knee-Deep in the Dead*) runs on ESP32-S3 and
ESP32-P4 badges and on the desktop from one package,
`com.micropythonos.doom`. It is not preinstalled: install it from the App Store
or [BadgeHub](badgehub.md).

One package carries both engines and the installer keeps only the one the
device can run:

| Host | Engine file | How it runs |
|------|-------------|-------------|
| ESP32-S3 badge | `esp32s3.xip` | flash-resident core, mapped from a littlefs2e extent and executed from flash through the cache |
| ESP32-P4 badge | `module_rv32imc.mpy` | MicroPython native module, mapped into PSRAM and executed from there; one build for both chip revisions |
| x86-64 desktop | `module_x64.mpy` | MicroPython native module |

The ESP32-S3 engine is too large for the available **internal** executable
RAM, so its shipping app uses a flash-resident core: the App Store writes it
into a contiguous extent at install time, a preloaded factory image already
carries it as one, and the loader maps it where it was linked. There is no
first-launch conversion in either case; only a copy that was sideloaded as an
ordinary file is converted once (with a "Preparing engine" screen, after
defragmenting room for it). A MicroPythonOS with the PSRAM native loader can
also run a sideloaded Xtensa natmod (`module_xtensawin.mpy`) on a MaTouch.
That is an explicit demo choice, not a second shipping path: the chooser is
not part of the AppStore manifest, stores no preference, and never falls back
silently. The core remains the default ESP32-S3 badge engine. The natmod
allocates its zone per session from C heap and frees it on stop, so leaving the
demo does not leak the block into the next launch.

The ESP32-P4 has no core build and runs the engine as a MicroPython native
module instead: the firmware maps the `rv32imc` module executable in PSRAM
(`0.24.0` or newer). One module serves both ESP32-P4 chip revisions. On a
Waveshare v3.2 board it ran at about **25–36 fps**.

The shareware WAD ships deflated as `doom1.wad.zip` and is unpacked into RAM at
each launch (PSRAM is volatile) - nothing is ever written to storage. The
inflated bytes come from a buffer outside MicroPython's garbage collector, so
the space goes back to the heap when the game stops and the core's 3 MiB zone
still has one contiguous block on the next launch. A first launch costs a few
seconds with an "Unpacking WAD" screen. A plain `doom1.wad` — next to the app,
at `/doom1.wad`, or on the SD card under `/sdcard/doom1.wad` — is used as a
file instead and skips the unpack.

## Requirements

- An ESP32-S3 badge needs a MicroPythonOS with littlefs2e extent support: the
  app checks for it and says "Doom needs a newer MicroPythonOS" instead of
  failing silently. The package is listed for ESP32-S3 and ESP32-P4 badges and
  x64 desktops; there is no engine for classic ESP32, ARM64 or the web build
  yet. The ESP32-P4 module needs MicroPythonOS 0.24.0 or newer (0.25.0 or newer
  on a v3.x chip) and works on both chip revisions; it was run on a v3.2
  board.
- Sound needs an i2s output. On a piezo-only board Doom is silent on purpose:
  11 kHz broadband effects through a resonator are a screech.

## Controls

Hold the badge sideways while playing.

| Touch | Action |
|-------|--------|
| left half | joystick: touch anywhere and drag from there - left/right turns, up/down walks |
| right, bottom | fire (**FIRE/ENTER**; hold to keep shooting) |
| right, middle | use / open (**OPEN/USE**) |
| right, top | menu / back (**MENU**); **hold it** for the licenses |

The touch controls are outlined and labelled for a few seconds at start and
whenever the menu opens, so the hint never costs a frame while playing. The
joystick has no fixed centre: the point where your thumb lands is the centre,
and the four directions are relative to it.

| Button | Action |
|--------|--------|
| arrows / joystick | turn and walk |
| Enter / A | use, open doors, select in menus |
| B / space | fire, and select in menus |
| Y | Doom's menu |
| X / Esc | back to the launcher |

A pad with only one button (a board whose keypad sends just Enter, Back, or
Next/Prev - the Freenove and Squixl BOOT key, the M5Stack Fire's middle button,
the two-button LilyGo) uses that button as the action button: it fires and
opens for as long as it is held, and selects in Doom's menus. The menu stays on
the touch band. A pad that has a fire button of its own - the fri3d badges' B -
keeps every button on the map above.

Saving works with the touch controls alone: an empty save slot is prefilled
with `DOOMPERSON`, and fire also sends Enter, the only key the save-name prompt
accepts. Saves and settings live in `prefs/com.micropythonos.doom/`.

## Licenses

The engine is GPL v2 or later; the complete corresponding source is
<https://github.com/MicroPythonOS/MicroPythonOS/tree/main/c_mpos/doom>.
`DOOM1.WAD` is id Software's shareware episode, distributed unmodified and
free of charge. The app shows both notices (hold the menu touch area), and
[`doom_legal.py`](https://github.com/MicroPythonOS/MicroPythonOS/blob/main/internal_filesystem/apps/com.micropythonos.doom/doom_legal.py)
in the app carries the text.

## Notes for developers

- The package is flat (eight files; no directories inside the app) because
  every littlefs directory costs about 8 KiB of metadata.
- The engines are built with `./scripts/build_doom_app.sh`; see
  [Native C/C++ Apps](native-apps.md) for the core/native-module split.
- The installer's `"native"` selection and the install-time extent are
  described in [Publishing Apps](publishing-apps.md#native-engines-in-one-package).
