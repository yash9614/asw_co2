# Domain 2: Security and Compliance (30%)

**Official Tasks**: 2.1 – 2.4  
**Heavily tested. Master the Shared Responsibility Model.**

## Task 2.1: Understand the AWS shared responsibility model

```mermaid
flowchart TB
    subgraph AWS["AWS Responsibility (of the cloud)"]
        A1[Physical security]
        A2[Hardware / Hypervisor]
        A3[Managed service infrastructure]
        A4[Global network]
    end
    subgraph Customer["Customer Responsibility (in the cloud)"]
        C1[Data]
        C2[IAM configuration]
        C3[OS & application config<br>on EC2]
        C4[Encryption choices]
        C5[Security Groups / NACLs]
    end
    AWS --- Shared[Shared Responsibility Model]
    Customer --- Shared
```

| Responsibility | AWS (of the cloud) | Customer (in the cloud) |
|----------------|--------------------|-------------------------|
| Physical security, hardware, hypervisor | Yes | No |
| Managed service infrastructure (e.g., RDS OS/DB engine) | Yes | No |
| Operating system (EC2) | No | Yes |
| Application code & data | No | Yes |
| IAM configuration & policies | No | Yes |
| Network traffic protection (Security Groups, NACLs) | Shared | Shared |
| Encryption configuration | Shared | Shared |

**Shifts by service type**:
- **EC2**: Customer owns OS patching, security groups, data, applications.
- **RDS**: AWS owns OS and DB software; customer owns data, access, schema.
- **Lambda / S3 / DynamoDB**: Minimal infrastructure responsibility for customer.

## Task 2.2: Understand AWS Cloud security, governance, and compliance concepts

- **AWS Artifact**: Download compliance reports (SOC, PCI-DSS, ISO, etc.).
- Encryption in transit (TLS) and at rest (KMS, S3 SSE, etc.).
- Least privilege.
- Auditing: CloudTrail (API calls), Config (configuration history), CloudWatch (metrics/logs).

## Task 2.3: Identify AWS access management capabilities

**IAM core components**:
- Users, Groups, Roles, Policies.
- Prefer **Roles** (temporary credentials via STS) over long-term access keys.
- MFA (especially for root and privileged users).
- **Root user**: Limited to specific tasks only (close account, change root email, remove locked resource policies, etc.). Enable MFA and do not use for daily work.
- **IAM Identity Center** (formerly SSO): Centralized access across accounts and applications.

## Task 2.4: Identify components and resources for security

| Service | Primary purpose |
|---------|-----------------|
| AWS Shield | DDoS protection (Standard free; Advanced paid) |
| AWS WAF | Layer 7 web application firewall |
| Amazon GuardDuty | Intelligent threat detection |
| Amazon Inspector | Vulnerability assessment |
| AWS Security Hub | Centralized security findings |
| Amazon Macie | Discover sensitive data in S3 |
| AWS Secrets Manager | Store and automatically rotate secrets |
| AWS KMS | Key management |
| AWS Config | Track and evaluate configuration changes |
| Amazon CloudTrail | Log API activity |

**Common exam distinctions**:
- Security Groups: instance-level, stateful, allow rules only.
- Network ACLs: subnet-level, stateless, allow + deny, numbered rules.

```mermaid
flowchart LR
    Internet --> NACL[Network ACL<br>Subnet level<br>Stateless]
    NACL --> SG[Security Group<br>Instance level<br>Stateful]
    SG --> EC2[EC2 Instance]
```

**Exam tip**: Almost every security question tests either the Shared Responsibility Model or "which service does X".

**Go deeper**: [Shared responsibility, IAM, and security](../deep-dives/security-and-iam.md) · [Security groups vs network ACLs](../deep-dives/networking-and-global-infrastructure.md#security-groups-vs-network-acls) · [Domain 2 practice questions](../practice-questions-scenarios.md#domain-2-security-and-compliance)
