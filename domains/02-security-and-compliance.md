# Domain 2: Security and Compliance (30%)

**Highest-weighted domain after Technology. Master this.**

## 2.1 Shared Responsibility Model

| Responsibility | AWS | Customer |
|----------------|-----|----------|
| Physical security of data centers | Yes | No |
| Hardware / networking infrastructure | Yes | No |
| Hypervisor | Yes | No |
| Operating system (EC2) | No | Yes |
| Application / data | No | Yes |
| IAM configuration | No | Yes |
| Encryption (client-side) | Shared | Shared |
| Network traffic protection | Shared | Shared |

**Shifts by service**:
- **EC2**: Customer manages OS, patches, security groups, data.
- **RDS**: AWS manages OS and DB software; customer manages data and access.
- **Lambda / S3**: Even less customer responsibility for infrastructure.

## 2.2 Security, Governance & Compliance Concepts

- **AWS Artifact**: On-demand access to compliance reports (SOC, PCI, ISO, etc.).
- Encryption: In transit (TLS/SSL) and at rest (KMS, S3 SSE, etc.).
- Least privilege principle.
- CloudTrail (API logging), Config (configuration tracking), CloudWatch (metrics/logs).

## 2.3 Access Management

**IAM components**:
- Users, Groups, Roles, Policies.
- Roles preferred for services and cross-account access (temporary credentials via STS).
- MFA strongly recommended (especially for root).
- Root user: Only for specific account-level tasks (close account, change root email, etc.).

**IAM Identity Center** (formerly SSO): Centralized access across accounts and applications.

## 2.4 Security Services (Know the purpose of each)

| Service | Purpose |
|---------|---------|
| AWS Shield | DDoS protection (Standard free, Advanced paid) |
| AWS WAF | Web application firewall (Layer 7) |
| Amazon GuardDuty | Threat detection |
| Amazon Inspector | Vulnerability assessment (EC2, containers, Lambda) |
| AWS Security Hub | Centralized security findings |
| Amazon Macie | Sensitive data discovery in S3 |
| AWS Secrets Manager | Store & rotate secrets |
| AWS KMS | Key management |
| AWS Config | Track configuration changes |
| Amazon CloudTrail | API activity logging |

**Key Exam Tip**: Security Groups = instance-level, stateful firewall. NACLs = subnet-level, stateless.
