# High-Yield Themes from Practice Sets

Recurring patterns and trap answers extracted from the analyzed practice question sets (~245 questions across 8 PDFs). Focus on these for maximum score impact.

## Most Frequently Tested Themes

1. **Shared Responsibility Model** — Almost every set has at least one question. Know the exact boundary for EC2, S3, RDS, Lambda, and DynamoDB.
2. **IAM least privilege + roles** — Temporary credentials, cross-account roles, MFA, Access Analyzer.
3. **S3 storage classes + lifecycle** — Intelligent-Tiering vs Standard-IA, Glacier variants, versioning, encryption choices (SSE-S3 vs SSE-KMS).
4. **EC2 pricing** — Spot for interruptible/batch/ML, Reserved vs Savings Plans, right-sizing based on utilization.
5. **Security Groups vs NACLs** — Stateful vs stateless, allow-only vs allow/deny.
6. **Global infrastructure** — Region selection for data residency/compliance, multi-AZ for HA, Edge Locations for CloudFront.
7. **Cost tools** — Budgets alerts, Cost Explorer, Organizations + consolidated billing, tags for allocation.
8. **Well-Architected pillars** — Especially Reliability (auto recovery, multi-AZ), Cost Optimization (right-sizing, Spot), Operational Excellence (as code, monitoring).
9. **Service selection** — “Which service?” questions dominate Domain 3 (Lambda vs EC2, Athena vs Redshift, Kendra vs OpenSearch, etc.).
10. **Support plans & Enterprise features** — IEM, Technical Account Manager, Concierge.

## Common Trap Answers

- Choosing Cross-Region Replication when the requirement is data residency (wrong — it copies outside).
- Using Security Groups for subnet-level control or NACLs for instance-level.
- Picking Reserved Instances when the workload is unpredictable (On-Demand or Spot is better).
- Selecting a managed database when the scenario requires full OS control (EC2 + self-managed).
- Confusing CloudTrail (API logging) with CloudWatch (metrics/logs) or Config (configuration tracking).
- Assuming all Free Tier is 12 months (some services are Always Free, and new customers now receive a credit-based Free plan).
- Relying on older material for support plans or Snow devices; see [Changes and naming to know](study-guide.md#changes-and-naming-to-know).

## Recommended Focus Order (from practice volume)

1. Domain 2 Security (Shared Responsibility + IAM + security services)
2. Domain 3 Technology (service-to-use-case, especially S3, EC2 pricing, Lambda, networking)
3. Domain 4 Billing (pricing models + cost tools)
4. Domain 1 Concepts (Well-Architected + CAF + benefits)

Use this alongside `practice-questions.md` and the domain notes. Re-attempt questions that map to these themes until the distinctions are automatic.
