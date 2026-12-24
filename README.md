# Photography Portfolio

A responsive, single-page photography portfolio built with plain HTML, CSS and JavaScript. No build step or package installation is needed.

## Website

Once GitHub Pages is enabled and deployment succeeds, the expected address is:

https://alexxue1949.github.io/mywesite/

## Enable GitHub Pages

1. Open **Settings → Pages** in this repository.
2. Under **Build and deployment**, choose **GitHub Actions** as the source.
3. Open **Actions** and check the workflow named **Deploy photography portfolio to GitHub Pages**.
4. When the workflow succeeds, the site will be available at the address above.

The workflow deploys automatically whenever you push a change to the `main` branch. You can also run it manually from the Actions tab.

### Repository visibility

This repository is currently private. GitHub Pages for a private repository depends on your GitHub plan. If GitHub tells you that Pages is not available for this private repository, you can either use a plan that supports private-repository Pages or make the repository public in **Settings → General → Danger Zone → Change repository visibility**. Making it public means the source code will be visible to everyone; do that only if you are comfortable with it.

## Personalize the page before sharing

Edit `index.html` and replace the sample details:

- `YOUR NAME` / `Your Name` — your photographer name
- `[Your City]` — your city
- `hello@yourname.com` — your real contact email
- Instagram and Behance links — your profile URLs
- Sample Unsplash image URLs — replace them with your own photographs

The current photographs are illustrative placeholders, not your original work. The page also loads the sample images and Google Fonts from external services.

## Files

- `index.html` — complete website
- `.github/workflows/pages.yml` — automatic GitHub Pages deployment
- `.nojekyll` — disables Jekyll processing for this static site
