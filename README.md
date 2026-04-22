# Portfolio Site

Static portfolio scaffold for presenting finance and quant projects.

## Files

- `index.html`: landing page
- `credit-risk.html`: credit risk case study
- `copper.html`: copper research case study
- `energy.html`: energy equity research case study
- `soyb.html`: options analytics case study
- `styles.css`: shared styling
- `assets/`: copied chart images used as hero visuals
- `files/`: copied markdown and PDF source materials used by the site

## Open locally

Double-click `index.html`, or serve the folder with a simple local server.

Example with Python:

```bash
cd portfolio-site
python -m http.server 8000
```

Then open `http://localhost:8000`.

## GitHub Pages deployment

This folder is already prepared as a static site.

### Recommended workflow

1. Create a new GitHub repository, for example `louis-portfolio`.
2. Upload the full contents of `portfolio-site` to the root of that repository.
3. In GitHub, open `Settings` -> `Pages`.
4. Under `Build and deployment`, choose:
   - `Source`: `Deploy from a branch`
   - `Branch`: `main`
   - `Folder`: `/ (root)`
5. Save and wait for the GitHub Pages URL to appear.

Your URL will usually look like:

`https://<your-github-username>.github.io/<repo-name>/`

## After deployment

- Add your final resume PDF into this folder and link it from `index.html`
- Add LinkedIn and GitHub profile links on the homepage
- Replace any placeholder personal wording with your preferred final branding
- Update `CV/PORTFOLIO_INTEGRATION_PACK.md` with the final public URL
