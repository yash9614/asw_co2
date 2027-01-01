# CLF-C02 Study Guide and Service Mind Maps

Checked against the official exam guide on January 1, 2027 (exam guide version 1.3, published October 29, 2026).

## Who the exam is for

The exam targets people with up to six months of experience with AWS, in any job role. It tests understanding of what AWS services do and when to use them. Coding, designing architectures, troubleshooting, implementation, and performance testing are out of scope, so learn to recognize use cases rather than memorize configuration steps.

## Exam format

- 90 minutes, 65 questions: 50 scored and 15 unidentified unscored questions.
- Multiple choice (one correct answer out of four) and multiple response (choose two or more from five or more options).
- Scaled score from 100 to 1,000; passing score is 700. The score is compensatory, so you do not need to pass each domain separately.
- No penalty for wrong answers: answer every question.

## Domains and tasks

| Domain | Weight | Tasks | Deep dives |
|--------|--------|-------|------------|
| [1. Cloud Concepts](domains/01-cloud-concepts.md) | 24% | 1.1 cloud benefits; 1.2 design principles; 1.3 migration; 1.4 cloud economics | [Concepts and migration](deep-dives/cloud-concepts-and-migration.md) |
| [2. Security and Compliance](domains/02-security-and-compliance.md) | 30% | 2.1 shared responsibility; 2.2 security, governance, compliance; 2.3 access management; 2.4 security resources | [Security and IAM](deep-dives/security-and-iam.md) |
| [3. Cloud Technology and Services](domains/03-cloud-technology-and-services.md) | 34% | 3.1 deploying and operating; 3.2 global infrastructure; 3.3 compute; 3.4 databases; 3.5 networking; 3.6 storage; 3.7 AI/ML and analytics; 3.8 other services | [Storage](deep-dives/storage.md), [Compute](deep-dives/compute-and-serverless.md), [Networking](deep-dives/networking-and-global-infrastructure.md), [Databases, monitoring, AI](deep-dives/databases-monitoring-and-ai.md) |
| [4. Billing, Pricing, and Support](domains/04-billing-pricing-and-support.md) | 12% | 4.1 pricing models; 4.2 billing and cost resources; 4.3 technical resources and support | [Billing and support](deep-dives/billing-and-support.md) |

## Mind maps of services by domain

Some services appear in more than one domain. Each is placed here under the domain where it is most often tested.

### Domain 1: Cloud Concepts

```mermaid
mindmap
  root((Domain 1<br/>Cloud Concepts))
    Cloud benefits
      Variable expense
      Economies of scale
      Elasticity and agility
    Well-Architected
      Operational Excellence
      Security
      Reliability
      Performance Efficiency
      Cost Optimization
      Sustainability
    Cloud adoption
      AWS CAF
      Professional Services
      AWS Partners
    Migration
      Application Discovery Service
      Migration Evaluator
      Migration Hub
      Application Migration Service
      DMS and SCT
      DataSync
    Economics
      TCO
      Rightsizing
      License Manager
```

### Domain 2: Security and Compliance

```mermaid
mindmap
  root((Domain 2<br/>Security))
    Identity
      IAM
      AWS STS
      IAM Identity Center
      Amazon Cognito
      Directory Service
    Data protection
      AWS KMS
      AWS CloudHSM
      Certificate Manager
      Secrets Manager
    Threat detection
      GuardDuty
      Inspector
      Macie
      Detective
      Security Hub
    Network protection
      Shield
      WAF
      Firewall Manager
      Security groups
      Network ACLs
    Governance and compliance
      Artifact
      Organizations SCPs
      Control Tower
      CloudTrail
      AWS Config
```

### Domain 3: Cloud Technology and Services

```mermaid
mindmap
  root((Domain 3<br/>Technology))
    Compute
      EC2
      Auto Scaling and ELB
      Lambda
      ECS EKS ECR
      Fargate
      Elastic Beanstalk
      Lightsail
      Batch
    Storage
      S3 and S3 Glacier
      EBS
      EFS
      FSx
      Storage Gateway
      AWS Backup
    Databases
      RDS and Aurora
      DynamoDB
      ElastiCache
      Redshift
      DocumentDB
      Neptune
    Networking
      VPC
      Route 53
      CloudFront
      Global Accelerator
      Direct Connect
      AWS VPN
      Transit Gateway
    Analytics and AI
      Athena
      Glue
      Kinesis
      EMR
      AWS Quick
      SageMaker AI
      Rekognition Comprehend Textract
      Lex Polly Transcribe Translate
    Integration and management
      SQS SNS EventBridge
      Step Functions
      API Gateway
      CloudFormation
      CloudWatch
      Systems Manager
```

