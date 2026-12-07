# V2 Gel Blaster Tuner

A single-page calculator for planning V2 gel blaster gearbox setups under a 300 fps cap. It covers:

- Spring (M70 to M150) and cylinder volume
- Barrel length and ID
- Gear ratio (13, 16 or 18:1)
- Solink or brushed motor, MOSFET, ROF and brake
- Pre- and post-engagement, AOE pad, teeth to grind and delayer size
- A range or stability slider with an Optimise button

All numbers are estimates from a simple model. Check every setup with a chrono, then use the chrono calibration on the page.

## Run it

Open `index.html` in any browser. It needs no build step and no server.

Settings are saved in the browser's localStorage. The page loads Inter fonts from Google Fonts and uses system fonts when offline.

## Put it on GitHub Pages

1. Create a new repository on GitHub. It can be public, or private if your plan allows Pages for private repos.
3. Click **Add file > Upload files**, then drag in `index.html`, `README.md`, `.gitignore` and `.nojekyll`.
4. Commit.
5. Go to **Settings > Pages**. Under **Build and deployment**, choose **Deploy from a branch**, then pick `main` and `/ (root)`. Save.
6. After a minute, the page is at `https://<your-username>.github.io/<repo-name>/`.

## Files

- `index.html`: the whole app (HTML, CSS and JS in one file)
- 
- `.nojekyll`: tells GitHub Pages to serve the files as they are
- 
- `.gitignore`: ignores OS junk files
