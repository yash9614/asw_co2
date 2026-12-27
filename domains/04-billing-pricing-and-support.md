# Domain 4: Billing, Pricing, and Support (12%)

## 4.1 Pricing Models

**EC2**:
- **On-Demand**: Pay per second/hour. Flexible, no commitment.
- **Reserved Instances**: 1 or 3 year commitment. Significant discount.
- **Spot Instances**: Spare capacity, up to 90% off. Can be interrupted.
- **Savings Plans**: Flexible commitment (compute or EC2-specific).
- **Dedicated Hosts/Instances**: Physical isolation / compliance.

**Storage**: Pay for storage used + requests + data transfer out.

**Data Transfer**: Inbound free; outbound charged (varies by service/Region).

## 4.2 Billing & Cost Management Tools

| Tool | Purpose |
|------|---------|
| AWS Cost Explorer | Visualize and analyze costs |
| AWS Budgets | Set alerts and budgets |
| Cost and Usage Report | Detailed billing data |
| AWS Pricing Calculator | Estimate costs |
| AWS Organizations + Consolidated Billing | Single bill for multiple accounts |
| Resource Tags | Allocate costs by project/team |

**AWS Free Tier**: 12-month, Always Free, and Trials.

## 4.3 Support Plans

| Plan | Key Features |
|------|--------------|
| Basic | Free. Documentation, forums, Trusted Advisor (limited) |
| Developer | Email support during business hours |
| Business | 24/7 phone + chat, faster response |
| Enterprise On-Ramp | Business + TAM access (limited) |
| Enterprise | 24/7 phone, Technical Account Manager (TAM), fastest response, Concierge |

**Trusted Advisor**: Best-practice checks (cost optimization, security, performance, fault tolerance, service limits). Full checks on Business+ plans.

## Key Tips

- Always tag resources for cost allocation.
- Use Spot for fault-tolerant / batch workloads (great for ML training).
- Review Trusted Advisor regularly.
- Consolidated Billing via Organizations helps with volume discounts.
