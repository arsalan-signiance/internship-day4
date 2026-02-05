# Day 4 Internship Log - Signiance Technology (DevOps Intern)

## Summary
Today I focused on strengthening AWS fundamentals and performing CLI-based hands-on labs. I completed Sections 1–11 of the AWS Solution Architect Associate course by Stéphane Maarek, covering AWS fundamentals, IAM, AWS CLI, EC2 fundamentals, EC2 instance storage, and Route 53 introduction.
I also practiced AWS CLI labs for S3 and IAM, and explored CloudWatch metrics via CLI.

---

## Course Progress (Sections 1–11)
### AWS Fundamentals
- Regions, Availability Zones, Edge locations
- Shared Responsibility Model

### IAM
- Users, Groups, Roles, Policies
- Managed vs inline policies (intro)
- Best practices: least privilege, MFA, avoid long-lived keys

### AWS CLI
- Installed AWS CLI
- Configured CLI using Access Key + Secret Access Key
- Verified identity with STS

### EC2 Fundamentals
- Instance basics, key pairs, security groups
- Instance lifecycle (start/stop/terminate)

### EC2 Storage (Intro)
- EBS vs Instance Store
- Persistence concept

### Route 53 (Intro)
- DNS basics: hosted zones, records, TTL

---

## Hands-on (AWS CLI)
### Lab 0: Test connection
- `aws sts get-caller-identity`

### Lab 1: S3
- Created bucket, uploaded file, listed, downloaded, cleaned up

### Lab 2: IAM
- Listed users, created user, attached policy

### Lab 3: CloudWatch
- Listed metrics using CLI

---

## Key Takeaways
- S3 bucket names must be globally unique
- Admin policies should be avoided in real production 
- Never store AWS keys in repositories
