# 12.3" Pro Dash (553-111) simulator

| | |
|---|---|
| Simulator version | 1.2 (Dec 7 2026) |
| Built from firmware | 6.0.269 (update-prodash-6.0.269.bin) |
| Live page | https://simulators.efisystempro.com/pro-dash-553-111/ |

## Note shown under the simulator
Simulator version 1.2 (Dec 7 2026). Holley 12.3" Pro Dash (553-111) simulator. Built from Holley Pro Dash firmware 6.0.269 (file update-prodash-6.0.269.bin; the dash's About page shows it as "SW version 6.0 build 269"), which supplies the default layouts, gauge settings, channels, backgrounds and switch art; menus, dialogs and the customize workflow follow Holley's 553-111 user manual. Gauge drawing, live data and anything Holley doesn't document are approximations. Your changes are saved in this browser. "USB" in the simulator means your computer: exports download a real layout file and imports read one. Tap the dash for the buttons; swipe left or right to change layouts, or swipe down for the main menu.

## Files in this folder
- `index.html`: the EFI System Pro header with the simulator below it. Add `?embed=1` to leave out the header (only works inside efisystempro.com pages).
- `app.html`: the simulator itself. It only runs inside `index.html`.
- `images/` and `content/`: pictures and files the page loads. Keep them next to `index.html`.
- `README.md`: this file.

## Notes for the website
- Search engines: this copy isn't listed on its own (`noindex, indexifembedded`); Google counts it as part of the website page that shows it in a frame.
- Outside loads: Google Fonts only.
- Settings people change are saved only in their own browser.

## Changes
### 1.2 (Dec 7 2026)
- Fixed the dash's own channel numbers (checked against the dash's config file, the way its program numbers them):
  IO1-IO13 are 2017-2029 (named as set up in Dash setup, e.g. "Fuel Level", "left.turn"), switches 2030-2033 ([next],
  [prev]), SSR outputs 2034-2037, speed inputs 2038-2039, Trip 1/2 2050/2051, Driveshaft RPM 2052, Gear (Calc) 2054.
  Before, the dash's inputs were offered as 377-389, which on the real dash are the ECU's inputs, and 2017/2018 were
  wrongly called Trip 1/2 Odometer (Holley's own factory screens use 2017 for a fuel pressure input). Gauges made earlier
  on a dash input through the channel list may point at an ECU input; re-pick their channel.

### 1.1 (Dec 2 2026)
- The RPM Bar gauge (the firmware's "Racepak RPM Bar") now shows; before, only its selection box appeared because of a
  drawing error. It has 15 bulbs (the gauge's Segments setting + 1; the factory screens use 15), lighting left to right
  as RPM rises. Each bulb is colored by the gauge's own warning and alarm settings: factory screens are green, red from
  the high warning (6500) and blue from the high alarm (7000). Unlit bulbs stay faintly visible in their own color, over
  a faint background panel. New RPM Bars get the factory settings.
- Thin Analog gauges now look like they do on a real Pro Dash (matched to a photo of one): a square background, a thin
  outline over the sweep with short hooks at both ends, short tick marks just inside it, and the value in the middle,
  with no scale numbers, crown, warning bands or needle. A short marker on the outline shows the value. Analog gauges
  are unchanged.
- (Source only: `src\app.html` also has the 6.86" LED strip code from Layout Builder 4.1; it stays hidden on this 12.3" simulator.)

### 1.0 (Nov 30 2026)
- First version on the website. The caption names the firmware it was built from: 6.0.269 (SW version 6.0 build 269).
