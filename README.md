
# AWS Governance & Management — Practical Documentation

**Cloud Governance Series | Beginner-Friendly Guide**

---

## Overview

This documentation covers three hands-on practicals for AWS governance and security services. Each practical walks through a real-world scenario with step-by-step setup instructions.

---

## Practical 1 — AWS Config: SSH Port Compliance & Notification

### What is AWS Config?
AWS Config is a governance and compliance service that continuously monitors and records your AWS resource configurations. Think of it as a CCTV camera for your AWS infrastructure settings — it tells you: *"Has anything changed? Does it comply with your rules?"*

| Term | Simple Meaning |
|------|---------------|
| Config Rule | A compliance policy you define (e.g., "SSH port must never be open to the world") |
| Config Recorder | The engine that watches and records every resource change |
| Conformance Pack | A bundle of multiple rules applied together |
| Remediation | Automatic fix when a rule is violated |

### Scenario
You have EC2 instances. Security policy says SSH (port 22) must **NEVER** be open to `0.0.0.0/0` (the internet). If someone opens it, you must get an instant SNS email notification.

**Flow:**
```
EC2 Security Group changed → AWS Config detects violation → SNS Topic triggered → Email notification sent
```

### Step-by-Step Setup

#### Step 1 — Create an SNS Topic for Notifications
1. Go to AWS Console → SNS → Topics → Create Topic
2. Type: **Standard**
3. Name: `ssh-compliance-alerts`
4. Click **Create Topic**
5. After creation, click **Create Subscription**:
   - Protocol: Email
   - Endpoint: your-email@example.com
6. Check your email and click **"Confirm subscription"**

> **Why:** Without confirming the subscription, AWS will not send emails to you.

#### Step 2 — Enable AWS Config
1. Go to AWS Console → AWS Config → Get Started
2. Under "Settings":
   - Recording strategy: All resources (or EC2 Security Groups specifically)
   - Delivery method: Create a new S3 bucket
   - SNS Notification: Select your `ssh-compliance-alerts` topic
3. Click Next → Next → Confirm

> **Note:** Config starts recording immediately. First-time setup may take 5–10 minutes.

#### Step 3 — Create a Config Rule
1. Go to AWS Config → Rules → Add Rule
2. Search for: `restricted-ssh`
3. Select: **restricted-ssh** (AWS Managed Rule)
4. Scope of changes: EC2 Security Groups
5. Click Next → Save

| Rule Setting | Value |
|---|---|
| Rule Name | restricted-ssh |
| Rule Type | AWS Managed Rule |
| Trigger Type | Configuration changes |
| Checks | Any Security Group with port 22 open to `0.0.0.0/0` or `::/0` |

#### Step 4 — Set Up EventBridge to Trigger SNS on Non-Compliance
1. Go to Amazon EventBridge → Rules → Create Rule
2. Name: `ssh-violation-alert`
3. Event Pattern:

```json
{
  "source": ["aws.config"],
  "detail-type": ["Config Rules Compliance Change"],
  "detail": {
    "configRuleName": ["restricted-ssh"],
    "newEvaluationResult": {
      "complianceType": ["NON_COMPLIANT"]
    }
  }
}
```

4. Target: SNS Topic → `ssh-compliance-alerts`
5. Click **Create**

#### Step 5 — Test It
1. Go to EC2 → Security Groups → Create or select a Security Group
2. Add an inbound rule: Type: SSH | Port: 22 | Source: `0.0.0.0/0`
3. Save the rule
4. Within 1–3 minutes, AWS Config will mark it **NON_COMPLIANT**
5. EventBridge fires → SNS sends you an email notification

> **Expected:** You will receive an email: *"AWS Config Rules Compliance Change"* with details about which Security Group violated the SSH rule.

### What You Built

| Component | Role |
|---|---|
| AWS Config Recorder | Watches all Security Group changes in real time |
| restricted-ssh Rule | Flags any group with port 22 open to internet as non-compliant |
| EventBridge Rule | Listens for non-compliance events from AWS Config |
| SNS Topic | Sends email notification to your inbox |

---

## Practical 2 — AWS Secrets Manager: Secure EC2-to-EC2 SSH Access

### What is AWS Secrets Manager?
Secrets Manager is a secure vault that stores sensitive data like passwords, API keys, and SSH private keys. Instead of copying key files around, your applications fetch secrets programmatically at runtime.

| Without Secrets Manager | With Secrets Manager |
|---|---|
| Private key sits on EC2 disk (risky) | Private key stored in encrypted vault |
| You manually copy `.pem` files to servers | EC2 fetches key from Secrets Manager via API |
| Key rotation requires file updates everywhere | Rotate once in Secrets Manager, all apps get new key |
| Audit trail: none | Full CloudTrail log of who accessed the secret |

