# AWS Certified Cloud Practitioner (CLF-C02) Study Repository

**Production-ready, industry-standard study materials for the AWS Certified Cloud Practitioner exam (CLF-C02).**

Amalgamated and refined from high-quality open-source notes and the official AWS exam guide. Optimized for clarity, exam relevance, and practical value for Data Science / ML / AI / Data Analytics aspirants.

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

## Recommended Study Path (2–4 Weeks)

1. **Days 1–5**: Domain 3 (services catalog) — largest domain. Build service → use-case mapping.
2. **Days 6–9**: Domain 2 (security) — Shared Responsibility Model is tested constantly.
3. **Days 10–12**: Domain 1 (concepts) + Domain 4 (billing).
4. **Final days**: Cheatsheet review, practice questions, weak-area drills, hands-on projects.

## Repository Structure

```
├── README.md
├── domains/
│   ├── 01-cloud-concepts.md          # Tasks 1.1–1.4
│   ├── 02-security-and-compliance.md  # Tasks 2.1–2.4
│   ├── 03-cloud-technology-and-services.md  # Tasks 3.1–3.8
│   └── 04-billing-pricing-and-support.md    # Tasks 4.1–4.3
├── cheatsheet.md
├── practice-questions.md
├── projects-for-ml-ai-aspirants.md
├── resources.md
└── LICENSE
```

## Key Principles for Success

- Master **service purpose and use-case matching** (the core of Domain 3).
- Know the **Shared Responsibility Model** cold (shifts by service type: EC2 vs RDS vs Lambda/S3).
- Understand **global infrastructure** (Regions, AZs, Edge Locations) and data residency.
- Differentiate pricing models (especially EC2 On-Demand / Reserved / Spot / Savings Plans).
- **For DS/ML/AI/DA aspirants**: Prioritize S3 (data lakes), Athena, Glue, Redshift, SageMaker, Kinesis, QuickSight, and related analytics/AI services under Task 3.7.

## Disclaimer

Educational materials only. Always cross-check with the official AWS exam guide and documentation. Not affiliated with Amazon Web Services.

**Official Exam Guide**: [AWS CLF-C02 Exam Guide](https://docs.aws.amazon.com/aws-certification/latest/cloud-practitioner-02/cloud-practitioner-02.html)

Last polished: December 2026
