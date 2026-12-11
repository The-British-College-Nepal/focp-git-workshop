# Practice Sandbox (`practice-sandbox/`)

Use this folder during the 30-minute session to safely practice **branching**, **editing Markdown**, **editing Python**, and **committing**.

## 5-Minute Exercise

1. Create a branch using proper naming:
   ```bash
   git switch -c practice/hello-git
   ```
2. Edit [`hello.py`](hello.py) to print your name, and tick the checklist below:
   - [ ] Created a new branch
   - [ ] Edited `hello.py`
   - [ ] Committed changes with a clear message
3. Stage and commit your work using a semantic commit:
   ```bash
   git add practice-sandbox/
   git commit -m "feat(sandbox): complete Git sandbox exercise"
   ```
4. Switch back to `main` and merge:
   ```bash
   git switch main
   git merge practice/hello-git
   ```
