# 🖥️ Linux System Health Monitoring & Alert Automation

![Bash](https://img.shields.io/badge/Bash-Scripting-green?logo=gnu-bash)
![Linux](https://img.shields.io/badge/Linux-Ubuntu-orange?logo=linux)
![AWS](https://img.shields.io/badge/AWS-EC2-yellow?logo=amazon-aws)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

A lightweight, production-ready Bash-based system health monitoring solution for Linux servers. Tracks CPU, memory, disk usage, failed services, and active user sessions — with automated email alerts via Postfix SMTP.

---

## 📌 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [How It Works](#how-it-works)
- [Script Breakdown](#script-breakdown)
- [Alert Flow](#alert-flow)
- [Setup & Installation](#setup--installation)
- [Configuration](#configuration)
- [Sample Output](#sample-output)
- [Key Learnings](#key-learnings)

---

## 📖 Overview

Manual monitoring of Linux servers is time-consuming and error-prone. This project automates system health checks on an **AWS Ubuntu EC2 instance**, generating structured logs and sending **email alerts** when thresholds are breached — reducing manual intervention significantly.

**Problem Solved:**
> "How do you know your server is struggling before it crashes?"

This script answers that by running scheduled health checks and alerting the admin proactively.

---

## ✨ Features

| Feature | Description |
|---------|-------------|
| 🔥 CPU Monitoring | Alerts when CPU usage exceeds defined threshold |
| 🧠 Memory Monitoring | Tracks RAM usage and triggers alert on high consumption |
| 💾 Disk Monitoring | Monitors all mounted partitions for disk space |
| 🔧 Service Monitoring | Detects and reports failed systemd services |
| 👤 User Session Tracking | Logs currently logged-in users for security auditing |
| 📧 Email Alerts | Sends automated alerts via Postfix SMTP |
| 📝 Structured Logging | Appends all checks to a timestamped log file |
| ⏰ Cron Scheduling | Runs automatically at defined intervals |

---

## 🛠️ Tech Stack

| Technology | Purpose |
|-----------|---------|
| **Bash** | Core scripting language |
| **Linux (Ubuntu 22.04)** | Target OS — AWS EC2 instance |
| **Postfix SMTP** | Email delivery for alerts |
| **Cron** | Scheduled automated execution |
| **systemctl** | Service status monitoring |
| **top / free / df** | System metric collection |

---

## ⚙️ How It Works

```
[ Cron Job Triggers Script Every 5 Minutes ]
                │
                ▼
    ┌─────────────────────────┐
    │   Collect System Metrics │
    │  CPU | RAM | Disk | Users│
    └─────────────┬───────────┘
                  │
                  ▼
    ┌─────────────────────────┐
    │  Compare Against        │
    │  Defined Thresholds     │
    └─────────────┬───────────┘
                  │
        ┌─────────┴──────────┐
        ▼                    ▼
   THRESHOLD OK?        THRESHOLD BREACHED?
   Log "Normal"         Send Email Alert
        │                    │
        ▼                    ▼
   Append to Log        Append to Log
   /var/log/            + Email Admin
   health_monitor.log
```

---

## 📜 Script Breakdown

### `health_monitor.sh` — Main Script

```bash
#!/bin/bash

# ─── CONFIGURATION ───────────────────────────────────────
ALERT_EMAIL="avickyvaishu22@gmail.com"
LOG_FILE="/var/log/health_monitor.log"
CPU_THRESHOLD=80      # Alert if CPU > 80%
MEM_THRESHOLD=85      # Alert if Memory > 85%
DISK_THRESHOLD=90     # Alert if Disk > 90%
TIMESTAMP=$(date '+%Y-%m-%d %H:%M:%S')

# ─── LOGGING FUNCTION ────────────────────────────────────
log() {
    echo "[$TIMESTAMP] $1" | tee -a "$LOG_FILE"
}

# ─── SEND EMAIL ALERT ────────────────────────────────────
send_alert() {
    local subject="$1"
    local message="$2"
    echo "$message" | mail -s "[ALERT] $subject" "$ALERT_EMAIL"
    log "ALERT SENT: $subject"
}

# ─── CPU CHECK ───────────────────────────────────────────
check_cpu() {
    CPU_USAGE=$(top -bn1 | grep "Cpu(s)" | awk '{print $2}' | cut -d'%' -f1)
    log "CPU Usage: ${CPU_USAGE}%"
    if (( $(echo "$CPU_USAGE > $CPU_THRESHOLD" | bc -l) )); then
        send_alert "High CPU Usage" \
            "WARNING: CPU usage is at ${CPU_USAGE}% on $(hostname). Threshold: ${CPU_THRESHOLD}%"
    fi
}

# ─── MEMORY CHECK ────────────────────────────────────────
check_memory() {
    MEM_TOTAL=$(free -m | awk '/Mem:/{print $2}')
    MEM_USED=$(free -m | awk '/Mem:/{print $3}')
    MEM_PERCENT=$(echo "scale=2; ($MEM_USED/$MEM_TOTAL)*100" | bc)
    log "Memory Usage: ${MEM_PERCENT}% (${MEM_USED}MB / ${MEM_TOTAL}MB)"
    if (( $(echo "$MEM_PERCENT > $MEM_THRESHOLD" | bc -l) )); then
        send_alert "High Memory Usage" \
            "WARNING: Memory usage is at ${MEM_PERCENT}% on $(hostname)."
    fi
}

# ─── DISK CHECK ──────────────────────────────────────────
check_disk() {
    df -h | awk 'NR>1 {print $5, $6}' | while read usage mount; do
        USAGE_NUM=${usage%\%}
        log "Disk $mount: ${usage} used"
        if [ "$USAGE_NUM" -gt "$DISK_THRESHOLD" ]; then
            send_alert "High Disk Usage on $mount" \
                "WARNING: Disk $mount is at ${usage} on $(hostname)."
        fi
    done
}

# ─── FAILED SERVICES CHECK ───────────────────────────────
check_services() {
    FAILED=$(systemctl --failed --no-legend | awk '{print $1}')
    if [ -n "$FAILED" ]; then
        log "FAILED SERVICES DETECTED: $FAILED"
        send_alert "Failed Services Detected" \
            "The following services have failed on $(hostname):\n$FAILED"
    else
        log "All services running normally."
    fi
}

# ─── LOGGED-IN USERS ─────────────────────────────────────
check_users() {
    USERS=$(who | awk '{print $1, $5}')
    USER_COUNT=$(who | wc -l)
    log "Active Sessions ($USER_COUNT): $USERS"
}

# ─── MAIN EXECUTION ──────────────────────────────────────
log "========== Health Check Started =========="
check_cpu
check_memory
check_disk
check_services
check_users
log "========== Health Check Completed =========="
```

---

## 📧 Alert Flow

### Postfix SMTP Configuration (Gmail Relay)

```bash
# /etc/postfix/main.cf key settings:
relayhost = [smtp.gmail.com]:587
smtp_use_tls = yes
smtp_sasl_auth_enable = yes
smtp_sasl_password_maps = hash:/etc/postfix/sasl_passwd
smtp_sasl_security_options = noanonymous
```

### Alert Email Format

```
Subject: [ALERT] High CPU Usage

WARNING: CPU usage is at 87.3% on ip-10-0-1-45.
Threshold: 80%
Timestamp: 2025-11-20 14:35:00
Hostname: ip-10-0-1-45
```

---

## 🚀 Setup & Installation

### Prerequisites

- Ubuntu 20.04 / 22.04 (AWS EC2 or local)
- Root or sudo access
- Gmail account (for SMTP relay)

### Step 1: Clone the Repository

```bash
git clone https://github.com/yourusername/linux-health-monitor.git
cd linux-health-monitor
```

### Step 2: Install Dependencies

```bash
sudo apt update
sudo apt install -y postfix mailutils bc
```

### Step 3: Configure Postfix

```bash
sudo nano /etc/postfix/main.cf
# Add SMTP relay settings (see Alert Flow section above)

# Add Gmail credentials
echo "[smtp.gmail.com]:587 your_email@gmail.com:your_app_password" \
    | sudo tee /etc/postfix/sasl_passwd
sudo postmap /etc/postfix/sasl_passwd
sudo systemctl restart postfix
```

### Step 4: Make Script Executable

```bash
chmod +x health_monitor.sh
```

### Step 5: Schedule with Cron

```bash
crontab -e

# Add this line — runs every 5 minutes:
*/5 * * * * /path/to/health_monitor.sh >> /var/log/health_monitor.log 2>&1
```

---

## ⚙️ Configuration

Edit these variables in `health_monitor.sh` to customize thresholds:

| Variable | Default | Description |
|----------|---------|-------------|
| `ALERT_EMAIL` | your email | Recipient for alerts |
| `CPU_THRESHOLD` | 80 | CPU % to trigger alert |
| `MEM_THRESHOLD` | 85 | Memory % to trigger alert |
| `DISK_THRESHOLD` | 90 | Disk % to trigger alert |
| `LOG_FILE` | /var/log/health_monitor.log | Log file path |

---

## 📋 Sample Output

```
[2025-11-20 14:30:00] ========== Health Check Started ==========
[2025-11-20 14:30:01] CPU Usage: 23.4%
[2025-11-20 14:30:01] Memory Usage: 61.2% (1254MB / 2048MB)
[2025-11-20 14:30:02] Disk /: 45% used
[2025-11-20 14:30:02] Disk /data: 91% used   ← ALERT TRIGGERED
[2025-11-20 14:30:02] ALERT SENT: High Disk Usage on /data
[2025-11-20 14:30:03] All services running normally.
[2025-11-20 14:30:03] Active Sessions (2): ubuntu (10.0.0.5), admin (10.0.0.8)
[2025-11-20 14:30:03] ========== Health Check Completed ==========
```

---

## 💡 Key Learnings

1. **`top -bn1`** gives a one-time CPU snapshot — perfect for non-interactive scripts
2. **`bc`** is required for floating-point comparisons in Bash (integers only by default)
3. **Postfix SMTP relay** requires Gmail App Password — not regular password (2FA accounts)
4. **Cron environment** is minimal — always use absolute paths in cron scripts
5. **`systemctl --failed`** is the cleanest way to detect failed services vs parsing logs

---

## 👨‍💻 Author

**Vignesh A** — Cloud Engineer  
📧 avickyvaishu22@gmail.com  
🔗 [LinkedIn](#) | [GitHub](#) | [Portfolio](#)
