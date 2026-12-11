# Connecting Git on Your Machine to GitHub

GitHub **does not accept your GitHub account password** when you run `git clone`, `git push`, or `git pull` from the terminal. You must link your machine to your GitHub account using one of the methods below.

---

## Methods Overview

| Method | Best For | Pros |
| :--- | :--- | :--- |
| **1. SSH Key (Recommended)** | Everyday work on your laptop | Set up once; no password prompts; works smoothly for private repos |
| **2. GitHub CLI (`gh`)** | Quick browser-based setup | Guided interactive login (`gh auth login`) |
| **3. HTTPS + Token (PAT)** | Lab machines or if SSH port 22 is blocked | Uses standard HTTPS; works with Git Credential Manager / VS Code |

> **Recommendation:** Use **Method 1 (SSH Key)** on your own machine. It is the industry standard and avoids repeated login errors.

---

## Method 1: SSH Key Setup (Recommended — Step by Step)

An SSH key pair has two files:
- **Private key** (`id_ed25519`) — stays on your computer. **Never share this file.**
- **Public key** (`id_ed25519.pub`) — safe to upload to GitHub.

### Step 1: Check for an Existing SSH Key
Open your terminal (Mac/Linux) or **Git Bash** (Windows) and run:

```bash
ls -al ~/.ssh
```

If you already see `id_ed25519.pub` (or `id_rsa.pub`), you can skip to **Step 4**, or generate a fresh key below.

### Step 2: Generate a New SSH Key
Run the following command using your **GitHub / University email**:

```bash
ssh-keygen -t ed25519 -C "your.email@student.leedsbeckett.ac.uk"
```

1. When prompted `Enter file in which to save the key`, press **Enter** to accept the default (`~/.ssh/id_ed25519`).
2. When prompted for a passphrase, press **Enter** twice for no passphrase (or enter a passphrase you will remember).

### Step 3: Add Your Key to the SSH Agent

**macOS / Linux / Windows (Git Bash):**
```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
```

*(On macOS, you can also run `ssh-add --apple-use-keychain ~/.ssh/id_ed25519` so it stays loaded after restarts.)*

### Step 4: Copy Your Public Key
Print your **public** key (note the `.pub` extension) and copy the entire output:

```bash
cat ~/.ssh/id_ed25519.pub
```

Shortcut to copy directly to your clipboard:
- **macOS:** `pbcopy < ~/.ssh/id_ed25519.pub`
- **Windows (Git Bash):** `clip < ~/.ssh/id_ed25519.pub`

### Step 5: Add the Public Key to GitHub
1. Sign in to **[github.com](https://github.com)**.
2. Click your profile picture (top-right) → **Settings**.
3. In the left sidebar, click **SSH and GPG keys**.
4. Click **New SSH key**.
5. Give it a clear **Title** (e.g., `My Laptop` or `MacBook Air`).
6. Set **Key type** to `Authentication Key`.
7. Paste your `.pub` key into the **Key** box and click **Add SSH key**.

### Step 6: Test Your Connection
Run:

```bash
ssh -T git@github.com
```

If prompted `Are you sure you want to continue connecting (yes/no)?`, type `yes` and press **Enter**.  
You should see:

```text
Hi <your-username>! You've successfully authenticated, but GitHub does not provide shell access.
```

### Step 7: Always Clone Using the **SSH** URL
On GitHub, click the green **Code** button → select the **SSH** tab (it starts with `git@github.com:...`):

```bash
git clone git@github.com:<your-username>/focp-portfolio-<your-student-id>.git
```

#### Already cloned with HTTPS by mistake? Switch it to SSH:
```bash
git remote set-url origin git@github.com:<your-username>/focp-portfolio-<your-student-id>.git
```

---

## Method 2: GitHub CLI (`gh`)

If you prefer logging in through your browser without manually managing keys:

1. Install GitHub CLI from [cli.github.com](https://cli.github.com).
2. Run:
   ```bash
   gh auth login
   ```
3. Choose **GitHub.com** → **SSH** (or **HTTPS**) → **Login with a web browser**, and follow the one-time code prompt.

---

## Method 3: HTTPS + Personal Access Token (PAT)

Use this on shared university lab computers (where you shouldn't leave an SSH key) or if a network blocks SSH:

1. On GitHub, go to **Settings** → **Developer settings** → **Personal access tokens** → **Tokens (classic)** → **Generate new token**.
2. Select the `repo` scope and copy the generated token (you only see it once).
3. Clone using the **HTTPS** URL (`https://github.com/...`). When Git asks for a **password**, paste your **token** instead of your GitHub password.

---

## Common Issues & Quick Fixes

- **`Permission denied (publickey)`**
  - Check `ssh -T git@github.com` works.
  - Ensure your key is added to the agent (`ssh-add -l`) and your `.pub` key is in GitHub **Settings → SSH and GPG keys**.
- **Git still asks for a username/password**
  - You cloned using `https://...` instead of `git@github.com:...`. Run `git remote -v` to check, and switch to SSH with `git remote set-url origin git@github.com:...`.
- **Campus Wi-Fi blocks port 22 (`ssh: connect to host github.com port 22: Operation timed out`)**
  - Add the following to `~/.ssh/config` so SSH runs over port 443:
    ```text
    Host github.com
      Hostname ssh.github.com
      Port 443
      User git
    ```
