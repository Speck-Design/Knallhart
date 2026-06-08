# Life Counter — Waveshare ESP32-S3-Knob-Touch-LCD-1.8

ESP-IDF 5.5 + LVGL 9.2 commander-damage life counter for the 360×360 ST77916
QSPI knob board (CST816 touch, built-in rotary encoder).

## Build & flash

```bash
cd life_counter_knob
idf.py set-target esp32s3
idf.py build
idf.py -p /dev/ttyACM0 flash monitor
```

The component manager pulls `lvgl/lvgl ~9.2.2`, `espressif/esp_lcd_st77916`, and
`espressif/knob` automatically on first build.

## How it works

- **Centre number** = the active counter. **Tap it** to cycle modes:
  `LIFE → COMMANDER → POISON → ENERGY → COUNTER`.
- **Rotate the knob** to change the active value (lethal thresholds colour the
  number red: life ≤ 0, poison ≥ 10).
- **8 ring slots** = commander damage from each opponent. **Tap a slot** to
  select it (accent ring); the knob then edits that slot. Tap again to deselect
  and return to editing the centre. Slots turn red at 21 (lethal).
- **MON** (top) toggles monarch.
- **RESET** (bottom) starts a new game: life → default, all counters cleared.

Brightness and default life persist in NVS (`storage.c`).

## Spots you'll likely tune on first boot

These depend on your exact panel/cabling — all isolated and commented:

- **Colours inverted / wrong order** — `display.c`, in `display_init`:
  `esp_lcd_panel_invert_color(s_panel, true)` and the `rgb_ele_order` field.
  Flip `invert` or switch `RGB`↔`BGR` if colours look off.
- **Image mirrored / rotated** — `display.c`: `esp_lcd_panel_mirror(s_panel, x, y)`
  and add `esp_lcd_panel_swap_xy(s_panel, true)` if needed.
- **Byte-swapped pixels** — `display.c` `flush_cb`: comment out
  `lv_draw_sw_rgb565_swap(...)` if colours look like noise/wrong endianness.
- **Touch taps land mirrored** — `touch.c` `touch_read_cb`: flip/swap `x`/`y`
  to match the display orientation above.
- **Knob direction reversed** — `encoder.c`: set `default_direction = 1`.

## Notes / assumptions

- **Encoder push-button:** the confirmed pin map for this board has only the
  A/B quadrature pins (8/7), no separate switch line, so navigation is handled
  by touch (tap centre = mode, tap slots = select). If your unit does expose a
  knob press, tell me the GPIO and I'll wire it to "cycle selection".
- **Fonts:** uses LVGL's built-in Montserrat (48/24/16/14) so it builds with no
  extra assets. To drop in your custom Poppins BPP=4 fonts, add the font `.c`
  files to `main/`, declare them, and swap the `&lv_font_montserrat_*` references
  in `ui.c`.
- **Display init commands:** uses the ST77916 driver's built-in default init
  sequence (`init_cmds = NULL`). If your panel needs the exact vendor table from
  the Waveshare demo, we can pass it via `st77916_vendor_config_t.init_cmds`.
- **Settings screen** (brightness slider, 20/40 default-life toggle, SAVE) isn't
  in this build yet — the plumbing (`storage.c`) is ready; it's the natural next
  step to port from the 240×240 version.
# Knallhart