### Domain 4: Billing, Pricing, and Support

```mermaid
mindmap
  root((Domain 4<br/>Billing and Support))
    Pricing
      On-Demand
      Reserved Instances
      Savings Plans
      Spot
      Dedicated options
    Cost planning
      Pricing Calculator
      Free Tier
    Cost tracking
      Budgets
      Cost Explorer
      Cost and Usage Reports
      Cost allocation tags
      Consolidated billing
    Optimization
      Compute Optimizer
      Trusted Advisor
    Support
      Basic
      Business Support+
      Enterprise
      Unified Operations
      Health Dashboard
    Partners
      Marketplace
      Partner Network
```

## Four-week study plan

This extends the shorter path in the [README](README.md#recommended-study-path-24-weeks). Compress or stretch it to fit your schedule.

| Week | Focus | Practice | Done when |
|------|-------|----------|-----------|
| 1 | Domain 3: global infrastructure, compute, storage, databases | [Labs](hands-on-labs.md) 0–4 | You can choose a storage, compute, or database service from a one-line requirement |
| 2 | Domain 3: networking, serverless, analytics, AI/ML; Domain 2: shared responsibility and IAM | Labs 5–9; Domain 2 questions | You can explain who patches what for EC2, RDS, Fargate, and Lambda |
| 3 | Domain 2: security services and auditing; Domain 1; Domain 4 | Remaining labs; Domains 1 and 4 questions | You can distinguish CloudTrail, CloudWatch, and Config, and every cost tool |
| 4 | Mixed review and timed practice | [Scenario question bank](practice-questions-scenarios.md), [original practice questions](practice-questions.md), official practice sets | You score consistently well and can explain why each wrong option is wrong |

## Answering scenario questions

1. Identify the main constraint: least cost, least operational overhead, high availability, security, or compliance.
2. Eliminate services that operate at the wrong layer or solve a different problem.
3. Prefer managed services when the question asks to reduce operational work.
4. For multiple-response questions, check exactly how many answers to select.
5. Watch for absolute words and for answer choices that move data across Regions when data residency matters.

## Readiness checklist

- [ ] Describe the six Well-Architected pillars and the six CAF perspectives.
- [ ] Match each migration scenario to a strategy and a migration service.
- [ ] Divide responsibilities between AWS and the customer for different service types.
- [ ] Choose between IAM users, groups, roles, Identity Center, and Cognito.
- [ ] Choose S3 storage classes and explain versioning, lifecycle, replication, and encryption.
- [ ] Compare security groups and network ACLs.
- [ ] Select an EC2 purchasing option and the right cost management tool.
- [ ] Name the current AWS Support plans.
- [ ] Complete and clean up the [hands-on labs](hands-on-labs.md).

## Changes and naming to know

| Topic | Current state as of January 2027 | Older material may say |
|-------|----------------------------------|------------------------|
| Domain weights | Cloud Concepts 24%, Security and Compliance 30%, Cloud Technology and Services 34%, Billing, Pricing, and Support 12% | Same weights; no change |
| AWS Support | Basic, Business Support+, Enterprise Support, Unified Operations | Developer, Business, Enterprise On-Ramp (discontinued January 1, 2027, except GovCloud (US)) |
| Free Tier | Credit-based Free plan and Paid plan for new customers, plus always-free offers and trials | Only the legacy 12-month free tier |
| Snow Family | Snowball support ended in commercial Regions after December 31, 2026; not in the in-scope list | Snowcone, Snowball, or Snowmobile as default offline transfer answers |
| Workforce sign-in | AWS IAM Identity Center | AWS Single Sign-On (AWS SSO) |
| Machine learning platform | Amazon SageMaker AI | Amazon SageMaker |
| Business intelligence | AWS Quick and AWS Quick Sight; the exam guide lists **Amazon Quick** | Amazon QuickSight |
| Application streaming | Amazon WorkSpaces Applications; the exam guide still lists **Amazon AppStream 2.0** | Amazon AppStream 2.0 |
| Out-of-scope examples | Amazon FSx for Lustre, Amazon Personalize, AWS Network Firewall, AWS Transfer Family, AWS CodeDeploy, AWS CloudShell | These services treated as exam topics |

Removing a service from the out-of-scope list does not automatically make it in scope. Check the [in-scope](https://docs.aws.amazon.com/aws-certification/latest/cloud-practitioner-02/clf-02-in-scope-services.html) and [out-of-scope](https://docs.aws.amazon.com/aws-certification/latest/cloud-practitioner-02/clf-02-out-of-scope-services.html) lists, and the [exam guide revisions](https://docs.aws.amazon.com/aws-certification/latest/cloud-practitioner-02/clf-02-revisions.html), before your exam.
