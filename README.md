# Training Compare

A small app for comparing my Strava activities by **year, month and week** and by **sport**. It shows records, performance trends and achievements.

## Views

- **Overview**: totals for a period (distance, moving time, elevation, activities, active days, pace/speed or relative effort) with the change from the previous period and from the same period a year earlier. Includes a clickable chart and a table of every period.
- **Compare**: any two periods side by side, plus running-total lines that compare periods at the same point in time.
- **Performance**: pace or speed, average distance, average time and relative effort per hour for each period (one sport at a time).
- **Records**: all-time bests (longest, longest time, most climbing, fastest, biggest day/week/month/year, streaks), records by year, and Strava's own best efforts for runs and rides.
- **Places**: activities grouped by town or country (all time or one period), a map of start points, your GPS tracks for each place, and an "Open in Strava" link on every activity for the full track.
- **Achievements**: achievements, PRs and kudos per period, most decorated activities, distance and activity-count milestones, and current streaks.

## How it runs

`index.html` is a single self-contained page. It runs as a Claude artifact and reads data through Claude's **Strava connector**, using the `get_athlete_profile`, `list_activities` (with simplified GPS tracks) and `get_athlete_best_efforts` tools. GPS tracks are cached in the app's IndexedDB. It can be installed as a Mac app from the Claude desktop app.

Opening `index.html` directly in a browser shows the layout, but it cannot load any data there, because the Strava connection is provided by Claude.

Activities are cached in the app's local storage. **Sync** fetches new activities, and **Full resync** reloads everything.

## Extending

Each view is a function registered in the `VIEWS` list near the end of the script. Add a new `[id, label, renderFunction]` entry to add a tab.
