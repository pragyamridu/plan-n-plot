# Year Planner

A calm, editorial-style planner and journal that runs entirely in your browser. One HTML file, no build step, no accounts, no server.

## Features

- **Home dashboard** with the date, a daily quote, year progress, upcoming items and a "Currently loving" note
- **Calendar** for all 12 months (Monday to Sunday) with events, holidays, selectable dates and monthly notes
- **Travel wishlist** with photos, status (Dreaming, Planned, Visited) and notes
- **To-do list** with priorities, categories, due dates and a progress bar
- **Bucket list** grouped by category, with optional target dates
- **Memories** gallery with photo uploads
- **Monthly recap** pages with a photo collage and reflection prompts
- **Year in numbers** that counts your progress automatically, plus a letter to your future self
- **Academic mode** (optional): timetable, exam countdowns, assignment tracking and an SGPA/CGPA calculator
- **Calendar import** from `.ics` or CSV files, as events or holidays
- **Installable and offline** on desktop and phone
- **Print styles** for the calendar and monthly recaps
- **Palettes:** Rose, Ocean, Moss, Mocha and Graphite
- **Settings** for the year, light or dark theme, backup and restore

## Use it

**Locally:** download `index.html` and open it in a browser.

**On GitHub Pages:** push this repo, open *Settings > Pages*, choose the `main` branch and the root folder. Your planner will be live at `https://<username>.github.io/<repo>/`.

## Install and offline use

When served over `https` (GitHub Pages) or `localhost`, the planner registers a service worker and can be installed from your browser (Install, or Add to Home Screen on a phone). After the first load it works with no connection. Opening `index.html` straight from disk works too, but without install or offline support. Keep `manifest.webmanifest`, `sw.js` and the icons next to `index.html`.

## Import dates

Settings > Import dates accepts `.ics` files (`SUMMARY` and `DTSTART` are read, repeating rules are ignored) or CSV rows containing a title and a date (`YYYY-MM-DD` or `DD/MM/YYYY`). Duplicates are skipped.

## Printing

Use the Print button on the Calendar or Monthly Recap page, then choose *Save as PDF*. Controls are hidden and colours are forced to the default light palette.

## Your data and privacy

Everything is stored on the device, in the browser you use:

- Text and planner data: `localStorage`
- Photos: `IndexedDB` (resized before saving)

Nothing is uploaded anywhere. Data does **not** sync between browsers or devices, and clearing browser data erases it. Use **Settings > Download backup** regularly. **Restore backup** brings the planner (photos included) back on any device.

## Customise

- **Year:** Settings > Year. The default is the upcoming year from October onward, otherwise the current year.
- **Holidays:** use *Add holiday* in the Calendar. The list starts empty.
- **Palettes:** Settings > Palette (applies to the light theme).
- **Colours:** edit the CSS variables at the top of the `<style>` block (`--bg`, `--head`, `--acc` and so on). Dark mode values are defined just below them.
- **Fonts:** the design prefers Cormorant Garamond and falls back to Georgia and system fonts. To use it, add a Google Fonts `<link>` for *Cormorant Garamond* to the `<head>`, or self-host the font files with `@font-face`.

## Browser support

Any current version of Chrome, Edge, Firefox or Safari. Private or incognito windows may discard data when closed.

## License

MIT. See `LICENSE` and replace `YOUR NAME` with your own.
