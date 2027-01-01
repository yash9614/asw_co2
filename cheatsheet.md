# AWS CLF-C02 Quick Cheatsheet

## Shared Responsibility Model
- **AWS**: Security *of* the cloud (infrastructure, hardware, facilities, managed-service foundations).
- **Customer**: Security *in* the cloud (data, IAM, OS on EC2, applications, encryption configuration).
- Responsibility shifts: EC2 (most customer) → RDS → Lambda/S3 (least customer).

## Global Infrastructure
- Region → multiple AZs → Edge Locations
- Region selection = latency + compliance / data residency + cost

## IAM
- Prefer **Roles** (temporary credentials) over long-term access keys.
- MFA on root and privileged identities.
- Least privilege.
- Root only for specific account-level tasks.

## Networking
- **Security Group**: Instance-level, stateful, allow only.
- **NACL**: Subnet-level, stateless, allow + deny, numbered.

## Compute Pricing (high-yield)
- On-Demand → flexible
- Reserved / Savings Plans → commitment discount
- Spot → cheapest, interruptible (great for ML training)

## Storage Quick Map
- S3 = Object (data lakes, static sites)
- EBS = Block (EC2 volumes)
- EFS = File (shared across EC2)
- Glacier = Archive

## Databases
- RDS / Aurora = Relational
- DynamoDB = NoSQL serverless
- Redshift = Data warehouse

## Security Services
- Shield = DDoS
- WAF = Web app firewall (L7)
- GuardDuty = Threat detection
- Macie = Sensitive data discovery in S3
- Secrets Manager = Store + rotate credentials
- Artifact = Compliance reports

## Support Plans
Basic → Business Support+ → Enterprise Support → Unified Operations  
Designated TAM = Enterprise Support and Unified Operations  
Legacy plans (discontinued January 1, 2027, except GovCloud): Developer, Business, Enterprise On-Ramp

## Data / ML Stack (for aspirants)
**S3 (data lake) → Glue / Athena / Redshift → SageMaker → QuickSight**
