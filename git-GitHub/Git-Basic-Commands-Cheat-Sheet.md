# Basic Git Commands & Everyday Workflow – Cheat Sheet
Created together with Gemini on 2026-12-06 | Manfred (Manne) Hoffmann | https://github.com/manne65-hd

> **Golden Rule:** Never edit multiple interconnected files directly in the GitHub web UI. Always work in a **local clone** on a dedicated **feature/bugfix branch**, verify everything with `git diff`, and merge via a Pull Request.

---

## 1. Inspecting Configuration & Identities
Check which settings are active and **which file** they come from (`system`, `global`, or `local`):

```bash
# Show all active settings with file origin
git config --list --show-origin

# Filter for user.name and user.email (works reliably in Git Bash)
git config --list --show-origin | grep user
```

---

## 2. Separating Work & Personal Accounts (Mixed Machine Setup)
Keep your global work identity untouched (`~/.gitconfig`) and override it **only inside your personal repository** (`.git/config`):

### A. Clone directly into the current empty folder (with username hint for Windows Credential Manager)
Adding `<username>@` in front of `github.com` tells the **Windows Git Credential Manager** which GitHub account to authenticate against, preventing collisions with a work account:

```bash
# Note the trailing dot (.) to clone directly into the current empty folder
git clone https://<username>@github.com/<username>/<repository>.git .
```

*(If already cloned, update the remote URL afterwards:)*
```bash
git remote set-url origin https://<username>@github.com/<username>/<repository>.git
```

### B. Set local commit author identity
```bash
git config --local user.name "Manfred (Manne) Hoffmann"
git config --local user.email "your-github-email@example.com"
```

---

## 3. Clean Feature / Bugfix Branch Workflow
1. **Create and switch to a new branch** (use `feat/...` for new content, `bugfix/...` for fixes):
   ```bash
   git switch -c feat/my-new-feature
   ```
2. **Review your local changes before committing:**
   ```bash
   # Compact file overview (M = modified, D = deleted, ?? = untracked)
   git status -s

   # Line-by-line diff of unstaged changes (use --cached after git add)
   git diff
   ```
3. **Stage and commit on the feature branch:**
   ```bash
   git add .
   git commit -m "Feat: describe what you added or changed"
   ```
4. **Merge into `main` (choose one of two options):**
   * **Option A — Via GitHub Pull Request (best for larger changes or visual web review):**
     ```bash
     git push -u origin feat/my-new-feature
     ```
     Then open a Pull Request on GitHub, review *Files changed*, click **Merge pull request**, and delete the remote branch.
   * **Option B — Fast Local Solo Merge with `--no-ff` (no need to push the branch first):**
     Using `--no-ff` (*no fast-forward*) forces a dedicated merge commit so the branch history remains visible in Git/GitHub graphs even though the branch never existed on `origin`. Adding `--no-edit` accepts the default merge commit message without opening an editor:
     ```bash
     git switch main
     git merge --no-ff --no-edit feat/my-new-feature
     git push
     git branch -d feat/my-new-feature
     ```

---
## 4. Generating Clean Diffs for AI Code Reviews

While visual diff tools (such as VS Code) are great for human inspection, plain-text CLI diffs are ideal for pasting into an AI assistant for a quick pre-commit review:

```bash
# Show compact file summary + full line-by-line diff of unstaged changes
git status -s && git diff

# Same check AFTER running 'git add' (staged changes ready to commit)
git status -s && git diff --cached

# Compare your entire feature branch against main (great before opening a PR)
git diff main...HEAD

# Print full output in terminal without 'less' pagination (':' prompt)
git --no-pager diff --cached

# Copy the diff directly to the clipboard (avoids pager & terminal selection)
git diff --cached | clip    # Windows (Git Bash / PowerShell)
git diff --cached | pbcopy  # macOS
```

### Inspecting Brand-New (Untracked) Files

Git ignores untracked (`??`) files until they are registered in the index, which is why `git diff` appears empty on newly created files. Use `-N` (*intent-to-add*) to include new files in `git diff` before fully staging them:

```bash
# Register new files as intent-to-add and inspect their full content
git add -N . && git status -s && git diff

# Or pipe directly to clipboard for an AI review
git add -N . && git diff | clip    # Windows
git add -N . && git diff | pbcopy  # macOS
```

---

## 5. Branch Overview & Cleanup
After merging a Pull Request on GitHub, bring `main` up to date and clean up stale branches:

```bash
# Standard cleanup after a normal PR merge
git switch main
git pull --prune
git branch -d feat/my-new-feature
```

### Inspect all local & remote branches
```bash
git fetch --prune && git branch -a -vv
```

### Delete a branch forcefully (local + remote)
Use uppercase `-D` only if Git warns that the branch is not fully merged (e.g., after a manual reset):
```bash
git branch -D bugfix/old-branch
git push origin --delete bugfix/old-branch
```

### Visual branch & commit graph
Open Git's built-in history viewer in the background (`&` keeps your terminal prompt usable):
```bash
gitk --all &
```

---

## 6. Emergency Recovery (When Commits Landed on the Wrong Branch)
If `main` got messy and you want `main` to match your clean branch 1:1:

```bash
# Option A: Merge changes and automatically let the other branch win any conflict
git switch main
git merge -X theirs origin/bugfix/clean-branch
git push

# Option B: Hard-reset main to match the clean branch identically (use with care!)
git switch main
git reset --hard origin/bugfix/clean-branch
git push --force-with-lease
```

---

## TWEAKS to replace nerdy default-behaviour with more convenient alternatives

### 1. Replace Vim with VS Code as Git's default editor
By default, Git falls back to **Vim** whenever it needs a commit or merge message—trapping many developers in a terminal editor they never asked for *(see [scary Vim screenshot](Screenshots/git-Bash-Triggers-Vim.png))*.  
Configure VS Code to open a regular tab instead and wait until you close it:
```bash
git config --global core.editor "code --wait"
```

### 2. Skip the editor prompt completely on local `--no-ff` merges
When performing a local solo merge (`--no-ff`), pass `--no-edit` to accept Git's auto-generated merge message (`Merge branch '...'`) immediately without opening any editor at all:
```bash
git merge --no-ff --no-edit feat/my-new-feature
```

### 3. Open Git's built-in visual commit graph in the background
Instead of deciphering ASCII art in `git log --graph`, launch `gitk` with a trailing `&` so your terminal prompt stays usable:
```bash
gitk --all &
```
