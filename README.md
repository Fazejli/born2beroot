# 🖥️ Born2beroot — Linux Server Hardening

> Setup and hardening of a Debian virtual machine following strict security policies.

![Score](https://img.shields.io/badge/Score-100%2F100-brightgreen?style=flat-square)
![OS](https://img.shields.io/badge/OS-Debian-A81D33?style=flat-square&logo=debian&logoColor=white)
![School](https://img.shields.io/badge/School-42-000000?style=flat-square)

---

## 📌 Overview

`Born2beroot` is a system administration project focused on setting up a secure Linux server from scratch inside a virtual machine. The project covers real-world server hardening techniques used in professional environments.

> ⚠️ No source code is shared in this repo (evaluation is based on a live defense). This README documents the configuration and concepts implemented.

---

## 🔐 Security Configuration Implemented

### Operating System
- **Debian** (latest stable) installed in VirtualBox
- **LVM** (Logical Volume Manager) with encrypted partitions

### SSH
- SSH running on **port 4242** (not default 22)
- Root login via SSH **disabled**
- Key-based authentication enforced

### Firewall — UFW
- Only **port 4242** open
- All other ports blocked by default

```bash
ufw allow 4242
ufw enable
ufw status
```

### Password Policy
- Minimum **10 characters**
- Must contain uppercase, lowercase, and numeric characters
- Password expires every **30 days**
- Minimum **2 days** before password change allowed
- Warning sent **7 days** before expiry
- Configured via `/etc/login.defs` and `libpam-pwquality`

### Sudo Policy
- Authentication limited to **3 attempts**
- Custom error message on wrong password
- All sudo commands logged to `/var/log/sudo/`
- TTY mode required
- Restricted `PATH` for sudo

### User & Group Management
- User added to `sudo` and `user42` groups
- Strong password policy enforced for all users

### Monitoring Script
A `monitoring.sh` bash script runs every **10 minutes via cron**, broadcasting system info to all terminals:

```
- OS & kernel version
- Physical/virtual CPUs
- RAM usage
- Disk usage
- CPU load
- Last reboot date
- LVM status
- Active connections
- Logged-in users
- IP & MAC address
- Number of sudo commands run
```

---

## 🧠 Key Concepts

- Linux system administration
- Server hardening & security best practices
- SSH configuration & access control
- Firewall management with UFW
- Password policy enforcement (PAM)
- Sudo privilege management & audit logging
- Cron job scheduling
- LVM & disk partitioning
- Virtual machine setup (VirtualBox)
