# Deep Dive: Databases, Monitoring, AI/ML, and Other Services

Summary notes: [Domain 3](../domains/03-cloud-technology-and-services.md).

## Databases

| Service | Data model | Remember |
|---------|------------|----------|
| **Amazon RDS** | Relational | Managed PostgreSQL, MySQL, MariaDB, Oracle, SQL Server, and Db2 |
| **Amazon Aurora** | Relational | AWS-built, compatible with MySQL and PostgreSQL; storage spans three AZs. Aurora Serverless adjusts capacity automatically |
| **Amazon DynamoDB** | Key-value and document | Serverless, single-digit millisecond performance. On-demand capacity charges per request; provisioned capacity suits predictable traffic |
| **Amazon ElastiCache** | In-memory | Caches frequent query results or sessions to reduce database load; supports Valkey, Redis OSS, and Memcached |
| **Amazon Redshift** | Columnar data warehouse | Complex analytical queries over large datasets (OLAP); Redshift Serverless is available |
| **Amazon DocumentDB** | Document | MongoDB-compatible |
| **Amazon Neptune** | Graph | Relationships such as social networks, fraud detection, and recommendations |
| Database on **EC2** | Any | Full control of OS and database software, with full responsibility for patching, backups, and availability |

DynamoDB features: **DAX** is an in-memory cache built for DynamoDB; **global tables** provide multi-Region, multi-active replication; **DynamoDB Streams** capture item changes; **TTL** deletes expired items.

### RDS availability and scaling

| Feature | Purpose | How it works |
|---------|---------|--------------|
| **Multi-AZ DB instance** | High availability | Synchronous standby in another AZ; automatic failover. The classic standby does not serve reads |
| **Multi-AZ DB cluster** | High availability plus some read capacity | Two readable standby instances |
| **Read replica** | Scale read traffic | Asynchronous copy; can be in another Region; can be promoted to a standalone database |
| **Automated backups / snapshots** | Restore data | Automated backups allow point-in-time recovery within the retention period; manual snapshots remain until deleted |

Aurora Global Database replicates across Regions for low-latency global reads and disaster recovery.

**Exam tip**: OLTP (many small transactions) → RDS, Aurora, or DynamoDB. OLAP (reporting and aggregations) → Redshift. Failover → Multi-AZ. More read capacity → read replicas.

### Analytics

| Need | Service |
|------|---------|
| Run serverless SQL directly on files in S3 | Amazon Athena (billed by data scanned; columnar formats and compression reduce cost) |
| Discover schemas, maintain a data catalog, run ETL | AWS Glue |
| Process big data with Apache Spark or Hadoop | Amazon EMR |
| Ingest and process streaming data in real time | Amazon Kinesis |
| Build dashboards and business intelligence | AWS Quick Sight, part of **AWS Quick** (formerly Amazon QuickSight) |
| Search, log analytics | Amazon OpenSearch Service |

Kinesis Data Streams stores a stream that custom consumers read; **Amazon Data Firehose** delivers streaming data to destinations such as S3 and Redshift without managing consumers. Kinesis can retain records for multiple consumers, whereas an SQS message is normally processed by one consumer and then deleted.

## Monitoring, auditing, and governance

| Service | Answers the question | Details |
|---------|----------------------|---------|
| **Amazon CloudWatch** | How is my system performing? | Metrics, dashboards, logs, and alarms. Alarms can notify through SNS or trigger Auto Scaling. Basic EC2 monitoring reports at 5-minute intervals; detailed monitoring at 1-minute intervals |
| **AWS CloudTrail** | Who did what, when, and from where? | Records API activity from the console, CLI, SDKs, and services |
| **AWS Config** | What did this resource look like, how did it change, and is it compliant? | Records configuration history and relationships; Config rules evaluate compliance and can trigger remediation |
| **AWS X-Ray** | Where is a request slow or failing? | Distributed tracing across application components |
| **AWS Health Dashboard** | Is an AWS event affecting my resources? | Service health plus account-specific events; the AWS Health API gives programmatic access |
| **AWS Trusted Advisor** | Am I following best practices? | Recommendations on cost optimization, performance, security, fault tolerance, service limits, and operational excellence |

