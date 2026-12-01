# Team Minik Agent Performance

A static dashboard. `index.html` is the page and `data.json` holds the numbers it shows.

## Publish on GitHub Pages
1. On GitHub, create a new public repository (for example `team-minik-dashboard`).
2. Click "Add file" > "Upload files" and upload `index.html` and `data.json`. Commit.
3. Go to Settings > Pages. Under "Build and deployment", set Source to "Deploy from a branch", Branch to `main` and folder to `/ (root)`. Save.
4. After a minute or two the page is live at `https://<your-account>.github.io/<repository-name>/`.

## Weekly update
Each week the new rows are added to `data.json` (one entry per agent per week in `weekly`). Upload the new `data.json` to the repository and commit. The page picks up new weeks automatically, including the trend line and week-over-week change.

Goals are in `data.json` under `goals`.

## Privacy
The repository and the page are public. They show agent names and weekly activity counts. Do not add contact details, client names or API keys.
