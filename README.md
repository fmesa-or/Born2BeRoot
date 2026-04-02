<div align="center">

# Born2BeRoot

![42 School](https://img.shields.io/badge/42-School-000000?style=flat-square) ![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black) ![Debian](https://img.shields.io/badge/Debian-A81D33?style=flat-square&logo=debian&logoColor=white) ![VirtualBox](https://img.shields.io/badge/VirtualBox-183A61?style=flat-square&logo=virtualbox&logoColor=white)

*An introduction to system administration through virtualization.*

</div>

---

## About the Project

Born2BeRoot is a system administration project focused on setting up a secure Linux server inside a virtual machine. The goal is to configure a minimal Debian (or Rocky) environment from scratch, following strict security rules: encrypted partitions with LVM, a hardened SSH service, a custom firewall with UFW, and a password policy enforced via PAM.

Beyond the technical setup, the project teaches you how a real server works — from user and group management to privilege escalation with `sudo`, and automated monitoring with `cron`. By the end, you understand not just *what* to configure, but *why* each rule matters.

## Key Concepts Learned

- Virtualization with VirtualBox / UTM
- Disk partitioning and encryption with LVM
- Debian system administration basics
- SSH hardening (custom port, no root login)
- Firewall configuration with UFW
- User and group management
- Password policy with PAM (`libpam-pwquality`)
- Privilege control with `sudo` and audit logs
- Automated monitoring script with `cron`
- AppArmor and its role in mandatory access control

## Requirements

- Hypervisor: `VirtualBox` (or `UTM` on Apple Silicon)
- OS: `Debian 12` (Bookworm) or `Rocky Linux`
- No graphical interface — server mode only

## Virtual Machine Setup Overview
```
Disk layout (LVM + encryption example)
├── /boot          ~500 MB  (unencrypted)
└── sda5 (encrypted)
    └── LVMGroup
        ├── root   ~10 GB
        ├── swap   ~2.3 GB
        ├── home   ~5 GB
        ├── var    ~3 GB
        ├── srv    ~3 GB
        ├── tmp    ~3 GB
        └── var--log ~4 GB
```

## Key Configurations

### SSH
- Running on port `4242`
- Root login disabled (`PermitRootLogin no`)

### UFW Firewall
- Only port `4242` allowed

### Password Policy
- Minimum 10 characters, at least 1 uppercase, 1 digit, max 3 consecutive identical characters
- Expires every 30 days, minimum 2 days before change, warning 7 days prior

### Sudo Rules
- Max 3 authentication attempts
- Custom error message on wrong password
- All sudo input/output logged to `/var/log/sudo/`
- TTY mode required
- Restricted `PATH`

## Monitoring Script

`monitoring.sh` runs every 10 minutes via `cron` and broadcasts to all terminals:
```bash
#Architecture, kernel version
#CPU physical cores / virtual cores
#RAM usage (used/total + %)
#Disk usage (used/total + %)
#CPU load %
#Last reboot date and time
#LVM active: yes/no
#Active TCP connections
#Logged-in users
#IPv4 and MAC address
#Number of sudo commands executed
```

## Bonus

- WordPress site running with `lighttpd`, `MariaDB` and `PHP`
- Additional service of your choice (e.g. `Fail2ban`)
- Extra partitions matching the subject's bonus layout

---

<div align="center">
Made with ☕ at <a href="https://42malaga.com">42 Málaga</a>
</div>
