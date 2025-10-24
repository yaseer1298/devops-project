# DevOps Project with Git

## 🧩 Objective
This project demonstrates how to manage a DevOps project using Git and GitHub best practices, including version control, branching, and pull requests.

---

## ⚙️ Tools Used
- **Git** – Version control system  
- **GitHub** – Remote repository hosting

---

## 🌿 Branching Strategy
| Branch | Purpose |
|--------|----------|
| `main` | Stable production-ready code |
| `dev` | Development/testing branch |
| `feature/*` | Feature-specific branches |

---

## 🧠 Git Workflow Summary
1. Initialize repository (`git init`)
2. Create branches (`main`, `dev`, `feature`)
3. Add and commit changes
4. Push to GitHub (`git push`)
5. Create pull requests to merge branches
6. Tag versions and update documentation

---

## 🧰 Git Commands Used
```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin <repo-URL>
git push -u origin main
git checkout -b dev
git checkout -b feature/login-page

