# Gym Tracker

A free, offline-capable gym logging app. No build step, no backend: it is plain HTML/JS and stores everything in your browser (localStorage).

Features: Food (Cronometer-style diary: month calendar, Breakfast/Lunch/Dinner/Snacks with subtotals, daily goals, barcode scanner, food search via Open Food Facts, manual entry, recent foods), Log (start routines, sets with a rest timer, working-weight sheet with exact/rounded weight and auto warm-ups), History, Progress (est. 1RM / top weight / volume charts, personal bests), Routines, kg/lb, JSON backup/restore, installable to the home screen.

## Host on GitHub Pages
1. Create a new repository on GitHub (e.g. `gym-tracker-web`).
2. Upload all files in this folder to the repo root (`index.html`, `sw.js`, `manifest.webmanifest`, icons).
3. Repo **Settings → Pages → Build and deployment**: Source = *Deploy from a branch*, Branch = `main`, folder `/ (root)`. Save.
4. After a minute your app is at `https://<your-username>.github.io/<repo-name>/`.
5. On your phone, open it and use **Add to Home Screen**.

## Notes
- Data lives per browser/device. Use **Routines → Backup → Export JSON** to back up or move devices.
- After editing files, bump `CACHE` in `sw.js` so installed copies update.

## Food and barcode scanning
- Barcode data and food search come from the free [Open Food Facts](https://world.openfoodfacts.org) database, so they need an internet connection. Coverage is good for packaged UK/EU foods but not complete; use Manual entry when a barcode is not found.
- The camera needs https (GitHub Pages is https) and your permission. Chrome/Android uses the built-in barcode detector; Safari/iOS and Firefox use the bundled `zxing.min.js` (Apache 2.0 licence, keep that file in the repo).
- Nutrition values are community-contributed, so check anything that looks odd.

## Logging and progress details
- Sets: weight stepper (step = your rounding step), reps (greyed suggestion shows until you type), effort 1/2/3 (reps left in the tank), per-set kg/lb switch, drop sets, machine tag per exercise, "vs last" hints, "Use last time's numbers", warm-up planner, optional rest timer.
- Suggestions use double progression: add a rep to your weakest set each time; once every set reaches the rep ceiling (the routine's target reps, or 12 if there is none) it suggests adding weight.
- Weekly sets per muscle are worked out from the exercise name. If an exercise is not recognised, tap "+ Muscles" on it (or the link under the chart) to choose its muscles.

## History and import
- History shows a month calendar (days with workouts are filled black); tap a day to see that day's workouts.
- Import accepts a Gym Tracker backup (.json, merged in without duplicates) or a Strong-style CSV with Date, Workout Name, Exercise Name, Set Order, Weight and Reps columns. CSV weights are read in your current unit (kg or lb).

## Sharing with other people
Just send them your GitHub Pages link. Each person's data lives in their own browser on their own device, so nobody sees anyone else's lifts. The first time someone opens the app it asks for their name and units. They can add it to their home screen for an app-like feel. Remind them to use Routines, then Backup, then Export JSON now and then, because clearing browser data or changing phone loses their data.

## Friends (groups, leaderboard, notifications)
Optional. Needs a free Supabase project. Follow **SETUP.md**. Gives group invite links, a per-exercise leaderboard, and notifications when a friend trains or out-lifts you.