### Scenario
Machine A (jump server / bastion) needs to SSH into Machine B **without** storing Machine B's private key as a file on Machine A. Instead, Machine A fetches the key from Secrets Manager at connection time.

**Architecture:**
```
Machine A (IAM Role attached) → Secrets Manager API → Fetches private key → SSH into Machine B
```

### Step-by-Step Setup

#### Step 1 — Launch Two EC2 Instances
1. Go to EC2 → Launch Instances
2. Launch **Machine A** (bastion/jump server):
   - Name: `machine-A-bastion` | AMI: Amazon Linux 2023
   - Key pair: Create new → `key-for-machine-A` → Download `.pem`
3. Launch **Machine B** (target server):
   - Name: `machine-B-target` | AMI: Amazon Linux 2023
   - Key pair: Create new → `key-for-machine-B` → Download `.pem`

> **Important:** You download BOTH key pairs, but `key-for-machine-B` will be stored in Secrets Manager. You will NOT keep it on Machine A's disk.

#### Step 2 — Store Machine B's Private Key in Secrets Manager
1. Read the content of the key file:
```bash
cat key-for-machine-B.pem
```
2. Go to AWS Console → Secrets Manager → Store a new secret
3. Secret type: **Other type of secret**
4. Switch to **Plaintext** tab and paste the entire private key content
5. Secret name: `ec2/machine-B/private-key`
6. Click Next → Next → Store

> **Security Note:** Secrets Manager encrypts your key using AWS KMS automatically.

#### Step 3 — Create an IAM Role for Machine A
1. Go to IAM → Roles → Create Role
2. Trusted entity: AWS Service → EC2
3. Attach a custom policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "secretsmanager:GetSecretValue",
        "secretsmanager:DescribeSecret"
      ],
      "Resource": "arn:aws:secretsmanager:REGION:ACCOUNT_ID:secret:ec2/machine-B/private-key*"
    }
  ]
}
```

4. Role name: `MachineA-SecretsManager-Role`
5. Attach to Machine A: EC2 → Select Machine A → Actions → Security → Modify IAM Role

#### Step 4 — SSH into Machine A
```bash
chmod 400 key-for-machine-A.pem
ssh -i key-for-machine-A.pem ec2-user@<MACHINE-A-PUBLIC-IP>
```

#### Step 5 — Fetch Key & SSH to Machine B from Machine A
```bash
#!/bin/bash
# Step 1: Fetch the private key from Secrets Manager
aws secretsmanager get-secret-value \
  --secret-id ec2/machine-B/private-key \
  --query SecretString \
  --output text > /tmp/machine-b-key.pem

# Step 2: Secure the key file permissions
chmod 600 /tmp/machine-b-key.pem

# Step 3: SSH into Machine B
ssh -i /tmp/machine-b-key.pem ec2-user@<MACHINE-B-PRIVATE-IP>

# Step 4: Clean up - delete the temp key after use
rm -f /tmp/machine-b-key.pem
```

> **Best Practice:** Always delete the temp key file after use. The key is never stored permanently on Machine A.

#### Step 6 — One-Liner Version (Advanced)
```bash
ssh -i <(aws secretsmanager get-secret-value \
  --secret-id ec2/machine-B/private-key \
  --query SecretString --output text) \
  ec2-user@<MACHINE-B-PRIVATE-IP>
