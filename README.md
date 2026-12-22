# Flinkt website

A responsive, static website starter for the Flinkt research community. It uses plain HTML, CSS and JavaScript, so no build step or package manager is required.

## What's included

- Landing page and six content areas: About, Research, Education, People and Contact
- Responsive navigation and mobile layout
- Editable content in `content.js`
- GitHub Actions workflow for automatic GitHub Pages deployment
- Temporary FlinKT mark and visual identity

## 1. Create the GitHub repository

1. Sign in to GitHub and create a new **public** repository named `flinkt` (or another name you prefer).
2. Do not initialise it with a README, licence or `.gitignore` because this starter already contains a README.
3. Upload the contents of this folder to the repository's root. Keep the `.github/workflows/deploy.yml` file and the `assets` folder.

## 2. Enable GitHub Pages

1. Open the repository's **Settings → Pages**.
2. Under **Build and deployment**, choose **GitHub Actions** as the source.
3. Open the **Actions** tab. The workflow should start after the files are pushed to the `main` branch.
4. When the workflow succeeds, the site will be available at `https://YOUR-GITHUB-USERNAME.github.io/flinkt/`.

If the repository is named `YOUR-GITHUB-USERNAME.github.io`, the address is instead `https://YOUR-GITHUB-USERNAME.github.io/`.

## 3. Update the content

Edit `content.js` to update:
- `focusAreas`: the four landing-page focus tiles
- `updates`: latest news, events and project highlights
- `themes`: research themes
- `projects`: ongoing projects
- `people`: core team profiles

Edit `index.html` for the About, Education, roadmap, partner, contact and social media text. Replace all sample names, example email addresses and placeholder copy before making the site public.

## 4. Add real profile photos and logos

Put image files in `assets/`, then update the relevant HTML or content structure to reference them. Use images only with permission and appropriate credits.

## 5. Local preview

Open `index.html` in a browser. No local server is required for this static starter.

## Important content checklist before launch

- Confirm the official FlinKT name expansion (if any), mission and vision.
- Replace temporary logo and agree the brand colours.
- Add Sunil's video URL and a short introduction.
- Confirm centre leader, contact email, postal address and LinkedIn page.
- Add real projects, publications, course/minor links and opportunities.
- Add partner/advisory board logos only after approval.
- Add accessibility text and photo credits for all images.
