# Pro Dash Layout Builder

| | |
|---|---|
| Builder version | 4.5 (Dec 7 2026) |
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
