# 7" Digital Dash simulator

| | |
|---|---|
| Simulator version | 1.5 (Dec 9 2026) |
| Built from firmware | 6.0.203 (fw-dash-6.0.203.tgz) |
| Live page | https://simulators.efisystempro.com/7in-digital-dash/ |

## Note shown under the simulator
Simulator version 1.5 (Dec 9 2026). Holley EFI 7" Digital Dash simulator (800 x 480 touchscreen). Built from Holley Digital Dash firmware 6.0.203 (file fw-dash-6.0.203.tgz; the dash's About page shows it as "SW version 6.0 build 203"), which supplies the factory screens (EFI connected and standalone), backgrounds, menu art, channel list and the ECU tuning menu tree. The menus follow the dash program and the screenshots in Holley's Digital Dash user manual; gauge drawing, live data and anything the firmware doesn't spell out are approximations. Use the Configuration menu's Standalone Mode box to switch between the EFI and standalone screens. Your changes are saved in this browser. "USB" in the simulator means your computer: exports download a real layout file and imports read one. Tap the dash for its buttons (Menu, Next, Prev, Record, Playback); like the real dash, it doesn't use swipes.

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
shown in the note under the dash.

Build: `py -3 -I src\build.py <unpacked fw-dash-6.0.203 folder>` writes `dash7.html`, `images\` and `content\`.
The unpacked folder comes from `fw-dash-6.0.203.tgz` in Holley's `techlibrary_digdash_6_0_203.zip` (Downloads).
Edit `src\app.html` (the page) and `src\build.py` (the data), never `dash7.html`.
`tools\sheet.html` draws the factory screens four at a time for checking (not part of the simulator).

### 1.5 (Dec 9 2026)
- The screen now sits in the 7" dash's own housing, drawn from Holley's product photo and its 7.5" x 4.625" size: black
  case, thin top and side bezels, a deeper bottom bezel with the Holley EFI logo (cropped from the dash's own main menu
  art), the light sensor in the bottom-left corner, and the black glass edge around the screen. It scales with the window.

### 1.4 (Dec 4 2026)
- The coolant gauge on EFI screen 1 (and the same layout in Layout_1.ini) now shows its thermometer symbol, like the oil
  gauge next to it. Holley's factory layout has it switched off; this is the one place the simulator differs from it on
  purpose. (Browsers that already saved their screens keep them; Reset simulator loads the new ones.)

### 1.3 (Dec 4 2026)
- With "Engine running" unchecked, the AFR readings now settle on a steady lean value instead of twitching; idle air,
  closed-loop correction, battery and g-force readings also hold still.
- The website loads this page as app.html?v=1.3, so a browser that kept an older copy gets the new one.
- (Checked: the coolant gauge on EFI screen 1 has no symbol because Holley's factory layout has its label switched off,
  and the manual's photo of that screen shows it the same way. Customize > Label > visible turns it on.)

### 1.2 (Dec 4 2026)
- Fixed: tapping the screen did nothing (no Menu/Next/Prev buttons, no customize taps). A line the screen taps rely on
  was lost in 1.1.

### 1.1 (Dec 4 2026)
Checked against Holley's Digital Dash user manual (its screenshots) and changed to match:
- Dashboard buttons where the dash has them: Playback and Menu in the top corners, Prev and Next at mid height, Record
  bottom left, USB eject bottom right. No swiping (the dash has a resistive touchscreen that only takes presses).
- Main menu: the dash's button order and size (Configuration, Dashboard, Data Log / Utilities, Customize, Tuning).
  Standalone mode hides Data Log and Tuning.
- Configuration is a window over the main menu with Screen and Clock groups, About, Update Firmware, Calibrate
  Accelerometer, Dash Configuration, the Standalone Mode box and OK.
- Dash Configuration tabs are Local I/O, CAN Devices, Vehicle and Misc. Local I/O lists IO1-IO10 with name, type, pin
  (B1, B3, B5/B26, B7-B13) and notes. Each mode starts from its factory setup (standalone: IO3 Engine RPM, IO5/IO6 turn
  signals, IO7 oil pressure, IO8 air temp, IO9 coolant temp).
- Corrected the dash's own channel numbers: 2000-2015 are its sensors and GPS (AccX ... GPS Dir) and 2016-2025 the
  local inputs IO1-IO10 (read from the factory config files).
- Tuning is now full screen like the dash: path title with X and Prev, the list on the left with values in light blue,
  and the editor on the right: number keypad with slider and the setting's real limits and units, pull-down lists with
  the real choices, enable/disable toggles, and user menus 1-4 (press and hold a setting for 2 seconds to add it).
  Values start as "--" because there is no ECU; tables and graphs say so.
- Customize menu: Add, Layout, Save, Background, Cancel, in the dash's dark style.
- Channel picker: the dash's single "Select value to monitor" list with Ok and Cancel.
- Gauge types in the manual's order; AFR Meter is offered only for AFR channels.
- Thin Analog now fills a thick bar along the arc; the AFR Meter turns its face so the green target AFR marker points
  up in closed loop; the Graph has its scale down the left side; the RPM Bar is a straight row.
- Soft switches map to the ECU's soft switch inputs ("OUTPUT n (Soft Switch #n)", Switched Output number).
- Security Settings is one window with the lock-out boxes, password and confirm, Save and Cancel.

### 1.0 (Dec 4 2026)
- First version on the website (simulators.efisystempro.com/7in-digital-dash/).

### 0.1 (Dec 4 2026)
First version, built from Digital Dash software 6.0.203. Started from the 12.3" Pro Dash simulator's page (the two
dashes run the same family of software), changed for the 7" dash:
- 800 x 480 screen. All 10 factory EFI screens and 6 standalone screens, with their backgrounds, plus the 18 layout
  files the dash ships for Import.
- Channel numbers, names, units and ranges from the dash program's own channel table (374 channels), plus the dash's
  own sensors and GPS (2001-2016) and its local inputs io.1-io.13 (2017-2029).
- Factory layouts are converted to current channel numbers the way the dash does it: files with no `v=` line use the
  dash's v2 map, `v=4` files the v4 map (both maps read from the dash program).
- Gauge type numbers from the dash program's drawing code: 0 analog, 1 bargraph, 2 digital, 3 AFR meter, 4 thin
  analog, 5 status LED, 6 RPM bar, 7 digital (gear readouts), 8 symbol, 9 graph, 10 G meter. The Add Gauge list is
  the dash's own.
- The dash's RobotoPlus font, so symbol labels (oil can, thermometer) show.
- Main menu on the dash's own background with its six buttons (Dashboard, Customize, Configuration, Tuning,
  Data Log, Utilities).
- Configuration: date/time and time zone, Set Clock, Sync HEFI, # of layouts, brightness, Standalone Mode (no EFI),
  Calibrate Accelerometer, Update Firmware, Dash Configuration, About.
- Dash Configuration: inputs io.1-io.13 with live values, switched outputs, engine RPM and speed source settings,
  CAN2 (OBD II) mode, plugins, touchscreen calibration.
- Tuning: the dash's whole ECU tuning menu tree (Basic, Advanced Tuning, Performance, System Setup; 796 entries).
  Values and tables live in the ECU, so opening a setting says the simulator has no ECU.
- Customize (add, move, edit and delete gauges, labels and switches), layout import/export, backgrounds, Utilities and
  security settings work as in the Pro Dash simulator.

Not checked against a real 7" dash (no photos or manual of its menus yet):
- the exact placement and look of the menu screens and dialogs (laid out from the names in the dash program);
- the layout version number written into exported files (`v=6`);
- how the AFR Meter (3) and Graph (9) gauge types look (no factory screen uses them).
(1.1: the menus, AFR Meter and Graph were then matched to the user manual's screenshots.)
