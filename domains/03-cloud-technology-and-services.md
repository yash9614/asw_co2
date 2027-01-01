# Domain 3: Cloud Technology and Services (34%)

**Official Tasks**: 3.1 – 3.8  
**Largest domain. Focus on "which service for which use case".**

## Task 3.1: Define methods of deploying and operating in the AWS Cloud

- Access methods: Management Console, **CLI**, SDKs, APIs.
- Infrastructure as Code: AWS CloudFormation.
- Deployment models: Cloud, Hybrid, On-premises.

**AWS CLI** is the primary tool for scripting, automation, and day-to-day operations. See `must-know-concepts.md` for key commands and patterns.

## Task 3.2: Define the AWS global infrastructure

```mermaid
flowchart TB
    Region[Region<br>Geographic area] --> AZ1[Availability Zone 1]
    Region --> AZ2[Availability Zone 2]
    Region --> AZ3[Availability Zone 3]
    Region --> Edge[Edge Locations<br>CloudFront / Global Accelerator]
```

- **Region**: Geographic area containing multiple Availability Zones. Choose for latency, compliance, cost, data residency.
- **Availability Zone (AZ)**: Isolated data centers within a Region. Use multiple AZs for high availability.
- **Edge Locations**: Points of presence for CloudFront and Global Accelerator.

## Task 3.3: Identify AWS compute services

| Service | Type / Use Case |
|---------|-----------------|
| Amazon EC2 | Virtual servers (IaaS) |
| **AWS Lambda** | **Serverless, event-driven compute** |
| Amazon ECS / EKS | Containers |
| AWS Fargate | Serverless containers |
| AWS Elastic Beanstalk | Easy web application deployment |
| Auto Scaling | Automatically adjust capacity |
| Elastic Load Balancing (ELB) | Distribute traffic |

**EC2 purchasing options**: On-Demand, Reserved Instances, Spot (up to ~90% discount, interruptible — excellent for ML training), Savings Plans, Dedicated Hosts/Instances.

**Instance families** (know high-level purpose): General purpose, Compute optimized, Memory optimized, Storage optimized, Accelerated computing (GPU — key for ML).

**Lambda highlights**: Pay only for compute time, automatic scaling, event sources (S3, API Gateway, EventBridge, etc.), execution role for permissions.

```mermaid
flowchart LR
    S3[S3 Object Created] -->|Event| Lambda[Lambda Function]
    Lambda -->|Process| Result[Write to S3 / DynamoDB]
```

## Task 3.4: Identify AWS database services

| Service | Type | Typical use case |
|---------|------|------------------|
| Amazon RDS | Relational | Managed MySQL, PostgreSQL, etc. |
| Amazon Aurora | Relational | High-performance MySQL/PostgreSQL compatible |
| Amazon DynamoDB | NoSQL | Serverless key-value / document at any scale |
| Amazon Redshift | Data warehouse | Analytics / BI |
| Amazon ElastiCache | In-memory | Caching (Redis / Memcached) |
| Amazon DocumentDB | Document | MongoDB-compatible |
| Amazon Neptune | Graph | Graph queries |

## Task 3.5: Identify AWS network services

```mermaid
flowchart TB
    IGW[Internet Gateway] --> Public[Public Subnet]
    Public --> NAT[NAT Gateway]
    NAT --> Private[Private Subnet]
    Private --> VPCEnd[VPC Endpoint<br>e.g. S3]
```

- VPC, public vs private subnets, Internet Gateway, NAT Gateway.
- Security Groups vs Network ACLs.
- Amazon Route 53 (DNS), Amazon CloudFront (CDN).
- AWS Direct Connect / VPN for hybrid connectivity.

## Task 3.6: Identify AWS storage services

