# Domain 3: Cloud Technology and Services (34%)

**Largest domain. Focus on service purpose and use cases.**

## 3.1 Deploying & Operating

- Console, CLI, SDKs, APIs, CloudFormation (IaC).
- Deployment models: Cloud, Hybrid, On-premises.

## 3.2 Global Infrastructure

- **Regions**: Geographic areas with multiple AZs (data residency, latency, compliance).
- **Availability Zones**: Isolated data centers within a Region (high availability).
- **Edge Locations**: CloudFront / Global Accelerator caching points.

**Data sovereignty** = Choose the correct Region.

## 3.3 Compute

| Service | Use Case |
|---------|----------|
| Amazon EC2 | Virtual servers (IaaS) |
| AWS Lambda | Serverless compute (event-driven) |
| Amazon ECS / EKS | Containers |
| AWS Fargate | Serverless containers |
| Elastic Beanstalk | Easy web app deployment |
| Auto Scaling | Automatically adjust capacity |
| Elastic Load Balancing | Distribute traffic |

**EC2 Instance Families**: General purpose, Compute optimized, Memory optimized, Storage optimized, Accelerated computing (GPU — important for ML).

**Purchasing options**: On-Demand, Reserved, Spot (up to 90% discount, interruptible), Savings Plans, Dedicated Hosts.

## 3.4 Storage

| Service | Type | Use Case |
|---------|------|----------|
| Amazon S3 | Object | Data lakes, backups, static websites, ML datasets |
| Amazon EBS | Block | Boot volumes, databases on EC2 |
| Amazon EFS | File | Shared file system for multiple EC2 |
| Amazon FSx | File | Windows / Lustre |
| S3 Glacier | Archive | Long-term, infrequent access |
| AWS Storage Gateway | Hybrid | On-prem to cloud storage |
| AWS Snow Family | Physical | Offline data transfer / edge |

**S3 Storage Classes**: Standard, IA, One Zone-IA, Intelligent-Tiering, Glacier Instant/Flexible/Deep Archive.

## 3.5 Databases

| Service | Type | Use Case |
|---------|------|----------|
| Amazon RDS | Relational | Managed MySQL, PostgreSQL, etc. |
| Amazon Aurora | Relational | High-performance MySQL/PostgreSQL compatible |
| Amazon DynamoDB | NoSQL | Serverless, high-scale key-value |
| Amazon Redshift | Data Warehouse | Analytics / BI |
| Amazon ElastiCache | In-memory | Redis / Memcached caching |
| Amazon DocumentDB | Document | MongoDB-compatible |
| Amazon Neptune | Graph | Graph databases |

## 3.6 Networking

- **VPC**: Isolated network.
- Public vs Private subnets.
- Internet Gateway, NAT Gateway.
- Security Groups vs NACLs.
- Route 53 (DNS), CloudFront (CDN), Direct Connect / VPN (hybrid).

## 3.7 Analytics, AI/ML & Other (High relevance for DS/ML aspirants)

| Service | Purpose |
|---------|---------|
| Amazon Athena | Serverless SQL on S3 |
| AWS Glue | ETL / data catalog |
| Amazon QuickSight | BI dashboards |
| Amazon SageMaker | Build, train, deploy ML models |
| Amazon Rekognition | Image/video analysis |
| Amazon Comprehend | NLP |
| Amazon Textract | Document text extraction |
| Amazon Polly / Transcribe / Translate | Speech & language |
| Amazon Kinesis | Real-time data streaming |
| Amazon EMR | Big data processing (Hadoop/Spark) |

**For Data Science / ML**: S3 as data lake + Athena/Glue/Redshift for analytics + SageMaker for modeling is the standard modern stack.
