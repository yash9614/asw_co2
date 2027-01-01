# Domain 1: Cloud Concepts (24%)

**Official Tasks**: 1.1 – 1.4

## Task 1.1: Define the benefits of the AWS Cloud

| Benefit | What it means | Exam signal |
|---------|---------------|-------------|
| Trade CapEx for OpEx | Pay for what you use instead of large upfront purchases | No big capital investment |
| Massive economies of scale | AWS buys at scale → lower unit costs | Lower price than building yourself |
| Stop guessing capacity | Scale up/down in minutes | Eliminate over/under-provisioning |
| Increase speed and agility | Resources available in minutes | Faster experimentation and time-to-market |
| Stop spending on data centers | Focus on business differentiation | No racking, power, cooling |
| Go global in minutes | Deploy in multiple Regions easily | Low latency + compliance options |

**Elasticity** (automatic short-term match to demand) vs **Scalability** (ability to grow over time) vs **Agility** (speed of change).

## Task 1.2: Identify design principles of the AWS Cloud

**AWS Well-Architected Framework — 6 Pillars**:

1. Operational Excellence — Operations as code, continuous improvement
2. Security — Protect data, systems, assets
3. Reliability — Recover from failures, meet demand
4. Performance Efficiency — Use resources efficiently
5. Cost Optimization — Avoid unnecessary spend
6. Sustainability — Minimize environmental impact

Core design principles:
- Design for failure
- Decouple components (vs monolithic)
- Implement elasticity
- Think parallel
- Automate everything (IaC)

## Task 1.3: Understand the benefits of and strategies for migration to the AWS Cloud

**AWS Cloud Adoption Framework (CAF)** perspectives: Business, People, Governance, Platform, Security, Operations.

**6 Rs of migration**:
- Rehost (lift-and-shift)
- Replatform (lift-and-reshape)
- Repurchase (move to SaaS)
- Refactor / Re-architect
- Retire
- Retain (keep on-prem for now)

## Task 1.4: Understand concepts of cloud economics

- Total Cost of Ownership (TCO) comparison
- Right-sizing
- Managed services reduce operational labor
- Reserved Instances / Savings Plans for steady workloads
- Spot for interruptible / batch / ML training

**Exam tip**: Questions often contrast traditional IT constraints with cloud benefits.

**Go deeper**: [Cloud concepts, Well-Architected, CAF, and migration](../deep-dives/cloud-concepts-and-migration.md) · [Domain 1 practice questions](../practice-questions-scenarios.md#domain-1-cloud-concepts)
