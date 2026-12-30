# git-scripts Installation

Self-hosting Git deployment infrastructure where the scripts deploy themselves.

---

## Pre-requisites

**Note:** This document assumes you are comfortable with Linux system administration. If you don't know how to configure the items below, this system is not for you.

Your server must have:

1. A Linux OS (examples assume Debian)
2. A static IP address
3. A local hostname (optional, but helpful)
4. SSH enabled
5. A non-root user with sudo privileges
6. Key-based SSH authentication for that user (no passwords)

---

## Conventions

> **Username:** All commands use `user` as the example username. Substitute your own username where appropriate.
>
> **Server:** All commands use `git.local` as the example server hostname. Substitute your own hostname or IP address where appropriate.
>
> **Paths:** All commands use `/git/` as the base directory. This can be changed, but you must update all references consistently.

---

## Step 1: Install Git

SSH to your server:

```bash
ssh user@git.local
```

Install Git (Debian/Ubuntu):

```bash
sudo apt install -y git
git --version
```

> **Note:** Commands in this document are for Debian. Substitute the relevant commands for your distribution.

---

## Step 2: Set Up Directory Structure

Create the base directory structure:

```bash
# Create base directory (default is /git, can be changed)
sudo mkdir -p /git
sudo chown user:user /git
cd /git

# Create the bare repo (infrastructure source)
git init --bare --object-format=sha256 git-scripts.git
```

> **Important:** `git-scripts` uses SHA-256 for object hashing. The `--object-format=sha256` flag is **required** or pushes will fail.

> **Default Branch:** Git defaults to `master` as the initial branch. To use `main` or another name:
>
> ```bash
> cd git-scripts.git
> git branch -m main
> cd ..
> ```
>
> Or configure globally: `git config --global init.defaultBranch main`

Create the deployment target directory:

```bash
mkdir -p scripts
```

Verify the structure:

```bash
ls -la /git/
```

You should see both `git-scripts.git` and `scripts` directories with `user:user` ownership and `775` permissions.

---

## Step 3: Install Bootstrap Hook

**On your workstation:**

Clone the repo (if you haven't already):

```bash
git clone https://github.com/pitx3/git-scripts.git
cd git-scripts
```

Copy the bootstrap hook to the server:

```bash
scp self-hooks/post-receive.bootstrap user@git.local:/git/git-scripts.git/hooks/post-receive
```

Make it executable on the server:

```bash
ssh user@git.local "chmod +x /git/git-scripts.git/hooks/post-receive"
```

**On the server, verify:**

```bash
ls -la /git/git-scripts.git/hooks/post-receive
```

Should show: `-rwxr-xr-x` (executable)

---

## Step 4: Configure Variables

**On your workstation,** verify and update the following files before pushing. Defaults are shown:

### `new-git-repo-server` (line ~70)

```bash
GITHUB_USER="<your-github-user>"
REPO_PATH="/git"
SCRIPTS_SOURCE="/git/scripts"
```

### `new-git-repo-workstation`

```bash
GITHUB_USER="<your-github-user>"
GIT_SERVER="user@git.local"
DEFAULT_ORIGIN_PATH="/git"
SCRIPTS_SOURCE="/git/scripts"
```

### `hooks/post-receive.default`

```bash
GITSCRIPTS_DIR="/git/scripts"
```

### `self-hooks/post-receive`

```bash
GITSCRIPTS_DIR="/git/scripts"
```

### `self-hooks/post-receive.bootstrap`

```bash
GITSCRIPTS_DIR="/git/scripts"
```

> **Important:** All `GITSCRIPTS_DIR` and `SCRIPTS_SOURCE` values must match your chosen deployment path.

---

## Step 5: Push to Server

**On your workstation:**

Configure remotes:

```bash
git remote rename origin github
git remote add origin user@git.local:/git/git-scripts.git
```

Push to the server:

```bash
git push origin main
```

> **DO NOT PUSH** until you have verified all paths and variables in Step 4.

---

## Done

That's it. You're set up.

The bootstrap hook will deploy the infrastructure to `/git/scripts/` on the first push. Subsequent pushes to any branch with `release` in the name will be handled by the deployed `self-hooks/post-receive`.

---

## Optional: GitHub Mirroring

**Note:** If you choose not to use GitHub Mirroring, the `sync-github` shared script will fail with a "GitHub CLI (gh) not found" error.

**Options if not using GitHub:**

1. Add a `PHASES` variable to your `pipeline.conf` that excludes `sync-github`
2. Or edit `/git/scripts/shared/sync-github` to exit immediately: `exit 0`

---

### Install GitHub CLI (Only If Mirroring)

**On the server:**

```bash
sudo apt install gh
gh --version
```

---

### Authenticate gh (Only If Mirroring)

```bash
gh auth login
```

**Answers to prompts:**

1. **GitHub.com**
2. **SSH**
3. **Generate a new SSH key** — `Y`
4. **Enter passphrase** — optional, but recommended for security
5. **Title for SSH key** — `(GitHub CLI)` default is fine
6. **How to authenticate?** — Since this is a no-desktop install, choose **Paste an authentication token**
7. **On another machine:**
   - Log into your GitHub.com account
   - Go to: https://github.com/settings/tokens
   - Generate a **Fine-grained token** (not classic)
   - Choose non-expiring if possible (or set expiry and re-authenticate later)
   - **Add permissions:**
     - Contents (read/write)
     - Repository creation (read/write)
     - Metadata (read-only) — added automatically
   - **IMMEDIATELY COPY THE GENERATED TOKEN** — you cannot retrieve it later
   - Paste the token into your SSH session

---

### Verify Authentication

```bash
gh auth status
```

Should show you are logged in to GitHub.com with the SSH key.

---

## License

[GPLv3](.LICENSE)
