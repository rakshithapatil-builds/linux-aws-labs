<img width="1085" height="113" alt="aws-webserver-nginx" src="https://github.com/user-attachments/assets/81b6e606-6dc1-4c86-9d64-eee1cd753ef1" />Lab 01 — EC2 Web Server (Manual from Ubuntu WSL)
Status: Done ✅
Region: ap-south-1
Tool: Ubuntu WSL only

## What I Did
I launched a real Ubuntu server on AWS, made it a web server, showed my own webpage on the internet through AWS CLI.

## What I Learnt
## 1. EC2
EC2 is a virtual computer in the cloud. Like a VM in VMware, but on Amazon's servers.
I learnt that EC2 does not come with a website by default. It is just empty Ubuntu. I have to install Nginx to make it a web server.

## 2. AMI 
It is the template to install the OS.
I used Ubuntu 22.04 AMI. Without AMI, AWS would not know what OS to install.
I learnt how to find the latest AMI ID using describe-images instead of hard-coding an old ID.

## 3. Key Pair (.pem)
Key Pair is my password to login to EC2.
AWS gave me a .pem file when I created the key. Without this file, I cannot SSH.
I learnt chmod 400 is compulsory. If the key is readable by others, AWS / SSH refuses it with Permission denied (publickey). That error means key permission is wrong, not password wrong.
I learnt if I lose the .pem file, I cannot login to that EC2 again. I have to create a new one.

## 4. Security Group
Security Group is a virtual firewall for EC2. It decides who can come IN.

I opened:
22 / SSH — so I can login from WSL
80 / HTTP — so anyone can see my website
443 / HTTPS — for secure website later
I learnt 0.0.0.0/0 means everyone on internet. It is okay for website (80), but dangerous for SSH (22). In a real job, SSH should be My IP only. I used 0.0.0.0/0 in lab only for simplicity.
I learnt if the website does not load, first check is Security Group — is port 80 open?
5. SSH
SSH is how I login to a remote Linux server from my WSL terminal.

## Command: ssh -i ~/rakshitha-aws-key.pem ubuntu@$PUBLIC_IP
ubuntu is the default username for Ubuntu AMI. For Amazon Linux it would be ec2-user — this is an interview question.
First time SSH asks Are you sure? — I type yes. After that, my prompt changes to ubuntu@ip-... which means I am inside EC2.

## 5. Nginx
Nginx is web server software. It shows the webpage when someone opens my Public IP.

I installed it with sudo apt install nginx -y
I checked it with sudo systemctl status nginx — it must say active (running)
I enabled it with sudo systemctl enable nginx — so it starts automatically even if EC2 restarts.
I changed the page at /var/www/html/index.html — that is where Nginx looks for the website.
I verified with curl localhost inside EC2, and curl http://$PUBLIC_IP from WSL.

## 6. Public IP vs Private IP
Public IP — to reach EC2 from internet. This is what I opened in browser.
Private IP — only inside AWS network. I cannot open it from my laptop.
I learnt Public IP changes if I stop/start EC2 (unless I use Elastic IP).
## 7. Cleanup / Cost
I learnt I must terminate EC2 after lab, otherwise AWS keeps charging.
terminate = delete forever. stop = pause, still counts for storage.
I deleted Security Group and Key Pair also, so next lab starts clean.
## 8. What Broke During My Lab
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
```bash
ssh -i ~/rakshitha-aws-key.pem ubuntu@$PUBLIC_IP
sudo apt update && sudo apt upgrade -y
sudo apt install nginx -y
sudo systemctl status nginx
sudo systemctl enable nginx
echo "<h1>Hello from Rakshitha - AWS Lab 01</h1><p>EC2 + Nginx + Ubuntu - Done from WSL</p>" | sudo tee /var/www/html/index.html
curl localhost
exit
curl http://$PUBLIC_IP
```
# Cleanup
```bash
aws ec2 terminate-instances --instance-ids $INSTANCE_ID
aws ec2 delete-security-group --group-id $SG_ID
aws ec2 delete-key-pair --key-name rakshitha-aws-key
rm ~/rakshitha-aws-key.pem
```
## Screenshots
screenshots/01-ec2-securitygroup.png — EC2 running with Public IP
screenshots/02-terminal-nginx.png — Terminal showing systemctl status nginx + curl localhost
screenshots/03-browser-page.png — Browser showing my page





