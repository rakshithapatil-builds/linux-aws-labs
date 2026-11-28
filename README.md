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

![Networking](lab-screenshots/linux-network-2.png)
---
### web server -nginx
![Networking](lab-screenshots/linux-network.png)

## 1. Users & Groups

```bash
sudo useradd -m dev-user
sudo groupadd devteam
sudo usermod -aG devteam dev-user
id dev-user
```
## What I learnt:
useradd = Create user
groupadd = Create group
usermod -aG = Add user to group
id = Show user ID and groups

## 2.Disk & System Admin
```bash
df -h
free -h
top
du -sh ~/cloud-lab
sudo journalctl -n 20
```
## What I learnt:
If disk is 100% full, what to do?

df -h - Confirm disk is full
du -sh /* - Find biggest folder
du -sh /var/* - Go deeper
Delete old logs in /var/log

## 3. Files & Permissions
```bash
mkdir ~/cloud-lab
echo "Hello Cloud" > ~/cloud-lab/welcome.txt
ls -l ~/cloud-lab/
chmod 600 ~/cloud-lab/welcome.txt
sudo chown dev-user:devteam ~/cloud-lab/welcome.txt
```
## What I learnt:
chmod = Change permissions
chown = Change owner
chmod 600 = Only owner can read + write
ls -l = Show permissions

## 4. Networking
```bash
ip a
ip -brief a
hostname -I
curl ifconfig.me
ping -c 4 google.com
```
## What I learnt:

My 3 IPs:

Linux (WSL): 172.19.12.132 - Private IP, WSL network, eth0
Docker: 172.17.0.1 - Private IP, Docker network, docker0
Windows WiFi: 192.168.1.x - Private IP, Home network
Router: Public IP - Check with curl ifconfig.me

Private vs Public:
Private = Room number inside hostel. Only inside. Example: 10.x.x.x, 172.16-31.x.x, 192.168.x.x
Public = Hostel address on Google Maps. Whole world can see. Router has it. Don't share Public IP.

eth0:
eth0 = First Ethernet card. eth = Ethernet, 0 = First card
Ethernet = Rules + Cable for wired network
wlan0 = WiFi card
lo = Laptop talking to itself, IP 127.0.0.

## Web Server - Nginx
```bash
sudo apt update
sudo apt install nginx -y
sudo systemctl start nginx
sudo systemctl status nginx
ss -tuln | grep 80
```
## What I learnt:

systemctl = Start / Stop / Check services
ss -tuln = Check open ports
Nginx runs on port 80
