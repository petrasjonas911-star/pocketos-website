# PocketOS website

A responsive static website for the PocketOS project, built with plain HTML, CSS and JavaScript.

## Run it locally

1. Download and extract the project.
2. Open the `pocketos-website` folder in VS Code.
3. Open `index.html` in a browser. (The VS Code Live Server extension is optional.)

## Publish with GitHub Pages

1. Sign in to [GitHub](https://github.com/).
2. Create a new **public** repository named `pocketos-website`.
3. Upload the contents of this folder to the repository's root. Make sure `index.html`, `styles.css`, and `script.js` are at the top level, not inside another nested folder.
4. In the repository, open **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Select branch **main** and folder **/(root)**, then click **Save**.
7. Wait a minute or two. GitHub will show the website URL in the Pages section.

## Before publishing

- Search `index.html` for the GitHub link `https://github.com/` and replace it with your repository URL.
- Update the build log dates and project status as development changes.
- The progress bar is currently a visual placeholder set to 28%; change `.progress-fill` in `styles.css` if you want a different display.
- The site uses Google Fonts when online, with fallback fonts if they cannot load.

## Project files

- `index.html` — page structure and content
- `styles.css` — layout, colors, responsive design and animations
- `script.js` — mobile navigation and current year
- `assets/favicon.svg` — browser tab icon
