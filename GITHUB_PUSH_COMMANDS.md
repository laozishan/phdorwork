# Push PathFit to GitHub

## Option A: create an empty GitHub repo first, then run these commands

Replace:

- `YOUR_USERNAME`
- `YOUR_REPO_NAME`

```bash
cd pathfit-github-ready

git init
git add .
git commit -m "Initial commit: PathFit PhD vs Work app"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
git push -u origin main
```

## Option B: using GitHub CLI

```bash
cd pathfit-github-ready

git init
git add .
git commit -m "Initial commit: PathFit PhD vs Work app"

gh repo create pathfit --public --source=. --remote=origin --push
```

## Enable GitHub Pages

After pushing:

1. Open your repo on GitHub.
2. Go to Settings → Pages.
3. Source: Deploy from a branch.
4. Branch: main.
5. Folder: /root.
6. Save.
