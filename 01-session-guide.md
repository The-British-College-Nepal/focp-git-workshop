# 30-Minute Session Guide: Git, GitHub & Portfolio Submission

Follow these five parts during the 30-minute practical session.

---

## Part 1: Why Git & GitHub? (00–05 min)

1. **Portfolio Weighting:** Your Programming Portfolio is **60% of the module**, and **20% of the portfolio** is graded directly on your **Use of Git and GitHub**.
2. **Evidence of Weekly Work:** Do not upload everything in one giant commit at the end of the semester. Commit **every week** so your commit history clearly shows how you progressed.
3. **Zero Lost Work:** Pushing to GitHub backs up your code so you can move seamlessly between campus machines and your personal laptop.
4. **Private Repository Rule (Mandatory):**
   - Your portfolio repository **MUST be Private**.
   - Keeping assessed code in a public repository may be treated as **academic dishonesty**.
5. **Naming Conventions (Mandatory):**
   - **Your Repo Name:** `focp-portfolio-<student-id>` (lowercase kebab-case, e.g., `focp-portfolio-c1234567`).
   - **Required Root Folders (DO NOT RENAME):** `notebooks/`, `project/`, `log/`, `README.md`. Renaming these caps your grade at **40**.
   - **Your Files & Folders:** Lowercase with hyphens or underscores, **no spaces** (e.g., `week_03_exercises.ipynb`, `grade_calculator.py`).

---

## Part 2: Setup & Clone Your Portfolio (05–12 min)

### 2.1 Configure Git (first time on a computer)
```bash
git config --global user.name "Your Full Name"
git config --global user.email "your.student.email@student.leedsbeckett.ac.uk"
```

### 2.2 Create Your Private Portfolio from the Template
1. Open the template repository: **[The-British-College-Nepal/focp-portfolio](https://github.com/The-British-College-Nepal/focp-portfolio)** (or use your GitHub Classroom link on MyBeckett if provided).
2. Click **Use this template** → **Create a new repository**.
3. Name it `focp-portfolio-<your-student-id>` (e.g., `focp-portfolio-c1234567`).
4. Set visibility to **Private** and click **Create repository**.

### 2.3 Link Your Machine to GitHub & Clone
Before cloning a private repository, link your machine to GitHub (SSH keys recommended). See the full step-by-step guide: **[Connecting Git to GitHub](04-connecting-git-to-github.md)**.

Clone using the **SSH** URL:
```bash
git clone git@github.com:<your-username>/focp-portfolio-<your-student-id>.git
cd focp-portfolio-<your-student-id>
```
Verify you see `README.md`, `notebooks/`, `project/`, and `log/`.

---

## Part 3: Daily Git Workflow (12–20 min)

Every time you finish a lab task, project feature, or logbook update, run the **4-step cycle**:

```bash
# 1. Check what changed
git status

# 2. Stage your changes
git add .

# 3. Commit with a semantic commit message
git commit -m "feat(week-03): complete hello world notebook"

# 4. Push to GitHub
git push
```

### Use Semantic Commit Messages
Semantic commits follow the format `<type>(<scope>): <short description>`, making your commit history easy for markers (and future employers) to read:

| Prefix | When to Use | Example |
| :--- | :--- | :--- |
| `feat:` | New weekly task, notebook, or project feature | `feat(week-04): add loop exercises` |
| `docs:` | Updating `README.md`, `log/logbook.md`, or comments | `docs(log): add week 4 reflection` |
| `fix:` | Fixing a bug in code or a notebook | `fix(project): handle empty user input` |
| `refactor:` | Improving variable names, functions, or code style | `refactor(project): extract menu helper` |
| `chore:` | Repo setup, `.gitignore`, or housekeeping | `chore: add Python gitignore` |

- **Avoid vague messages:** `stuff`, `asdf`, `update`, `final final v2`.

---

## Part 4: Branching & Markdown (20–25 min)

### 4.1 Why Use Branches?
Branches let you work on a new feature or weekly task without breaking your working `main` branch.

```bash
# Create and switch to a new branch (use lowercase kebab-case)
git switch -c feature/update-readme

# Make your edits to README.md or log/logbook.md, then stage & commit:
git add README.md
git commit -m "docs(readme): add student details and portfolio summary"

# Switch back to main and merge your branch
git switch main
git merge feature/update-readme

# Push main to GitHub
git push
```

*(You can practice this safely right now in [`practice-sandbox/`](practice-sandbox/README.md).)*

### 4.2 Completing `README.md` & `log/logbook.md`
- **`README.md`:** Replace all `[Placeholders]` with your name, student ID, and a clear summary of your notebooks and project.
- **`log/logbook.md`:** Use Markdown headings (`##`), bullet lists (`-`), links (`[Week 3](../notebooks/week-03-hello-world/README.md)`), and check your spelling.

---

## Part 5: Final Submission Workflow (25–30 min)

Before the deadline (**11:00 AM, Monday 7th December 2026**):

1. Check all root folders are still named `notebooks/`, `project/`, `log/`, and `README.md`.
2. Ensure `README.md` and `log/logbook.md` are complete and proofread.
3. Test your Python code in `project/` so it runs cleanly without errors.
4. Make your final commit using the **standard University guideline** message `"Final Commit"` and push:
   ```bash
   git add .
   git commit -m "Final Commit"
   git push
   ```
5. Open your **private** GitHub repository in a browser and verify all files are visible on `main`.
6. Complete the **blank submission** on **MyBeckett** — without this, your submission is incomplete.
