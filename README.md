# 🧠 Git Command Cheat Sheet

> A complete, beginner-friendly Git cheat sheet by [Shakil Khan](https://github.com/holleshakilkhan-bit) — AI Developer | SaaS Builder 🇧🇩
>
> Protidin-er kajer sob Git command ek jaygay. Star ⭐ diye rekho, kaje lagbe!

---

## ⚙️ 1. Setup (Prothombar)

```bash
git --version                                   # Git install ache kina dekho
git config --global user.name "Shakil Khan"     # Tomar naam set koro
git config --global user.email "you@email.com"  # Tomar email set koro
git config --list                               # Sob setting dekho
```

## 🚀 2. Notun Project Shuru

```bash
git init                        # Current folder-e Git shuru koro
git clone <repo-url>            # GitHub theke repo download koro
git clone <repo-url> my-folder  # Nirdishto folder-e clone koro
```

## 📸 3. Daily Workflow (Sobcheye Beshi Lage)

```bash
git status                      # Ki change hoyeche dekho
git add <file>                  # Ekta file stage koro
git add .                       # Sob file stage koro
git commit -m "message"         # Commit koro
git push                        # GitHub-e pathao
git pull                        # GitHub theke latest nao
```

> 💡 **Golden Rule:** `add → commit → push`

## 🌿 4. Branch

```bash
git branch                      # Sob branch dekho
git branch feature-login        # Notun branch banao
git checkout feature-login      # Branch-e jao
git checkout -b feature-login   # Branch baniye sathe sathe jao
git switch main                 # Main branch-e firo (new style)
git merge feature-login         # Branch main-e merge koro
git branch -d feature-login     # Branch delete koro
```

## 🔍 5. History & Difference

```bash
git log                         # Commit history dekho
git log --oneline               # Short history
git log --oneline --graph --all # Graph shoho history
git diff                        # Ki change hoyeche dekho
git diff --staged               # Staged change dekho
git show <commit-id>            # Ekta commit-er detail dekho
```

## ↩️ 6. Undo / Bhul Thik Kora

```bash
git restore <file>              # File-er change batil koro
git restore --staged <file>     # Stage theke namiye ano
git reset --soft HEAD~1         # Last commit batil, change thakbe
git reset --hard HEAD~1         # Last commit + change sob batil ⚠️
git revert <commit-id>          # Safe bhabe commit ultao
git commit --amend              # Last commit message thik koro
```

## ☁️ 7. Remote (GitHub)

```bash
git remote -v                              # Remote list dekho
git remote add origin <repo-url>           # GitHub repo connect koro
git push -u origin main                    # Prothombar push
git push origin feature-login              # Branch push koro
git pull origin main                       # Main theke pull koro
git fetch                                  # Na merge kore update ano
```

## 📦 8. Stash (Kaj Lukiye Rakha)

```bash
git stash                       # Change lukiye rakho
git stash list                  # Lukano kajer list
git stash pop                   # Lukano kaj firiye ano
git stash drop                  # Lukano kaj delete koro
```

## 🏷️ 9. Tag & Release

```bash
git tag v1.0                    # Version tag dao
git tag                         # Sob tag dekho
git push origin v1.0            # Tag GitHub-e pathao
```

## 🛠️ 10. Useful Extra

```bash
git rm <file>                   # File delete + stage koro
git mv old.txt new.txt          # File rename koro
git clean -fd                   # Untracked file/folder delete ⚠️
git blame <file>                # Ke kon line likheche dekho
git cherry-pick <commit-id>     # Onno branch theke commit ano
git rebase main                 # Branch main-er upore bosao
```

## 🆘 11. Common Problem & Solution

| Problem | Solution |
|---|---|
| `push rejected` | Age `git pull` koro, tarpor `git push` |
| Merge conflict | File khule `<<<<<<<` ongsho thik kore `git add .` + `git commit` |
| Bhul commit message | `git commit --amend -m "new message"` |
| File add korte bhule gecho | `git add <file>` then `git commit --amend --no-edit` |
| Wrong branch-e commit | `git log` theke id niye sothik branch-e `git cherry-pick <id>` |

## 📝 12. .gitignore Example

```gitignore
# Python
__pycache__/
*.pyc
venv/
.env

# Node
node_modules/

# OS
.DS_Store
Thumbs.db
```

---

<p align="center">
  Made with ❤️ by <a href="https://github.com/holleshakilkhan-bit">Shakil Khan</a> · Jessore, Bangladesh 🇧🇩
</p>
<p align="center">⭐ Star this repo if it helps you!</p>

---

## 13. ⚡ Useful Git Aliases

Speed up daily work — ekbar set korlei hobe:

```bash
git config --global alias.st status
git config --global alias.co checkout
git config --global alias.br branch
git config --global alias.cm "commit -m"
git config --global alias.lg "log --oneline --graph --all"
```

Then use: `git st`, `git co main`, `git lg` 🚀
