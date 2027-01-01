# Deep Dive: Cloud Concepts, Well-Architected, CAF, and Migration

Summary notes: [Domain 1: Cloud Concepts](../domains/01-cloud-concepts.md).

## Cloud service and deployment models

| Model | What AWS (or the provider) supplies | AWS example |
|-------|-------------------------------------|-------------|
| IaaS | Virtual machines, networks, and storage that you configure | Amazon EC2 |
| PaaS | A platform that runs your application or database | Elastic Beanstalk, Amazon RDS |
| SaaS | Finished software delivered to end users | Amazon Connect, products from AWS Marketplace |

- **Cloud**: everything runs in AWS.
- **Hybrid**: AWS resources connect to infrastructure outside AWS, for example an on-premises data center linked by AWS VPN or Direct Connect.
- **On-premises (private cloud)**: resources run in the customer's own facilities, sometimes with virtualization and resource management tools.
- Characteristics of cloud computing: on-demand self-service, broad network access, shared resource pools, rapid elasticity, and measured usage.

## Well-Architected Framework: six pillars

| Pillar | Main question | Design practices | Example in practice |
|--------|---------------|------------------|---------------------|
| Operational Excellence | Can we run and improve the workload reliably? | Perform operations as code, make small reversible changes, refine procedures, learn from operational failures | Deploy with CloudFormation; run regular post-incident reviews |
| Security | Are data, systems, and assets protected? | Strong identity, traceability, security at every layer, automate security, protect data, keep people away from data where possible | IAM least privilege, MFA, KMS encryption, CloudTrail |
| Reliability | Does the workload keep working and recover? | Automatically recover, test recovery, scale horizontally, stop guessing capacity, automate changes | Multi-AZ RDS, Auto Scaling across AZs, backups |
| Performance Efficiency | Are we using the right resources efficiently? | Use advanced managed technologies, go global, use serverless, experiment, choose solutions based on workload | Pick GPU instances for training; cache with ElastiCache |
| Cost Optimization | Are we avoiding unnecessary spending? | Adopt a consumption model, measure overall efficiency, stop paying for racking data centers, analyze spend, use managed services | Spot for batch jobs, S3 lifecycle rules, rightsizing |
| Sustainability | Is environmental impact minimized? | Maximize utilization, reduce downstream impact, use managed services, remove unneeded resources | Delete unused EBS volumes; use Graviton processors; scale dev environments to zero outside working hours |

**AWS Well-Architected Tool** runs a review of a workload against these pillars, records risks, and tracks improvements over time. Lenses extend the framework to specific areas such as machine learning.

General cloud design guidance: stop guessing capacity, test at production scale, automate with architecture experiments, consider evolutionary architectures, drive architectures using data, and improve through game days (simulated failures).

**Exam tip**: One action can serve several pillars; answer based on the stated goal. "Recover automatically from an AZ failure" points to Reliability, "reduce environmental impact" to Sustainability, and "make frequent, small, reversible changes" to Operational Excellence.

## AWS Cloud Adoption Framework (CAF)

AWS CAF guides the **organization-wide** move to the cloud. Well-Architected reviews **individual workloads**.

| Group | Perspective | Focus |
|-------|-------------|-------|
| Business capabilities | Business | Investments align with business results; accelerate transformation |
| Business capabilities | People | Culture, skills, and organizational change |
| Business capabilities | Governance | Manage cloud initiatives and benefits while controlling risk |
| Technical capabilities | Platform | Build and modernize scalable, hybrid architectures |
| Technical capabilities | Security | Confidentiality, integrity, and availability of data and workloads |
| Technical capabilities | Operations | Run, monitor, and support cloud services |

CAF transformation domains (the business outcomes named in the exam guide) include reducing business risk, improving environmental, social, and governance (ESG) performance, increasing revenue, and increasing operational efficiency.

CAF phases: **Envision → Align → Launch → Scale**.

## Migration strategies

| Strategy | Meaning | Example |
|----------|---------|---------|
| Rehost | Move as-is ("lift and shift") | Copy a virtual machine to EC2 with AWS Application Migration Service |
| Relocate | Move at the hypervisor or platform level | Move a VMware environment without rewriting apps |
| Replatform | Make limited optimizations | Move a self-managed MySQL server to Amazon RDS |
| Repurchase | Replace with a different product, usually SaaS | Switch an on-premises CRM to a hosted CRM |
| Refactor / re-architect | Redesign for cloud-native features | Break a monolith into Lambda and DynamoDB services |
| Retire | Shut down what is no longer needed | Decommission an unused reporting server |
| Retain | Keep in place for now | Leave a recently upgraded system on-premises |

The seven strategies above add **relocate** to the six strategies listed in the Domain 1 summary.

## Migration and transfer services

| Need | Service |
|------|---------|
| Inventory on-premises servers and their dependencies | AWS Application Discovery Service |
| Estimate the business case and savings before moving | Migration Evaluator |
| Track progress of migrations across tools | AWS Migration Hub |
| Minimal-downtime lift-and-shift of servers | AWS Application Migration Service (AWS MGN) |
| Move a database while the source stays online | AWS Database Migration Service (AWS DMS) |
| Convert schema and code between different database engines | AWS Schema Conversion Tool (AWS SCT) |
| Automate online file and object transfers | AWS DataSync |
| Replicate servers for fast recovery after a disaster | AWS Elastic Disaster Recovery |
| Expert help from AWS itself | AWS Professional Services |
| Expert help from third parties | AWS Partners (system integrators, independent software vendors) |

**Exam tip**: Same database engine (MySQL to MySQL) → DMS alone is usually enough. Different engine (Oracle to PostgreSQL) → SCT converts the schema, and DMS moves the data. Continuous replication for disaster recovery → Elastic Disaster Recovery.

## Cloud economics and licensing

- On-premises fixed costs include hardware, facilities, power, cooling, maintenance, and staff. Migration turns much of this into variable cost.
- **Total cost of ownership (TCO)** should include labor saved by managed services, not just infrastructure prices.
- **License included**: the AWS price already covers the software license (for example, Windows or SQL Server on some EC2 and RDS options).
- **Bring Your Own License (BYOL)**: reuse existing licenses. Dedicated Hosts are often chosen when the license is tied to physical sockets or cores. **AWS License Manager** tracks license usage.
- **Rightsizing**: match capacity to measured usage. **AWS Compute Optimizer** analyzes utilization and recommends instance types and configurations.
- Automation reduces repetitive labor and human error, which lowers operating cost.

**Official sources**: [Well-Architected Framework](https://aws.amazon.com/architecture/well-architected/) · [AWS CAF](https://aws.amazon.com/cloud-adoption-framework/) · [AWS migration services](https://aws.amazon.com/cloud-migration/)