## Lab 02 — S3 + IAM (Manual from Ubuntu WSL)
Status: Done ✅
Region: ap-south-1 (Mumbai)
Tool: Ubuntu WSL only
Cost: $0.00 — bucket + user deleted after lab
## What I Did
I created storage on AWS (S3), hosted a website on it without any server, and created an IAM user who can ONLY use S3 and CANNOT use EC2.

## 1. S3
S3 is storage, not a server.

Like Google Drive for apps. I put files in a Bucket, AWS gives me a website link.
Bucket = Folder. Name must be globally unique in the whole world. That is why I used my name + date + random number.
Object = File inside bucket. Example: index.html
I learnt I do NOT need EC2 + Nginx to host a simple website. S3 can host a static website directly. That is cheaper and easier.

## 2. S3 Static Website Hosting
I enabled website hosting with aws s3 website
Website URL format: http://<bucket>.s3-website.ap-south-1.amazonaws.com
I learnt I must turn off Block Public Access + add a Bucket Policy that allows s3:GetObject for everyone, otherwise browser shows Access Denied.

## 3. IAM
IAM = Who can do What in AWS.

User = A person / app. Example: rakshitha-s3-only
Policy = Rule in JSON. Example: "Allow S3, Deny EC2"
Role = Temporary permission for a service, not a person. I did not use Role in this lab.
I learnt AWS has no default permission. New user has ZERO permission until I attach a policy.
## 4. Least Privilege
Least Privilege = Give only the permission needed, nothing extra.

