# Interview Questions, Industrial Concepts & Must-Know AWS Topics

Focused on concepts that appear in both certification exams **and** real-world interviews / industry work, with special attention to **SageMaker**, **Bedrock**, **Kiro**, and **Amazon Q**. Tailored for DS / ML / AI / DA aspirants.

## Must-Know Core AWS Concepts (Industrial)

| Concept | Why it matters in industry | CLF-C02 relevance |
|---------|----------------------------|-------------------|
| Shared Responsibility Model | Determines who owns security, compliance, and operations for any workload | Domain 2 (heavily tested) |
| Regions & Availability Zones | Data residency, latency, high availability, disaster recovery | Task 3.2 |
| IAM Roles + Least Privilege | Secure access without long-lived credentials; foundation of every production system | Domain 2 |
| S3 as Data Lake | Standard pattern for analytics and ML (raw → processed zones) | Tasks 3.6 & 3.7 |
| Serverless (Lambda, Fargate) | Cost-efficient, scalable event-driven architectures | Compute section |
| Spot Instances | Major cost lever for training and batch jobs | Pricing + compute |
| Cost Allocation Tags + Budgets | Chargeback, FinOps, avoiding surprise bills | Domain 4 |
| CloudTrail + Config + CloudWatch | Auditing, compliance, and operational visibility | Security & governance |

## SageMaker — Must Know

**What it is**: Fully managed platform for the end-to-end ML lifecycle (prepare data, train, tune, deploy, monitor).

**When to use**:
- You need to train or fine-tune a custom model on your own data.
- You want full control over the training environment, algorithms, or serving infrastructure.
- Classical ML (tabular, forecasting, computer vision) or deep customization of foundation models.

**Key industrial concepts**:
- Data Wrangler / Feature Store for production feature management
- Model Registry + Pipelines for MLOps and reproducibility
- Clarify for bias and explainability (regulatory / responsible AI)
- Model Monitor for drift detection in production
- JumpStart for quick starts with foundation models or algorithms
- Inference options: real-time endpoints, serverless, asynchronous, batch transform

**CLF-C02 level**: "SageMaker is the service for building, training, and deploying machine learning models."

## Amazon Bedrock — Must Know

**What it is**: Fully managed, serverless platform to build generative AI applications using foundation models (Claude, Llama, Titan, Mistral, etc.) via API.

**When to use**:
- You want to call foundation models without managing infrastructure.
- Building chatbots, RAG applications, agents, summarization, or content generation.
- Need Guardrails, Knowledge Bases, or Agents with minimal ops overhead.

**Key industrial concepts**:
- Serverless, pay-per-token pricing
- Model choice without rewriting application code
- Knowledge Bases for RAG
- Agents for tool-using workflows
- Guardrails for safety and content filtering
- Data stays within AWS boundary

**CLF-C02 level**: Appears under AI/ML services — "serverless access to foundation models."

## Bedrock vs SageMaker — Decision Guide (Industry Standard)

| Need | Prefer |
|------|--------|
| Call existing foundation models via API, serverless, minimal ops | **Bedrock** |
| Train or heavily customize a model on your own data | **SageMaker** |
| RAG, agents, or generative AI features in an application | **Bedrock** (usually) |
| Classical ML, tabular data, full MLOps control | **SageMaker** |
| Cost-optimized high-volume inference with hardware control | Often **SageMaker** |
| Fastest time-to-production for GenAI features | **Bedrock** |

Many production systems use both: Bedrock for generative features and SageMaker for custom predictive models.

## Amazon Q and Kiro — Current Landscape (Late 2026)

- **Amazon Q Developer**: AI coding assistant powered by Bedrock. Provides code completion, chat, security scanning, and AWS guidance. IDE plugins are being phased out (end of support April 30, 2027); console and documentation experiences continue.
- **Kiro**: AWS's agentic, spec-driven IDE and CLI (successor direction for coding assistance). Turns prompts into structured specifications (requirements, design, tasks) then into code, tests, and docs. Built on Bedrock. Emphasizes engineering rigor over pure "vibe coding."

**Industrial relevance**: These tools accelerate development and reduce toil. For interviews, understand the difference between using a ready assistant (Q/Kiro) versus building your own generative AI application (Bedrock) versus training custom models (SageMaker).

## Sample Interview Questions

1. **Explain the Shared Responsibility Model and how it changes between EC2, RDS, and Lambda.**
2. **When would you choose Spot Instances for an ML training job? What are the risks?**
3. **Describe a modern data lake architecture on AWS. Which services would you use and why?**
4. **What is the difference between Amazon SageMaker and Amazon Bedrock? Give a use case for each.**
5. **How would you implement least-privilege access for a data science team that needs to train models and query data in S3?**
6. **A company must keep customer data within a specific country. How does AWS support this?**
7. **What tools would you use to detect model drift and bias in a production ML system?**
8. **Explain the difference between Security Groups and Network ACLs.**
9. **How do AWS Organizations and Consolidated Billing help with cost management?**
10. **You need to build a chatbot that answers questions from internal documents. Which AWS services would you consider and why?**

## Industrial Patterns Worth Knowing

- **Data Lakehouse**: S3 + Glue Catalog + Athena / Redshift + SageMaker
- **Event-driven ML**: S3 event → Lambda → SageMaker endpoint or Bedrock
- **RAG on AWS**: S3/documents → Bedrock Knowledge Bases (or custom with OpenSearch + Bedrock)
- **Cost-aware ML**: Spot training, serverless inference where possible, tagging, Budgets alerts
- **Governance**: Model Cards, Clarify, CloudTrail, Config, IAM Identity Center

These topics bridge certification knowledge and real-world data/ML engineering work.
