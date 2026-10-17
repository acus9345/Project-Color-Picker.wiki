# Project Color Picker

A small desktop color picker written in Rust with [macroquad](https://github.com/not-fl3/macroquad). It works in 15 color modes, picks colors from anywhere on your screen, and keeps up to 100 saved colors.

![Project Color Picker](https://raw.githubusercontent.com/acus9345/Project-Color-Picker/ai-redesigned/assets/showcase.png)

- **`ai-redesigned`** (default branch): the redesigned version described on this page
- **`master`**: the original version

---

## Getting it running

### Windows
Open `target/debug/tool1.exe` from the repository, or build it yourself:

```
cargo run
```

### macOS
Build the app on a Mac with [Rust](https://rustup.rs) installed:

```
bash macos/build-app.sh
```

This creates `dist/Project Color Picker.app`, which runs on Apple Silicon and Intel Macs (macOS 10.15+). It isn't signed with an Apple developer account, so the first time, right-click the app and choose **Open**.

Every push also builds the app on GitHub's Mac machines. The zipped `.app` can be downloaded from the latest run on the [Actions tab](https://github.com/acus9345/Project-Color-Picker/actions/workflows/macos.yml).

### Linux
`cargo run` works. **Pick Screen** isn't available on Linux.

---

## The window

| Part | What it does |
|---|---|
| **Color plane** (big square) | Drag to pick. What the two axes mean depends on the mode (see below). |
| **Hue bar** | Picks the hue. In GRAY mode it's a brightness bar instead. |
| **Alpha bar** | Transparency, shown over a checkerboard. |
| **New / Current** | *New* is the color you're editing. *Current* is the last color you copied (or the one at launch); click it to go back to it. |
| **Pick Screen** | Picks a color from anywhere on your screen. |
| **Mode menu** | Switches between the 15 color modes. |
| **Channel sliders** | One slider per channel of the current mode, with its value next to it. |
| **Saved colors** | 100 slots, 8 visible at a time, with a scroll bar underneath. |
| **Value box** | The color written out in the current mode. Click it to type a value. |
| **# box** | The hex code. Click it to copy. |
| **Title bar toggles** | The half-circle dims out-of-range colors; the pin keeps the window on top. |

---

## Color modes

| Mode | Color plane | Sliders |
|---|---|---|
| RGBA, HEX | Saturation × brightness | R, G, B, A |
| HSL, HSLA | Saturation × lightness | H, S, L, A |
| HSB | Saturation × brightness | H, S, B, A |
| CMYK | Cyan × magenta, at the current Y and K | C, M, Y, K |
| HWB | Whiteness × blackness; the useful area is a triangle | H, W, B, A |
| OKLCH | Chroma × hue, at the current lightness | L, C, H, A |
| LAB | CIE 1931 chromaticity diagram, with the sRGB triangle | L, a, b, A |
| XYZ, xyY | CIE 1931 chromaticity diagram | X, Y, Z / x, y, Y, plus A |
| GRAY | Black to white | G, A |
| YUV | U × V, at the current Y | Y, U, V, A |
| YPbPr | Pb × Pr, at the current Y | Y, Pb, Pr, A |
| Munsell | Hue ring with the 10 hue families and the notation (e.g. `1.7G 7.5 / 13.3`) in the middle | V, C, A |

**Dimming:** on the YUV, YPbPr, OKLCH and HWB planes, the half-circle button in the title bar dims the colors a screen can't actually show, so the usable region stands out. It's off by default.

The Munsell mode is an approximation built on HSV, not real Munsell data.

---

## Controls

### Mouse
- **Drag** the color plane, the hue and alpha bars, or any slider.
- **Scroll** over a slider to nudge it one step. Scroll over the saved colors to move through them.
- **Saved colors:** click an empty slot to save the current color, click a saved one to use it, right-click to replace it, middle-click to clear it.

### Typing a value
Click the value box, type, and press **Enter**; **Esc** cancels. Clicking elsewhere applies a valid value.
- Type the numbers for the current mode, e.g. `30, 144, 255, 255` in RGBA.
- `#hex` works in every mode, including the short form `#f80`.
- A pasted `rgba(...)`-style wrapper is ignored, so you can paste a value straight from elsewhere.

### Keyboard
On macOS, **Cmd** works wherever **Ctrl** does.

| Key | Action |
|---|---|
| **Ctrl+C** | Copy the values of the current mode |
| **Ctrl+V** | Paste a color (in the current mode's format or as `#hex`) |
| **P** | Pick from the screen |
| **Esc** | Close the mode menu, cancel typing, or cancel a screen pick |

### Picking from the screen
- **Windows:** a magnifier follows the cursor. Click to pick, use the **arrow keys** to move one pixel at a time, **Esc** cancels. The picked color's hex is copied.
- **macOS:** opens macOS's own color sampler. Click anywhere to pick, **Esc** cancels. The hex is copied too.

---

## Saved settings

The app remembers your last color, mode, pin and dim setting, plus your saved colors.

| | Where |
|---|---|
| Windows, Linux | `state.txt` and `palette.txt` next to the program |
| macOS | `~/Library/Application Support/Project Color Picker/` |

`palette.txt` has one saved color per line (`r, g, b, a`) and `-` for an empty slot. You can edit it by hand.

---

## Building from source

Requires stable Rust.

```
cargo run              # debug build
cargo build --release  # optimized build
```

Window size: change `WINDOW_SCALE` at the top of `src/main.rs`. The window can also be resized freely; the UI scales with it.

Project layout:
- `src/main.rs`: the whole app (color math, UI, and the Windows / macOS specific parts)
- `assets/`: app icon and images
- `macos/`: the script that builds the `.app`, and its notes
- `.github/workflows/macos.yml`: builds and checks the macOS app on every push

---

## License

[MIT](https://github.com/acus9345/Project-Color-Picker/blob/ai-redesigned/LICENSE) © 2026 acus9345
