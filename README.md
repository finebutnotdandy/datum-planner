# Datum Planner

Sketch floor plans on a tablet, the way you would on graph paper.

Datum Planner is a free, open source web app made by a working floorplanner. Draw with a pen, add doors, windows and symbols, take measurements from a Bluetooth laser, and export a clean sketch for drafting.

![Datum Planner screenshot](screenshot.png)

## What it does

- Graph paper canvas with pen, line, wall, rail and shape tools that snap to the grid
- Doors, windows, stairs, fixtures, furniture and room labels
- Measurements in metres or millimetres, typed in or sent from a Leica DISTO laser over Bluetooth
- Colour fills, sticky notes, a north arrow, and a photo or old plan to trace over
- Several pages per job, exported as PDF or PNG
- A spreadsheet of the month's jobs
- Saves on the device, and keeps working offline after the first visit

## Use it

**[Open Datum Planner](https://finebutnotdandy.github.io/datum-planner/)** in Chrome on an Android tablet or a computer, then choose **Install app** or **Add to Home screen**.

Bluetooth needs a browser that supports Web Bluetooth, and a secure (https) address. In Brave you may need to turn on the Web Bluetooth setting. Without Bluetooth you can still type measurements in.

**Back up your work.** Jobs are stored only in your browser. Clearing the browser's data deletes them. Use **Job > Download backup** for anything you need to keep.

## Host your own copy

There is nothing to build. Put these files on any https web host, keeping the folder layout:

- `index.html`
- `sw.js`
- `manifest.webmanifest`
- `icons/`

To try it on a computer, run `python3 -m http.server` in this folder and open http://localhost:8000.

When you change the app, also change `CACHE_VERSION` in `sw.js` so that people get the new version.

## Address search

Address suggestions come from the public [Photon](https://photon.komoot.io) server, using data © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors. The app searches the country your device is set to, which you can change in Settings. That server is shared and limits heavy use. If your copy gets busy, run your own Photon server and change the address in `index.html`.

## Privacy

See [PRIVACY.md](PRIVACY.md).

## Contributing

Bug reports and suggestions are welcome. By contributing code, you agree to release it under the licence below.

## Licence

Copyright (C) 2026 Datum Dimensions

This program is free software: you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation, either version 3 of the License, or (at your option) any later version.

It is distributed in the hope that it will be useful, but without any warranty. See [LICENSE](LICENSE) for the full terms. Check important measurements yourself before relying on them.

Leica and DISTO are trademarks of their owner. This project is not affiliated with or endorsed by Leica Geosystems.
