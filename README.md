

This repo includes a preconfigured `vercel.json` for one-click deploys on Vercel.

## GitHub Repo Setup
- Commit and push to a new repo:
  ```bash
  git init
  git add -A
  git commit -m "chore: initial commit"
  git branch -M main
  git remote add origin <your-github-repo-url>
  git push -u origin main
  ```
- CI runs automatically via `.github/workflows/ci.yml`.
- Code style enforced by **Prettier** and **ESLint**.
