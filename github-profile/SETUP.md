# Deploy Your GitHub Profile README

This folder contains everything for your **GitHub Profile README** — the special repo that shows up on [github.com/mithulram](https://github.com/mithulram).

## One-time setup (2 minutes)

### 1. Create the profile repository

On GitHub, create a **new public repository** named exactly:

```
mithulram
```

> Important: The repo name must match your username exactly (`mithulram/mithulram`).  
> Check **"Add a README file"** is **unchecked** — we'll push our own.

### 2. Push these files

From your machine:

```bash
# Clone the empty profile repo
git clone https://github.com/mithulram/mithulram.git
cd mithulram

# Copy files from this folder (after merging the PR, or copy from github-profile/)
cp -r /path/to/remote_cursor/github-profile/* .
cp -r /path/to/remote_cursor/github-profile/.github .

git add .
git commit -m "feat: add stunning GitHub profile README"
git push origin main
```

### 3. Enable GitHub Actions

1. Go to **Settings → Actions → General**
2. Set **Workflow permissions** to **Read and write permissions**
3. The snake animation workflow will run automatically and populate `output/`

### 4. Pin your best repos

On your profile, pin 6 repos (suggested):

- `rupee-route`
- `remote_cursor`
- `secure-asset-access-api`
- `service-health-incident-monitor`
- `mithulram-portfolio`
- `automotive-security-test-bench`

### 5. Update your GitHub bio (optional)

Go to **Profile → Edit profile** and add:

```
Full-stack engineer @ SRMIST · Tamil Nadu · Flutter · Fintech · Automotive Security
☕ Building RupeeRoute, RemoteCursor & production-grade portfolio projects
Portfolio → mithulram-portfolio.vercel.app
```

## What's included

| File | Purpose |
|------|---------|
| `README.md` | Your profile page — animated header, stats, projects, humor |
| `.github/workflows/snake.yml` | Auto-updates the contribution snake every 6 hours |

## Customize

- **LinkedIn URL**: Update the badge link in `README.md` if your handle differs
- **Quotes widget**: Powered by [quotes-github-readme](https://github.com/PiyushSuthar/github-readme-quotes)
- **Stats**: Auto-pull from [github-readme-stats](https://github.com/anuraghazra/github-readme-stats)
