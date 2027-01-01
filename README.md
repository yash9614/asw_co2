# AWS Certified Cloud Practitioner (CLF-C02) Study Repository

**Production-ready, industry-standard study materials for the AWS Certified Cloud Practitioner exam (CLF-C02).**

Amalgamated and refined from high-quality open-source notes, the official AWS exam guide, and analyzed practice question sets. Optimized for clarity, exam relevance, and practical value for Data Science / ML / AI / Data Analytics aspirants. Complements the companion repo for **AWS Certified AI Practitioner (AIF-C01)**.

## Exam Overview

| Item | Details |
|------|---------|
| Exam Code | CLF-C02 |
| Questions | 65 (50 scored + 15 unscored) |
| Duration | 90 minutes |
| Passing Score | 700 / 1000 (no penalty for guessing) |
| Cost | ~$100 USD |
| Domains | 4 |

### Domain Weights (Study Priority)

| Priority | Domain | Weight | Official Tasks |
|----------|--------|--------|----------------|
| 1 | Cloud Technology and Services | 34% | 3.1 – 3.8 |
| 2 | Security and Compliance | 30% | 2.1 – 2.4 |
| 3 | Cloud Concepts | 24% | 1.1 – 1.4 |
| 4 | Billing, Pricing, and Support | 12% | 4.1 – 4.3 |

**Focus first on Domains 3 and 2** — together they account for 64% of the scored content.

## Start Here

| I want to... | Open |
|--------------|------|
| Follow a structured study plan and see services by domain | [Study guide and service mind maps](study-guide.md) |
| Quickly review a domain | [Domain notes](#repository-structure) |
| Understand a service in more depth | [Service deep dives](#service-deep-dives) |
| Practice with scenario questions | [80 scenario questions](practice-questions-scenarios.md) |
| Try AWS safely at low cost | [Hands-on lab checklist](hands-on-labs.md) |

## Recommended Study Path (2–4 Weeks)

1. **Days 1–5**: Domain 3 (services catalog) — largest domain. Build service → use-case mapping. Review `comparisons.md` and `mind-map.md`.
2. **Days 6–9**: Domain 2 (security) — Shared Responsibility Model is tested constantly.
3. **Days 10–12**: Domain 1 (concepts) + Domain 4 (billing).
4. **Final days**: Cheatsheet + `high-yield-from-practice.md` review, practice questions, weak-area drills, hands-on projects.

For a longer schedule, see the [four-week study plan](study-guide.md#four-week-study-plan).

## Service Deep Dives

| Topic | Notes |
|-------|-------|
| Cloud concepts, Well-Architected, CAF, migration | [deep-dives/cloud-concepts-and-migration.md](deep-dives/cloud-concepts-and-migration.md) |
| Shared responsibility, IAM, security services | [deep-dives/security-and-iam.md](deep-dives/security-and-iam.md) |
| S3, EBS, EFS, FSx, Storage Gateway, Snow Family | [deep-dives/storage.md](deep-dives/storage.md) |
| EC2 purchasing options, serverless, containers | [deep-dives/compute-and-serverless.md](deep-dives/compute-and-serverless.md) |
| Global infrastructure, VPC, security groups, NACLs | [deep-dives/networking-and-global-infrastructure.md](deep-dives/networking-and-global-infrastructure.md) |
| Databases, monitoring, AI/ML, other services | [deep-dives/databases-monitoring-and-ai.md](deep-dives/databases-monitoring-and-ai.md) |
| Billing, pricing, support plans | [deep-dives/billing-and-support.md](deep-dives/billing-and-support.md) |

Current naming and retired services are tracked in [Changes and naming to know](study-guide.md#changes-and-naming-to-know).

## Repository Structure

```
├── README.md
├── domains/
│   ├── 01-cloud-concepts.md
│   ├── 02-security-and-compliance.md
│   ├── 03-cloud-technology-and-services.md
│   └── 04-billing-pricing-and-support.md
├── study-guide.md                      # Study plan, domain-wise service mind maps, naming changes
├── deep-dives/                         # Detailed service notes linked from each domain
├── hands-on-labs.md                    # Free Tier labs with cost-safety and cleanup checks
├── practice-questions-scenarios.md     # 80 original scenario questions with collapsible answers
├── mind-map.md                        # Visual overview (Mermaid)
├── comparisons.md                      # High-yield tables (SG vs NACL, S3 classes, EC2 pricing, etc.)
├── high-yield-from-practice.md         # Recurring themes & traps from practice sets
├── must-know-concepts.md               # Lambda, S3, CLI, Billing, MCP Server + expanded high-yield
├── cheatsheet.md
├── practice-questions.md
├── projects-for-ml-ai-aspirants.md
├── overlaps-with-aif-c01.md
├── interview-and-industry.md
├── resources.md
└── LICENSE
```

## Key Principles for Success

- Master **service purpose and use-case matching** (the core of Domain 3).
- Know the **Shared Responsibility Model** cold (shifts by service type: EC2 vs RDS vs Lambda/S3).
- Understand **global infrastructure** (Regions, AZs, Edge Locations) and data residency.
- Differentiate pricing models (especially EC2 On-Demand / Reserved / Spot / Savings Plans).
- **For DS/ML/AI/DA aspirants**: Prioritize **S3** (data lakes), **Lambda** (event-driven processing), Athena, Glue, Redshift, SageMaker, Bedrock, and related services. See `must-know-concepts.md` for focused coverage.

## Practice Questions

The `practice-questions.md` file contains cleaned, high-yield questions extracted and analyzed from the 8 practice sets (set-1.pdf – set-8.pdf) in the shared Google Drive folder. Approximately 245 questions were present across the sets. Pair with `high-yield-from-practice.md` for recurring themes and trap answers.

[practice-questions-scenarios.md](practice-questions-scenarios.md) adds 80 original questions across all four domains. For additional external drills, see [kananinirav's practice exams](https://github.com/kananinirav/AWS-Certified-Cloud-Practitioner-Notes/tree/master/practice-exam).

## Related Repository

- Companion notes for **AWS Certified AI Practitioner (AIF-C01)**: [yash9614/asw_co1](https://github.com/yash9614/asw_co1)

## Acknowledgements

- [kananinirav/AWS-Certified-Cloud-Practitioner-Notes](https://github.com/kananinirav/AWS-Certified-Cloud-Practitioner-Notes) (MIT License, Copyright (c) 2022 kananinirav): used as a topic reference to identify areas for deeper coverage. The deep dives, study guide, and scenario questions added from that review were written independently for this repository; its practice exam questions were not reproduced.
- The other source repositories listed in [resources.md](resources.md#source-repositories-inspiration).
- Official [AWS CLF-C02 exam guide](https://docs.aws.amazon.com/aws-certification/latest/cloud-practitioner-02/cloud-practitioner-02.html) and AWS documentation, used to verify service behavior and current names.

## Disclaimer

Educational materials only. Always cross-check with the official AWS exam guide and documentation. Not affiliated with Amazon Web Services. Practice questions are not official AWS exam content.

**Official Exam Guide**: [AWS CLF-C02 Exam Guide](https://docs.aws.amazon.com/aws-certification/latest/cloud-practitioner-02/cloud-practitioner-02.html)

Last polished: December 2026
