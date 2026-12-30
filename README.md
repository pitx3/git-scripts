# git-scripts

Self-hosting Git deployment infrastructure where the scripts deploy themselves.

---

## Why This Exists

I'm building a Linux distribution from stage0/hex0. I need Git infrastructure that:

- Works with core systems only
- Can create repos with custom pipeline capabilities
- Deploys itself without external dependencies

This is that infrastructure.

---

## Documentation Status

**I built this for me.** Documentation is thin. Configuration is fragile. Maybe I'll make it robust over time, maybe I won't.

If you find this and want to use it:

- Read the code
- Understand what it does
- Adapt it to your environment

I'm not maintaining this for general use. But if it helps you, great.

---

## What It Does

Push to a branch with `release` in the name → infrastructure deploys itself → all repos use updated infrastructure.

One repo (`git-scripts.git`) rules them all.

```
Workstation ──► Local Git Server (git.local) ──► GitHub (mirror, optional)
                        │
                        ▼
                 System A / System B (deploy targets)
```

---

## Architecture

```
/git/
├── git-scripts.git/           # Bare repo - infrastructure source
│   ├── hooks/                 # Templates for other repos
│   ├── pipelines/             # Pipeline templates
│   ├── shared/                # Shared libraries
│   └── self-hooks/            # git-scripts.git's own hooks
│
├── scripts/                   # Deployed infrastructure (all repos use this)
│   ├── hooks/
│   ├── pipelines/
│   └── shared/
│
└── <repo>.git/                # Other bare repos
    ├── hooks/                 # Deployed from hooks/*.default
    └── pipeline-scripts/      # Per-repo deployment logic
```

---

## Quick Overview

| Component | Purpose |
|-----------|---------|
| `git-scripts.git` | Infrastructure source repo |
| `scripts/` | Deployed infrastructure (used by all repos) |
| `new-git-repo` | Creates new repos with hooks pre-configured |
| `release` branch | Push to deploy infrastructure updates |

---

## Getting Started

- **[INSTALLATION.md](./INSTALLATION.md)** — Set up the deployment system on your server
- **[bash-scripts/](./bash-scripts/)** — `new-git-repo` and related utilities

---

## Requirements

- Linux server (examples assume Debian)
- Git with SHA-256 support
- SSH access
- Comfortable with system administration

---

## License

[GPLv3](.LICENSE)