My S3 user needed S3 only, so I gave S3 only and explicitly denied EC2.
In a real job, if I give a fresher full Admin access, they can delete production servers by mistake. Least Privilege prevents that.
This is the #1 answer interviewers want to hear for "What is IAM?"
## 5. How I Tested IAM
I tested as the new user:
aws ec2 describe-instances → Failed with AccessDenied — Correct, policy works.
aws s3 ls → Worked — Correct, policy works.
If EC2 had worked, my policy was wrong.
## 6. Access Key / Secret Key Security
Access Key ID = Like username. Secret Key = Like password.
I learnt NEVER to paste Secret Key in chat, GitHub, or screenshots. If it leaks, anyone can use my AWS account.
If a key leaks, I must delete it immediately with delete-access-key and create a new one.
I learnt I cannot delete an IAM user if it still has Access Keys or attached policies. Order is: Delete Keys → Detach Policy → Delete User.
## 7. Difference Lab 01 vs Lab 02
Lab 01 - EC2	Lab 02 - S3
Server, I manage OS	Storage, AWS manages it
Need Nginx	No Nginx needed
Need Security Group	Need Bucket Policy
Pay per hour server runs	Pay per GB stored
Good for dynamic apps	Good for static websites, backups
Installation (Already Done in Lab 01)
sudo apt update && sudo apt upgrade -y
sudo apt install -y unzip curl git
aws configure
aws sts get-caller-identity
Commands Used (Full Lab)
# Step 1: Unique Bucket Name
```bash
export BUCKET_NAME=rakshitha-lab02-$(date +%Y%m%d)-$RANDOM
echo $BUCKET_NAME
```
# Step 2: Create Bucket
```bash
aws s3 mb s3://$BUCKET_NAME --region ap-south-1
aws s3 ls
```
# Step 3: Create Website File
```bash
cat > /tmp/index.html << 'EOF'
<h1>Hello from Rakshitha - Lab 02 S3</h1>
<p>Website hosted on S3, no EC2 needed</p>
EOF
```
# Step 4: Upload
```bash
aws s3 cp /tmp/index.html s3://$BUCKET_NAME/index.html
aws s3 ls s3://$BUCKET_NAME/
```
# Step 5: Make Public + Enable Website
```bash
aws s3api put-public-access-block --bucket $BUCKET_NAME --public-access-block-configuration BlockPublicAcls=false,IgnorePublicAcls=false,BlockPublicPolicy=false,RestrictPublicBuckets=false
aws s3api put-bucket-policy --bucket $BUCKET_NAME --policy "{\"Version\":\"2012-10-17\",\"Statement\":[{\"Sid\":\"PublicRead\",\"Effect\":\"Allow\",\"Principal\":\"*\",\"Action\":\"s3:GetObject\",\"Resource\":\"arn:aws:s3:::$BUCKET_NAME/*\"}]}"
aws s3 website s3://$BUCKET_NAME/ --index-document index.html
echo "Open: http://$BUCKET_NAME.s3-website.ap-south-1.amazonaws.com"
```
# Step 6: Create IAM User + Policy
```bash
aws iam create-user --user-name rakshitha-s3-only
cat > /tmp/s3-only-policy.json << 'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow", "Action": ["s3:ListBucket", "s3:GetObject", "s3:PutObject"], "Resource": ["arn:aws:s3:::*"] },
    { "Effect": "Deny", "Action": ["ec2:*"], "Resource": "*" }
  ]
}
EOF
aws iam create-policy --policy-name S3OnlyNoEC2 --policy-document file:///tmp/s3-only-policy.json
aws iam list-policies --scope Local --query 'Policies[?PolicyName==`S3OnlyNoEC2`].Arn' --output text
export POLICY_ARN=<PASTE-POLICY-ARN>
aws iam attach-user-policy --user-name rakshitha-s3-only --policy-arn $POLICY_ARN
aws iam list-attached-user-policies --user-name rakshitha-s3-only
```
# Step 7: Test as New User (Use keys safely, never paste Secret in chat)
```bash
aws iam create-access-key --user-name rakshitha-s3-only
# Test EC2 should FAIL, S3 should WORK
AWS_ACCESS_KEY_ID=<NEW-KEY> AWS_SECRET_ACCESS_KEY=<NEW-SECRET> aws ec2 describe-instances --region ap-south-1
AWS_ACCESS_KEY_ID=<NEW-KEY> AWS_SECRET_ACCESS_KEY=<NEW-SECRET> aws s3 ls s3://$BUCKET_NAME/ --region ap-south-1
```
# Step 8: Cleanup - ORDER MATTERS
```bash
aws s3 rm s3://$BUCKET_NAME --recursive
aws s3 rb s3://$BUCKET_NAME
aws iam list-access-keys --user-name rakshitha-s3-only
aws iam delete-access-key --user-name rakshitha-s3-only --access-key-id <KEY-ID>
aws iam detach-user-policy --user-name rakshitha-s3-only --policy-arn $POLICY_ARN
aws iam delete-policy --policy-arn $POLICY_ARN
aws iam delete-user --user-name rakshitha-s3-only
aws s3 ls
aws iam list-users
```
## Screenshots
screenshots/aws-s3-policy.png — S3 bucket + website open in browser
screenshots/aws-iam-user.png — IAM user with S3OnlyNoEC2 policy attached
screenshots/aws-iam-policyfors3.png — EC2 = AccessDenied, S3 = Success
screenshots/aws-iam-accesskey -create accesskey

## Lab 03 — VPC + Monitoring (Manual from Ubuntu WSL)

## What I Did
I built my own private network in AWS (VPC), put an EC2 inside it, made it a website, and watched it with CloudWatch.

What I Learnt
## 1. VPC
VPC = My own network in the cloud.

Lab 01 EC2 was in Default VPC (AWS gave it). Lab 03 I built my own.
I used CIDR 10.1.0.0/16 = 65,536 IPs for my whole VPC. I used 10.1 not 10.0 to avoid clash with old VPC.
## 2. CIDR
CIDR = Short way to write how many IPs.
10.1.0.0/16 = VPC, 65k IPs
10.1.1.0/24 = Public Subnet, 256 IPs
10.1.2.0/24 = Private Subnet, 256 IPs
0.0.0.0/0 = Everyone / All internet
Bigger number after / = Smaller network = Fewer IPs.
## 3. Subnet
Subnet = Part of VPC.

