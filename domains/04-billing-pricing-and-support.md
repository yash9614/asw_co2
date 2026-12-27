# Domain 4: Billing, Pricing, and Support (12%)

**Official Tasks**: 4.1 – 4.3

## Task 4.1: Compare AWS pricing models

**EC2 / Compute**:
- **On-Demand**: Pay per second/hour. No commitment. Maximum flexibility.
- **Reserved Instances**: 1- or 3-year commitment. Significant discount. Various payment options.
- **Spot Instances**: Spare capacity. Up to ~90% discount. Can be interrupted (ideal for fault-tolerant, batch, or ML training workloads).
- **Savings Plans**: Flexible commitment (Compute Savings Plans or EC2 Instance Savings Plans).
- **Dedicated Hosts / Instances**: Physical isolation for compliance or licensing.

**Storage & data transfer**:
- Pay for storage used + requests + data transfer **out** of AWS (inbound is free).
- S3 pricing varies by storage class and retrieval frequency.

## Task 4.2: Understand resources for billing, budget, and cost management

| Tool | Purpose |
|------|---------|
| AWS Cost Explorer | Visualize and analyze cost and usage |
| AWS Budgets | Set custom budgets and receive alerts |
| Cost and Usage Report (CUR) | Detailed billing data for analysis |
| AWS Pricing Calculator | Estimate costs before deployment |
| AWS Organizations + Consolidated Billing | Single bill across accounts; volume discounts |
| Cost Allocation Tags | Attribute costs to projects, teams, or environments |
| AWS Free Tier | 12-month free, Always Free, and Trials |

## Task 4.3: Identify AWS technical resources and AWS Support options

| Support Plan | Key characteristics |
|--------------|---------------------|
| Basic | Free. Documentation, forums, limited Trusted Advisor |
| Developer | Email support (business hours) |
| Business | 24/7 phone + chat, faster response times |
| Enterprise On-Ramp | Business features + limited TAM access |
| Enterprise | 24/7 phone, dedicated Technical Account Manager (TAM), fastest response, Concierge, full Trusted Advisor |

**AWS Trusted Advisor**: Automated best-practice checks (cost, security, performance, fault tolerance, service limits). More checks available on higher support plans.

**Exam tips**:
- Spot is the answer for maximum discount on interruptible workloads.
- Consolidated Billing is a feature of AWS Organizations.
- TAM is only available on Enterprise (and limited on Enterprise On-Ramp).
- Always tag resources for cost allocation.
