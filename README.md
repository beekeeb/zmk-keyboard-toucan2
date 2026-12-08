# ZMK config for beekeeb Toucan2 Keyboard

[The beekeeb Toucan2 Keyboard](https://beekeeb.com/introducing-toucan2/) is a wireless split 42-key column‑stagger keyboard that a display and a trackpad, with an aggressive stagger on the pinky columns.

# Customizations

- **Keymap**: [config/toucan.keymap](config/toucan.keymap)
- **General configs**: [boards/shields/toucan/toucan_left.conf](boards/shields/toucan/toucan_left.conf) and [boards/shields/toucan/toucan_right.conf](boards/shields/toucan/toucan_right.conf)
- **Swipe shortcuts**: the `swipe_button_mapper` node in [boards/shields/toucan/toucan.dtsi](boards/shields/toucan/toucan.dtsi)
- **Invert scroll / trackpad settings**: the `tps43_trackpad` node in [boards/shields/toucan/toucan_right.overlay](boards/shields/toucan/toucan_right.overlay)

# Personal Corne v4 keymap

`config/toucan.keymap` carries the Corne v4 bindings, including home-row mods
(balanced, 200 ms tapping term, 175 ms quick tap, 125 ms prior idle), modifier
aliases, the six original Corne v4 layers, and a Mouse layer.

| Index | Layer | Display name | Hold from Base |
| --- | --- | --- | --- |
| 0 | Base | `BAS` | Default |
| 1 | Symbols | `SYM` | Enter or Space |
| 2 | Numbers | `NUM` | G or H |
| 3 | Functions | `FUN` | T or Y |
| 4 | Navigation | `NAV` | Caps Lock |
| 5 | General | `GEN` | Z or period |
| 6 | Mouse | `PTR` | Tab |

The Caps Lock/Navigation thumb key uses a dedicated hold-tap: a tap sends
Caps Lock with a 100 ms key-down duration to accommodate macOS's short-press
filter, while holding still activates Navigation after the existing 200 ms
hold-tap decision window. Other layer-tap keys keep their existing behavior.
The owner confirmed that this adjustment resolves the Caps Lock issue on macOS.

The six outer-column keys remain disabled, as in the Corne configuration.
The Functions-layer underglow toggle is inactive unless
`CONFIG_ZMK_RGB_UNDERGLOW` is enabled; Toucan2's status LED is a separate feature.

Hold the left middle thumb key (Tab) to enter Mouse; tap it to send Tab.
Release it to leave Mouse. Touching the trackpad does not change layers.
The Mouse layer follows the Dilemma click/modifier positions: F is left click,
S is right click, G is middle click, D is Ctrl, A is Ctrl+Shift, Z is Alt,
X is Shift, C is Alt+Shift, Escape is MEH, and W is Hyper. Positions refer to
Base-layer keys. Hold Tab and F while moving a trackpad finger to drag, then
release F before Tab. Other Mouse-layer keys are disabled except the transparent
Tab position. Dilemma's drag-scroll and sniping keys are not included.

Trackpad clicks and gestures work independently of the Mouse layer. The
original scroll override still applies on layers 1 and 2 (Symbols and Numbers).
Pointer movement is scaled to 1.5× using `&zip_xy_scaler 3 2` in `toucan.dtsi`.
Trackpad press-and-hold dragging uses a 300 ms recognition threshold (reduced
from 500 ms). Hold your finger in place until the gesture is recognized, then
move to drag. Keyboard-held left click does not depend on this threshold.
Other trackpad gestures, driver sensitivity, scroll scaling, split transport,
display, and power settings remain the Toucan2 defaults. The default shield keymap
remains available when no personal keymap is supplied.

## Keymap diagram

![Toucan2 keymap showing all seven layers](docs/toucan-keymap.svg)

For dual-function keys, the center label is the tap action and the bottom label
is the hold action. Pink keys show where to hold to enter each layer. The
`▽` symbol marks a transparent key that inherits its binding from a lower layer.

Regenerate the diagram from the repository root with [keymap-drawer](https://github.com/caksoylar/keymap-drawer) 0.23.0.

```sh
keymap -c docs/keymap-drawer.yaml parse -z config/toucan.keymap |
  keymap -c docs/keymap-drawer.yaml draw -j config/toucan.json -o docs/toucan-keymap.svg -
```

# Verification

GitHub Actions builds all three entries in `build.yaml` on push and pull request:
left with the display and Studio, right with the trackpad, and settings reset.
Before merging, require all three builds to succeed and download their firmware
artifacts. See [local verification](docs/verification.md) for build commands and
results.

After flashing both halves, check every layer entry listed above, home-row
modifiers, Bluetooth/output selection, and the bootloader/reset bindings.
Confirm that touching the trackpad does not change layers, tapping Tab sends Tab, and holding Tab activates Mouse until released. Check the F/S/G mouse
buttons, modifier combinations, and text/window dragging with Tab+F.
Check movement, taps, hold/drag,
two-finger scrolling, zoom, and three-finger swipes, plus scrolling while Symbols
or Numbers is held. Hardware behavior requires testing on the keyboard.
For trackpad-only dragging, check text selection and window movement with the
shorter hold, and confirm ordinary taps/pauses do not cause unwanted drags.

# License

The code in this repo is available under the MIT license.

The included shield nice_view_gem is modified from https://github.com/M165437/nice-view-gem licensed under the MIT License.

The linked trackpad module is based on https://github.com/geeksville/zmk_driver_azoteq

ZMK code snippets are taken from the ZMK documentation under the MIT license.

The embedded font QuinqueFive is designed by GGBotNet, licensed under under the SIL Open Font License, Version 1.1.
