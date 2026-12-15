# AWS IAM User and Permission Management

![AWS](https://img.shields.io/badge/AWS-Cloud%20Security-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white)
![Service](https://img.shields.io/badge/Service-AWS%20IAM-DD344C?style=for-the-badge&logo=amazonaws&logoColor=white)
![Level](https://img.shields.io/badge/Level-Beginner%20Practical-0A7EA4?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-2EA043?style=for-the-badge)

A foundational cloud security practical focused on **AWS Identity and Access Management (IAM)**. This project demonstrates how to move away from everyday root/administrator credential usage by provisioning a dedicated IAM user, attaching service-specific AWS managed policies, and validating both permitted and denied operations across **Amazon S3**, **Amazon RDS**, and **Amazon EC2** through the AWS Management Console.

---

## Table of Contents

- [Problem Statement](#problem-statement)
- [Project Objectives](#project-objectives)
- [Technologies and AWS Services Used](#technologies-and-aws-services-used)
- [Project Architecture](#project-architecture)
- [Repository Structure](#repository-structure)
- [Implementation Overview](#implementation-overview)
- [IAM User Creation Workflow](#iam-user-creation-workflow)
- [Permission Verification](#permission-verification)
- [Screenshots](#screenshots)
- [Security Warning](#security-warning)
- [Learning Outcomes](#learning-outcomes)
- [Future Enhancements](#future-enhancements)
- [Author](#author)
- [License](#license)

---

## Problem Statement

Using the AWS Account Root User or an unrestricted administrator identity for routine tasks introduces severe security and operational risks. An overly permissive session can accidentally modify critical infrastructure, delete production data, or expose full account control if credentials are compromised.

Organizations need structured identity management so individual users authenticate with their own credentials and only hold permissions aligned with their specific operational responsibilities.

---

## Project Objectives

1. **Understand AWS IAM Fundamentals:** Explore the IAM Dashboard, account security recommendations, and core identity components.
2. **Create a Dedicated IAM User:** Provision an individual IAM user (`Akku`) with AWS Management Console access instead of relying on the root user.
3. **Assign Granular Managed Policies:** Attach AWS managed policies granting different access levels across compute, storage, and database services.
4. **Validate Access Controls Practically:** Log in as the newly created IAM user and verify how IAM enforces both **explicit allows** and **implicit denials** in real AWS service consoles.
5. **Document Cloud Security Hygiene:** Apply secure documentation practices, including credential protection and sensitive account redaction.

---

## Technologies and AWS Services Used

| Category | Service / Tool | Purpose in This Project |
| :--- | :--- | :--- |
| **Identity & Security** | **AWS IAM** | Created IAM user, enabled console sign-in, and attached AWS managed permission policies. |
| **Object Storage** | **Amazon S3** | Verified full object upload permissions (`AmazonS3FullAccess`) using an S3 bucket. |
| **Relational Database** | **Amazon RDS** | Verified database configuration workflow access (`AmazonRDSFullAccess`). |
| **Compute** | **Amazon EC2** | Verified read-only restriction (`AmazonEC2ReadOnlyAccess`) by testing key pair creation denial. |
| **Interface** | **AWS Management Console** | Primary web interface used for IAM administration and user permission testing. |
| **Documentation** | **Markdown & Mermaid** | Structured technical documentation and access-control workflow diagrams. |

---

## Project Architecture

The diagram below illustrates the end-to-end administrative provisioning and permission evaluation flow implemented in this practical. See [diagrams/architecture.md](./diagrams/architecture.md) for full architectural notes.

```mermaid
flowchart TD
    A["Administrator"] --> B["AWS IAM Console"]
    B --> C["Create IAM User (Akku)"]
    C --> D["Attach AWS Managed Policies"]
    D --> E["IAM User Console Login"]
    E --> F{"Permission Verification"}
    F -->|"Action Permitted by Policy"| G["Access Allowed (e.g., S3 Upload, RDS Setup)"]
    F -->|"No Matching Allow Statement"| H["Access Denied (e.g., EC2 CreateKeyPair)"]
```

---

## Repository Structure

```text
AWS-IAM-User-Management/
│
├── README.md                                    # Main project overview and quick guide
├── LICENSE                                      # MIT License
├── .gitignore                                   # Security rules excluding keys, .pem, and secrets
│
├── documentation/
│   ├── project-overview.md                      # Introduction, scope, and expected outcomes
│   ├── implementation-steps.md                  # Step-by-step console implementation guide
│   ├── iam-concepts.md                          # Core IAM concepts (Users, Roles, Policies, MFA)
│   ├── testing-and-validation.md                # Confirmed test outcomes & policy reference guide
│   └── conclusion-and-future-scope.md           # Summary, skills gained, and next steps
│
├── screenshots/
│   └── README.md                                # Screenshot placeholders & redaction checklist
│
└── diagrams/
    └── architecture.md                          # Detailed Mermaid architecture diagram
```

### Quick Documentation Links

| Document | Contents |
| :--- | :--- |
| [Project Overview](./documentation/project-overview.md) | Introduction to AWS IAM, problem statement, objectives, scope, and expected outcomes. |
| [Implementation Steps](./documentation/implementation-steps.md) | Step-by-step console login, IAM user creation, policy assignment, and IAM sign-in guide. |
| [IAM Concepts](./documentation/iam-concepts.md) | Detailed breakdown of Users, Groups, Roles, Policies, Permissions, AuthN/AuthZ, Least Privilege, and MFA. |
| [Testing and Validation](./documentation/testing-and-validation.md) | Confirmed S3, RDS, and EC2 lab outcomes plus a reference `AmazonS3ReadOnlyAccess` test table. |
| [Conclusion and Future Scope](./documentation/conclusion-and-future-scope.md) | Project conclusion, acquired cloud skills, and next-step enhancements. |
| [Architecture Diagram](./diagrams/architecture.md) | Full Mermaid flowchart and policy evaluation breakdown. |
| [Screenshots Guide](./screenshots/README.md) | Placeholder mapping and mandatory AWS Account ID redaction checklist. |

---

## Implementation Overview

This practical was completed directly in the **AWS Management Console** without external automation scripts or third-party tools:

1. **Account Security Check:** Reviewed the IAM Dashboard to confirm root account security baselines (Root MFA enabled and no active root access keys).
2. **User Provisioning:** Created an IAM user named `Akku` with console password authentication enabled.
3. **Direct Policy Attachment:** Attached four AWS managed policies directly to the user:
   - `AmazonEC2ReadOnlyAccess`
   - `AmazonRDSFullAccess`
   - `AmazonS3FullAccess`
   - `IAMUserChangePassword`
4. **Multi-Service Validation:** Signed in via the account-specific IAM sign-in URL as `Akku` and tested actions across Amazon S3, Amazon RDS, and Amazon EC2.

For detailed step-by-step instructions, refer to [documentation/implementation-steps.md](./documentation/implementation-steps.md).

---

## IAM User Creation Workflow

```mermaid
flowchart LR
    S1["1. Sign in to AWS Console"] --> S2["2. Open IAM Dashboard"]
    S2 --> S3["3. Create User & Enable Console Access"]
    S3 --> S4["4. Attach Managed Policies"]
    S4 --> S5["5. Review Summary & Sign-in URL"]
    S5 --> S6["6. Authenticate as IAM User"]
```

---

## Permission Verification

After authenticating as IAM user `Akku`, operations were tested across three AWS services to observe how IAM evaluates attached policies:

| AWS Service | Attached Managed Policy | Tested Operation | Expected Result | Confirmed Result |
| :--- | :--- | :--- | :--- | :--- |
| **Amazon S3** | `AmazonS3FullAccess` | Upload image files to bucket `zeal-bucket-1234` | Allowed | **Allowed** — 2 JPEG files uploaded (`Upload succeeded`) |
| **Amazon RDS** | `AmazonRDSFullAccess` | Access Aurora/RDS *Create database* configuration | Allowed | **Allowed** — Database creation interface and credential settings accessible |
| **Amazon EC2** | `AmazonEC2ReadOnlyAccess` | Create a new EC2 SSH key pair (`ec2:CreateKeyPair`) | Denied | **Denied** — Explicit authorization error returned by AWS |

> [!NOTE]
> Complete validation details, along with an additional reference example demonstrating `AmazonS3ReadOnlyAccess` behavior, are documented in [documentation/testing-and-validation.md](./documentation/testing-and-validation.md).

---

## Screenshots

> [!IMPORTANT]
> Before adding your screenshots to the [`screenshots/`](./screenshots/README.md) directory, **redact your 12-digit AWS Account ID** from the top-right navigation bar, browser URL bar, sign-in URLs, user ARNs, and error messages. Follow the instructions in [screenshots/README.md](./screenshots/README.md).

| Step | Placeholder File Path | Description |
| :--- | :--- | :--- |
| **1. IAM Dashboard** | `screenshots/01-iam-dashboard.png` | IAM Dashboard showing root MFA active, no root access keys, and account resource counts. |
| **2. IAM User & Policies** | `screenshots/02-iam-user-permissions.png` | IAM user `Akku` summary page displaying the 4 directly attached AWS managed policies. |
| **3. S3 Upload Allowed** | `screenshots/03-s3-upload-allowed.png` | Successful upload of 2 files to Amazon S3 bucket `zeal-bucket-1234` as IAM user `Akku`. |
| **4. RDS Access Allowed** | `screenshots/04-rds-create-db-access.png` | Amazon RDS *Create database* configuration screen accessed as IAM user `Akku`. |
| **5. EC2 Write Denied** | `screenshots/05-ec2-keypair-denied.png` | Authorization error blocking `ec2:CreateKeyPair` due to `AmazonEC2ReadOnlyAccess`. |

<!-- Uncomment the image links below once redacted screenshots are saved in the screenshots/ folder:
### 1. IAM Dashboard Overview
![IAM Dashboard](./screenshots/01-iam-dashboard.png)

### 2. IAM User Summary and Attached Policies
![IAM User Permissions](./screenshots/02-iam-user-permissions.png)

### 3. Permitted Action — Amazon S3 Object Upload
![S3 Upload Allowed](./screenshots/03-s3-upload-allowed.png)

### 4. Permitted Action — Amazon RDS Database Configuration Access
![RDS Access Allowed](./screenshots/04-rds-create-db-access.png)

### 5. Denied Action — Amazon EC2 Create Key Pair Blocked
![EC2 CreateKeyPair Denied](./screenshots/05-ec2-keypair-denied.png)
-->

---

## Security Warning

> [!CAUTION]
> **Strict Cloud Credential & Repository Hygiene Rules**
> - **Never upload AWS passwords:** Console sign-in passwords and downloaded `credentials.csv` files must never be stored in a Git repository.
> - **Never commit Access Keys or Secret Access Keys:** Programmatic keys (`AKIA...` and secret keys) can be scraped by automated bots within seconds of a public push, leading to account compromise and unexpected billing.
> - **Never upload private `.pem` or `.ppk` files:** SSH key pairs grant direct server access and are excluded via [`.gitignore`](./.gitignore).
> - **Always redact sensitive account metadata:** Blur or mask your 12-digit AWS Account ID, custom sign-in URLs, internal IP addresses, and full ARNs in all screenshots before committing.

---

## Learning Outcomes

- Gained hands-on familiarity with the **AWS IAM Dashboard** and root account security best practices.
- Learned the difference between **authentication** (signing in as an IAM user) and **authorization** (evaluating attached JSON policies per API action).
- Observed **implicit deny** in action when attempting a write operation (`ec2:CreateKeyPair`) under a read-only policy (`AmazonEC2ReadOnlyAccess`).
- Understood why direct user policy attachment works for quick learning labs, while **IAM User Groups** and **least-privilege custom policies** are preferred in production environments.
- Practiced secure technical documentation by isolating credentials and redacting account identifiers.

---

## Future Enhancements

The items below were **not** part of this beginner practical and represent planned next steps for advancing this lab:

- **Enable MFA for IAM Users:** Configure virtual MFA on IAM user `Akku` (currently `Enabled without MFA`).
- **Adopt IAM User Groups:** Transition from direct policy attachment to role-based IAM Groups (e.g., `Developers`, `StorageAdmins`, `ReadOnlyAuditors`).
- **Author Custom Least-Privilege Policies:** Replace broad policies such as `AmazonS3FullAccess` and `AmazonRDSFullAccess` with custom JSON policies scoped to specific bucket ARNs and required actions.
- **Automated Permission Auditing:** Use **AWS IAM Access Analyzer** and **IAM Policy Simulator** to systematically audit unused permissions.
- **Infrastructure as Code (IaC):** Provision IAM groups and policies reproducibly using AWS CloudFormation or Terraform.

Full details are available in [documentation/conclusion-and-future-scope.md](./documentation/conclusion-and-future-scope.md).

---

## Author

- **Name:** [Your Name]
- **GitHub:** [@your-github-username](https://github.com/your-github-username)
- **LinkedIn:** [Your LinkedIn Profile](https://linkedin.com/in/your-profile)

---

## License

This project documentation is licensed under the [MIT License](./LICENSE).
