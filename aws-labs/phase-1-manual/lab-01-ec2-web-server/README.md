# Lab 01 - EC2 Web Server

## Installation
```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y unzip curl git
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install
aws --version
rm -rf awscliv2.zip aws/
aws configure
aws sts get-caller-identity
```
