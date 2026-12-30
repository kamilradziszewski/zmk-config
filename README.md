# zmk-config — Ferris Sweep (Colemak-DH)

ZMK firmware for a **Ferris Sweep** (34 keys, Bluetooth, **nice!nano v2** per half),
porting the kanata Colemak-DH config from
[`kamilradziszewski/dotfiles`](https://github.com/kamilradziszewski/dotfiles) (`dot_config/kanata/`).

**Source of truth:** [Kanata home-row-mods](https://github.com/kamilradziszewski/dotfiles/tree/main/dot_config/kanata/profiles/home-row-mods).
Use the profile from the dotfiles revision that pins this submodule when comparing releases.

The **keyboard emits Colemak-DH letters directly** — keep macOS on **US-QWERTY**,
exactly like the kanata setup. The macOS side (Raycast, Leader-key, all shortcuts)
is unchanged; the keyboard just sends the same chords.

> **Shield = `cradio`.** In ZMK the classic Ferris Sweep is the `cradio` shield.
> If you actually have a **splitkb.com “Aurora Sweep”**, change `cradio_left` /
> `cradio_right` to `splitkb_aurora_sweep_left` / `_right` in
> [`build.yaml`](build.yaml) and rename `config/cradio.*` to `config/splitkb_aurora_sweep.*`.

---

## 1. Build (GitHub Actions — no local toolchain)

1. Commit and push the keymap from `keyboards/zmk-config` in the dotfiles checkout.
2. Open **Actions** in the ZMK repository. Each push runs **Build ZMK firmware**
   and produces a `firmware` artifact containing `cradio_left.uf2` and `cradio_right.uf2`.
3. After testing both halves, record the new `keyboards/zmk-config` commit in dotfiles.

`config/west.yml` and `.github/workflows/build.yml` are pinned to the same ZMK
`main` commit (`4dd95d7840eb3d5a3f59bb29fbf1ab054715ef85`) so the ZMK source
and build workflow stay on the same Zephyr 4.1 snapshot. This is a development
snapshot, not a stable release; update both pins together when choosing another
ZMK version. The nice!nano v2 target is `nice_nano@2.0.0//zmk`; the in-tree
`cradio` shield is unchanged.

## 2. Flash on macOS (Finder or Terminal)

Download and unzip the `firmware` artifact from the successful Actions run.
Flash **one half at a time**: both halves mount as `NICENANO`.

For **each half**:

1. Leave the battery switch **OFF** and connect the half to your Mac with a USB
   **data** cable. USB powers the controller; the switch does not mount the drive.
2. Double-tap the **reset** button to enter the bootloader. A USB drive named
   `NICENANO` should appear. If it doesn't, try a known-good data cable and
   double-tap **reset** again.
3. In Finder, drag the matching `.uf2` file onto `NICENANO`. Alternatively,
   in Terminal, run **only the command for the connected half**. These examples
   assume you extracted the files to `~/Downloads/firmware/`.

   **Left half:**

   ```sh
   cp -X ~/Downloads/firmware/cradio_left.uf2 /Volumes/NICENANO/
   ```

   **Right half:**

   ```sh
   cp -X ~/Downloads/firmware/cradio_right.uf2 /Volumes/NICENANO/
   ```

4. Wait for `NICENANO` to disappear as the controller reboots. Unplug USB
   and switch the battery **ON** for wireless use. Repeat from step 1 for
   the other half.

**First time only:** after flashing both halves, also flash ZMK’s
[`settings_reset`](https://zmk.dev/docs/troubleshooting/connection-issues#reset-procedure)
firmware to each half if the halves don’t pair, then re-flash the normal firmware.
Pair to macOS via **Bluetooth** (the **left** half is the central that talks to the Mac).

## 3. Edit with a GUI

- **Primary — [Nick Coutsos keymap-editor](https://nickcoutsos.github.io/keymap-editor/)**
  (web): authorize it against this `zmk-config` repo to edit ordinary key
  assignments and inspect the layers. This keymap also contains custom
  positional hold-taps and release-aware macros; review editor changes carefully
  to ensure those behavior definitions are preserved.
- **Optional — [ZMK Studio](https://zmk.studio)**: live key-swaps over USB, but it
  **only reassigns existing behaviors** — it can’t create combos / hold-taps /
  mod-morphs / macros. Enable it via the commented block in `build.yaml`.

---

## Layer reference

| # | Layer | Activation | What it does |
|---|-------|-----------|--------------|
| 0 | Base | always | Colemak-DH with bilateral opposite-hand home-row mods. Thumbs: LO=Backspace, LI=Space/Nav, RI=Enter/NumSym, RO=Tab/Forward Delete. Base-only modifier combos; **G+H = Esc**. `,`→⇧`'`, `.`→⇧`"`. |
| 1 | NumSym | hold RI from Base | Digits 1–0, coding symbols, and shifted punctuation forks. |
| 2 | Navigation | hold LI from Base | Window placement, browser history/tab shortcuts, arrows, display/media controls. Physical B toggles native Caps Lock. Q enters FKeys; Y is Play/Pause. Hold physical A and press D/F for previous/next Zellij session. |
| 3 | Apps | hold physical M from Base | One-shot (3 s) layer: each letter sends `meh`+its Colemak-DH output. Thumbs: Leader (⌃F5), Raycast (⌃F6), ⌘. |
| 4 | FKeys | Q from Navigation | F1–F12 with modifier keys; an F-key returns to Base on release; the layer expires after 3 s idle. Bottom row: Bluetooth and firmware controls. |
| 5 | Forward Delete | hold RO, then tap LI | Sends Forward Delete; all other keys pass through. |
| 6–7 | Navigation Shift / Zellij Sessions | hold physical A in Navigation | A holds Shift; the conditional overlay remaps physical D/F only while Navigation is active. |

Full per-key grids are in [`config/cradio.keymap`](config/cradio.keymap).

**Base digits:** Tap physical `Q W E R T Y U I O P` for `q w f p b j l u y ;`.
Hold one alone for 1 second to send `1 2 3 4 5 6 7 8 9 0` respectively, once.
Pressing another key before the timeout selects the letter immediately.

**Punctuation:** With either Shift active, physical comma, period and slash
send `'`, `"` and `?` on Base and NumSym. Shifted NumSym `J`, `K` and `N`
send `<`, `>` and `=`. For same-hand punctuation, let Shift engage first.

**FKeys bottom row (physical QWERTY positions):** `C V B N M` select Bluetooth
profiles 1–5, and `,` clears pairing for the selected profile. `X` and `.`
reboot the left and right halves respectively; `Z` and `/` put the left and
right halves into bootloader mode for flashing.

---

## Known differences from the kanata config

These are deliberate adaptations where ZMK and kanata don’t map 1:1. Test the
timing on the keyboard before relying on the new firmware.

- **Home-row mods.** ZMK uses balanced positional hold-taps with
  `hold-trigger-key-positions`, `hold-trigger-on-release`,
  `tapping-term-ms = 200`, and `require-prior-idle-ms = 150`. Both hands
  include all four thumbs as hold triggers for shortcuts such as Cmd+Space,
  Cmd+Enter and Cmd+Tab. ZMK evaluates the first release, so overlapping
  same-hand rolls can resolve differently from Kanata.
- **Thumb timing.** Thumb hold-taps and Apps use a 200 ms hold term and a
  150 ms quick-tap window for re-presses.
- **One-shot layers and shift.** Apps uses ZMK's `&sl` sticky layer with a 3 s
  timeout; the A/semicolon shift holds use sticky Shift with a 500 ms timeout
  and quick-release.
- **FKeys idle timeout.** FKeys uses a 3 s sticky-layer timeout, re-armed by
  modifier and thumb key presses. Each F-key macro holds the key
  until physical release, then switches to Base. This approximates Kanata’s
  physical-idle timer; a modifier held for more than 3 s may still let the ZMK
  timeout expire.
- **Modifier combos.** The ten Base-only modifier pairs use ZMK combos with
  `slow-release`, so the modifiers remain held until both combo keys are
  released. Their 25 ms window matches Kanata’s configured chord timeout.
- **Keyboard backlight.** Navigation `.` and `/` send standard consumer
  keyboard brightness down/up, not Kanata's Apple-specific events. macOS
  may ignore them. Display brightness remains on physical `C` and `V`.
- **Right-hand modifiers** use ZMK’s `RSHFT`/`RCTRL`/`RALT`/`RGUI` variants,
  matching the Kanata profile.
- **Thumb order.** Bindings assume key-positions `30 31 32 33` =
  left-outer, left-inner, right-inner, right-outer (LO/LI/RI/RO). If a hand’s two
  thumb keys feel swapped, swap those two bindings in each layer (30↔31 and/or
  32↔33) — it’s the most build-dependent detail.
