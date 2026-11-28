# Linux + AWS Labs

**By Rakshitha Patil | Final Year CSE | Looking for Cloud / DevOps Internship - Jan 2026**

I learn by doing labs in Ubuntu (WSL), not just theory.

## Screenshots

### Users & Groups
![Users](lab-screenshots/linux%20user%2Bgrp.png)

### Disk & System Admin
![Disk 1](lab-screenshots/linux-disk+sysadmin-1.png)
![Disk 2](lab-screenshots/linux-disk+sysadmin-2.png)
![Disk 3](lab-screenshots/linux-disk+2Bsysadmin-3.png)
![Disk 4](lab-screenshots/linux-disk+sysadmin-4.png)
![Disk 5](lab-screenshots/linux-disk+sysadmin-5.png)

### Files & Permissions
![Permissions](lab-screenshots/linux-files-permissions.png)

### Networking
![Networking](lab-screenshots/linux-network.png)

---

## 1. Users & Groups

```bash
sudo useradd -m dev-user
sudo groupadd devteam
sudo usermod -aG devteam dev-user
id dev-user
