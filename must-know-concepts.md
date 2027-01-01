# Must-Know AWS Concepts (Highlighted)

Focused coverage of high-frequency services and tools for the CLF-C02 exam **and** real-world DS / ML / AI / DA work: **Lambda**, **S3**, **AWS CLI**, **Billing**, **AWS MCP Server**, and related concepts.

## 1. Amazon S3 (Simple Storage Service)

**What it is**: Object storage designed for durability, scalability, and low cost. Foundation of almost every data lake and many ML pipelines.

**Key concepts for exam & industry** (full details in the [storage deep dive](deep-dives/storage.md)):
- Buckets (global unique names) and objects (files + metadata).
- Storage classes: Standard, Standard-IA, One Zone-IA, Intelligent-Tiering, Glacier Instant / Flexible / Deep Archive.
- Lifecycle policies (automatically move or expire objects).
- Versioning, encryption (SSE-S3, SSE-KMS, SSE-C), Block Public Access.
- Event notifications (can trigger Lambda).
- Static website hosting.
- Data lake pattern: raw zone → processed zone.

**Exam tip**: S3 is the default answer for durable object storage, data lakes, static content, and backups. See `comparisons.md` for the full storage-class table.

## 2. AWS Lambda

**What it is**: Serverless compute. You upload code; AWS runs it in response to events and scales automatically. You pay only for compute time used.

**Key concepts**:
- Event-driven (S3, API Gateway, EventBridge, SQS, DynamoDB streams, etc.).
- No servers to manage; automatic scaling.
- Execution role (IAM role that Lambda assumes).
- Timeout (up to 15 minutes) and memory configuration.
- Layers for shared code/dependencies.
- Cold starts (especially with larger runtimes or VPC).
- Ideal for light processing, API backends, data transformation, and glue between services.

**Common pattern**: S3 object created → Lambda processes the file → writes results back to S3 or DynamoDB.

**Exam tip**: Choose Lambda when the requirement is “serverless”, “event-driven”, or “no infrastructure to manage”.

## 3. AWS CLI (Command Line Interface)

**What it is**: Unified tool to interact with AWS services from the terminal. Essential for automation, scripting, and day-to-day operations.

**Key concepts for CLF-C02 and practice**:
- Authentication methods: access keys, IAM roles, IAM Identity Center, temporary credentials via STS.
- `aws configure` (or profiles) to set credentials and default Region.
- Output formats: json, text, table, yaml.
- `--query` (JMESPath) for filtering results.
- High-level commands: `aws s3 cp`, `aws s3 sync`, `aws s3 ls`.
- Common commands: `aws sts get-caller-identity`, `aws ec2 describe-instances`, `aws iam list-users`.

**Industry use**: Scripting deployments, inventory, cost checks, and integration with CI/CD pipelines.

## 4. Billing, Pricing & Cost Management

**Core tools**:
- **AWS Cost Explorer**: Visualize and analyze costs and usage.
- **AWS Budgets**: Set alerts and budgets (can trigger actions).
- **Cost and Usage Report (CUR)**: Detailed billing data (often queried with Athena).
- **AWS Pricing Calculator**: Estimate costs before deployment.
- **AWS Organizations + Consolidated Billing**: Single bill across accounts + volume discounts + SCPs.
- **Cost Allocation Tags**: Attribute costs to projects, teams, or environments.
- **AWS Free Tier**: Credit-based plans for new customers (up to 6 months on the Free plan), legacy 12-month offers, Always Free, and Trials. See [current Free Tier details](deep-dives/billing-and-support.md#aws-free-tier).

**Pricing models to know cold**:
- EC2: On-Demand, Reserved Instances, Spot, Savings Plans, Dedicated.
- Data transfer: Inbound free; outbound charged.
- S3: Storage + requests + data transfer out.

**Exam tip**: Spot for interruptible/batch/ML training; Organizations for multi-account cost separation; tags for allocation. See `comparisons.md` for the EC2 pricing table.

## 5. AWS MCP Server (Model Context Protocol)

**What it is** (as of 2026): A managed remote Model Context Protocol (MCP) server that gives AI agents and coding assistants secure, authenticated access to AWS services through a small, fixed set of tools.

**Key points**:
- Part of the AWS Agent Toolkit.
- Allows agents to call AWS APIs (via tools such as `call_aws`) using your existing IAM credentials.
- Supports documentation search and sandboxed script execution.
- Authentication via OAuth or SigV4; full audit via CloudTrail.
- No extra charge for the MCP server itself; you pay for the AWS resources you use.
- Available in select Regions (e.g., us-east-1, eu-central-1) but can call any Region.

**Relevance**: Bridges generative AI assistants (Kiro, Amazon Q, external agents) with AWS operations. Important for modern AI-assisted development workflows.

## 6. Other High-Yield Concepts (Expanded)

| Concept | Why it matters |
|---------|----------------|
| **Shared Responsibility Model** | Constantly tested; boundary shifts by service type |
| **IAM Roles + STS** | Preferred over long-term keys; temporary credentials |
| **Security Groups vs NACLs** | Stateful vs stateless; instance vs subnet |
| **Well-Architected Framework** | Pillars and design principles (reliability, cost, ops excellence) |
| **CAF perspectives** | Business, People, Governance, Platform, Security, Operations |
| **CloudFormation** | Infrastructure as Code |
| **CloudTrail** | API activity logging (audit) |
| **CloudWatch** | Metrics, logs, alarms |
| **Auto Scaling** | Automatically adjust capacity |
| **Elastic Load Balancing** | Distribute traffic |
| **Athena** | Serverless SQL on S3 |
| **Glue** | ETL and data catalog |
| **SageMaker** | Build, train, deploy ML models |
| **Bedrock** | Serverless foundation models via API |
| **VPC endpoints** | Private access to S3 and other services without Internet Gateway |
| **Organizations + SCPs** | Multi-account guardrails and consolidated billing |

## Recommended Hands-on Practice

1. Create an S3 bucket, upload a file, set a lifecycle rule.
2. Write a simple Lambda triggered by an S3 event.
3. Use the AWS CLI to list buckets, describe instances, and check identity (`sts get-caller-identity`).
4. Set a Budget alert and explore Cost Explorer.
5. (Optional) Connect an MCP-compatible client to the AWS MCP Server and run a simple AWS query through an agent.

For a complete sequence with cost-safety and cleanup steps, use the [hands-on lab checklist](hands-on-labs.md).

These concepts appear repeatedly on the CLF-C02 exam and form the foundation of almost every production data and AI workload on AWS. Pair with `high-yield-from-practice.md` and `comparisons.md` for maximum retention.
