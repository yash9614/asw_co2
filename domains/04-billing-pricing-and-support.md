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
| AWS Free Tier | New customers: credit-based Free plan for up to 6 months or a Paid plan with credits. Legacy accounts: 12-month free offers. Always Free and Trials also exist |

## Task 4.3: Identify AWS technical resources and AWS Support options

| Support Plan | Key characteristics |
|--------------|---------------------|
| Basic | Free. Account and billing support, documentation, AWS re:Post, core Trusted Advisor checks |
| AWS Business Support+ | 24/7 phone, web, and chat support; contextual AI assistance; full Trusted Advisor checks; Support API |
| Enterprise Support | Designated Technical Account Manager (TAM), faster critical response, proactive guidance |
| Unified Operations | Mission-critical workloads; designated TAM and Domain Specialist Engineers, continuous proactive support |

Developer Support, Business Support, and Enterprise On-Ramp were discontinued on January 1, 2027, except in AWS GovCloud (US). Older practice questions may still mention them. See [AWS Support plans](https://docs.aws.amazon.com/awssupport/latest/user/aws-support-plans.html).

**AWS Trusted Advisor**: Automated best-practice checks (cost, security, performance, fault tolerance, service limits). More checks available on higher support plans.

**Exam tips**:
- Spot is the answer for maximum discount on interruptible workloads.
- Consolidated Billing is a feature of AWS Organizations.
- A designated TAM is included with Enterprise Support and Unified Operations.
- Always tag resources for cost allocation.

**Go deeper**: [Billing, pricing, and support](../deep-dives/billing-and-support.md) · [EC2 purchasing options](../deep-dives/compute-and-serverless.md#purchasing-options) · [Domain 4 practice questions](../practice-questions-scenarios.md#domain-4-billing-pricing-and-support)