Public Subnet (10.1.1.0/24) = Can reach internet. For web server. I enabled map-public-ip-on-launch so EC2 gets Public IP automatically.
Private Subnet (10.1.2.0/24) = Cannot reach internet. For database. I did NOT attach IGW route to it.
I learnt both subnets must be in same region as VPC. My VPC was in us-east-1, so subnets must be in us-east-1a, not ap-south-1a.
## 4. Region Mistake I Made
My aws configure default region was us-east-1, but I tried to create subnet in ap-south-1a.
Error: Value (ap-south-1a) for parameter availabilityZone is invalid. Subnets can only be created in us-east-1a...
I learnt: VPC, Subnets, IGW, EC2 must ALL be in same region. I fixed it by using us-east-1a for everything and setting aws configure set region us-east-1.
## 5. Internet Gateway (IGW)
IGW = Door to Internet.

Without IGW, even Public Subnet cannot reach internet.
I created IGW and attached it to my VPC.
## 6. Route Table
Route Table = Map for traffic.

I created a Route Table with 2 routes:
10.1.0.0/16 -> local (inside VPC)
0.0.0.0/0 -> IGW (to internet)
I associated it with Public Subnet ONLY. Private Subnet has no IGW route, so it stays private.
## 7. EC2 in Custom VPC
I learnt if I forget --subnet-id or --vpc-id, EC2 goes to Default VPC again.
I launched EC2 with --subnet-id $PUBLIC_SUBNET and --security-group-ids $SG_ID where SG was created with --vpc-id $VPC_ID.
I installed Nginx, changed /var/www/html/index.html, verified with curl localhost inside EC2 and curl http://$PUBLIC_IP from WSL + browser.
## 8. CloudWatch
CloudWatch = Monitoring / CCTV for EC2.

I checked CPU with get-metric-statistics — it was 0-5% because Nginx was idle.
I created an Alarm rakshitha-high-cpu: If CPU > 70% for 5 mins, alarm triggers. State was OK = CPU fine.
In real jobs, CloudWatch alarms tell the team when server is overloaded.
## 9. Cleanup Order
I learnt cleanup must be in reverse order, otherwise AWS says "has dependencies":
EC2 -> SG + Key + Alarm -> Detach IGW -> Delete IGW -> Delete Subnets -> Delete Route Table -> Delete VPC last.

Commands Used 

# Step 1: VPC
```bash
export VPC_CIDR=10.1.0.0/16
aws ec2 create-vpc --cidr-block $VPC_CIDR --tag-specifications 'ResourceType=vpc,Tags=[{Key=Name,Value=rakshitha-vpc}]' --query 'Vpc.VpcId' --output text
export VPC_ID=<PASTE-VPC-ID>
```
# Step 2: Subnets - BOTH in us-east-1a, NO SPACE
```bash
aws ec2 create-subnet --vpc-id $VPC_ID --cidr-block 10.1.1.0/24 --availability-zone us-east-1a --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=rakshitha-public-subnet}]' --query 'Subnet.SubnetId' --output text
export PUBLIC_SUBNET=<PASTE-PUBLIC-SUBNET>
aws ec2 create-subnet --vpc-id $VPC_ID --cidr-block 10.1.2.0/24 --availability-zone us-east-1a --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=rakshitha-private-subnet}]' --query 'Subnet.SubnetId' --output text
export PRIVATE_SUBNET=<PASTE-PRIVATE-SUBNET>
aws ec2 modify-subnet-attribute --subnet-id $PUBLIC_SUBNET --map-public-ip-on-launch
```
# Step 3: IGW + Route Table
```bash
aws ec2 create-internet-gateway --tag-specifications 'ResourceType=internet-gateway,Tags=[{Key=Name,Value=rakshitha-igw}]' --query 'InternetGateway.InternetGatewayId' --output text
export IGW_ID=<PASTE-IGW-ID>
aws ec2 attach-internet-gateway --internet-gateway-id $IGW_ID --vpc-id $VPC_ID
aws ec2 create-route-table --vpc-id $VPC_ID --tag-specifications 'ResourceType=route-table,Tags=[{Key=Name,Value=rakshitha-public-rt}]' --query 'RouteTable.RouteTableId' --output text
export RT_ID=<PASTE-RT-ID>
aws ec2 create-route --route-table-id $RT_ID --destination-cidr-block 0.0.0.0/0 --gateway-id $IGW_ID
aws ec2 associate-route-table --route-table-id $RT_ID --subnet-id $PUBLIC_SUBNET
```
# Step 4: SG in YOUR VPC
```bash
aws ec2 create-security-group --group-name rakshitha-vpc-sg --description "VPC Web SG" --vpc-id $VPC_ID --query 'GroupId' --output text
export SG_ID=<PASTE-SG-ID>
aws ec2 authorize-security-group-ingress --group-id $SG_ID --protocol tcp --port 22 --cidr 0.0.0.0/0
aws ec2 authorize-security-group-ingress --group-id $SG_ID --protocol tcp --port 80 --cidr 0.0.0.0/0
```
# Step 5: Key + AMI + EC2 in YOUR Subnet
```bash
aws ec2 create-key-pair --key-name rakshitha-vpc-key --query 'KeyMaterial' --output text > ~/rakshitha-vpc-key.pem
chmod 400 ~/rakshitha-vpc-key.pem
export AMI_ID=$(aws ec2 describe-images --owners 099720109477 --filters "Name=name,Values=ubuntu/images/hvm-ssd/ubuntu-jammy-22.04-amd64-server-*" --query 'Images | sort_by(@, &CreationDate) | [-1].ImageId' --output text)
aws ec2 run-instances --image-id $AMI_ID --count 1 --instance-type t2.micro --key-name rakshitha-vpc-key --security-group-ids $SG_ID --subnet-id $PUBLIC_SUBNET --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=rakshitha-vpc-web}]' --query 'Instances[0].InstanceId' --output text
export INSTANCE_ID=<PASTE-INSTANCE-ID>
aws ec2 describe-instances --instance-ids $INSTANCE_ID --query 'Reservations[0].Instances[0].[InstanceId,PublicIpAddress,PrivateIpAddress,State.Name]' --output table
export PUBLIC_IP=<PASTE-PUBLIC-IP>
```
# Step 6: Nginx

