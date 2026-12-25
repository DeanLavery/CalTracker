# Calorie & Macro Tracker

*A project made with [Claude Code](https://claude.com/claude-code).*

A simple calorie, macro and weight tracker that runs in your phone's browser. It's one HTML file with no frameworks and no build step, and it has no accounts or server: everything you log stays on your device.

## Features

- **Daily summary:** calories eaten against your target, plus protein, carbs and fat.
- **Barcode scanning:** take a photo of a barcode and the product is looked up on Open Food Facts.
- **Manual:** search 1,588 Australian foods and ingredients, build up a meal list and log it all at once.
- **Batch:** add a recipe's raw ingredients, weigh the cooked dish, and log bowls by weight.
- **Profile and goals:** calorie targets for weight loss, maintenance or bulking, worked out from your height, weight, age and activity, plus a protein target.
- **Weight tracking:** log your weight and see a monthly graph.
- **Backup:** export and import all your data as a JSON file.

## Files

| File | Purpose |
|---|---|
| `index.html` | The app |
| `manifest.webmanifest` | Home screen name, icon and full-screen launch |
| `apple-touch-icon.png`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png` | App icons |
| `icon.svg` | Source drawing for the icons (not used by the app) |

## Install on your phone

1. Host the files on any static web host, such as GitHub Pages, Netlify or Cloudflare Pages.
2. Open the site's link on your phone.
3. Add it to your home screen:
   - **iPhone (Safari):** tap Share, then **Add to Home Screen**.
   - **Android (Chrome):** tap ⋮, then **Install app** or **Add to Home screen**.

## Updating

Replace the files on your host, then close and reopen the app. Your data isn't affected, as long as the web address stays the same.

## Your data

Your data is stored in the browser on your device, never in these files or on the host.

- **Export a backup regularly** (Backup → Export JSON), especially before updates.
- **On iPhone, removing the app from the home screen deletes its data.** Export first.
- **Changing the web address starts the app empty.** Import your backup at the new address.

## Data sources

- **Food database:** Australian Food Composition Database, Release 3.0, from Food Standards Australia New Zealand (FSANZ). Values are per 100 g; carbs are available carbohydrate, the same basis as Australian nutrition labels.
- **Greek yoghurt and black beans:** these two aren't in the Australian database, so they use USDA FoodData Central values.
- **Barcode lookups:** Open Food Facts, a free database of food products, contributed by its users.

Nutrition values are averages, so treat them as a guide, not medical advice.
