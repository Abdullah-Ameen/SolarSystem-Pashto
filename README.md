# Our Solar System

An interactive solar system for students and teachers, in 8 languages:
Pashto, Dari, English, Arabic, Urdu, Turkish, French and Spanish.

**Live site:** https://mapsandmathacademy.com/SolarSystem/

![Preview](data/preview.jpg)

## What it does

- **Real planet positions.** The Sun, the eight planets, the Moon, Pluto, Ceres and
  Halley's Comet are placed where they really are on the date shown, on their real
  oval orbits. Pick any date from 1800 to 2100, or let time run.
- **Two views:** a flat top view, and a side view of the Sun's "gravity funnel".
- **Click any planet** for a description and a table of key facts.
- **Learning tools:**
  - Your age and weight on other planets
  - Real sizes and real distances, to scale
  - A 10-question quiz and a printable teacher worksheet with an answer key
  - Tonight's sky: which planets you can see, with best time, height and direction
    for your own location (the location stays on your device)
  - The next solar and lunar eclipses
  - Compare any two planets side by side
  - Why we have seasons
  - Share with a QR code
- **Works offline** after the first visit, and can be installed on a phone like an app.
- **Feedback button** that opens the visitor's own email app.

## Data sources

- Planet orbits: NASA/JPL approximate orbital elements (J2000).
- Planet facts: NASA planetary fact sheets.
- Eclipses: Jean Meeus, *Astronomical Algorithms*, chapter 54 (checked against
  NASA's eclipse list for 2026-2029).

## Files

| File | What it holds |
|---|---|
| `index.html` | The page |
| `css/style.css` | All styling, including the phone layout |
| `js/gravity-well.js` | The 3D drawing, orbits, time controls and views |
| `js/i18n.js` | Page text and planet descriptions in all 8 languages |
| `js/i18n-learn.js` | Text for the learning tools in all 8 languages |
| `js/facts.js` | Planet numbers for the fact tables |
| `js/learn.js`, `js/learn2.js` | The learning tools and feedback form |
| `js/script.js` | Planet popups and keyboard access |
| `worksheet.html`, `js/worksheet.js` | Printable teacher worksheet |
| `sw.js`, `manifest.json` | Offline support and phone install |

To add a language, copy one language block in `js/i18n.js` and in `js/i18n-learn.js`,
translate it, and add an option to the language menu in `index.html`.

When you add or rename a file, add it to the list in `sw.js` and raise `VERSION`
there, so visitors' offline copies update.

## Author

© Abdullah Ameen
