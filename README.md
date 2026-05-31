# ☁️ AWS Basics Notes

My personal study notes on AWS Cloud fundamentals for the DevOps career path.

---

## 📌 What is AWS?

Amazon Web Services (AWS) is a cloud platform that provides servers, storage, databases, and networking over the internet — so you don't need physical hardware.

---

## 📌 Key AWS Services (Basics)

### 🖥️ EC2 – Elastic Compute Cloud
- Virtual servers in the cloud
- You choose OS (Ubuntu, Amazon Linux, etc.)
- Connect via SSH

```bash
# Connect to EC2
ssh -i "mykey.pem" ubuntu@<ec2-public-ip>
```

### 🪣 S3 – Simple Storage Service
- Store files (images, backups, logs) in "buckets"
- Highly durable and scalable
- Access via AWS Console or CLI

```bash
# Upload file to S3
aws s3 cp myfile.txt s3://my-bucket-name/

# List files in bucket
aws s3 ls s3://my-bucket-name/
```

### 👤 IAM – Identity and Access Management
- Manage users, roles, and permissions
- Never use the root account for daily tasks
- Assign only required permissions (least privilege)

### 🌐 VPC – Virtual Private Cloud
- Your private network inside AWS
- Control subnets, routing, and security groups

### 🔒 Security Groups
- Act as a virtual firewall for EC2 instances
- Allow/deny inbound and outbound traffic by port

---

## 📌 AWS CLI Basics

```bash
# Configure AWS CLI
aws configure

# List all S3 buckets
aws s3 ls

# List EC2 instances
aws ec2 describe-instances

# Check your IAM user
aws iam get-user
```

---

## 📌 AWS Free Tier

AWS offers a **free tier** for 12 months:
- 750 hrs/month EC2 (t2.micro)
- 5 GB S3 storage
- 25 GB DynamoDB

---

## 📌 Key Concepts

| Term | Meaning |
|------|---------|
| Region | Geographic location (e.g. ap-south-1 = Mumbai) |
| Availability Zone | Data center within a region |
| AMI | Amazon Machine Image – OS template for EC2 |
| Key Pair | SSH key to securely connect to EC2 |
| Elastic IP | Fixed public IP for your EC2 instance |

---

*Notes by Lokesh Reddy | DevOps Learning Journey*
