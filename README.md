## Linux + AWS Labs — Rakshitha
My hands-on labs for System Administrator / Cloud Support/Devops Engineer roles.
Everything done from Ubuntu WSL.
## What I know 
Linux: user management, permissions, services, logs, Bash basics
AWS: EC2, S3, IAM, VPC, Security Groups — manual first, then Terraform / CloudFormation
Windows Server: AD, DNS, DHCP, Group Policy
Networking: IP, Subnet, DNS, DHCP, VPN, Firewall
## Repo structure
```bash
linux-aws-labs/
├── linux-labs/              -> Linux System Administration labs
├── aws-labs/
│   ├── README.md            -> AWS overview + how to revise
│   ├── phase-1-manual/     -> Phase 1: Console + AWS CLI, NO Terraform yet
│   │   ├── lab-01-ec2-web-server/
│   │   ├── lab-02-s3-and-iam/
│   │   └── lab-03-vpc-monitoring/
│   ├── phase-2-terraform/   -> Phase 2: Same labs, now in Terraform code
│   └── phase-3-cloudformation/ -> Phase 3: Same labs, now in CloudFormation
└── lab-screenshots/         -> All screenshots
```

## My Rule
Manual -> Terraform -> CloudFormation

1.First I do it manually so I understand WHAT it is.
2.Then I automate the SAME thing with Terraform so I learn HOW to automate.
3.Then I do the SAME thing with CloudFormation so I know AWS native way.
## If I jump to Terraform first, I will know syntax but not systems.

## How I Work
OS: Ubuntu WSL only (no PowerShell, no CMD)
Region: ap-south-1 (Mumbai) for ALL labs
Cost: Free Tier only. Terminate everything after lab. Billing must stay $0.00.
Git: Every lab = 1 commit. Message format: Add AWS Phase 1 Lab 01: EC2 + Nginx from WSL - manual