CloudTrail details:
- **Event history** is enabled by default and retains 90 days of management events per Region.
- Create a **trail** to deliver events to S3 for longer retention, including multi-Region and organization trails.
- **Management events**: control-plane actions, such as creating a bucket or launching an instance.
- **Data events**: high-volume data-plane activity, such as S3 object reads and writes or Lambda invocations. Not logged by default.
- **CloudTrail Insights**: detects unusual API activity rates or error rates.
- Log file integrity validation shows whether delivered log files were changed.

CloudWatch details:
- EC2 basic metrics do not include memory usage inside the guest OS; install the **CloudWatch agent** to collect memory and application logs.
- An alarm has three states: OK, ALARM, and INSUFFICIENT_DATA.

Governance:
- **AWS Organizations**: group accounts into organizational units (OUs), apply SCPs, and use consolidated billing.
- **AWS Control Tower**: set up and govern a multi-account environment with guardrails.
- **AWS Resource Access Manager (AWS RAM)**: share resources such as subnets and Transit Gateways across accounts.
- **Service Quotas**: view and request increases to service limits.

**Exam tip**: "Who terminated the instance?" → CloudTrail. "Alert when CPU exceeds 80%" → CloudWatch. "Which security groups allowed public SSH last Tuesday, and are they compliant now?" → Config.

## AI and ML services

| Input → desired result | Service |
|------------------------|---------|
| Images or video → objects, faces, text, moderation | Amazon Rekognition |
| Text → entities, sentiment, key phrases, language | Amazon Comprehend |
| Scanned documents → printed or handwritten text, forms, tables | Amazon Textract |
| Speech → text | Amazon Transcribe |
| Text → natural-sounding speech | Amazon Polly |
| Text → another language | Amazon Translate |
| Build a chatbot or voice assistant | Amazon Lex |
| Build, train, tune, and deploy your own models | **Amazon SageMaker AI** (formerly Amazon SageMaker) |
| Use existing foundation models through an API | Amazon Bedrock |
| Generative AI assistant for work or AWS tasks | Amazon Q |
| Contact center in the cloud | Amazon Connect (not an ML service itself; integrates with Lex) |

The three levels to distinguish: **ready-made AI services** (call an API, no ML expertise needed), **foundation model platforms** (Bedrock), and **custom ML platforms** (SageMaker AI). You can also run your own frameworks on EC2 for maximum control.

Amazon Personalize (recommendations) and Amazon Fraud Detector are listed as **out of scope**; they may still appear in older practice material.

## Other in-scope service categories

| Category | Service | Purpose |
|----------|---------|---------|
| Business applications | Amazon Connect | Cloud contact center |
| Business applications | Amazon SES | Send transactional and marketing email |
| End-user computing | Amazon WorkSpaces | Persistent virtual cloud desktops |
| End-user computing | Amazon WorkSpaces Applications (formerly Amazon AppStream 2.0) | Stream individual desktop applications to a browser |
| End-user computing | Amazon WorkSpaces Secure Browser | Secure browser access to internal websites and SaaS apps |
| Frontend and mobile | AWS Amplify | Build, deploy, and host web and mobile frontends |
| IoT | AWS IoT Core | Connect devices and route their messages to AWS services |

**Official sources**: [RDS Multi-AZ](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.html) · [CloudTrail event history](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/view-cloudtrail-events.html) · [AWS Config](https://docs.aws.amazon.com/config/latest/developerguide/WhatIsConfig.html) · [In-scope services](https://docs.aws.amazon.com/aws-certification/latest/cloud-practitioner-02/clf-02-in-scope-services.html)
