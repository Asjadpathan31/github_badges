# BadgeLab — GitHub Badge Generator

A free, no-login browser tool that turns any public GitHub profile into a set of README badges and a copy-ready Markdown snippet.

## Live app

After GitHub Pages deployment: https://asjadpathan31.github.io/github_badges/

## Features

- Look up any public GitHub username through GitHub's public API
- Preview public repository, follower, following, gist and profile badges
- Choose badge style and accent colour
- Copy a Markdown block ready for a GitHub profile README
- Responsive layout; no framework, build step, backend or API token

## Run locally

Open `index.html` in a browser, or run:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000`.

## Deploy

- **Render:** `render.yaml` defines a free static-site Blueprint. Connect the repository in Render and create a Blueprint deployment.
- **GitHub Pages:** `.github/workflows/pages.yml` publishes on pushes to `main`. In repository Settings → Pages, choose **GitHub Actions** as the source if Pages is not enabled yet.

## Privacy

The app does not ask for a GitHub token and does not store usernames. It sends the entered username to the public GitHub API in the browser. Shields.io is used to render badge images. GitHub's unauthenticated API rate limits apply.

## Tech

HTML · CSS · Vanilla JavaScript · GitHub REST API · Shields.io

## Author

Asjad Pathan · [GitHub](https://github.com/Asjadpathan31) · [Portfolio](https://asjadpathan31.github.io/portfolio/)
