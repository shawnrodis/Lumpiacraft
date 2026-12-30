<p align="center"><img src="docs/icon-readme.png" alt="Lumpiacraft icon" width="96"></p>

# Lumpiacraft

Lumpia Recipe Scaler. Scale a Filipino lumpia recipe by ground beef weight, with fractions, unit conversion, and a prep checklist. Single-file web app.

I made this to scale our family recipe to the ground beef I have, without redoing the math each time.

Live: https://shawnrodis.github.io/Lumpiacraft/

![Light mode](docs/screenshots/light.jpg)

![Dark mode](docs/screenshots/dark.jpg)

## Features

- Scale every ingredient from the meat weight you have (lbs, kg, or grams), with presets and a slider
- Fractions or decimals, toggleable
- Prep checklist with progress tracking
- Dark mode (light by default; your choice is remembered)
- Screenshot button in the header, captures the whole page in light and dark mode
- Checks for updates on opening, with Check for updates and Reinstall / patch buttons in the header
- Philippine flag in the header 🇵🇭

## Version

v1.2.0: update check on opening, Check for updates + Reinstall / patch buttons.

v1.2.0 patch (2026-12-30): copied/shared diagnostics log now
starts with a one-line health summary (version, platform,
session uptime, update/disk n/a-web with last update-check
result, clock skew, recent error count); update/reinstall
checks warn in the log if the device clock is over 2 minutes
off the server (live page only — unknown from a downloaded
file); UI stalls over 2s are logged, deduped. No recipe
changes. Live page and release file updated in place, still
v1.2.0.

v1.2.0 patch (2026-12-28): diagnostics log is now a
localStorage ring (newest 200 lines survive reloads) with a
Copy log button in the footer next to Send log; update checks
log start/result, dedupe overlapping checks, refuse
draft/prerelease releases, match the exact
Lumpiacraft-vX.Y.Z.html asset, and name a real GitHub rate
limit as one. No updater added and no recipe changes. Live
page and release file updated in place, still v1.2.0.

v1.2.0 patch (2026-12-21): new app icon (favicon, apple-touch-icon, and README); no other changes.

v1.2.0 patch (2026-12-21): icon corners fixed — the favicon and
README icon have transparent rounded corners instead of flat grey
squares; the apple-touch-icon stays full-bleed for iOS. Live page
and release file updated in place, still v1.2.0.

v1.1.0: Screenshot button in the header (light + dark captures).

v1.0.0: first release.

## Donations

Free and open source, and staying that way. Donations are optional, any amount, none expected.

- **Venmo:** [@Shawn-Rodis](https://venmo.com/u/Shawn-Rodis)
- **Cash App:** [$ShawnRodis](https://cash.app/$ShawnRodis)

## License

GPL-3.0, see [LICENSE](LICENSE).
