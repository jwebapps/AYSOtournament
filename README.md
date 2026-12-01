# Area 2J 12U Boys Tournament

Static, mobile-friendly tournament web app for December 5-6, 2026. No build step, dependencies, backend, or API keys.

## Publish on GitHub Pages

1. Create a new GitHub repository, for example `soccer-tournament`.
2. Upload the contents of this folder to the root of the repository (including the assets folder). Commit to `main`.
3. In Settings > Pages, under Build and deployment, choose Deploy from a branch, then `main` and `/ (root)`. Save.
4. Open the published URL shown in Settings > Pages.

## Scores

The official 12U Boys Google Sheet is queried directly by the browser using Google Visualization. It must be accessible to the viewer. The organizer's sheet is read-only from this app. The initial schedule is embedded. Automatic checks begin at scheduled kickoff plus 40 minutes (Pacific time), retry every two minutes while completed-game scores are missing, pause between games, and stop when all scores arrive. Manual refresh is available. Keep the page open for automatic checks; background tabs may throttle timers. Live access should be tested with the Refresh scores button on the deployed site.

## Files

- `index.html`: page layout
- `styles.css`: responsive styles
- `app.js`: tournament data, badges, bracket and refresh logic
- `assets/toast-player.jpg`: team logo
- `.nojekyll`: serves static files directly on GitHub Pages
