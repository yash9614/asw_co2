# CLF-C02 Scenario Practice Question Bank

80 original scenario-based questions, distributed approximately in proportion to the exam domain weights. These are practice questions, not official AWS exam questions.

Try each question before expanding the answer. For a timed run, allow about 90 seconds per question and record the domains you miss.

| Domain | Exam weight | Questions |
|--------|-------------|-----------|
| [1. Cloud Concepts](#domain-1-cloud-concepts) | 24% | 19 |
| [2. Security and Compliance](#domain-2-security-and-compliance) | 30% | 24 |
| [3. Cloud Technology and Services](#domain-3-cloud-technology-and-services) | 34% | 27 |
| [4. Billing, Pricing, and Support](#domain-4-billing-pricing-and-support) | 12% | 10 |

## Domain 1: Cloud Concepts

Review: [Cloud concepts deep dive](deep-dives/cloud-concepts-and-migration.md)

### Question 1

A startup wants to avoid buying servers before it knows whether its product will succeed. Which cloud benefit best matches this goal?

- **A.** Obtaining dedicated hardware at no cost
- **B.** Eliminating all spending on software licenses
- **C.** Exchanging upfront capital expense for variable operating expense
- **D.** Moving every workload to a single Availability Zone

<details>
<summary>Show answer</summary>

**Answer: C**

Cloud services let the startup pay for resources as it uses them instead of making a large initial purchase.

</details>

### Question 2

An online education platform sees heavy traffic only during exam weeks. Its instance count rises during those weeks and falls afterward. What is this behavior called?

- **A.** Data residency
- **B.** Data replication across accounts
- **C.** Rightsizing a license
- **D.** Elasticity

<details>
<summary>Show answer</summary>

**Answer: D**

Elasticity matches capacity to demand over time, releasing resources when demand drops.

</details>

### Question 3

A company wants its operations team to deploy infrastructure through version-controlled templates and to make small changes that are easy to roll back. Which Well-Architected pillar is the primary focus?

- **A.** Sustainability
- **B.** Operational Excellence
- **C.** Cost Optimization
- **D.** Performance Efficiency

<details>
<summary>Show answer</summary>

**Answer: B**

Operational Excellence includes performing operations as code and making frequent, small, reversible changes.

</details>

### Question 4

A retailer deploys its application across three Availability Zones and regularly tests automatic recovery. Which Well-Architected pillar does this mainly address?

- **A.** Reliability
- **B.** Sustainability
- **C.** Cost Optimization
- **D.** Security

<details>
<summary>Show answer</summary>

**Answer: A**

Reliability covers recovering from failures and meeting demand, including testing recovery procedures.

</details>

### Question 5

An organization asks each team to shut down unused development environments to reduce energy consumption in the data centers supporting its workloads. Which pillar is most directly concerned?

- **A.** Security
- **B.** Sustainability
- **C.** Reliability
- **D.** Operational Excellence

<details>
<summary>Show answer</summary>

**Answer: B**

Sustainability focuses on reducing the environmental impact of running cloud workloads.

</details>

### Question 6

A machine learning team tries several instance families, including GPU and AWS Graviton instances, to find which one processes its workload most efficiently. Which pillar is this an example of?

- **A.** Performance Efficiency
- **B.** Security
- **C.** Reliability
- **D.** Operational Excellence

<details>
<summary>Show answer</summary>

**Answer: A**

Performance Efficiency involves experimenting with and selecting resource types suited to the workload.

</details>

### Question 7

Before approving a new production system, an architect wants a guided review that records risks against AWS best practices. Which tool should be used?

- **A.** AWS Artifact
- **B.** AWS Migration Hub
- **C.** Amazon Inspector
- **D.** AWS Well-Architected Tool

<details>
<summary>Show answer</summary>

**Answer: D**

The AWS Well-Architected Tool compares a workload with the framework and records identified risks.

</details>

### Question 8

A bank is planning a company-wide move to AWS. Leadership wants to address staff skills, organizational culture, and changes to roles. Which AWS CAF perspective covers this?

- **A.** Platform
- **B.** People
- **C.** Security
- **D.** Operations

<details>
<summary>Show answer</summary>

**Answer: B**

The People perspective of AWS CAF addresses culture, skills, leadership, and organizational change.

</details>

### Question 9

Which AWS CAF perspective focuses on managing cloud initiatives to maximize business value while minimizing risk, including portfolio and priority management?

- **A.** People
- **B.** Platform
- **C.** Operations
- **D.** Governance

<details>
<summary>Show answer</summary>

**Answer: D**

Governance in AWS CAF orchestrates cloud initiatives, aligns priorities, and manages risk.

</details>

### Question 10

A company moves an application from its own data center to EC2 without changing the application. Which migration strategy is this?

- **A.** Rehost
- **B.** Repurchase
- **C.** Refactor
- **D.** Retire

<details>
<summary>Show answer</summary>

**Answer: A**

Rehosting, or lift and shift, moves the application as it is.

</details>

### Question 11

A business replaces its self-hosted customer relationship system with a third-party software-as-a-service product. Which migration strategy is it using?

- **A.** Replatform
- **B.** Repurchase
- **C.** Retain
- **D.** Relocate

<details>
<summary>Show answer</summary>

**Answer: B**

Repurchasing means moving to a different product, commonly SaaS.

</details>

### Question 12

During a migration assessment, a company finds a reporting server that nobody has used for two years. What strategy should it apply to that server?

- **A.** Retain
- **B.** Rehost
- **C.** Retire
- **D.** Refactor

<details>
<summary>Show answer</summary>

**Answer: C**

Retiring means decommissioning systems that are no longer needed.

</details>

### Question 13

A team needs a list of on-premises servers and information about how those servers communicate before planning a migration. Which AWS service helps?

- **A.** AWS Application Discovery Service
- **B.** AWS DataSync
- **C.** Amazon CloudFront
- **D.** AWS Elastic Disaster Recovery

<details>
<summary>Show answer</summary>

**Answer: A**

Application Discovery Service collects inventory and dependency data from on-premises environments.

</details>

### Question 14

A company wants to move hundreds of on-premises virtual servers to EC2 with minimal changes and minimal downtime. Which service is designed for this?

- **A.** AWS Schema Conversion Tool
- **B.** AWS Application Migration Service
- **C.** AWS Transfer Family
- **D.** Amazon EMR

<details>
<summary>Show answer</summary>

**Answer: B**

AWS Application Migration Service continuously replicates source servers and converts them to run on AWS.

</details>

### Question 15

A company is moving an Oracle database to Amazon Aurora PostgreSQL. The database schemas and stored procedures must be converted. Which tool should the company use?

- **A.** AWS Application Discovery Service
- **B.** Migration Evaluator
- **C.** AWS Schema Conversion Tool
- **D.** AWS Backup

<details>
<summary>Show answer</summary>

**Answer: C**

AWS SCT converts schemas and database code between different engines. AWS DMS can then migrate the data.

</details>

### Question 16

An enterprise already owns software licenses tied to physical CPU cores and wants to reuse them on AWS. Which licensing approach and compute option fit best?

- **A.** Bring Your Own License on Dedicated Hosts
- **B.** License included on AWS Lambda
- **C.** Bring Your Own License on Amazon S3
- **D.** Spot Instances with no license changes needed

<details>
<summary>Show answer</summary>

**Answer: A**

BYOL reuses existing licenses, and Dedicated Hosts provide visibility into physical sockets and cores.

</details>

### Question 17

When comparing the total cost of ownership of an on-premises system with AWS, which costs should be included for the on-premises system? (Select TWO)

- **A.** AWS Lambda invocation charges
- **B.** S3 request charges
- **C.** Physical facilities, power, and cooling
- **D.** CloudFront data transfer charges
- **E.** Staff time spent maintaining hardware

<details>
<summary>Show answer</summary>

**Answer: C, E**

On-premises TCO includes facilities, energy, hardware, and the labor to maintain it. The other options are AWS service charges.

</details>

### Question 18

A company wants recommendations on whether its EC2 instances are larger than necessary, based on observed utilization. Which service provides these recommendations?

- **A.** AWS Artifact
- **B.** Amazon Cognito
- **C.** AWS Compute Optimizer
- **D.** AWS Direct Connect

<details>
<summary>Show answer</summary>

**Answer: C**

AWS Compute Optimizer analyzes utilization metrics and recommends resource configurations.

</details>

### Question 19

A firm wants AWS employees themselves to help plan and carry out a large migration. Which offering should it engage?

- **A.** AWS Marketplace
- **B.** Amazon WorkSpaces
- **C.** AWS re:Post community
- **D.** AWS Professional Services

<details>
<summary>Show answer</summary>

**Answer: D**

AWS Professional Services is AWS's own consulting organization. Partners are third-party companies.

</details>

## Domain 2: Security and Compliance

Review: [Security and IAM deep dive](deep-dives/security-and-iam.md)

### Question 20

A company runs its own database software on an Amazon EC2 instance. Who is responsible for installing security patches on the instance's guest operating system?

- **A.** AWS, in every case
- **B.** The customer
- **C.** The internet service provider
- **D.** AWS, unless the instance is stopped

<details>
<summary>Show answer</summary>

**Answer: B**

On EC2, the customer manages the guest operating system and installed software.

</details>

### Question 21

After moving the same database to Amazon RDS, which task becomes the responsibility of AWS?

- **A.** Patching the underlying operating system of the database host
- **B.** Managing database user accounts
- **C.** Designing the database schema
- **D.** Deciding which applications may access the data

<details>
<summary>Show answer</summary>

**Answer: A**

RDS manages the host OS and offers managed engine patching. Customers still manage data, schemas, and database access.

</details>

### Question 22

Which responsibility always remains with the customer, regardless of whether the workload uses EC2, RDS, or Lambda?

- **A.** Classifying its data and controlling access to it
- **B.** Maintaining physical data center security
- **C.** Replacing failed physical disks
- **D.** Patching the virtualization hypervisor

<details>
<summary>Show answer</summary>

**Answer: A**

Customers always own their data and decide who can access it.

</details>

### Question 23

A developer deploys a containerized application on AWS Fargate. Which task is the developer responsible for?

- **A.** Fixing vulnerabilities in the application code and container image
- **B.** Patching the host servers that run the container
- **C.** Securing the physical network
- **D.** Maintaining the hypervisor

<details>
<summary>Show answer</summary>

**Answer: A**

Fargate manages the underlying compute platform; the customer manages its application and images.

</details>

### Question 24

An EC2 application needs to read objects from an S3 bucket. Which solution follows AWS security best practices?

- **A.** Store the root user's access keys in the application code
- **B.** Attach an IAM role to the instance with read permission for that bucket
- **C.** Create IAM user access keys and share them among all instances
- **D.** Make the bucket public

<details>
<summary>Show answer</summary>

**Answer: B**

Roles provide automatically rotated temporary credentials and avoid storing long-term keys.

</details>

### Question 25

Five new analysts need identical permissions. More analysts will join later. How should an administrator manage their permissions with the least effort?

- **A.** Attach the same inline policy separately to every analyst
- **B.** Share one set of credentials among all analysts
- **C.** Create an IAM group, attach the required policy, and add the analysts to the group
- **D.** Give each analyst root access

<details>
<summary>Show answer</summary>

**Answer: C**

A group lets the administrator manage one set of permissions for many users.

</details>

### Question 26

An IAM policy allows an action, and another applicable policy explicitly denies the same action. What is the result?

- **A.** The action is allowed because Allow overrides Deny
- **B.** The action is denied
- **C.** The action is allowed if the user has MFA disabled
- **D.** IAM ignores both policies

<details>
<summary>Show answer</summary>

**Answer: B**

An explicit deny always overrides an allow.

</details>

### Question 27

A company with 20 AWS accounts wants employees to sign in once with their corporate credentials and access assigned accounts. Which service should it use?

- **A.** Amazon S3 access points
- **B.** IAM access keys shared across accounts
- **C.** AWS Secrets Manager
- **D.** AWS IAM Identity Center

<details>
<summary>Show answer</summary>

**Answer: D**

IAM Identity Center provides centralized workforce access to multiple AWS accounts and applications.

</details>

### Question 28

A mobile app needs to let its customers register, sign in, and reset their passwords. Which service is intended for this?

- **A.** AWS IAM Identity Center
- **B.** AWS Directory Service Simple AD
- **C.** AWS Artifact
- **D.** Amazon Cognito

<details>
<summary>Show answer</summary>

**Answer: D**

Amazon Cognito manages authentication for users of customer-facing web and mobile applications.

</details>

### Question 29

Which combination best protects an AWS account's root user? (Select TWO)

- **A.** Create root access keys for daily automation
- **B.** Share the root password with senior administrators
- **C.** Enable multi-factor authentication
- **D.** Use the root user only for tasks that require it
- **E.** Use the root user for application deployments

<details>
<summary>Show answer</summary>

**Answer: C, D**

Root has unrestricted access, so protect it with MFA and use it only when necessary.

</details>

### Question 30

A developer accidentally publishes an IAM access key in a public code repository. What should happen first?

- **A.** Wait for the key to expire automatically
- **B.** Deactivate the exposed key and review CloudTrail for activity by that key
- **C.** Delete the CloudTrail logs
- **D.** Add the user to another IAM group

<details>
<summary>Show answer</summary>

**Answer: B**

Disabling the key stops further use, and CloudTrail shows whether it was misused.

</details>

### Question 31

An auditor asks for evidence that an AWS Region and service have passed a SOC 2 audit. Where can the customer download the report?

- **A.** Amazon CloudWatch
- **B.** AWS Health Dashboard
- **C.** AWS Artifact
- **D.** Amazon CloudFront

<details>
<summary>Show answer</summary>

**Answer: C**

AWS Artifact provides on-demand access to AWS compliance reports and agreements.

</details>

### Question 32

A security team wants to identify personal information, such as customer names and identification numbers, stored across many S3 buckets. Which service should it use?

- **A.** Amazon Inspector
- **B.** AWS Shield
- **C.** AWS CloudHSM
- **D.** Amazon Macie

<details>
<summary>Show answer</summary>

**Answer: D**

Amazon Macie uses automated discovery to find and protect sensitive data in Amazon S3.

</details>

### Question 33

Which service continuously scans EC2 instances and container images in Amazon ECR for software vulnerabilities?

- **A.** Amazon GuardDuty
- **B.** AWS WAF
- **C.** Amazon Inspector
- **D.** Amazon Macie

<details>
<summary>Show answer</summary>

**Answer: C**

Amazon Inspector assesses workloads for vulnerabilities and unintended network exposure.

</details>

### Question 34

A company wants managed threat detection that analyzes CloudTrail logs, VPC Flow Logs, and DNS logs for suspicious activity. Which service fits?

- **A.** AWS Config
- **B.** AWS Certificate Manager
- **C.** Amazon Macie
- **D.** Amazon GuardDuty

<details>
<summary>Show answer</summary>

**Answer: D**

GuardDuty is a managed threat detection service that analyzes these log sources.

</details>

### Question 35

An organization wants to ensure that no member account can launch resources outside two approved Regions. Which feature enforces this guardrail?

- **A.** An S3 lifecycle rule
- **B.** An IAM group in one member account
- **C.** A service control policy in AWS Organizations
- **D.** A security group rule

<details>
<summary>Show answer</summary>

**Answer: C**

SCPs set the maximum permissions available to accounts in an organization.

</details>

### Question 36

A web application is receiving SQL injection and cross-site scripting attempts. Which service can filter these requests?

- **A.** AWS Shield Standard only
- **B.** AWS WAF
- **C.** Amazon Macie
- **D.** AWS Direct Connect

<details>
<summary>Show answer</summary>

**Answer: B**

AWS WAF inspects web requests and blocks common application-layer attacks.

</details>

### Question 37

Which AWS service provides protection against common network and transport layer DDoS attacks to all AWS customers at no additional charge?

- **A.** AWS Shield Advanced
- **B.** AWS Firewall Manager
- **C.** Amazon Inspector
- **D.** AWS Shield Standard

<details>
<summary>Show answer</summary>

**Answer: D**

Shield Standard is automatically included for AWS customers. Shield Advanced is a paid subscription.

</details>

### Question 38

Regulatory rules require a company to use dedicated hardware security modules that it controls for storing cryptographic keys. Which service should it choose?

- **A.** AWS CloudHSM
- **B.** AWS Certificate Manager
- **C.** Amazon Cognito
- **D.** AWS Artifact

<details>
<summary>Show answer</summary>

**Answer: A**

AWS CloudHSM provides dedicated, customer-controlled hardware security modules.

</details>

### Question 39

A company needs TLS certificates for its load balancer and wants AWS to manage renewal of public certificates. Which service should it use?

- **A.** AWS CloudTrail
- **B.** AWS Certificate Manager
- **C.** Amazon GuardDuty
- **D.** AWS License Manager

<details>
<summary>Show answer</summary>

**Answer: B**

ACM provisions and manages TLS certificates and handles renewal for integrated services.

</details>

### Question 40

A security administrator wants a list showing whether each IAM user has MFA enabled and how old their access keys are. What should the administrator use?

- **A.** VPC Flow Logs
- **B.** S3 Storage Lens
- **C.** IAM credential report
- **D.** AWS Health Dashboard

<details>
<summary>Show answer</summary>

**Answer: C**

The IAM credential report lists all users in the account and the status of their credentials.

</details>

### Question 41

Which service identifies resources, such as S3 buckets or KMS keys, that are shared with external entities?

- **A.** AWS IAM Access Analyzer
- **B.** AWS Compute Optimizer
- **C.** Amazon Polly
- **D.** AWS Budgets

<details>
<summary>Show answer</summary>

**Answer: A**

IAM Access Analyzer detects resource access granted to principals outside a zone of trust.

</details>

### Question 42

A company manages dozens of accounts and wants to centrally deploy AWS WAF rules across all of them. Which service should it use?

- **A.** AWS Firewall Manager
- **B.** Amazon Macie
- **C.** AWS Secrets Manager
- **D.** Amazon Route 53

<details>
<summary>Show answer</summary>

**Answer: A**

AWS Firewall Manager centrally configures firewall protections across accounts in AWS Organizations.

</details>

### Question 43

An administrator needs to block all traffic from a specific malicious IP address to every instance in a subnet. Which control should be used?

- **A.** A deny rule in the instances' security groups
- **B.** An IAM permissions boundary
- **C.** A deny rule in the subnet's network ACL
- **D.** An S3 bucket policy

<details>
<summary>Show answer</summary>

**Answer: C**

Network ACLs support deny rules and apply to an entire subnet. Security groups only support allow rules.

</details>

## Domain 3: Cloud Technology and Services

Review: [Domain 3 notes](domains/03-cloud-technology-and-services.md)

### Question 44

A company must keep its customer records within Germany because of local regulations. What should it do first when deploying on AWS?

- **A.** Choose the least expensive Region and enable caching
- **B.** Choose any Region and use CloudFront
- **C.** Choose an Edge location as the primary database
- **D.** Choose an AWS Region located in Germany

<details>
<summary>Show answer</summary>

**Answer: D**

Data residency requirements are addressed primarily by selecting a Region in the required location.

</details>

### Question 45

A company wants its web application to remain available if an entire data center fails within one Region. How should it deploy?

- **A.** Across multiple Availability Zones
- **B.** On multiple instances in a single subnet
- **C.** On one larger EC2 instance
- **D.** Only in a Local Zone

<details>
<summary>Show answer</summary>

**Answer: A**

Availability Zones are isolated from one another, so spreading across them protects against a single-location failure.

</details>

### Question 46

Which infrastructure component do Amazon CloudFront and Amazon Route 53 use to serve users with low latency around the world?

- **A.** AWS edge locations
- **B.** EC2 Dedicated Hosts
- **C.** EBS volumes
- **D.** Amazon FSx file systems

<details>
<summary>Show answer</summary>

**Answer: A**

CloudFront and Route 53 use a global network of edge locations.

</details>

### Question 47

A factory needs to run AWS services locally in its own facility because of very low latency requirements, while using the same AWS APIs. Which service fits?

- **A.** AWS Outposts
- **B.** Amazon CloudFront
- **C.** AWS Global Accelerator
- **D.** Amazon S3 Glacier

<details>
<summary>Show answer</summary>

**Answer: A**

AWS Outposts installs AWS-managed infrastructure on the customer's premises.

</details>

### Question 48

A team wants to create identical development, test, and production environments repeatedly from a template. Which approach should it use?

- **A.** Define the environments in AWS CloudFormation templates
- **B.** Create each resource manually in the console
- **C.** Take screenshots of the console settings
- **D.** Use AWS Artifact to copy environments

<details>
<summary>Show answer</summary>

**Answer: A**

CloudFormation provisions repeatable infrastructure as code.

</details>

### Question 49

Which statements about Amazon S3 versioning are correct? (Select TWO)

- **A.** It helps recover objects after accidental deletion
- **B.** It can be returned to a never-enabled state after being enabled
- **C.** It automatically copies every object to another Region
- **D.** It makes all objects publicly readable
- **E.** A normal delete adds a delete marker instead of removing existing versions

<details>
<summary>Show answer</summary>

**Answer: A, E**

Versioning preserves previous versions, and deleting creates a delete marker. Once enabled, versioning can only be suspended.

</details>

### Question 50

A research group stores datasets whose access patterns are unpredictable. It wants to lower storage costs automatically without retrieval fees. Which S3 storage class should it use?

- **A.** S3 Glacier Deep Archive
- **B.** S3 One Zone-IA
- **C.** S3 Intelligent-Tiering
- **D.** S3 Standard-IA

<details>
<summary>Show answer</summary>

**Answer: C**

Intelligent-Tiering moves objects between tiers automatically based on access and charges no retrieval fees.

</details>

### Question 51

Financial records must be kept for ten years. They are almost never read, and retrieval within 48 hours is acceptable. Which storage class costs the least?

- **A.** S3 Standard
- **B.** S3 Intelligent-Tiering
- **C.** S3 Express One Zone
- **D.** S3 Glacier Deep Archive

<details>
<summary>Show answer</summary>

**Answer: D**

Deep Archive is the lowest-cost S3 class and is designed for long-term retention with retrieval in hours.

</details>

### Question 52

A company can regenerate a set of image thumbnails and wants inexpensive storage with millisecond access. Losing the data if one Availability Zone fails is acceptable. Which class fits?

- **A.** S3 Standard
- **B.** S3 One Zone-IA
- **C.** S3 Glacier Deep Archive
- **D.** Amazon EBS io2

<details>
<summary>Show answer</summary>

**Answer: B**

One Zone-IA offers low-cost, millisecond access for re-creatable data stored in a single AZ.

</details>

### Question 53

A regulator requires that certain objects cannot be deleted or overwritten for seven years, even by the root user. Which feature should be used?

- **A.** S3 Transfer Acceleration
- **B.** S3 Intelligent-Tiering
- **C.** S3 Object Lock in compliance mode
- **D.** S3 Object Lock in governance mode

<details>
<summary>Show answer</summary>

**Answer: C**

Compliance mode prevents any user, including root, from deleting or overwriting protected versions until retention expires.

</details>

### Question 54

A company needs S3 encryption with keys whose usage it controls through key policies and audits in AWS CloudTrail. Which option meets this need?

- **A.** No encryption
- **B.** S3 Transfer Acceleration
- **C.** Default SSE-S3 encryption
- **D.** SSE-KMS with a customer managed key

<details>
<summary>Show answer</summary>

**Answer: D**

SSE-KMS customer managed keys give the customer control over key policies and record key usage in CloudTrail.

</details>

### Question 55

A user wants to give a partner access to download one private S3 object for the next 30 minutes. What should the user provide?

- **A.** The bucket owner's password
- **B.** A presigned URL
- **C.** A public-read bucket policy
- **D.** An IAM root access key

<details>
<summary>Show answer</summary>

**Answer: B**

A presigned URL grants temporary access to a specific object.

</details>

### Question 56

Several Linux web servers in different Availability Zones need to read and write the same shared files. Which storage service should be used?

- **A.** Amazon EBS General Purpose volumes
- **B.** Amazon EFS
- **C.** EC2 instance store
- **D.** S3 Glacier Flexible Retrieval

<details>
<summary>Show answer</summary>

**Answer: B**

Amazon EFS is a managed NFS file system that many Linux instances can mount concurrently across AZs.

</details>

### Question 57

An application needs very fast temporary scratch space. The data can be discarded if the instance stops. Which storage option is appropriate?

- **A.** Amazon EFS
- **B.** Amazon S3 Standard
- **C.** EC2 instance store
- **D.** Amazon FSx for Windows File Server

<details>
<summary>Show answer</summary>

**Answer: C**

Instance store provides temporary storage on the host, and its data is lost when the instance stops.

</details>

### Question 58

A company must replace its on-premises physical backup tapes while continuing to use its existing backup software. Which solution fits?

- **A.** Amazon ElastiCache
- **B.** AWS Storage Gateway Tape Gateway
- **C.** Amazon EBS Multi-Attach
- **D.** Amazon FSx for Windows File Server

<details>
<summary>Show answer</summary>

**Answer: B**

Tape Gateway presents a virtual tape library and stores the backups in AWS cloud storage.

</details>

### Question 59

An on-premises application writes files over NFS. The company wants those files stored as objects in Amazon S3 with local caching. Which service should it use?

- **A.** Amazon EBS snapshots
- **B.** Amazon S3 File Gateway
- **C.** Amazon DynamoDB
- **D.** Volume Gateway stored volumes

<details>
<summary>Show answer</summary>

**Answer: B**

S3 File Gateway exposes NFS and SMB file shares backed by objects in S3.

</details>

### Question 60

A batch processing job can save checkpoints and restart if interrupted. Which EC2 purchasing option gives the lowest compute cost?

- **A.** On-Demand Instances
- **B.** Dedicated Hosts
- **C.** On-Demand Capacity Reservations
- **D.** Spot Instances

<details>
<summary>Show answer</summary>

**Answer: D**

Spot Instances use spare capacity at a steep discount and suit fault-tolerant workloads.

</details>

### Question 61

A company expects steady compute spending for the next year but may switch between EC2 instance families, Regions, and AWS Fargate. Which purchasing option is most flexible?

- **A.** Standard Reserved Instances
- **B.** EC2 Instance Savings Plans
- **C.** Zonal Reserved Instances
- **D.** Compute Savings Plans

<details>
<summary>Show answer</summary>

**Answer: D**

Compute Savings Plans apply across instance families and Regions and also cover Fargate and Lambda.

</details>

### Question 62

A job needs to process uploaded images, and each image takes about 20 seconds to process. The team does not want to manage servers. Which service is the best fit?

- **A.** Amazon EC2 Dedicated Hosts
- **B.** AWS Lambda
- **C.** Amazon Lightsail database
- **D.** Amazon EMR on a permanent cluster

<details>
<summary>Show answer</summary>

**Answer: B**

Lambda runs short, event-driven tasks without server management.

</details>

### Question 63

A data processing task runs in a container for two hours every night. The team wants to run the container without managing EC2 instances. Which option should it choose?

- **A.** AWS Lambda with a 15-minute timeout
- **B.** Amazon S3 static website hosting
- **C.** Amazon ECS with AWS Fargate
- **D.** AWS CloudFormation without compute

<details>
<summary>Show answer</summary>

**Answer: C**

Fargate runs containers serverlessly and is suitable for tasks longer than Lambda's 15-minute limit.

</details>

### Question 64

An order service sometimes receives bursts of orders that overwhelm downstream processing. Which service can buffer the orders so workers process them at their own pace?

- **A.** AWS CloudTrail
- **B.** Amazon CloudFront
- **C.** Amazon SQS
- **D.** AWS X-Ray

<details>
<summary>Show answer</summary>

**Answer: C**

SQS is a queue that decouples components and buffers messages until consumers are ready.

</details>

### Question 65

Which database is best suited to a serverless application that needs consistent single-digit millisecond lookups by key at large scale?

- **A.** Amazon DynamoDB
- **B.** Amazon Redshift
- **C.** Amazon RDS for Oracle
- **D.** A database installed on EC2

<details>
<summary>Show answer</summary>

**Answer: A**

DynamoDB is a serverless key-value database designed for consistent low-latency access.

</details>

### Question 66

A company uses Amazon RDS for PostgreSQL. It needs automatic failover if the primary database's Availability Zone fails. What should it enable?

- **A.** S3 Cross-Region Replication
- **B.** RDS Multi-AZ deployment
- **C.** DynamoDB streams
- **D.** A larger instance store

<details>
<summary>Show answer</summary>

**Answer: B**

RDS Multi-AZ maintains a standby in another Availability Zone and fails over automatically.

</details>

### Question 67

An analyst wants to run SQL queries occasionally against CSV files stored in Amazon S3 without provisioning servers. Which service should the analyst use?

- **A.** Amazon EC2
- **B.** Amazon ElastiCache
- **C.** Amazon Athena
- **D.** Amazon Neptune

<details>
<summary>Show answer</summary>

**Answer: C**

Athena is serverless and queries data directly in S3.

</details>

### Question 68

Instances in a private subnet need to download operating system updates from the internet, but the internet must not be able to initiate connections to them. What should be used?

- **A.** A public IP address on each instance
- **B.** A VPC peering connection
- **C.** An S3 bucket policy
- **D.** A NAT gateway

<details>
<summary>Show answer</summary>

**Answer: D**

A NAT gateway allows outbound connections from private subnets and blocks unsolicited inbound connections.

</details>

### Question 69

A private application needs to access Amazon S3 without traversing the public internet. Which solution adds no hourly charge for the connection itself?

- **A.** A gateway VPC endpoint
- **B.** A NAT gateway
- **C.** An internet gateway on each private instance
- **D.** AWS Direct Connect to S3 public endpoints

<details>
<summary>Show answer</summary>

**Answer: A**

Gateway VPC endpoints provide private access to S3 and DynamoDB at no additional charge.

</details>

### Question 70

A company wants to connect 30 VPCs and its on-premises network through a central hub. Which service simplifies this design?

- **A.** AWS Transit Gateway
- **B.** AWS PrivateLink for a single service
- **C.** Amazon CloudFront
- **D.** AWS Certificate Manager

<details>
<summary>Show answer</summary>

**Answer: A**

Transit Gateway acts as a central hub for connecting many VPCs and on-premises networks.

</details>

## Domain 4: Billing, Pricing, and Support

Review: [Billing and support deep dive](deep-dives/billing-and-support.md)

### Question 71

A solutions architect needs to estimate the monthly cost of a proposed architecture before the company creates an AWS account. Which tool can be used?

- **A.** AWS Cost Explorer
- **B.** AWS Pricing Calculator
- **C.** AWS Cost and Usage Reports
- **D.** AWS Budgets reports

<details>
<summary>Show answer</summary>

**Answer: B**

The Pricing Calculator is publicly available and estimates costs for planned workloads.

</details>

### Question 72

A finance manager wants an email when actual spending reaches 80% of the monthly amount allocated to a project. Which tool should be used?

- **A.** AWS Pricing Calculator
- **B.** Amazon Inspector
- **C.** AWS Budgets
- **D.** Migration Evaluator

<details>
<summary>Show answer</summary>

**Answer: C**

AWS Budgets sends alerts based on actual or forecasted cost and usage thresholds.

</details>

### Question 73

A data analyst needs the most detailed billing line items and wants to query them with Amazon Athena. What should the company configure?

- **A.** AWS Cost and Usage Reports delivered to Amazon S3
- **B.** AWS Trusted Advisor security checks
- **C.** CloudFront access logs only
- **D.** AWS Artifact reports

<details>
<summary>Show answer</summary>

**Answer: A**

Cost and Usage Reports provide the most detailed cost and usage data and are delivered to S3.

</details>

### Question 74

A company tags resources with a CostCenter tag, but the tag does not appear in Cost Explorer. What must the company do?

- **A.** Activate the tag as a cost allocation tag in the Billing console
- **B.** Make the tag public
- **C.** Convert the tag into an SCP
- **D.** Recreate all resources in another Region

<details>
<summary>Show answer</summary>

**Answer: A**

User-defined tags must be activated as cost allocation tags before they appear in billing reports.

</details>

### Question 75

Which are benefits of consolidated billing in AWS Organizations? (Select TWO)

- **A.** Elimination of all data transfer charges
- **B.** Automatic encryption of every S3 bucket
- **C.** A single bill for multiple accounts
- **D.** Free Enterprise Support for every account
- **E.** Combined usage that helps the organization reach volume pricing tiers

<details>
<summary>Show answer</summary>

**Answer: C, E**

Consolidated billing combines bills and aggregates usage across accounts, which can increase volume discounts.

</details>

### Question 76

Which type of data transfer generally has no charge?

- **A.** Data transferred from AWS to the internet beyond free allowances
- **B.** Data transferred between two AWS Regions
- **C.** Data transferred between Availability Zones
- **D.** Data transferred from the internet into AWS

<details>
<summary>Show answer</summary>

**Answer: D**

Inbound data transfer from the internet is generally free. Outbound and inter-Region transfers are usually charged.

</details>

### Question 77

A business-critical company wants a designated Technical Account Manager. Which is the least expensive current support plan that includes one?

- **A.** Basic Support
- **B.** AWS Business Support+
- **C.** AWS Free Tier
- **D.** AWS Enterprise Support

<details>
<summary>Show answer</summary>

**Answer: D**

Enterprise Support includes a designated TAM, as does Unified Operations. Basic and Business Support+ do not.

</details>

### Question 78

A student using the free support included with every AWS account needs help with a billing question. What can the student use?

- **A.** A designated Technical Account Manager
- **B.** The AWS Support API
- **C.** AWS account and billing support included with Basic Support
- **D.** Domain Specialist Engineers

<details>
<summary>Show answer</summary>

**Answer: C**

Basic Support includes customer service for account and billing questions.

</details>

### Question 79

A company wants to buy third-party firewall software and have the charges appear on its AWS bill. Which service should it use?

- **A.** AWS Artifact
- **B.** AWS Marketplace
- **C.** Amazon Connect
- **D.** AWS Migration Hub

<details>
<summary>Show answer</summary>

**Answer: B**

AWS Marketplace offers third-party software that can be billed through AWS.

</details>

### Question 80

A team notices an unexpected jump in spending and wants a view of cost trends over the past several months, grouped by service. Which tool should it use?

- **A.** AWS Pricing Calculator
- **B.** AWS Cost Explorer
- **C.** AWS CloudFormation
- **D.** Amazon Inspector

<details>
<summary>Show answer</summary>

**Answer: B**

Cost Explorer visualizes historical costs and usage and can group them by service, account, or tag.

</details>

## More practice

- [Original practice questions in this repository](practice-questions.md)
- [High-yield themes and traps](high-yield-from-practice.md)
- [kananinirav's CLF-C02 practice exams](https://github.com/kananinirav/AWS-Certified-Cloud-Practitioner-Notes/tree/master/practice-exam) — an external collection for additional drills. Some answers may reflect older service names or plans, so verify them against current AWS documentation.
- [AWS Skill Builder](https://skillbuilder.aws/) — official AWS training and exam preparation.
