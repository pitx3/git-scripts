# Troubleshooting: new-git-repo Scripts

Common issues specific to the `new-git-repo` scripts.

---

## Configuration Errors

### GitHub repos fail to create or authentication errors

**Symptom:**
```
error: could not create remote repository at github.com/<your-github-username>/...
```
or
```
HTTP 401: Bad credentials
```
or
```
ERROR: Not authenticated with GitHub. Run: gh auth login
```

**Possible Causes:**

1. **Placeholder not replaced** - `GITHUB_USER` still contains `<your-github-username>` instead of your actual username
2. **Wrong username** - `GITHUB_USER` is set, but not to your GitHub account
3. **GitHub CLI not authenticated** - `gh auth login` hasn't been run on the Local Git Server

**Solution:**

**For Cause 1 (Placeholder):**

Edit **both** scripts and replace the placeholder:

**Server script** (`/git/scripts/new-git-repo`):
```bash
# Change this:
GITHUB_USER="<your-github-username>"

# To this:
GITHUB_USER="actual-username"  # Your real GitHub username
```

**Workstation script** (`~/.local/scripts/new-git-repo`):
```bash
# Change this:
GITHUB_USER="<your-github-username>"

# To this:
GITHUB_USER="actual-username"  # Your real GitHub username
```

**For Cause 2 (Wrong username):**

Verify your GitHub username:
```bash
# On any machine with gh installed
gh api user | jq -r .login
```

Then update both scripts with the correct username.

**For Cause 3 (Not authenticated):**

On the Local Git Server:
```bash
ssh <user>@<hostname>
gh auth login
gh auth status
```

Follow the prompts to authenticate. Verify with `gh auth status` - it should show your username and confirmed token scopes.

