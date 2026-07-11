# Deploy the GitHub profile README

This folder is a **standalone git repo**. On GitHub it must be published as a public repository named **`aaronleebrooks`** (exact match to your username) so GitHub shows `README.md` on your profile.

Reference: [Managing your profile README](https://docs.github.com/en/account-and-profile/how-tos/profile-customization/managing-your-profile-readme)

## Prerequisites

- GitHub account: `aaronleebrooks`
- Auth ready for `git push` (SSH key or HTTPS credential / `gh auth login`)

## 1. Create the remote repository

**Option A — GitHub UI**

1. New repository
2. Repository name: **`aaronleebrooks`** (must match your username)
3. Visibility: **Public**
4. Do **not** initialize with a README, `.gitignore`, or license (this folder already has the README)
5. Create repository

**Option B — GitHub CLI**

```bash
gh repo create aaronleebrooks --public --source=. --remote=origin --push
```

Run that from inside `github_profile/` after the local commit below (or create empty first, then push).

## 2. Commit and push from this folder

From `github_profile/`:

```bash
git add README.md PINNED_REPOS.md DEPLOY.md .gitignore
git commit -m "Add GitHub profile README"

# If origin is not set yet:
git remote add origin git@github.com:aaronleebrooks/aaronleebrooks.git
# or: git remote add origin https://github.com/aaronleebrooks/aaronleebrooks.git

git push -u origin main
```

## 3. Verify

1. Open [https://github.com/aaronleebrooks](https://github.com/aaronleebrooks)
2. Confirm the profile README renders above your repositories
3. Confirm stats widgets and badges load (they depend on public GitHub APIs / third-party services)
4. Confirm contact links: email, LinkedIn, portfolio

If the repo existed before July 2020 and the README does not appear automatically, open the repo and use **Share to profile**.

## 4. Pin repos

Follow [PINNED_REPOS.md](./PINNED_REPOS.md). Prefer 1–2 strong pins (start with `portfolio_2026` when ready) over filling all six slots.

## Nested repo note (parent `new_job` workspace)

`github_profile/` has its own `.git`. If you later track the parent `new_job` project in git:

- Prefer **not** committing `github_profile/.git` into the parent repo
- Add `github_profile/.git` to the parent `.gitignore`, **or** keep `github_profile/` entirely outside the parent repo's tracked tree
- Treat this folder as a separate remotes/workflow from the portfolio site

## Updating the profile later

Edit `README.md` here, commit, and `git push`. Changes appear on your profile after GitHub refreshes the page.
