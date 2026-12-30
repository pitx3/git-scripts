# new-git-repo Scripts

Automated Git repository provisioning for a self-hosted Git system with GitHub mirroring.

## Overview

The `new-git-repo` scripts create new Git repositories across three locations in a single command:

1. **Local Git Server** (e.g. git.local) - Bare repository at `/git/<repo>.git`
2. **GitHub** - Remote mirror at `github.com/<user>/<repo>`
3. **Workstation** - Local working repository with initial commit

> **Disclaimer:** This system was built and tested on **Debian 13**. While it should work on other Debian-based distributions, no guarantees are made for Arch, Fedora, RHEL, or other non-Debian systems. Paths, package names, and behaviors may differ.

## Conventions

Throughout this documentation:
- `git.local` is used as an **example hostname** for your Local Git Server. 
  Replace with your actual hostname or IP address.
- `<your-github-username>` indicates a placeholder you must replace.
- `<user>@<hostname>` indicates you should use your actual SSH credentials.

## File Naming

| Context | Server Script | Workstation Script |
|---------|---------------|-------------------|
| **In repository** | `new-git-repo-server` | `new-git-repo-workstation` |
| **Installed location** | `/git/scripts/new-git-repo` | `~/.local/scripts/new-git-repo` |

The descriptive names (`-server`, `-workstation`) are only for the source files in the repository. Once installed, both are simply `new-git-repo` in their respective locations.

---

## Prerequisites

These scripts assume the following infrastructure is already in place:

### On Local Git Server (git.local)
- `/git/scripts/` directory with:
  - `hooks/*.default` - Hook templates
  - `pipelines/*.default` - Pipeline templates
  - `shared/` - Shared library scripts (readrefs, debugging, sync-github, deploy-pipelines)
- GitHub CLI (`gh`) installed and authenticated
- SSH access from git.local to github.com configured

### On Workstation
- `~/.local/scripts/` directory exists
- SSH key authentication to Local Git Server configured
- `~/.bash_functions` sourced from `~/.bashrc`

---

## Scripts

### Server Script

**Source file:** `new-git-repo-server`

**Installed location:** `/git/scripts/new-git-repo`

**Purpose:** Creates bare repositories on the Local Git Server with automatic GitHub mirroring.

**Usage:**
```
/git/scripts/new-git-repo <repo-name> [OPTIONS]
```

**Options:**
- `--path <path>` - Override `$REPO_PATH` default value
- `--no-github` - Skip GitHub repo creation
- `--public` - Make GitHub repo public (default: private)
- `--help` - Show help

**Configuration:**

Before first use, edit the script and change:
```
GITHUB_USER="<your-github-username>"  # REQUIRED: Your GitHub username
REPO_PATH="/git"                      # Default path, change if needed

# If your infrastructure is NOT at /git/scripts/, also update:
source "/git/scripts/shared/debugging"  # Change path if needed
```

**Dependencies:**
- Sources `/git/scripts/shared/debugging` (must exist on server at the specified path)

---

### Workstation Script

**Source file:** `new-git-repo-workstation`

**Installed location:** `~/.local/scripts/new-git-repo`

**Purpose:** Creates local repository and orchestrates Local Git Server + GitHub provisioning.

**Usage:**
```
new-git-repo <repo-name> [OPTIONS]
```

**Options:**
- `--no-origin` - Skip Local Git Server provisioning (local repo only)
- `--no-github` - Skip GitHub creation
- `--origin-path <path>` - Path on Local Git Server (default: `$DEFAULT_ORIGIN_PATH`)
- `--remotepath <path>` - Override remote URL path
- `--server <user@host>` - Local Git Server SSH target (default: `$GIT_SERVER`)
- `--public` - Make GitHub repo public
- `--help` - Show help

**Configuration:**

Before first use, edit the script and change:
```
GITHUB_USER="<your-github-username>"  # REQUIRED: Your GitHub username
GIT_SERVER="<user>@<hostname-or-ip>"  # REQUIRED: Your server address
DEFAULT_ORIGIN_PATH="/git"            # Default path, change if needed
```

**Dependencies:**
- Self-contained (debug functions are inlined in the script)

---

## Installation

### 1. Copy Scripts to Locations

```bash
# Server script (on git.local)
scp new-git-repo-server <user>@<hostname>:/git/scripts/new-git-repo
ssh <user>@<hostname> "chmod +x /git/scripts/new-git-repo"

# Workstation script (on workstation)
cp new-git-repo-workstation ~/.local/scripts/new-git-repo
cp new-git-repo-workstation.help ~/.local/scripts/new-git-repo.help
chmod +x ~/.local/scripts/new-git-repo
```

**Note:** The help file (`new-git-repo.help`) must be in the same directory as the workstation script for `--help` to work.

### 2. Configure Both Scripts

Edit both scripts as described in the "Scripts" section above.

**Summary:**
- `GITHUB_USER` - Change in **both** scripts (required)
- `GIT_SERVER` - Change in workstation script only (required)
- `REPO_PATH` / `DEFAULT_ORIGIN_PATH` - Change if not using `/git` (optional)

**Important:**
- Path variables default to `/git` - change **BOTH** if using a different path
- If your infrastructure is not at `/git/scripts/`, update the `source` line in the server script

### 3. Set Up Bash Functions Wrapper

Create or edit `~/.bash_functions`:

```bash
# Do NOT chmod this file - it's sourced, not executed

new-git-repo() {
    ~/.local/scripts/new-git-repo "$@"
}
```

Add to `~/.bashrc` (at the END of the file):

```bash
if [ -f ~/.bash_functions ]; then
    source ~/.bash_functions
fi
```

Reload:
```bash
source ~/.bashrc
```

---

## Quick Start

```bash
# Create a new repository (all three locations)
new-git-repo my-project

# Create local-only repository
new-git-repo my-project --no-origin

# Create without GitHub mirror
new-git-repo my-project --no-github

# Custom server path
new-git-repo my-project --origin-path /custom/git
```

---

## Notes

- Repository names should be lowercase with hyphens (e.g., `my-project`)
- Initial branch is always `main` (SHA-256 repositories)
- GitHub repos are private by default
- **REQUIRED:** Change `GITHUB_USER` and `GIT_SERVER` before first use
- **The `--help` option requires `new-git-repo.help` to be in the same directory as the script**
- **Server script dependency:** The server script sources `/git/scripts/shared/debugging`. If your infrastructure is installed at a different path (e.g., `/var/git/scripts/`), update the `source` line at the top of the server script.
- **Path defaults:** The default path for repositories is `/git`. If using a different path, update **BOTH** `REPO_PATH` (server) and `DEFAULT_ORIGIN_PATH` (workstation).

---

## Troubleshooting

See **[TROUBLESHOOTING.md](TROUBLESHOOTING.md)** for detailed troubleshooting.

### Quick Reference

| Problem | Check This |
|---------|------------|
| GitHub errors | `GITHUB_USER` set to your username? |
| SSH errors | `GIT_SERVER` set to your server? |
| Command not found | `~/.bash_functions` sourced at end of `.bashrc`? |
| --help fails | `new-git-repo.help` in same directory as script? |
| Repo exists | Name already taken on server? |
| Path errors | `--origin-path` or script defaults correct? |
| Debugging not found (server) | Infrastructure path correct in `source` line? |

---

## License

[GPLv3](../LICENSE)
