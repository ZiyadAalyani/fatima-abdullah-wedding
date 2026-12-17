# Push this project to GitHub

1. Install Git from https://git-scm.com/ (check with `git --version`).
2. Create an EMPTY repository on https://github.com (do not add a README) and copy its URL.
3. In this folder, run:

```
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPO.git
git push -u origin main
```

First time using Git? Run once:
```
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

Later updates: `git add .` -> `git commit -m "update"` -> `git push`

Then import the repo in Vercel and follow VERCEL_SETUP.md. Add ADMIN_KEY and DATABASE_URL
as Vercel Environment Variables (see .env.example). Do not commit secrets.
