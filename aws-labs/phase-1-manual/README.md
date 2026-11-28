Lab 01 — EC2 Web Server (Manual from Ubuntu WSL)
Status: Done ✅
Region: ap-south-1
Tool: Ubuntu WSL only

## What I Did
I launched a real Ubuntu server on AWS, made it a web server, showed my own webpage on the internet through AWS CLI.


## What I Learnt
1. EC2
EC2 is a virtual computer in the cloud. Like a VM in VMware, but on Amazon's servers.

I used t2.micro because it is Free Tier — 1 CPU, 1 GB RAM, enough for a small website.
I learnt that EC2 does not come with a website by default. It is just empty Ubuntu. I have to install Nginx to make it a web server.
2. AMI
AMI is the template to install the OS.

I used Ubuntu 22.04 AMI. Without AMI, AWS would not know what OS to install.
I learnt how to find the latest AMI ID using describe-images instead of hard-coding an old ID.
3. Key Pair (.pem)
Key Pair is my password to login to EC2.

AWS gave me a .pem file when I created the key. Without this file, I cannot SSH.
I learnt chmod 400 is compulsory. If the key is readable by others, AWS / SSH refuses it with Permission denied (publickey). That error means key permission is wrong, not password wrong.
I learnt if I lose the .pem file, I cannot login to that EC2 again. I have to create a new one.
4. Security Group
Security Group is a virtual firewall for EC2. It decides who can come IN.

I opened:
22 / SSH — so I can login from WSL
80 / HTTP — so anyone can see my website
443 / HTTPS — for secure website later
I learnt 0.0.0.0/0 means everyone on internet. It is okay for website (80), but dangerous for SSH (22). In a real job, SSH should be My IP only. I used 0.0.0.0/0 in lab only for simplicity.
I learnt if the website does not load, first check is Security Group — is port 80 open?
5. SSH
SSH is how I login to a remote Linux server from my WSL terminal.

Command: ssh -i ~/rakshitha-aws-key.pem ubuntu@$PUBLIC_IP
ubuntu is the default username for Ubuntu AMI. For Amazon Linux it would be ec2-user — this is an interview question.
First time SSH asks Are you sure? — I type yes. After that, my prompt changes to ubuntu@ip-... which means I am inside EC2.
6. Nginx
Nginx is web server software. It shows the webpage when someone opens my Public IP.

I installed it with sudo apt install nginx -y
I checked it with sudo systemctl status nginx — it must say active (running)
I enabled it with sudo systemctl enable nginx — so it starts automatically even if EC2 restarts.
I changed the page at /var/www/html/index.html — that is where Nginx looks for the website.
I verified with curl localhost inside EC2, and curl http://$PUBLIC_IP from WSL.
7. Public IP vs Private IP
Public IP — to reach EC2 from internet. This is what I opened in browser.
Private IP — only inside AWS network. I cannot open it from my laptop.
I learnt Public IP changes if I stop/start EC2 (unless I use Elastic IP).
8. Cleanup / Cost
I learnt I must terminate EC2 after lab, otherwise AWS keeps charging.
terminate = delete forever. stop = pause, still counts for storage.
I deleted Security Group and Key Pair also, so next lab starts clean.
9. What Broke During My Lab
During apt upgrade, a popup came: "Daemons using outdated libraries — which services should be restarted?"
I learnt this is normal. I just pressed Enter on <Ok> and upgrade continued.
I learnt if SSH says Permission denied, check chmod 400 first.
I learnt if browser shows nothing, check order: Nginx running? → Security Group port 80? → Public IP correct? → Instance running?
Installation (Do Once)
sudo apt update && sudo apt upgrade -y
sudo apt install -y unzip curl git
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install
aws --version
rm -rf awscliv2.zip aws/
aws configure
aws sts get-caller-identity
Commands Used (Full Lab)
# Key Pair
aws ec2 create-key-pair --key-name rakshitha-aws-key --query 'KeyMaterial' --output text > ~/rakshitha-aws-key.pem
chmod 400 ~/rakshitha-aws-key.pem

# Security Group
aws ec2 create-security-group --group-name rakshitha-web-sg --description "Web server SG"
export SG_ID=<YOUR-SG-ID>
aws ec2 authorize-security-group-ingress --group-id $SG_ID --protocol tcp --port 22 --cidr 0.0.0.0/0
aws ec2 authorize-security-group-ingress --group-id $SG_ID --protocol tcp --port 80 --cidr 0.0.0.0/0
aws ec2 authorize-security-group-ingress --group-id $SG_ID --protocol tcp --port 443 --cidr 0.0.0.0/0

# Launch EC2
aws ec2 describe-images --owners 099720109477 --filters "Name=name,Values=ubuntu/images/hvm-ssd/ubuntu-jammy-22.04-amd64-server-*" --query 'Images | sort_by(@, &CreationDate) | [-1].ImageId' --output text
export AMI_ID=<PASTE-AMI-ID>
aws ec2 run-instances --image-id $AMI_ID --count 1 --instance-type t2.micro --key-name rakshitha-aws-key --security-group-ids $SG_ID --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=rakshitha-web-server-01}]'
aws ec2 describe-instances --filters "Name=tag:Name,Values=rakshitha-web-server-01" --query 'Reservations[0].Instances[0].[InstanceId,PublicIpAddress,State.Name]' --output table
export INSTANCE_ID=<YOUR-INSTANCE-ID>
export PUBLIC_IP=<YOUR-PUBLIC-IP>

# SSH + Nginx
ssh -i ~/rakshitha-aws-key.pem ubuntu@$PUBLIC_IP
sudo apt update && sudo apt upgrade -y
sudo apt install nginx -y
sudo systemctl status nginx
sudo systemctl enable nginx
echo "<h1>Hello from Rakshitha - AWS Lab 01</h1><p>EC2 + Nginx + Ubuntu - Done from WSL</p>" | sudo tee /var/www/html/index.html
curl localhost
exit
curl http://$PUBLIC_IP

# Cleanup
aws ec2 terminate-instances --instance-ids $INSTANCE_ID
aws ec2 delete-security-group --group-id $SG_ID
aws ec2 delete-key-pair --key-name rakshitha-aws-key
rm ~/rakshitha-aws-key.pem
Screenshots
screenshots/01-ec2-console.png — EC2 running with Public IP
screenshots/02-terminal-nginx.png — Terminal showing systemctl status nginx + curl localhost
screenshots/03-browser-page.png — Browser showing my page