| Service | Type | Key use cases |
|---------|------|---------------|
| **Amazon S3** | **Object** | **Data lakes, static websites, backups, ML datasets** |
| Amazon EBS | Block | EC2 boot volumes and persistent storage |
| Amazon EFS | File | Shared file system across multiple EC2 instances |
| Amazon FSx | File | Windows File Server / Lustre |
| S3 Glacier family | Archive | Long-term, infrequent access |
| AWS Storage Gateway | Hybrid | Bridge on-premises to cloud storage |
| AWS Snow Family (legacy) | Physical | Formerly offline bulk data transfer / edge computing; Snowball support ended in commercial Regions after December 31, 2026. See [current alternatives](../deep-dives/storage.md#aws-snow-family-retired-for-most-customers) |

**S3 storage classes**: Standard, Standard-IA, One Zone-IA, Intelligent-Tiering, Glacier Instant Retrieval, Glacier Flexible Retrieval, Glacier Deep Archive.

**S3 is the foundation** of most data lakes and many serverless workflows (events can trigger Lambda).

## Task 3.7: Identify AWS AI/ML services and analytics services

**High relevance for DS / ML / AI / DA aspirants**

| Service | Category | Purpose |
|---------|----------|---------|
| Amazon SageMaker | ML | Build, train, and deploy machine learning models |
| Amazon Rekognition | AI | Image and video analysis |
| Amazon Comprehend | AI | Natural language processing |
| Amazon Textract | AI | Extract text and data from documents |
| Amazon Polly / Transcribe / Translate | AI | Speech synthesis, speech-to-text, translation |
| Amazon Lex | AI | Conversational interfaces |
| Amazon Athena | Analytics | Serverless SQL queries on S3 |
| AWS Glue | Analytics | ETL and data catalog |
| Amazon QuickSight | Analytics | Business intelligence dashboards |
| Amazon Kinesis | Analytics | Real-time data streaming |
| Amazon EMR | Analytics | Big data processing (Hadoop / Spark) |
| Amazon Redshift | Analytics | Cloud data warehouse |

```mermaid
flowchart LR
    S3[S3 Data Lake] --> Glue[Glue / Athena]
    Glue --> Redshift[Redshift]
    S3 --> SageMaker[SageMaker]
    SageMaker --> QuickSight[QuickSight]
    S3 -->|Events| Lambda[Lambda]
```

**Modern data/ML stack pattern**: **S3 data lake** → Glue / Athena / Redshift for analytics → SageMaker for modeling → QuickSight for visualization. Lambda often sits in the middle for event-driven processing.

## Task 3.8: Identify services from other in-scope AWS service categories

| Service | Category | Purpose |
|---------|----------|---------|
| Amazon SQS | Application Integration | Message queuing (decouple components) |
| Amazon SNS | Application Integration | Pub/sub notifications |
| Amazon EventBridge | Application Integration | Event bus |
| AWS Step Functions | Application Integration | Orchestrate workflows |
| AWS CloudFormation | Management & Governance | Infrastructure as Code |
| AWS Organizations | Management & Governance | Multi-account management + SCPs + consolidated billing |
| AWS Trusted Advisor | Management & Governance | Best-practice recommendations |
| Amazon CloudWatch | Management & Governance | Metrics, logs, alarms |
| AWS CloudTrail | Management & Governance | API logging |
| AWS Config | Management & Governance | Configuration tracking |

**Note on emerging tools**: The **AWS MCP Server** (Model Context Protocol) gives AI agents secure access to AWS services. See `must-know-concepts.md` for details. It is increasingly relevant for AI-assisted development but is not a core exam topic for CLF-C02.

**Exam tip**: Most Domain 3 questions are scenario-based — match the requirement (cost, latency, durability, serverless, real-time, etc.) to the correct service.

**Go deeper**:
- [Storage: S3, EBS, EFS, FSx, Storage Gateway, Snow Family](../deep-dives/storage.md)
- [EC2, compute pricing, serverless, and containers](../deep-dives/compute-and-serverless.md)
- [Global infrastructure, VPC, and network security](../deep-dives/networking-and-global-infrastructure.md)
- [Databases, monitoring, AI/ML, and other services](../deep-dives/databases-monitoring-and-ai.md)
- [Domain 3 practice questions](../practice-questions-scenarios.md#domain-3-cloud-technology-and-services)

**Naming note**: The current exam guide calls these services **Amazon SageMaker AI** and **Amazon Quick** (business intelligence, formerly Amazon QuickSight; now branded AWS Quick). See [Changes and naming to know](../study-guide.md#changes-and-naming-to-know).
