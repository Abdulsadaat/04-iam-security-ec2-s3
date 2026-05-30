# 🔑 IAM Role-Based Security: EC2 Access to S3

> **AWS Lab Project** | IAM · EC2 · S3 · Roles · Policies · Instance Profile · Least Privilege

---

## 📋 Project Overview

This project demonstrates the correct AWS-native way to grant an EC2 instance access to an S3 bucket — using an IAM Role with a custom policy, attached as an instance profile. No static access keys. No hardcoded credentials. Just role-based, least-privilege access the way AWS intends it.

This pattern is fundamental to secure cloud architecture and is used in nearly every production AWS environment.

---

## 🏗️ Architecture Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                         AWS Account                         │
│                                                             │
│  ┌─────────────────────┐         ┌─────────────────────┐   │
│  │     EC2 Instance     │         │     S3 Bucket        │   │
│  │                     │         │                     │   │
│  │  ┌───────────────┐  │  assume  │  Objects:           │   │
│  │  │  IAM Role     │──┼─────────▶│  - reports/         │   │
│  │  │  (via Instance│  │  role    │  - configs/         │   │
│  │  │   Profile)    │  │         │  - assets/          │   │
│  │  └───────────────┘  │         │                     │   │
│  │                     │         │  Permissions:       │   │
│  │  App code runs       │         │  ✅ s3:GetObject     │   │
│  │  aws s3 cp ...       │         │  ✅ s3:ListBucket    │   │
│  │  (no keys needed)   │         │  ❌ s3:DeleteObject  │   │
│  │                     │         │  ❌ Other buckets    │   │
│  └─────────────────────┘         └─────────────────────┘   │
│                                                             │
│  ┌──────────────────────────────────────────────────────┐   │
│  │  IAM Policy: s3-read-policy                          │   │
│  │  Effect: Allow                                       │   │
│  │  Actions: s3:GetObject, s3:ListBucket                │   │
│  │  Resource: arn:aws:s3:::my-lab-bucket/*              │   │
│  └──────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘

        ❌ NO static access keys
        ❌ NO hardcoded credentials in code
        ✅ Temporary credentials via instance metadata service
        ✅ Auto-rotated by AWS
        ✅ Scoped to exact bucket and actions needed
```

---

## 🔧 AWS Services Used

| Service | Purpose |
|---|---|
| **IAM Role** | Identity that EC2 assumes to get temporary credentials |
| **IAM Policy** | Defines exactly which S3 actions are allowed on which resource |
| **Instance Profile** | Container that attaches an IAM role to an EC2 instance |
| **EC2** | Compute instance that uses the role — no keys stored |
| **S3** | Target bucket that the EC2 instance reads from |

---

## 🚀 Step-by-Step Build

### Step 1: Create the S3 Bucket

```bash
BUCKET_NAME="my-iam-lab-bucket-$(date +%s)"
REGION="us-east-1"

aws s3api create-bucket \
  --bucket $BUCKET_NAME \
  --region $REGION

# Upload a test file
echo "Hello from S3!" > test-object.txt
aws s3 cp test-object.txt s3://${BUCKET_NAME}/test-object.txt

echo "Bucket: $BUCKET_NAME"
```

### Step 2: Create the IAM Policy

```bash
# Uses the policy document in iam/s3-read-policy.json
# Replace BUCKET_NAME before running

aws iam create-policy \
  --policy-name "ec2-s3-read-policy" \
  --policy-document file://iam/s3-read-policy.json \
  --description "Grants EC2 read-only access to the lab S3 bucket"
```

### Step 3: Create the IAM Role (with EC2 trust)

```bash
# The trust policy allows EC2 service to assume this role
aws iam create-role \
  --role-name "ec2-s3-lab-role" \
  --assume-role-policy-document file://iam/ec2-trust-policy.json \
  --description "Lab role: allows EC2 to read from S3"

# Attach the custom S3 policy
aws iam attach-role-policy \
  --role-name "ec2-s3-lab-role" \
  --policy-arn "arn:aws:iam::YOUR-ACCOUNT-ID:policy/ec2-s3-read-policy"

# Also attach SSM so we can access the instance without SSH
aws iam attach-role-policy \
  --role-name "ec2-s3-lab-role" \
  --policy-arn "arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore"
```

### Step 4: Create the Instance Profile

```bash
# Instance profile is the "wrapper" that lets EC2 use an IAM role
aws iam create-instance-profile \
  --instance-profile-name "ec2-s3-lab-profile"

aws iam add-role-to-instance-profile \
  --instance-profile-name "ec2-s3-lab-profile" \
  --role-name "ec2-s3-lab-role"
```

### Step 5: Launch EC2 with the Instance Profile

```bash
INSTANCE_ID=$(aws ec2 run-instances \
  --image-id ami-0c02fb55956c7d316 \
  --instance-type t3.micro \
  --iam-instance-profile Name="ec2-s3-lab-profile" \
  --subnet-id YOUR-SUBNET-ID \
  --security-group-ids YOUR-SG-ID \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=iam-lab-instance}]' \
  --query 'Instances[0].InstanceId' \
  --output text)

echo "Instance launched: $INSTANCE_ID"
```

### Step 6: Test S3 Access via SSM (No SSH!)

```bash
# Start SSM session — no SSH port, no key pair needed
aws ssm start-session --target $INSTANCE_ID

# Inside the session, test S3 access:
aws s3 ls s3://YOUR-BUCKET-NAME/                  # Should work ✅
aws s3 cp s3://YOUR-BUCKET-NAME/test-object.txt . # Should work ✅
aws s3 rm s3://YOUR-BUCKET-NAME/test-object.txt   # Should FAIL ✅ (no delete permission)
```

---

## 📄 IAM Policy Documents

### s3-read-policy.json (least-privilege S3 access)
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["s3:GetObject"],
      "Resource": "arn:aws:s3:::YOUR-BUCKET-NAME/*"
    },
    {
      "Effect": "Allow",
      "Action": ["s3:ListBucket"],
      "Resource": "arn:aws:s3:::YOUR-BUCKET-NAME"
    }
  ]
}
```

### ec2-trust-policy.json (allows EC2 to assume the role)
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Service": "ec2.amazonaws.com" },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

---

## 📁 Repository Structure

```
04-iam-security-ec2-s3/
├── README.md
├── iam/
│   ├── s3-read-policy.json         # Custom IAM policy (read-only S3)
│   └── ec2-trust-policy.json       # Trust policy: allows EC2 to assume role
└── scripts/
    ├── 01-create-bucket.sh
    ├── 02-create-iam-role.sh
    ├── 03-launch-ec2-with-role.sh
    └── 04-test-access.sh           # SSM-based test commands
```

---

## 💡 Key Takeaways

1. **Never use static access keys on EC2** — if the instance is compromised, your keys are exposed. Roles rotate credentials automatically
2. **Instance profiles ≠ IAM roles** — you attach a role to an instance profile; the profile is what EC2 actually uses
3. **Trust policies define WHO can assume the role** — without the EC2 service principal in the trust policy, the role can't be assumed
4. **Least privilege matters** — the policy only grants `GetObject` and `ListBucket` — not `DeleteObject`, `PutObject`, or access to other buckets
5. **SSM Session Manager replaces SSH** — secure, audited access with zero open ports

---

## 🔗 Related Projects

- [01 - Secure VPC Architecture](../01-secure-vpc-architecture)
- [02 - Highly Available Multi-Tier Web Application](../02-ha-multitier-webapp)

---

*Built by Abdul Nazir Sadaat | AWS Cloud Engineer | Rancho Cordova, CA*
