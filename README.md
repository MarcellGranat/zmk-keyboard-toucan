# ZMK config for beekeeb Toucan Keyboard, with Hungarian accents

[The beekeeb Toucan Keyboard](https://beekeeb.com/toucan-keyboard/) is a wireless split 42-key column-stagger keyboard with a display and a trackpad, with an aggressive stagger on the pinky columns. This is a fork of the upstream config with a personal layout in `config/toucan.keymap`.

## Goal

A small keyboard that stays out of the way, with three aims:

- **Hungarian letters without switching layouts.** Hold Space and tap a vowel to get á é í ó ö ő ú ü ű.
- **Terminal navigation.** Arrows, Home/End, Page Up/Down and the modifiers sit on the home row or thumbs, so they work with a tiling window manager and vim-style habits.
- **Data science and code.** Symbols, digits and function keys are one layer away, with no reaching.

It targets macOS. The accent layer relies on macOS dead keys and does not work on Windows or iOS.

## Layers

| Layer | How to reach it | What it has |
|---|---|---|
| BASE | default | letters; plain right Option on the right outer thumb (hold it for Superwhisper push-to-talk); Option on a held `D`, Ctrl on held `Z` and `.`, Shift on held `/` and on the Enter thumb |
| NAV | hold the left middle thumb | digits, arrows, Home/End/PgUp/PgDn, Bluetooth profiles, right-click (right middle thumb), left-click and drag (right outer thumb), Shift+Enter |
| SYM | hold the right middle thumb | symbols for code and regexes; the trackpad scrolls |
| ADJ | hold NAV and SYM together | function keys, volume, play/pause |
| HUN | hold Space | Hungarian accented letters |

## Examples

### Hungarian

Hold Space and tap the key. Hold the Enter thumb (Shift) as well for a capital.

| Letter | Keys |
|---|---|
| á é í ó ú | Space + `A` `E` `I` `O` `U` |
| ö ü | Space + `L` `J` |
| ő ű | Space + `;` `M` |

This needs the macOS **ABC – Extended** input source (System Settings, Keyboard, Input Sources). In terminals such as Ghostty set `macos-option-as-alt = right`, or the left Option turns into an Alt code and you get `eo` instead of ó. Plain ABC covers á é í ó ú ö ü but not ő and ű. ő and ű use Option + `J`, so no other shortcut on your Mac can use it.

### Terminal navigation

- Hold NAV, tap `H` `J` `K` `L` for left, down, up, right.
- Hold NAV, tap `N` `M` `,` `.` for Home, Page Down, Page Up, End.
- Hold `D` for Option, for example Option + `H` / `L` to move focus in [AeroSpace](https://github.com/nikitabobko/AeroSpace), or Option + a digit for a workspace.
- Hold NAV and tap the Enter thumb for Shift + Enter, a new line in chat boxes.

### Data science

- Hold SYM, tap the left top row for `^ & * ( )`: powers, masks and function calls.
- Hold SYM, tap the right home row for `- = [ ] \`: column selection and regex escapes.
- Hold SYM, tap the right top row for `! @ # $ %`, and the right bottom row for `_ + { } | ~`: dictionaries, pipes and shell tricks.
- Hold NAV and SYM for the function keys: F1 to F3 on `X` `C` `V`, F4 to F6 on `S` `D` `F`, F7 to F9 on `W` `E` `R`.

## Build

GitHub Actions builds the firmware with the usual ZMK user-config workflow (`.github/workflows/build.yml`). To build on your own machine, use [west](https://docs.zephyrproject.org/latest/develop/west/index.html) with the Zephyr SDK and the targets in `build.yaml`:

- left half (central, with ZMK Studio): `toucan_left rgbled_adapter nice_view_gem`
- right half (trackpad): `toucan_right rgbled_adapter`
- `settings_reset`, only for re-pairing the halves

Flash by double-tapping the reset button on the XIAO and copying the `.uf2` onto the drive that appears. Keymap changes only need the left half.

A layout saved in [ZMK Studio](https://zmk.studio) overrides the flashed keymap until you use "Restore Stock Settings".

# License

The code in this repo is available under the MIT license.

The included shield nice_view_gem is modified from https://github.com/M165437/nice-view-gem licensed under the MIT License.

ZMK code snippets are taken from the ZMK documentation under the MIT license.

The embedded font QuinqueFive is designed by GGBotNet, licensed under under the SIL Open Font License, Version 1.1.
