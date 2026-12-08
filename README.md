# Fleet Tyre Performance Monitor

A web app for tracking tyre performance across customer fleets in Saudi Arabia. It covers customers, the fleet, tyre fitments, inspections, alerts, trials, removals and claims, and reports such as the Monthly QAP report (PDF / Word).

The whole app is one file: `index.html`.

## Where it runs

- **On claude.ai (the live version):** records, photos, downloads and Google Calendar sync are all saved in your claude.ai account.
- **On GitHub Pages or any web host:** the app opens, but nothing is saved. It shows "Not saved · preview", and any entries are lost when the page is closed. Photo upload and Google Calendar sync don't work outside claude.ai.

To run it as a standalone app with saved data, it needs a database, sign-in and photo storage (for example Supabase or Firebase) in place of the claude.ai services.