```

### What You Built

| Component | Role |
|---|---|
| Secrets Manager Secret | Encrypted storage for Machine B's private key |
| IAM Role on Machine A | Grants permission to read the secret (no hardcoded keys) |
| AWS CLI on Machine A | Fetches secret value at runtime |
| Bash Script | Automates: fetch key → set permissions → SSH → cleanup |

---

## Practical 3 — AWS KMS: Key Management Service Simplified

### What is AWS KMS?
AWS Key Management Service (KMS) is a managed service for creating and controlling encryption keys. It is the foundation of encryption across AWS — S3, EBS, RDS, Secrets Manager, and more all use KMS under the hood.

| CMK (Customer Managed Key) | AWS Managed | AWS Owned |
|---|---|---|
| Your key, your control | AWS-owned key per service, no extra cost | Fully managed by AWS, invisible to you |

### Scenario
Create your own KMS Customer Managed Key (CMK), use it to encrypt an S3 bucket, and verify that only IAM users with explicit KMS permissions can read the data.

### Step-by-Step Setup

#### Step 1 — Create a Customer Managed Key (CMK)
1. Go to AWS Console → KMS → Customer managed keys → Create key
2. Key type: **Symmetric** | Key usage: **Encrypt and decrypt**
3. Alias: `my-s3-encryption-key`
4. Key administrators: Select your IAM admin user
5. Key users: Select the IAM user or role that needs encrypt/decrypt
6. Click **Finish**

| Key Setting | What It Means |
|---|---|
| Symmetric Key | Same key encrypts and decrypts — simpler, used for most AWS services |
| Asymmetric Key | Public/private key pair — used for digital signing or external encryption |
| Key Alias | Friendly name instead of a long key ARN |
| Key Policy | JSON document defining who can use or manage this key |

#### Step 2 — Create an S3 Bucket with KMS Encryption
1. Go to S3 → Create bucket
2. Bucket name: `my-encrypted-bucket-demo-2024`
3. Under "Default encryption":
   - Encryption type: **Server-side encryption with AWS KMS keys (SSE-KMS)**
   - AWS KMS key: Choose `my-s3-encryption-key`
4. Click **Create bucket**

> **Result:** Every object uploaded to this bucket will be automatically encrypted using your CMK. Without KMS decrypt permission, no one can read the files.

#### Step 3 — Test Encryption (Upload and Download)
```bash
# Upload a test file - will be auto-encrypted
echo "This is sensitive data" > test.txt
aws s3 cp test.txt s3://my-encrypted-bucket-demo-2024/

# Download and read - works if you have kms:Decrypt permission
aws s3 cp s3://my-encrypted-bucket-demo-2024/test.txt downloaded.txt
cat downloaded.txt
```

#### Step 4 — Verify Encryption is Active
```bash
# Check the object's encryption metadata
aws s3api head-object \
  --bucket my-encrypted-bucket-demo-2024 \
  --key test.txt

# Output will show:
# "ServerSideEncryption": "aws:kms",
# "SSEKMSKeyId": "arn:aws:kms:region:account:key/your-key-id"
```

#### Step 5 — Test Access Denial (Remove KMS Permission)
1. Go to KMS → `my-s3-encryption-key` → Key users → Remove a test user
2. As that user, try to download:

```bash
aws s3 cp s3://my-encrypted-bucket-demo-2024/test.txt test-download.txt

# You will receive:
# An error occurred (AccessDenied): User: arn:aws:iam::...
# is not authorized to perform: kms:Decrypt
```

> **Key Learning:** The S3 bucket is accessible (IAM allows S3 read), but the data is unreadable without KMS decrypt permission. This is **defense-in-depth** — two separate permission layers.

### KMS Key Policy — Simple Example
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "Enable IAM Root Permissions",
      "Effect": "Allow",
      "Principal": { "AWS": "arn:aws:iam::ACCOUNT_ID:root" },
      "Action": "kms:*",
      "Resource": "*"
    },
    {
      "Sid": "Allow Key Users to Encrypt Decrypt",
      "Effect": "Allow",
      "Principal": { "AWS": "arn:aws:iam::ACCOUNT_ID:user/developer" },
      "Action": ["kms:Encrypt", "kms:Decrypt", "kms:GenerateDataKey"],
      "Resource": "*"
    }
  ]
}
```

### KMS Key Rotation
```bash
# Enable automatic key rotation (rotates every year)
aws kms enable-key-rotation --key-id alias/my-s3-encryption-key

# Check rotation status
aws kms get-key-rotation-status --key-id alias/my-s3-encryption-key
```

> **Important:** Key rotation creates a new backing key but keeps the same alias and ARN. Old data encrypted with the previous key can still be decrypted — AWS handles this automatically.

### What You Built

| Component | Role |
|---|---|
| KMS Customer Managed Key | Your own encryption key stored in hardware security modules (HSMs) |
| S3 SSE-KMS | All objects auto-encrypted using your CMK on upload |
| Key Policy | Fine-grained control over who can encrypt and decrypt |
| Key Rotation | Annual automatic rotation for compliance and security |

---

## Summary

| Practical | Service | What We Did | Key Takeaway |
|---|---|---|---|
| P1 | AWS Config | Monitor SSH port; alert on non-compliance | Governance: detect & notify policy violations instantly |
| P2 | Secrets Manager | Store EC2 private key; fetch at runtime for SSH | Security: no keys on disk; IAM-controlled vault access |
| P3 | AWS KMS | Create CMK; encrypt S3 bucket; test access control | Encryption: your key, your control, two-layer protection |

> **Overall Governance Principle:** AWS Config = watch and report | Secrets Manager = secure credentials | KMS = encrypt everything. Together, these three services form a solid security baseline for any AWS environment.
