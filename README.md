# ☁️ AWS Security Labs — Hands-On Portfolio

**Author:** Satyam Kumar  
**AWS SAA-C03 Certified** | Security Analyst | Cloud Security Enthusiast  
[![LinkedIn](https://img.shields.io/badge/LinkedIn-satyam--kumar--s18-blue?logo=linkedin)](https://linkedin.com/in/satyam-kumar-s18)
[![GitHub](https://img.shields.io/badge/GitHub-SatyamFiresight-black?logo=github)](https://github.com/SatyamFiresight)

---

## 🧪 About This Project

This repository documents **10 hands-on AWS Security Labs** I performed on my personal AWS account. Each lab covers a core AWS security service or concept — from IAM and MFA to VPC Network ACLs and GuardDuty — with step-by-step documentation and real AWS Console screenshots as proof of execution.

> All labs were performed under my personal AWS account. No shared or corporate credentials were used.

---

## 📋 Labs Overview

| # | Lab | Key AWS Service | Concept |
|---|-----|----------------|---------|
| 1 | [Enable MFA for IAM Users](#lab-1-enable-multi-factor-authentication-mfa-for-iam-users) | IAM | Identity Security |
| 2 | [IAM Users & Groups — Least Privilege](#lab-2-create-iam-users-and-groups-with-least-privilege) | IAM | Access Control |
| 3 | [AWS CloudTrail Log Analysis](#lab-3-set-up-and-analyze-aws-cloudtrail-logs) | CloudTrail | Audit & Logging |
| 4 | [S3 Bucket Policies & Public Access](#lab-4-configure-s3-bucket-policies-and-test-public-access-settings) | S3 | Data Protection |
| 5 | [AWS Config — Resource Change Tracking](#lab-5-use-aws-config-to-track-resource-changes) | AWS Config | Compliance |
| 6 | [IAM Roles on EC2 Instances](#lab-6-create-and-attach-iam-roles-to-ec2-instances) | IAM + EC2 | Least Privilege |
| 7 | [Security Groups — Inbound/Outbound Rules](#lab-7-set-up-security-groups-and-test-inboundoutbound-rules) | VPC / EC2 | Network Security |
| 8 | [EBS Volume & Snapshot Encryption](#lab-8-encrypt-an-ebs-volume-and-snapshot) | EBS + KMS | Data Encryption |
| 9 | [Amazon GuardDuty — Threat Detection](#lab-9-enable-guardduty-and-review-findings) | GuardDuty | Threat Detection |
| 10 | [VPC with Subnets & Network ACLs](#lab-10-create-a-vpc-with-subnets-and-configure-network-acls) | VPC + NACL | Network Segmentation |

---

## Lab 1: Enable Multi-Factor Authentication (MFA) for IAM Users

**Objective:** Enable MFA for a newly created IAM user to enforce multi-factor authentication at login.

### Steps Performed
- Created a new IAM user with programmatic and console access
- Navigated to IAM → Users → Security Credentials
- Selected **Assign MFA device** → Virtual MFA
- Scanned QR code using Google Authenticator
- Entered two consecutive OTPs to complete MFA registration

### Verification
The IAM console confirmed "MFA device assigned." Login required both password + OTP — MFA enforced successfully.

### Screenshots
| MFA Device Assignment | MFA Login Confirmation |
|---|---|
| ![MFA User Creation](screenshots/lab01-mfa-user-creation.png) | ![MFA Assigned](screenshots/lab01-mfa-assigned.png) |

---

## Lab 2: Create IAM Users and Groups with Least Privilege

**Objective:** Implement the principle of least privilege using IAM Groups and scoped policies.

### Steps Performed
- Created group `ReadOnlyTeam` with `ReadOnlyAccess` policy attached
- Created a new IAM user and added them to `ReadOnlyTeam`
- Tested write-level operations with the user

### Verification
Write operations returned `Access Denied` — confirming least privilege was correctly enforced.

### Screenshots
| Group Permissions | User Membership |
|---|---|
| ![Group Permissions](screenshots/lab02-group-permissions.png) | ![User Membership](screenshots/lab02-user-membership.png) |

---

## Lab 3: Set Up and Analyze AWS CloudTrail Logs

**Objective:** Enable CloudTrail to capture all API activity and verify event logging.

### Steps Performed
- Created a **Multi-Region CloudTrail** trail with a dedicated S3 log bucket
- Performed a test action: created a new S3 bucket (`CreateBucket`)
- Opened Event History and filtered by `CreateBucket`
- Verified requester identity, timestamp, and API metadata in the event log

### Verification
CloudTrail correctly logged the `CreateBucket` event with full API call metadata.

### Screenshots
| Trail Dashboard | Event History — CreateBucket |
|---|---|
| ![Trail Dashboard](screenshots/lab03-trail-dashboard.png) | ![Event History](screenshots/lab03-event-history-createbucket.png) |

---

## Lab 4: Configure S3 Bucket Policies and Test Public Access Settings

**Objective:** Lock down an S3 bucket using bucket policies and validate access control.

### Steps Performed
- Created a new S3 bucket with all public access blocked at account level
- Wrote a custom bucket policy granting access only to a specific IAM principal
- Tested access with both an authorized and an unauthorized IAM user

### Verification
Authorized user accessed the bucket. Unauthorized user received `Access Denied` — bucket policy enforced correctly.

### Screenshots
| Bucket Policy JSON | Access Test Results |
|---|---|
| ![Bucket Policy](screenshots/lab04-bucket-policy-json.png) | ![Access Test](screenshots/lab04-access-test-results.png) |

---

## Lab 5: Use AWS Config to Track Resource Changes

**Objective:** Track resource configuration drift and view change history using AWS Config.

### Steps Performed
- Enabled AWS Config with "Record all resources" across the region
- Modified an existing EC2 instance's Security Group
- Viewed the resource timeline in AWS Config

### Verification
AWS Config showed a detailed before/after diff of the Security Group change — change tracking confirmed.

### Screenshots
| Compliance View | Resource Timeline |
|---|---|
| ![Compliance View](screenshots/lab05-compliance-view.png) | ![Resource Timeline](screenshots/lab05-resource-timeline.png) |

---

## Lab 6: Create and Attach IAM Roles to EC2 Instances

**Objective:** Attach an IAM Role to an EC2 instance to enable credential-free AWS CLI access.

### Steps Performed
- Created IAM Role with `S3ReadOnlyAccess` and trusted entity set to EC2
- Launched an EC2 instance and attached the role via **Actions → Modify IAM Role**
- SSH'd into the instance and ran `aws s3 ls` to verify access

### Verification
EC2 instance listed S3 buckets via CLI **without any stored credentials** — role-based access confirmed.

### Screenshots
| EC2 Role Attachment | CLI Output |
|---|---|
| ![EC2 Role](screenshots/lab06-ec2-role-attachment.png) | ![CLI Output](screenshots/lab06-cli-output.png) |

---

## Lab 7: Set Up Security Groups and Test Inbound/Outbound Rules

**Objective:** Create a custom Security Group and verify port-level traffic filtering.

### Steps Performed
- Created a Security Group allowing only port **22 (SSH)**
- Attached the SG to an EC2 instance
- Tested SSH (port 22) — connection succeeded
- Tested HTTP (port 80) — connection failed as expected

### Verification
Port 22 allowed, port 80 blocked — Security Group rules behaved exactly as configured.

### Screenshots
| SG Rules | Test Results |
|---|---|
| ![SG Rules](screenshots/lab07-sg-rules.png) | ![Test Result](screenshots/lab07-test-result.png) |

---

## Lab 8: Encrypt an EBS Volume and Snapshot

**Objective:** Launch an EC2 instance with an encrypted EBS volume and create an encrypted snapshot.

### Steps Performed
- Launched EC2 instance with EBS encryption enabled (AWS-managed KMS key)
- Verified encryption status in EC2 → Volumes
- Created a snapshot of the encrypted volume
- Verified snapshot also shows `Encrypted = True`

### Verification
Both the volume and snapshot confirmed `Encrypted = True` — encryption propagation verified.

### Screenshots
| Volume Encryption | Snapshot Encryption |
|---|---|
| ![Volume Encryption](screenshots/lab08-volume-encryption.png) | ![Snapshot Encryption](screenshots/lab08-snapshot-encryption.png) |

---

## Lab 9: Enable GuardDuty and Review Findings

**Objective:** Activate Amazon GuardDuty for continuous threat detection and analyze findings.

### Steps Performed
- Enabled GuardDuty in the AWS region
- Waited for initial threat intelligence data processing
- Reviewed findings: IAM anomalies, potential port scanning events

### Verification
GuardDuty dashboard showed **Running** status with active findings — threat detection operational.

### Screenshots
| GuardDuty Dashboard | Findings Page |
|---|---|
| ![GuardDuty Dashboard](screenshots/lab09-guardduty-dashboard.png) | ![Findings](screenshots/lab09-findings.png) |

---

## Lab 10: Create a VPC with Subnets and Configure Network ACLs

**Objective:** Build a custom VPC with public/private subnet segmentation and NACL-based traffic control.

### Steps Performed
- Created VPC with CIDR `10.0.0.0/16`
- Created:
  - Public subnet: `10.0.1.0/24`
  - Private subnet: `10.0.2.0/24`
- Attached an Internet Gateway; configured Route Table:
  - Public subnet → IGW
  - Private subnet → local only
- Configured NACL to allow SSH inbound temporarily; deny all others
- Tested connectivity from a public subnet instance

### Verification
Public subnet instance was reachable. Private subnet was fully isolated. NACLs blocked unauthorized ports as expected.

### Screenshots
| VPC Overview | NACL Configuration | Subnet Application |
|---|---|---|
| ![VPC](screenshots/lab10-vpc.png) | ![NACL Config](screenshots/lab10-nacl-config.png) | ![Subnet](screenshots/lab10-subnet-application.png) |

---

## 🛠️ AWS Services Covered

`IAM` `MFA` `CloudTrail` `S3` `AWS Config` `EC2` `Security Groups` `EBS` `KMS` `GuardDuty` `VPC` `NACLs` `KMS`

---

## 🔐 Security Note

> All resources in this lab were created and **deleted after each exercise** to avoid unnecessary charges.  
> No credentials, access keys, or sensitive configuration files are stored in this repository.  
> All screenshots are from my personal AWS account (Account Alias: `Spy's_villa`).

---

## 📌 Connect With Me

- 💼 [LinkedIn](https://linkedin.com/in/satyam-kumar-s18)
- 💻 [GitHub](https://github.com/SatyamFiresight)
- 🏅 AWS SAA-C03 Certified | AZ-900 | SC-900 | Qualys CSAM
