# Carter Malousek | Baja Race Truck Engineering Portfolio

I designed, simulated, and built a Baja desert race truck. CAD, interactive suspension models, drawings, and build photos.

Live site: https://cartermalousek.github.io/Engineering-Portfolio/

## What's here

- `index.html` is the whole site: the page, its interactive suspension models, and the project data.
- `assets/` holds the CAD renders, drawings, and build photos.
- `portfolio.json` and `agent-brief.md` carry the same project data for job-application agents.
- `.nojekyll` tells GitHub Pages to serve the files exactly as they are.

## Publishing on GitHub Pages

1. Create a new public repository. Name it `<your-username>.github.io` to serve the site at
   `https://<your-username>.github.io/`, or give it any other name (for example `portfolio`) to serve it
   at `https://<your-username>.github.io/portfolio/`.
2. On the repository page choose Add file, then Upload files, and drag in everything in this folder,
   including the `assets` folder. Commit the upload.
3. Open Settings, then Pages. Under Build and deployment choose Deploy from a branch, branch `main`,
   folder `/ (root)`, and save. The site goes live about a minute later at the address shown there.

`.nojekyll` is a hidden file, so macOS Finder may not show or drag it. The site works without it.

## Updating

The site is edited in Claude. After a change, rebuild this folder with `build_github_site.py`
and upload the new files over the old ones.

## Rights

The photos, CAD renders, drawings, and text are © Carter Malousek. All rights reserved.
