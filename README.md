<div align="center">

# ⚡ AutoStreak

**Never miss a day on your GitHub contribution graph.**

AutoStreak is a lightweight Windows desktop app that automatically makes commits to a dedicated GitHub repo on a schedule you control — keeping your streak alive while you focus on real work.

[![Platform](https://img.shields.io/badge/platform-Windows-blue?style=flat-square)](https://github.com)
[![Python](https://img.shields.io/badge/built%20with-Python-yellow?style=flat-square)](https://python.org)
[![License](https://img.shields.io/badge/license-MIT-green?style=flat-square)](LICENSE)

</div>

---

## ✨ Features

- **Zero maintenance** — runs silently in the background, commits on its own schedule
- **Multiple GitHub accounts** — manage and switch between profiles anytime
- **Randomized timing** — commits at natural, irregular intervals so it doesn't look like a bot
- **Customizable schedule** — set commits per day, active hour window, and whether to randomize
- **System tray** — lives quietly in your taskbar, out of your way
- **Full history** — see every commit ever made, across all profiles, in a scrollable timeline
- **Beautiful dashboard** — dark theme with per-profile stats, progress bars, and live status

---

## 📋 Requirements

- **Windows 10 or 11**
- **Git** installed → [git-scm.com](https://git-scm.com)
- **Python 3.10+** installed with "Add to PATH" checked → [python.org](https://python.org)
- A **GitHub account** with a Personal Access Token

> Git and Python are only needed on your machine — not bundled in the EXE.

---

## 🚀 Getting Started

### 1. Download

Grab `AutoStreak.exe` from the [**Releases**](../../releases) page.

No installer needed. Just double-click and run.

### 2. Create a GitHub Personal Access Token

1. Go to [github.com/settings/tokens](https://github.com/settings/tokens)
2. Click **Tokens (classic)** → **Generate new token**
3. Set expiry as you like (or no expiry)
4. Check these scopes:
   - ✅ `repo` — full repo access
   - ✅ `user:email` — read your primary email
5. Click **Generate token** and copy it — you won't see it again

### 3. First-time Setup

The setup wizard opens automatically on first launch and walks you through:

| Step | What happens |
|---|---|
| 🔍 System Check | Verifies Git and Python are installed |
| 🔑 GitHub Login | Enter your username + token (verified live) |
| 📁 Repo Setup | Name your streak repo — AutoStreak creates and clones it |
| ⏰ Schedule | Pick commits/day, active hours, randomize toggle |
| 🚀 Done | Config saved, worker starts |

---

## 🖥️ Dashboard

After setup, the dashboard is your control center:

**Switch Profile** — see all accounts at a glance, switch the active one instantly

**Profiles** — add, edit, or delete GitHub accounts

**History** — full timeline of every commit, with per-profile stats and totals

**Settings** — adjust the active profile's schedule without re-running setup

---

## 🔧 How It Works

1. AutoStreak creates a small public repo on your GitHub (e.g. `my-streak`)
2. A background worker checks your schedule every few minutes
3. When it's time, it writes a timestamped entry to `streak.txt`, commits it, and pushes
4. GitHub counts the push as a contribution — your streak stays green ✅

Commits use natural-sounding messages like *"minor improvements"*, *"daily sync"*, *"cleanup"* and are spaced out across your chosen active hours window.

---

## 📁 Files AutoStreak Creates

AutoStreak stores everything next to the `.exe`:

```
AutoStreak.exe
config.json        ← your profiles and settings
history.json       ← commit log
repos/             ← local clones of your streak repos
logs/              ← per-profile activity logs
```

---

## ❓ Troubleshooting

| Problem | Fix |
|---|---|
| Push fails with 403 | Your token may have expired — go to Profiles → Edit and enter a new one |
| No green squares appearing | Make sure your token has `user:email` scope and the email matches your GitHub account |
| App won't start | Run from Command Prompt to see the error message |
| Tray icon not showing | Try right-clicking the taskbar overflow (hidden icons arrow) |
| Want to change the schedule | Open the dashboard → Settings, or go to Profiles → Edit |

---

## ⚠️ Disclaimer

AutoStreak is a personal productivity tool. Use it responsibly — it's meant to maintain a streak when you're doing real work but forget to push, not to fabricate activity on shared or professional profiles. Your GitHub account is your responsibility.

---

## 📄 License

MIT — do whatever you want with it.

---

<div align="center">
Made with Python + Tkinter &nbsp;·&nbsp; Runs on Windows 10/11
</div>