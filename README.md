<div align="center">
<img width="1200" height="475" alt="GHBanner" src="https://github.com/user-attachments/assets/0aa67016-6eaf-458a-adb2-6e31a0763ed6" />
</div>

# Run and deploy your AI Studio app

This contains everything you need to run your app locally.

View your app in AI Studio: https://ai.studio/apps/drive/1z4NDJC22zBoVAqBZ3He23moRw2uCw1Hr

## Run Locally

**Prerequisites:**  Node.js


1. Install dependencies:
   `npm install`
2. Set the `GEMINI_API_KEY` in [.env.local](.env.local) to your Gemini API key
3. Run the app:
   `npm run dev`

## Build and Preview

1. Create a production build:
   `npm run build`

2. Preview the production build locally:
   `npm run preview`

The `build` command will output production-ready files into `dist/`.

## Environment variables

Keep secrets out of your repository. This project looks for the following environment variables:

- `GEMINI_API_KEY` — used by the frontend to access the Gemini API. Put this in your local file: `.env.local`.

Example `.env.example` (do not commit your real key):

```
# .env.example
GEMINI_API_KEY=REPLACE_ME
```

Notes:
- `.env.local` is ignored by `.gitignore` so it won't be committed to the repo.
- For production builds, set environment variables in your deployment platform or create a `.env.production` file and never commit actual secrets.

## CSS & Tailwind

This project loads Tailwind from a CDN inside `index.html` which means you don't need a local Tailwind build step. However `index.html` expects `/index.css`, which must exist during development and production to avoid a 404.

I added `index.css` with a minimal reset; you can expand it or integrate a PostCSS/Tailwind build if you prefer.

## GitHub Pages (Automatic deploy)

This repo includes a GitHub Actions workflow to build and deploy the app to GitHub Pages automatically when you push to `main`.

- The action runs `npm ci` and builds with a repo-based `base` path so the app assets load when served from: `https://<username>.github.io/<repo>/`.
- The action uses `peaceiris/actions-gh-pages` to publish the `dist/` output to the `gh-pages` branch.

If you prefer to use a different publish branch (or a custom domain) update `.github/workflows/deploy.yml`.

After the first push to `main` (or subsequent pushes), enable GitHub Pages in repository settings:

1. Go to Settings → Pages
2. Source: Choose `gh-pages` branch (root)
3. Save — your site will be published at `https://<username>.github.io/<repo>/`.