```bash
ssh -i ~/rakshitha-vpc-key.pem ubuntu@$PUBLIC_IP
sudo apt update && sudo apt install nginx -y
sudo systemctl enable nginx
echo "<h1>Hello from Rakshitha - Lab 03 VPC</h1>" | sudo tee /var/www/html/index.html
curl localhost
exit
curl http://$PUBLIC_IP
```
# Step 7: CloudWatch
```bash
aws cloudwatch get-metric-statistics --namespace AWS/EC2 --metric-name CPUUtilization --dimensions Name=InstanceId,Value=$INSTANCE_ID --start-time $(date -u -d '1 hour ago' +%Y-%m-%dT%H:%M:%SZ) --end-time $(date -u +%Y-%m-%dT%H:%M:%SZ) --period 300 --statistics Average
aws cloudwatch put-metric-alarm --alarm-name rakshitha-high-cpu --metric-name CPUUtilization --namespace AWS/EC2 --statistic Average --period 300 --threshold 70 --comparison-operator GreaterThanThreshold --dimensions Name=InstanceId,Value=$INSTANCE_ID --evaluation-periods 1
aws cloudwatch describe-alarms --alarm-names rakshitha-high-cpu --query 'MetricAlarms[0].[AlarmName,StateValue,Threshold]' --output table
```
# Step 8: Cleanup - ORDER MATTERS
```bash
aws ec2 terminate-instances --instance-ids $INSTANCE_ID
aws ec2 wait instance-terminated --instance-ids $INSTANCE_ID
aws ec2 delete-security-group --group-id $SG_ID
aws ec2 delete-key-pair --key-name rakshitha-vpc-key
rm ~/rakshitha-vpc-key.pem
aws cloudwatch delete-alarms --alarm-names rakshitha-high-cpu
aws ec2 detach-internet-gateway --internet-gateway-id $IGW_ID --vpc-id $VPC_ID
aws ec2 delete-internet-gateway --internet-gateway-id $IGW_ID
aws ec2 delete-subnet --subnet-id $PUBLIC_SUBNET
aws ec2 delete-subnet --subnet-id $PRIVATE_SUBNET
aws ec2 delete-route-table --route-table-id $RT_ID
aws ec2 delete-vpc --vpc-id $VPC_ID
```
## Screenshots
screenshots/aws-igw-routetable.png — VPC + Subnets + IGW
screenshots/aws-webserver-nginx..png — EC2 with Public IP + Browser page
screenshots/aws-vpc&subnets.png — CloudWatch CPU / Alarm
