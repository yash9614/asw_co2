# AWS CLF-C02 Quick Cheatsheet

## Shared Responsibility Model
- **AWS**: Security *of* the cloud (infrastructure, hardware, facilities).
- **Customer**: Security *in* the cloud (data, IAM, OS on EC2, applications).

## Global Infrastructure
- Region → Multiple AZs → Edge Locations
- Choose Region for compliance, latency, cost.

## IAM
- Prefer **Roles** over long-term credentials.
- MFA on root and privileged users.
- Least privilege.

## Networking
- Security Group: Instance-level, stateful, allow only.
- NACL: Subnet-level, stateless, allow + deny.

## Compute Pricing
- On-Demand: Flexible
- Reserved / Savings Plans: Discount for commitment
- Spot: Cheapest, interruptible

## Storage Quick Guide
- S3: Object (data lakes, static sites)
- EBS: Block (EC2 volumes)
- EFS: File (shared across EC2)
- Glacier: Archive

## Databases
- RDS / Aurora: Relational
- DynamoDB: NoSQL serverless
- Redshift: Data warehouse

## Security Services
- Shield = DDoS
- WAF = Web app firewall
- GuardDuty = Threat detection
- Macie = Sensitive data in S3
- Secrets Manager = Rotate credentials
- Artifact = Compliance reports

## Support
- Basic (free) → Developer → Business → Enterprise
- TAM only on Enterprise

## ML / Data Stack (for aspirants)
S3 → Glue / Athena → SageMaker / Redshift → QuickSight
