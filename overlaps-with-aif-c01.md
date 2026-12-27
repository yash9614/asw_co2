# Overlaps Between CLF-C02 and AIF-C01

This repository covers the **AWS Certified Cloud Practitioner (CLF-C02)**. The companion repository [asw_co1](https://github.com/yash9614/asw_co1) covers the **AWS Certified AI Practitioner (AIF-C01)**.

## Shared / Overlapping Topics

| Topic | CLF-C02 Depth | AIF-C01 Depth | Notes |
|-------|---------------|---------------|-------|
| **Amazon SageMaker** | High-level purpose (build/train/deploy ML models) under Task 3.7 | Deep: Studio, Data Wrangler, Feature Store, Clarify, Model Monitor, Pipelines, JumpStart, Canvas, inference options | CLF expects "use SageMaker for custom ML"; AIF expects tool-level distinctions |
| **AI Services** (Rekognition, Comprehend, Textract, Polly, Transcribe, Translate, Lex, Personalize, Forecast, Kendra) | Service-to-use-case mapping under Task 3.7 | Detailed capabilities, custom options, and exam keywords | Same services appear; AIF goes deeper on limitations and advanced features |
| **Security & Compliance** | Shared Responsibility Model, IAM, Artifact, GuardDuty, etc. (Domain 2) | Securing AI systems, governance tools, responsible AI (Domains 4 & 5) | Foundation is identical; AIF adds AI-specific governance |
| **Global Infrastructure** | Regions, AZs, Edge Locations (Task 3.2) | Appears in context of data residency for AI workloads | Same concepts |
| **S3, Athena, Glue, Redshift, QuickSight** | Core data/analytics services | Used as data sources and for ML pipelines | CLF covers purpose; AIF assumes them as building blocks |
| **IAM, Roles, Least Privilege** | Core of Domain 2 | Required for securing AI services and SageMaker | Identical principles |
| **Amazon Bedrock** | Mentioned under AI/ML services (Task 3.7) | Core of generative AI (Domain 2 & 3): foundation models, Guardrails, Knowledge Bases, Agents | CLF = "serverless foundation models via API"; AIF = deep generative AI platform |
| **Amazon Q** | Emerging / light mention | Covered in generative AI notes (Q Developer, Q Business) | Evolving; see below |

## Key Distinctions for Cross-Exam Study

- **CLF-C02** tests breadth: "Which service solves this business/IT problem?"
- **AIF-C01** tests AI/ML depth: "Which tool or technique within the AI stack?" plus responsible AI and generative AI patterns (RAG, prompt engineering, fine-tuning).

**Recommended path**: Complete CLF-C02 first (foundational cloud knowledge), then AIF-C01 (specialized AI knowledge). Many CLF concepts transfer directly.

## Amazon Q and Kiro (Current as of late 2026)

- **Amazon Q Developer**: Generative AI coding assistant (code completion, chat, security scanning). IDE plugins and paid subscriptions are winding down; end of support for IDE plugins is April 30, 2027. Console and documentation experiences continue.
- **Kiro**: AWS's agentic, spec-driven development environment (IDE + CLI). Positioned as the successor for coding assistance. Built on Amazon Bedrock. Emphasizes structured specifications (requirements → design → tasks) before code generation.

For CLF-C02, know that generative AI assistants and platforms exist; for AIF-C01, deeper knowledge of Bedrock and related tools is expected.
