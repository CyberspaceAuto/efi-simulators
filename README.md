# EFI Simulators

Clickable simulators of Holley EFI displays and the Pro Dash Layout Builder, provided as reference material.
Each folder is one page on the website. GitHub Pages serves this repository, and the website shows each page in a frame,
so a change pushed here shows on the website within a minute or two.

| Page | Version | Built from firmware | Live page |
|---|---|---|---|
| [Sniper 2 EFI handheld (3.5")](sniper2-handheld/) | 1.3 | 2.0.350, dated Dec 9 2024 (tslcd35st_sniper_fw_02_00_0350.fwu) | https://simulators.efisystempro.com/sniper2-handheld/ |
| [Terminator X handheld (3.5")](terminator-x-handheld/) | 1.0 | 3.0.104, dated Apr 4 2025 (TermX.3.0.104.fwu) | https://simulators.efisystempro.com/terminator-x-handheld/ |
| [5" touchscreen dash (553-200)](5in-dash/) | 1.3 | 02.02.057 (tslcd50_02_02_0570.fwu) | https://simulators.efisystempro.com/5in-dash/ |
| [12.3" Pro Dash (553-111)](pro-dash-553-111/) | 1.2 | 6.0.269 (update-prodash-6.0.269.bin) | https://simulators.efisystempro.com/pro-dash-553-111/ |
| [7" Digital Dash](7in-digital-dash/) | 1.5 | 6.0.203 (fw-dash-6.0.203.tgz) | https://simulators.efisystempro.com/7in-digital-dash/ |
| [Pro Dash Layout Builder](prodash-layout-builder/) | 4.11 | 6.0.269 (update-prodash-6.0.269.bin) | https://simulators.efisystempro.com/prodash-layout-builder/ |

Each folder's README.md has its version, notes and full change history. Releases are tagged `<folder>-v<version>`.

## Putting a page on the website (Magento 2.4.7 + Amasty Blog Pro)
In the blog post editor, add a Page Builder **HTML Code** element (the normal text editor can strip iframes) with:

```html
<iframe src="https://simulators.efisystempro.com/<folder>/?embed=1" loading="lazy" style="width:100%;height:900px;border:0" allow="fullscreen"></iframe>
```

`?embed=1` leaves out the EFI System Pro header, but only when the page is framed by efisystempro.com (the blog post
already has the header). Opened on its own, or framed by any other site, every page shows the header. Each folder's
`index.html` is the header page; the simulator itself is `app.html`, which only runs inside it. The header is in
`efi-header.js` at the top of the repository (one copy for every page).

Magento's Content Security Policy must allow the frame: add `https://simulators.efisystempro.com` to `frame-src` in the
store's `csp_whitelist.xml`, then flush the cache. The pages here carry `noindex, indexifembedded`, so search engines
don't list the GitHub copies on their own but count them as part of the blog post that embeds them.

All values and live data are simulated; nothing connects to a real ECU. Visitors' settings and files stay in their own browser.
