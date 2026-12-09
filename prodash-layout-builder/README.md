# Pro Dash Layout Builder

| | |
|---|---|
| Builder version | 4.11 (Dec 9 2026) |
| Built from firmware | 6.0.269 (update-prodash-6.0.269.bin) |
| Live page | https://simulators.efisystempro.com/prodash-layout-builder/ |

## What it does
Make your own Pro Dash screens with a mouse: move, resize and add gauges, labels and switches, pick channels, colors and backgrounds (or upload your own picture), then download the layout files and load them into the dash from a USB stick. help.html explains how to load them.

## Files in this folder
- `index.html`: the EFI System Pro header with the builder below it. Add `?embed=1` to leave out the header (only works inside efisystempro.com pages).
- `app.html`: the builder itself. It only runs inside `index.html`.
- `help.html`: how to load the layout into the dash (the builder links to it).
- `images/` and `content/`: pictures and files the page loads. Keep them next to `index.html`.
- `README.md`: this file.

## Notes for the website
- Search engines: this copy isn't listed on its own (`noindex, indexifembedded`); Google counts it as part of the website page that shows it in a frame.
- Outside loads: Google Fonts only.
- Settings people change are saved only in their own browser.

## Changes
### 4.11 (Dec 9 2026)
- 7" Digital Dash backups: Open .ini or backup now opens a 7" dash backup (Dash_Config_<date>.tgz from the dash's
  Utilities > Backup/Restore > Backup Configuration): all its screens, its start screen, its mode (Holley EFI or
  Standalone), its own background pictures and its Local I/O setup. Download dash backup (.tgz) writes one back for the
  dash's Restore Configuration.
- Dash setup (I/O) for the 7": names and types of inputs IO1-IO10 (pins B1-B13). Types offered: disabled, I:RPM,
  I:SW to 12V, 100psi Oil Pres, Holley CTS, Holley MAT (the ones seen in the 7"'s own files). Other types in an opened
  backup are kept as they are. The inputs' names show in the channel list, and Simulate / Test gauges move them.
- The 7"'s I/O file is written from the opened backup (or the 7"'s factory file), changing only the inputs you edit:
  checked byte for byte against Holley's factory 7" backups. Not yet restored on a real 7" dash.
- A 7" backup opened with a Pro Dash picked (or the other way round) says which dash to pick.
- A 7" backup has no ECU input/output names (the dash leaves .hefi files out of it).

### 4.10 (Dec 9 2026)
- The welcome box now mentions the 7" Digital Dash.

### 4.9 (Dec 9 2026)
- New dash choice: 7" Digital Dash (Holley's older 800x480 dash). Pick it in the Dash list; its ECU list is Holley EFI /
  Standalone. Its own factory screens, Holley extra layouts, backgrounds, channel list (with its own numbers and names)
  and Add gauge types (Analog, Bargraph, Digital, Thin Analog, AFR Meter, RPM Bar, Symbol, Status LED, Graph, G Meter)
  come from its firmware 6.0.203. The screen sits in the 7" housing (drawn from a photo of the dash).
- 7" screens download as .ini files in the 7"'s own format (v=6, its gauge type numbers), and its .ini files open,
  including older ones (their channel numbers are converted, as the dash does). Download all screens (.zip) works too.
- Simulate and Test gauges work on the 7" with its own channels. Not on the 7" yet: Dash setup (I/O), dash backups (.tgz),
  tune files, Gauge faces and the designer screens. The 7" .ini export is not yet checked on a real 7" dash.
- Builder sources: prodash-sim/src/rebuild_site.py rebuilds this page from the sources (no firmware folder needed).

### 4.8 (Dec 7 2026)
- Test gauges now covers every input, in folding sections so it stays tidy: On screen N (the screen's gauges and
  switches, open), Dash inputs and outputs (IO1-IO13, switches, speed inputs and SSR outputs as set up in Dash setup,
  each with a likely range for its sensor type), ECU inputs and outputs (named from an opened tune or backup), and
  Find any channel (search by name or number and add a slider for it). Sweep all runs everything listed.
- Fixed the dash's own channel numbers (checked against the dash's config file, the way its program numbers them):
  IO1-IO13 are 2017-2029 (named as set up in Dash setup, e.g. "Fuel Level", "left.turn"), switches 2030-2033 ([next],
  [prev]), SSR outputs 2034-2037, speed inputs 2038-2039, Trip 1/2 2050/2051, Driveshaft RPM 2052, Gear (Calc) 2054.
  Before, the dash's inputs were offered as 377-389, which on the real dash are the ECU's inputs, and 2017/2018 were
  wrongly called Trip 1/2 Odometer (Holley's own factory screens use 2017 for a fuel pressure input). Gauges made earlier
  on a dash input through the channel list may point at an ECU input; re-pick their channel.

### 4.7 (Dec 7 2026)
- "Live data" is now a Simulate drop-down with the 5" simulator's drive modes: Off (gauges hold still), Key on engine
  off (0 RPM, 0 oil pressure, 12.4 V: low-oil and low-voltage warnings fire as in the car), Idle (warms up, closed loop
  comes on), Cruise 55 mph, WOT pull, and 1/4 mile run (staged on the trans brake, launch, shifts through 4 gears at
  6800 RPM, nitrous stages 1-2, boost, then shut down and roll out, every 20 s). Every standard channel moves together.
  The choice is remembered.
- New "Test gauges" button opens a side panel (hidden otherwise) with only the channels on the current screen: a slider
  over each gauge's own range with its warning/alarm zones shown under it, an On switch for on/off channels, and the
  screen's switches. Moving a slider holds that channel ("held · release" gives it back); Sweep all runs every channel
  low -> high -> low in 6 s so each warning colour, flash and peak marker shows; Release all. Clicking a gauge on the
  screen highlights its row. Only one side panel (this or Gauge faces) is open at a time.
- Code: src/testdrive.js (build.py injects it after designs.js); simTick() replaces the simulator's data step in the
  builder only.

### 4.6 (Dec 7 2026)
- New tune button next to "Open .ini or backup" that follows the ECU picker: "Load .hefi file" for HP and Dominator,
  "Load .terx file" for Terminator X, "Load .sniper file" for Sniper, and no button for Standalone. The open button is
  back to "Open .ini or backup" (dash files only).
- Terminator X (.terx): reads the ECU's input names (block 0xA3: 50 input slots of 0x170 bytes, name first, +0x2C = 1
  when set up) and shows them by name in the channel list. Tested with our own CAN IO tune (Trans Pressure, CAN Only,
  12v CAN ... on inputs 1-7, matching the inputs that tune broadcast in our CAN captures). Output names aren't read yet:
  no sample tune with named outputs.