For detailed GitHub authentication setup, see: [GitHub CLI Authentication Guide](https://docs.github.com/en/github-cli/github-cli/authenticating-with-the-github-cli)

Delete any incorrectly-created repos from GitHub and retry.

---

### SSH connection fails to Local Git Server

**Symptom:**
```
ssh: Could not resolve hostname <hostname-or-ip>
```
or
```
Permission denied (publickey).
```
or
```
ssh: connect to host <hostname> port 22: Connection refused
```

**Possible Causes:**

1. **Placeholder not replaced** - `GIT_SERVER` still contains `<user>@<hostname-or-ip>` instead of your actual server address
2. **Incorrect user/server combination** - The username or hostname is wrong
3. **SSH key authentication not set up** - SSH keys haven't been configured between workstation and server

**Solution:**

**For Cause 1 (Placeholder):**

Edit the workstation script:
```bash
# Change this:
GIT_SERVER="<user>@<hostname-or-ip>"

# To this:
GIT_SERVER="q@git.local"  # use your actual user@hostname or user@IP
```

**For Cause 2 (Incorrect user/server):**

Verify you can reach the server:
```bash
# Test with the exact values you're using
ssh <user>@<hostname> "echo success"
```

If this fails with "could not resolve hostname", check:
- Hostname spelling
- DNS configuration
- Or use IP address instead: `user@192.168.1.100`

**For Cause 3 (SSH keys not set up):**

Set up SSH key authentication:
```bash
# On workstation - check if you have SSH keys
ls -la ~/.ssh/id_*.pub

# If not, create one
ssh-keygen -t ed25519 -C "your-email@example.com"

# Copy to server
ssh-copy-id <user>@<hostname>

# Verify
ssh <user>@<hostname> "echo SSH works!"
```

If that succeeds without a password prompt, you're good.

---

## Command Not Found

### "new-git-repo: command not found"

**Symptom:**
```
bash: new-git-repo: command not found
```

**Cause:**
The `~/.bash_functions` wrapper is not configured correctly.

**Solution:**

1. Verify `~/.bash_functions` exists and contains:
   ```bash
   new-git-repo() {
       ~/.local/scripts/new-git-repo "$@"
   }
   ```

2. Verify `~/.bashrc` sources it (at the END of the file):
   ```bash
   grep bash_functions ~/.bashrc
   ```

3. Reload:
   ```bash
   source ~/.bashrc
   ```

4. Test:
   ```bash
   type new-git-repo
   ```
   Should show: `new-git-repo is a function`

---

### "--help" fails or shows wrong file

**Symptom:**
```
cat: cannot open '.../new-git-repo.help': No such file or directory
```

**Cause:**
The help file (`new-git-repo.help`) is not in the same directory as the workstation script.

**Solution:**

Copy the help file to the same location as the script:
```bash
cp new-git-repo-workstation.help ~/.local/scripts/new-git-repo.help
```

The script looks for the help file relative to its own location.

---

### "gh: command not found" (on server)

**Symptom:**
```
ERROR: GitHub CLI (gh) not found
```

**Cause:**
GitHub CLI is not installed on the Local Git Server.

**Solution:**

This is a **prerequisite issue**. Install `gh` on the server:

```bash
ssh <user>@<hostname>

# Debian/Ubuntu
sudo apt install gh

# Fedora
sudo dnf install gh

# Arch
sudo pacman -S gh

# Gentoo
sudo emerge app-crypt/gh

# Then authenticate
gh auth login
```

---

## Repository Errors

### "Repository already exists"

**Symptom:**
```
ERROR: Repository already exists at /git/<repo>.git
```

**Cause:**
A repo with that name already exists on the Local Git Server.

**Solution:**

**Option A:** Use a different name
```bash
new-git-repo my-project-v2
```

**Option B:** Remove existing repo (if safe)
```bash
ssh <user>@<hostname> "rm -rf /git/<repo>.git"
```

**Option C:** Use custom path
```bash
new-git-repo my-project --origin-path /git/alternate
```

---

### Repos created in wrong location

**Symptom:**
Repo created at `/home/user/repo.git` instead of `/git/repo.git`

**Cause:**
`REPO_PATH` (server) or `DEFAULT_ORIGIN_PATH` (workstation) doesn't match your actual installation path.

**Solution:**

**Server script:**
```bash
REPO_PATH="/git"  # Change to match your setup
```

**Workstation script:**
```bash
DEFAULT_ORIGIN_PATH="/git"  # Must match server's REPO_PATH
```

**IMPORTANT: Both variables must be set to the same path.** Or use the flag:
```bash
new-git-repo my-project --origin-path /git
```

---

## Prerequisite Issues

These errors indicate missing infrastructure (not bugs in the scripts):

| Error | Missing Prerequisite |
|-------|---------------------|
| `/git/scripts/ does not exist` | Server infrastructure not set up |
| `hooks/*.default not found` | Hook templates missing |
| `pipelines/*.default not found` | Pipeline templates missing |
| `shared/readrefs: No such file` | Shared scripts missing |
| `shared/debugging: No such file` | Debugging script missing (server script dependency) |
| `gh auth status` fails | GitHub CLI not authenticated |

**Solution:** These scripts assume the infrastructure is already in place. Set up the prerequisites first (see main project documentation).

---

## Dependency Issues

### Server script: "cannot source /git/scripts/shared/debugging"

**Symptom:**
```
/git/scripts/new-git-repo: line 3: /git/scripts/shared/debugging: No such file or directory
```

**Cause:**
The server script has a hardcoded path to `/git/scripts/shared/debugging`. This file must exist at the specified location on the Local Git Server.

**Solution:**

**Option A:** Ensure the shared scripts are installed at the default location:
```bash
ssh <user>@<hostname>
ls -la /git/scripts/shared/
```

Should contain at minimum:
- `debugging`
- `readrefs`
- `sync-github`
- `deploy-pipelines`

If missing, copy them from your git-scripts repository:
```bash
scp shared/* <user>@<hostname>:/git/scripts/shared/
```

**Option B:** If your infrastructure is installed at a different path, update the server script:
```bash
# Edit /git/scripts/new-git-repo

# Change this:
source "/git/scripts/shared/debugging"

# To match your installation path:
source "/var/git/scripts/shared/debugging"
```

---

### Server script: wrong infrastructure path

**Symptom:**
```
ERROR: /git/scripts/hooks/*.default not found
```
(or similar errors for pipelines, shared, etc.)

**Cause:**
The server script assumes infrastructure is at `/git/scripts/`. If installed elsewhere, multiple paths in the script need updating.

**Solution:**

Edit the server script (`/git/scripts/new-git-repo`) and update all hardcoded paths:
```bash
# Find and replace these paths:
/git/scripts/           # → Your actual path
/git/scripts/shared/    # → Your actual shared path
/git/scripts/hooks/     # → Your actual hooks path
/git/scripts/pipelines/ # → Your actual pipelines path
```

---

## Debug Mode

To enable detailed output from the scripts themselves, check any error messages printed to stderr. The scripts use `set -e` and will exit on the first error with a descriptive message.

For deployment-related issues (post-receive hooks, pipeline execution), check the per-repo log:
```bash
ssh <user>@<hostname>
tail -50 /git/<repo>.git/post-receive.log
```

---

## Still Having Issues?

1. **Verify placeholders replaced** - Are `<your-github-username>` and `<user>@<hostname-or-ip>` changed to real values?
2. **Verify prerequisites** - All required directories and scripts exist on server?
3. **Check configuration** - `GITHUB_USER`, `GIT_SERVER`, and paths updated in both scripts?
4. **Check infrastructure path** - If not at `/git/scripts/`, is the `source` line updated?
5. **Test SSH** - Can you reach the server without a password?
   ```bash
   ssh <user>@<hostname> "echo success"
   ```
6. **Run manually** - Test server script directly:
   ```bash
   ssh <user>@<hostname> "/git/scripts/new-git-repo test-repo --no-github"
   ```

---

## Quick Reference: Placeholder Values

| Placeholder               | Replace With                | Example                                  |
| ------------------------- | --------------------------- | ---------------------------------------- |
| `<your-github-username>`  | Your GitHub username        | `pitx3`                                  |
| `<user>@<hostname-or-ip>` | Your server SSH target      | `user@git.local` or `user@192.168.1.100` |
| `/git` (default)          | Your repo path if different | `/var/git` or `/srv/git`                 |

---

## License

[GPLv3](../LICENSE)
