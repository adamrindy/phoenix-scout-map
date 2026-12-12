# Phoenix Scout Map

An interactive map of all 1,408 scout photos from the Phoenix location deck (29 spots), with a day planner for Feb 10–12, 2027.

Open `index.html` through the GitHub Pages link. Double-clicking it locally may leave the map blank, because browsers block some features on local files.

## What it does
- One numbered pin per spot (deck order), colored by area. Click a pin to see its photos, notes and nearest spots.
- Photo points: each scout photo plotted where it was taken. Click a dot to open it full size.
- ★ Favorite / ? Considering for whole locations, and for individual shots inside a location. Name a shot in the photo viewer (e.g. "steel stairs"). Marked shots show on the map and under each stop in the day plan.
- A notes box per location.
- Day plan: add spots to Day 1–3, reorder them, see rough distances and times between stops, and open each day's route in Google Maps for real drive times.
- Measure distance: click points on the map to measure.
- Marks are saved in each person's own browser. To share them, use **Copy share link** (it opens the map with your marks) or **Export marks** / **Import**.

## Publish on GitHub Pages
1. Install GitHub Desktop and sign in.
2. File → Add Local Repository → choose this SCOUT_MAP folder → "create a repository" → Create.
3. Click **Publish repository**. Uncheck "Keep this code private" (free GitHub Pages needs a public repo).
4. On github.com, open the repo → Settings → Pages → Source: "Deploy from a branch", Branch: `main`, folder `/ (root)` → Save.
5. After a minute or two the link appears at the top of that page: `https://<your-username>.github.io/<repo-name>/`

To update later, change files here, then Commit and Push in GitHub Desktop.

Note: a public Pages site can be opened by anyone with the link. The page asks search engines not to index it.
