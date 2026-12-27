# Domain 1: Cloud Concepts (24%)

## 1.1 Benefits of the AWS Cloud

| Benefit | Description | Example |
|---------|-------------|---------|
| Trade CapEx for OpEx | Pay only for what you use | No large upfront server purchases |
| Massive economies of scale | AWS buys at volume → lower prices for you | Lower unit cost than on-prem |
| Stop guessing capacity | Scale up/down in minutes | Auto Scaling |
| Increase speed & agility | Provision resources in minutes | Spin up environments for experiments |
| Stop spending on data centers | Focus on business, not infrastructure | No racking, power, cooling |
| Go global in minutes | Deploy in multiple Regions easily | Low-latency for global users |

**Elasticity** vs **Scalability**:
- Elasticity: Automatic, short-term scaling to match demand.
- Scalability: Ability to grow over time (vertical or horizontal).

## 1.2 Design Principles — AWS Well-Architected Framework

Six pillars:

1. **Operational Excellence** — Run and monitor systems, continuous improvement.
2. **Security** — Protect data, systems, and assets.
3. **Reliability** — Recover from failures, meet demand.
4. **Performance Efficiency** — Use computing resources efficiently.
5. **Cost Optimization** — Avoid unnecessary costs.
6. **Sustainability** — Minimize environmental impact.

Key design principles:
- Design for failure
- Decouple components
- Implement elasticity
- Think parallel
- Automate (Infrastructure as Code)

## 1.3 Migration to AWS

**AWS Cloud Adoption Framework (CAF)** perspectives:
- Business, People, Governance, Platform, Security, Operations.

Common migration strategies (6 Rs):
- Rehost (lift-and-shift)
- Replatform
- Repurchase
- Refactor
- Retire
- Retain

## 1.4 Cloud Economics

- Total Cost of Ownership (TCO): Compare on-prem vs cloud.
- Right-sizing: Match instance size to workload.
- Managed services reduce operational overhead.
- Reserved Instances / Savings Plans for predictable workloads.

**Key Takeaway**: Cloud lets you focus on differentiating your business instead of managing infrastructure.
