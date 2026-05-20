# Monaro

24/7 household AI assistant for Paolo & Kisha, running on OpenClaw.

**Private repo — contains personal and financial information. Do not make public.**

---

## What this is

Monaro is an always-on AI assistant running on a ThinkPad (Omarchy Linux) via OpenClaw. It connects to WhatsApp through a dedicated eSIM, monitors the household heartbeat, and manages work, family, and admin across both Paolo's and Kisha's lives.

Stack: OpenClaw · Claude API (Sonnet + Haiku) · WhatsApp (Baileys) · Omarchy Linux (Arch)

---

## Repo structure

```
monaro/
├── memory/
│   ├── IDENTITY.md     # Who Monaro is — persona and operating principles
│   ├── USER.md         # Household context — people, contacts, schedule
│   ├── HEARTBEAT.md    # Proactive task checklist, run on each wake cycle
│   ├── BILLS.md        # Recurring bills and payment tracker
│   └── PROJECTS.md     # Active projects across work and personal
├── skills/             # Custom OpenClaw skills (added over time)
├── .gitignore
└── README.md
```

---

## Setup (ThinkPad / Omarchy)

```bash
# 1. Install Node.js
sudo pacman -S nodejs npm

# 2. Install OpenClaw (v2026.1.29 or later)
curl -fsSL https://openclaw.ai/install.sh | bash

# 3. Clone this repo
git clone git@github.com:[USERNAME]/monaro.git ~/Projects/monaro

# 4. Run onboarding
openclaw onboard --install-daemon

# 5. Point OpenClaw at the memory files
#    Set workspace path to ~/Projects/monaro/memory in openclaw.json

# 6. Link WhatsApp (eSIM)
openclaw channels login --channel whatsapp

# 7. Verify
openclaw gateway status
openclaw dashboard
```

---

## Keeping memory files in sync

Monaro reads and writes to the `memory/` files as it runs. To keep this repo up to date:

- **Editing from another device** (adding bills, updating projects, etc.): edit the file, commit, push. Pull on the ThinkPad before the next gateway restart.
- **After Monaro has been running a while**: commit any changes it has written back to the memory files from the ThinkPad so the repo stays current.

Suggested habit: quick `git pull` on ThinkPad at the start of each week, `git add . && git commit` after any manual edits.

---

## Security notes

- Never commit `openclaw.json` (contains API keys) — it is in `.gitignore`
- Never commit anything in `credentials/` — also gitignored
- Keep this repo **private**
- OpenClaw must be version 2026.1.29+ (patches CVE-2026-25253)
- Dashboard runs on `localhost:18789` — LAN only, never expose publicly
- All "send" actions (email, external messages) are gated behind manual approval
# monaro