- Sniper (.sniper): reads the names of the Sniper's three custom inputs and shows them on the Custom1-3 channels. Tested
  with Holley's Race Cam base tune and our own Sniper 1/2 tunes (all still named "Custom #1-3", so nothing changes for
  them); a tune with renamed custom inputs hasn't been tried.
- As with the .hefi, numbering by input slot (dash channel 376+N) isn't yet checked on a running Terminator X.

### 4.5 (Dec 7 2026)
- The open button is now "Open .ini, backup or tune", so it's clear it also takes the ECU tune / global config (.hefi).
  The help page and messages use the new name.

### 4.4 (Dec 7 2026)
- Open .ini or backup also takes the ECU's global config (.hefi, from Holley EFI software or the dash's Utilities >
  Global Config > Download). The builder reads the names of the ECU's inputs and outputs from it and shows them in the
  channel list, for example "Input 1 (Gear Position)" or "Output 2 (WaterPump)", so gauges can be put on ECU inputs by
  name. Named inputs and outputs are listed without "Include disabled". The .hefi is only read: it isn't changed and
  doesn't go into the dash backup. (A dash backup can't name ECU inputs: the dash gets those names from the ECU.)
- The .hefi's I/O table is found by its shape (a 119572-byte block: 80 input and 62 output slots, the same table
  Holley's dash programs use); ECU Input N is channel 376+N and Output N is 576+N, numbered by slot. Tested with a
  customer's Dominator .hefi (38 inputs, 32 outputs). Not yet checked against a running car.
- The help page explains where ECU inputs come from.

### 4.3 (Dec 7 2026)
Opening a dash backup (.tgz from the dash's Backup Configuration), from a customer report:
- The builder now uses the dash's own screen count and start screen. A dash set to 4 screens opens with 4, on the
  screen the dash starts on, instead of all 10 starting at screen 1 (which made it look as if the customer's own screen
  hadn't come across).
- Download dash backup keeps every screen the dash had (all 10), not only the ones in use, and writes the screen
  showing in the builder as the dash's start screen. Restoring a backup no longer drops the unused screens.
- ECU inputs and outputs are named after the gauge that shows them (for example "Input 1 (Nitrous Pressure)"). A
  backup only holds their channel numbers; the ECU gives the dash the names when connected.
- An input set to the dash's tach type (code 3) is now named as "Engine RPM (tach input)" in the note. It is still kept
  exactly as the dash had it.
- Tested with the customer's backup: the I/O file comes back byte for byte, with all 10 screens and the same start screen.

### 4.2 (Dec 2 2026)
- The RPM Bar gauge (the firmware's "Racepak RPM Bar") now shows; before, only its selection box appeared because of a
  drawing error. It has 15 bulbs (the gauge's Segments setting + 1; the factory screens use 15), lighting left to right
  as RPM rises. Each bulb is colored by the gauge's own warning and alarm settings: factory screens are green, red from
  the high warning (6500) and blue from the high alarm (7000). Unlit bulbs stay faintly visible in their own color, over
  a faint background panel. New RPM Bars get the factory settings.
- Thin Analog gauges now look like they do on a real Pro Dash (matched to a photo of one): a square background, a thin
  outline over the sweep with short hooks at both ends, short tick marks just inside it, and the value in the middle,
  with no scale numbers, crown, warning bands or needle. A short marker on the outline shows the value. Analog gauges
  are unchanged.

### 4.1 (Dec 2 2026)
- With the 6.86" dash picked, the bezel now shows the dash's 14 built-in rectangular LEDs above the screen, placed as in
  Holley's 553-112 product photo: warning LEDs A and B near the left end, the 10 shift lights in the middle, warning LEDs
  C and D near the right end. Hover over an LED to see what it is.
  - The shift lights follow the Shift Light settings (Dash setup → Shift Light) and the simulated RPM. The green LEDs
    fill from Min to Warning, the yellow from Warning to Alarm and the red from Alarm to Max; at Max the bar flashes if a
    flash mode is picked. Inverted, Outside in, Drag mode and brightness work.
  - Warning LEDs A-D light in their warning/alarm colors from their own settings. The dash's factory settings use them for
    the left turn input (A), battery voltage (B), coolant temperature (C) and the right turn input (D).
  - The lighting is our reading of the settings; Holley's exact behaviour isn't documented in what we have.
- The 12.3" dash has no built-in LEDs (it uses the separate 553-107 shift light), so nothing changes there.

### 4.0 (Dec 1 2026)
- Same builder as zip V4 (Nov 30 2026). It's now published from GitHub, with the version shown in the toolbar and on the help page.
- The help page names the Pro Dash firmware it was built from: 6.0.269.

### V1-V3 (Oct 30 - Nov 2026)
- Zips sent before version numbering. V1 was the first web package (Oct 30 2026).