If you want to use the root site (https://<username>.github.io), you can remove `--base /<repo>/` from the build step; otherwise the automatic build uses the repo name.

## Custom domain / CNAME

If you'd like to use a custom domain, add a repository secret named `GH_PAGES_CUSTOM_DOMAIN` with the value set to your domain (e.g., `www.example.com`). The workflow creates a `dist/CNAME` file automatically before deploying which tells GitHub Pages to use your custom domain.

To use the custom domain, go to Settings → Secrets and create `GH_PAGES_CUSTOM_DOMAIN`. The workflow will then write `dist/CNAME` with that value before publishing.

## Root site vs. project site

By default the workflow builds with `--base /<repo>/` for GitHub Project Pages. For the GitHub user root site (https://<username>.github.io), set the `USE_ROOT_SITE` environment variable to `true` in the workflow or run the action with `USE_ROOT_SITE=true` — that will build with the default base (`/`) and publish the output.

You can run the workflow manually (Actions → Build and deploy to GitHub Pages → Run workflow) and set `use_root_site` to `true` to build for the root site. On regular pushes, the default remains `false` and the workflow will include the repo base.

## Secret scanning

This repo includes a secret-scanning job that runs on push and pull requests using `perryzjc/detect-secrets-action`. It helps prevent secrets from entering your repository.

To add a baseline for existing secrets so they don't block the scan use:

```bash
pip install detect-secrets
detect-secrets scan > .secrets.baseline
git add .secrets.baseline
git commit -m "Add secrets baseline"
```

The workflow will fail on new secrets not found in `.secrets.baseline` — if a secret is legitimately required, add it to the baseline, otherwise rotate the secret and remove it from the repo.

## 🔁 Push to GitHub: connect local to `https://github.com/Vsrikanth1909/srikanth`

To publish this project to the GitHub repo `Vsrikanth1909/srikanth`, run the commands below from your local `d:\rwt` directory.

PowerShell:
```powershell
cd d:\rwt
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/Vsrikanth1909/srikanth.git
git push -u origin main
```

SSH (if you prefer SSH keys):
```powershell
git remote add origin git@github.com:Vsrikanth1909/srikanth.git
git push -u origin main
```

Using GitHub CLI (adds remote and pushes for you):
```powershell
gh repo create Vsrikanth1909/srikanth --public --source=. --remote=origin
git push -u origin main
```

After pushing the first commit, the GitHub Actions workflow will trigger. Visit the repository Actions tab to view the job logs and confirm the build/deploy process.

### Set secrets using GitHub CLI (optional)
To set your custom domain or other repository secrets easily using the GitHub CLI:

```powershell
# Set custom domain for Pages
gh secret set GH_PAGES_CUSTOM_DOMAIN --body "www.example.com"

# To create or update other secrets
gh secret set GEMINI_API_KEY --body "REPLACE_WITH_REAL_KEY"
```

Remember: do not put real values into `.env.example`; instead, add them via repository secrets or `.env.local` for local development.

### Automatic GitHub Pages setup

The workflow included in `.github/workflows/deploy.yml` sets the Pages source automatically. It will:

- Publish `dist/` to the `gh-pages` branch.
- Use the GitHub REST API to configure the Pages source to the `gh-pages` branch after publishing.

For the action to configure Pages, the job uses token permissions `pages: write` and `id-token: write` so it can update repo settings.

If you previously committed a secret in `.env.example` or elsewhere, rotate that secret immediately and avoid committing secrets in example files — `.env.example` should contain placeholders only.

## 🚀 Deployment

Your project can be deployed to multiple platforms. Below are the quickest options.

### GitHub Pages (automatic via GitHub Actions)

The repository already includes a GitHub Actions workflow that automatically builds and deploys to GitHub Pages on every push to `main`.

1. Ensure your code is pushed to the repo.
2. Go to your GitHub repository → Settings → Pages.
3. The workflow will have created a `gh-pages` branch. Set the source to `gh-pages` (root) if not already set.
4. Your site will be published at: `https://Vsrikanth1909.github.io/srikanth/`

**Notes:**
- Deployments are automatic and free.
- The workflow builds with `--base /srikanth/` by default so assets load under the repo path.
- To use a custom domain, set the `GH_PAGES_CUSTOM_DOMAIN` repository secret (see README section above).
- To deploy to root site, manually run the workflow with `use_root_site: true`.

### Netlify

Netlify offers continuous deployment from GitHub with a simple setup.

**Via Netlify UI:**
1. Go to https://app.netlify.com and sign in (or create an account).
2. Click "New site from Git" → authorize GitHub → select this repository.
3. Build settings:
   - Build command: `npm run build`
   - Publish directory: `dist`
4. Add environment variables: Settings → Build & deploy → Environment → add `GEMINI_API_KEY`.
5. Deploy — Netlify will build and publish automatically.

**Via Netlify CLI (faster):**
```powershell
npm i -g netlify-cli
netlify login
netlify init
npm run build
netlify deploy --prod --dir=dist
```

Netlify will provide a free `.netlify.app` subdomain and supports custom domains.

### Vercel

Vercel offers automatic deployments from GitHub with a zero-config experience for Vite projects.

**Via Vercel UI:**
1. Go to https://vercel.com and sign in (or create an account with GitHub).
2. Click "New Project" → import this repository from GitHub.
3. Vercel auto-detects Vite; configure:
   - Build command: `npm run build`
   - Output directory: `dist`
4. Add environment variables: Settings → Environment Variables → add `GEMINI_API_KEY`.
5. Deploy — Vercel will build and publish automatically.

**Via Vercel CLI (faster):**
```powershell
npm i -g vercel
vercel login
vercel --prod
```

Vercel provides a free `.vercel.app` domain and supports custom domains.

### Comparison

| Platform | Cost | Setup | Custom Domain | Auto Deploy |
|----------|------|-------|---------------|------------|
| GitHub Pages | Free | Built-in | Free (via DNS) | ✅ (via Actions) |
| Netlify | Free tier | Via UI/CLI | Free + paid plans | ✅ |
| Vercel | Free tier | Via UI/CLI | Free + paid plans | ✅ |

All three automatically rebuild and redeploy when you push to `main`.

### Environment variables for production

For GitHub Pages, environment variables are handled by the GitHub Actions workflow (via secrets).
For Netlify/Vercel, add `GEMINI_API_KEY` and other secrets in the platform's dashboard under Build & deploy → Environment Variables.

Never commit real keys to the repository; always use platform-specific secret management.
