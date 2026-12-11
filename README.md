# SHE Menu

A phone-friendly web app that shows the weekly meal plan of the **Sports Hostel of Excellence (College)**, Sports Development Authority of Tamil Nadu (SDAT).

It shows one meal at a time (Pre-Training, Breakfast, Lunch, Pre-Evening Training, Dinner), lets you move between days, and works offline once installed.

## Features

- Day navigator (Today, Tomorrow, weekday names) with swipe and arrow keys
- One card per meal, with a "Now" / "Next" tag on today's current meal
- Month calendar to jump to any date
- Copy a single meal, or the whole week, to share on WhatsApp
- Extras page: dry-fruit rotation and the additional provision for weight-reduction athletes
- Dark and light themes, text size setting, optional meal timings
- Installable (PWA) with offline support

The weekly plan repeats every week. Menu data comes from the hostel's "New Menu" sheet.

## Install on a phone

1. Host the files (see below) and open the link in Chrome on Android.
2. Tap the menu (three dots), then **Install app** or **Add to Home screen**.

## Host it for free

**GitHub Pages:** Settings, then Pages, then deploy from the `main` branch and `/ (root)`. Your link will be `https://<your-username>.github.io/she-menu/`.

**Netlify Drop:** drag this folder onto https://app.netlify.com/drop.

## Change the menu

All menu items are in the `DAYS` object near the top of the script in `index.html`. Each day has `pre`, `bk`, `ln`, `ev` and `dn` lists (pre-training, breakfast, lunch, pre-evening training, dinner). Meal timings are in the `MEALS` list.

After you edit anything, change `CACHE = "she-menu-v1"` in `sw.js` to a new value such as `she-menu-v2`, so phones that already installed the app pick up the update.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole app (HTML, CSS, JavaScript, menu data) |
| `manifest.webmanifest` | Name, colours and icons for installing on a phone |
| `sw.js` | Offline cache |
| `icon-*.png` | App icons (standard and maskable) |

No build step and no dependencies.
