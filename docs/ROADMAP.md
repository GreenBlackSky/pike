# Pike — roadmap

## Firebase

Not built yet.

1. **Hosting**: this app's `dist/` on its own Firebase Hosting site.
2. **Sign-in and sync**: Google sign-in (optional); data in Firestore under
   `users/{uid}/apps/pike/`, same documents as today, so the
   shopping list on the phone is the one edited on the computer. Implement
   `FirebaseDatabase` in `src/lib/db/firebase.ts`.
3. **Moving in**: on first sign-in, upload what is in this browser.
4. Later, maybe: the starter recipes as a shared, read-only collection
   instead of a copy per user.

## Backlog (asked for, to build later)

Not to be implemented until asked.

1. **Cooking session**: "Start cooking" on a recipe opens a step-by-step
   view. Each step is ticked off when done, and the current one stands
   out. For each ingredient line you can enter the amount you really used
   (it starts at the scaled amount), so the cook in the log holds real
   quantities and macros, not just the recipe's. The session is saved as
   you go, so closing the app loses nothing; finishing it logs the cook
   (like "I made this").
2. **Timers**: start a countdown from a recipe step ("bake 15–18 min"),
   from the recipe sheet or a cooking session; steps that name a time get
   a timer button. Several can run at once, and they keep running while
   you look at another tab.
3. **Notifications**: when a timer ends, a phone notification (with sound
   or vibration), even with the app in the background or the screen off.
   Needs the browser's notification permission, asked the first time a
   timer starts.
4. **Continue cooking**: from the Log tab, reopen a cooking
   session you are in the middle of, at the step you were on, with its
   portions, the amounts entered so far and any timers still running.

## Light and dark mode

Not to be implemented until asked. The app follows the phone's light or
dark setting, with no way to choose. Add a switch — Match device / Light /
Dark — saved per device in localStorage (not in the database, like screen
choices). The stylesheet already supports forcing either look
(`data-theme` on `<html>`); what is missing is the setting, a place for it
(the Log tab, next to the backup card), and the `theme-color` meta tag
following the choice.

## Changed during the port

- In the original, every tab was drawn inside the "Loading…" box, which
  centred all text, made it smaller and greyed it out. The port draws the
  screens as the stylesheet intended: left-aligned, full-size, full colour.
- A fresh install starts with the starter recipes and ingredients (the
  original got them from claude.ai's database).
- Adding a recipe's missing items to the shopping list no longer adds the
  same ingredient twice when a recipe lists it twice.
- The on-page debug log, heartbeat and 20-second watchdog (claude.ai
  connection troubleshooting) are gone.

## Changed since the port

- The week plan (four batch dishes over the week, today's meals and the
  calorie bar) is gone. Home now has two buttons: "Cook with what I have",
  a random recipe the pantry covers (or the closest, when none is fully in
  stock), and "Hit it", a random recipe from the whole library.
- New look, after the Star Trek: Strange New Worlds bridge (navy, cyan,
  gold, Oxanium), a new icon, and light Trek wording: "Hit it", Stores for
  the pantry tab, Log for stats, a stardate under the title.

## Ideas, not decided

- Linking to Tina: "I made this" could log a portion there (Tina
  already holds these recipes as saved meals).
- Prices per ingredient instead of per-recipe cost tiers.
- Unit tests for `kitchen.ts` and `quantity.ts` (pure functions).
