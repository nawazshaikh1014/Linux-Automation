
# Linux Automation: Disk Usage Monitor

A simple, production-ready Bash script to monitor disk usage and send alerts when usage crosses a configurable threshold. Ideal for cron-based automation on servers.

## ✨ Features
- Configurable threshold (default: 80%)
- Monitor a specific mount point (default: `/`)
- Logs to both **syslog** and an optional file
- Sends alerts via `mail` (if available) or prints to stdout
- Safe, **POSIX-compliant** use of `df` with portable flags
- Dry-run mode for testing

## 🚀 Quick Start
```bash
# 1) Make script executable
chmod +x scripts/disk_monitor.sh

# 2) Run once manually
./scripts/disk_monitor.sh

# 3) (Optional) Configure via environment variables
THRESHOLD=75 TARGET_MOUNT=/ ALERT_EMAIL=admin@example.com LOG_FILE=/var/log/disk_monitor.log   ./scripts/disk_monitor.sh
```

## 🧰 Prerequisites
- Bash (tested with bash 4+)
- `mail` / `mailx` for email alerts (optional)
- Permissions to write to `/var/log` if you enable file logging

## ⚙️ Configuration (Environment Variables)
| Variable        | Default | Description |
|-----------------|---------|-------------|
| `THRESHOLD`     | `80`    | Alert threshold in percent |
| `TARGET_MOUNT`  | `/`     | Mount point to monitor |
| `ALERT_EMAIL`   | none    | Email address to send alerts |
| `LOG_FILE`      | none    | Path to log file (e.g., `/var/log/disk_monitor.log`) |
| `DRY_RUN`       | `0`     | Set to `1` to print actions without sending alerts |

You can also place variables in your shell profile (e.g., `/etc/environment`, `~/.bashrc`) or a service wrapper.

## 🕒 Run via Cron
Edit your crontab:
```bash
crontab -e
```
Add an hourly job:
```cron
# Disk usage monitor (hourly)
0 * * * * THRESHOLD=80 TARGET_MOUNT=/ ALERT_EMAIL=admin@example.com   /absolute/path/to/scripts/disk_monitor.sh >> /var/log/disk_monitor.cron.log 2>&1
```

## 🧪 Dry Run Example
```bash
DRY_RUN=1 THRESHOLD=50 TARGET_MOUNT=/ ./scripts/disk_monitor.sh
```
Outputs what would happen without actually sending an email.

## 📦 Repo Structure
```
linux-automation/
├── LICENSE
├── README.md
├── .gitignore
├── config/
│   └── .env.example
└── scripts/
    └── disk_monitor.sh
```

## 🛡️ Security Notes
- Prefer absolute paths in cron.
- Keep thresholds realistic to avoid alert fatigue.
- Ensure `mail` is configured correctly (e.g., postfix, ssmtp, msmtp).

## 🗂️ GitHub Setup
```bash
git init
git add .
git commit -m "Initial commit: disk usage monitor"
git branch -M main
git remote add origin https://github.com/<your-username>/linux-automation.git
git push -u origin main
```

## 👤 Author
Mohammad Nawaz Rashid Shaikh — Mumbai

## 📝 License
MIT — see `LICENSE` for full text.
