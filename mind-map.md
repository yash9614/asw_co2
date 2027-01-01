# CLF-C02 High-Level Mind Map & Intuitive Diagrams

Visual overviews of the exam domains and key relationships. Use Mermaid-compatible viewers (GitHub, VS Code, Obsidian, etc.).

## Domain Overview

```mermaid
mindmap
  root((CLF-C02))
    Domain 1 Cloud Concepts 24%
      Benefits of cloud
      Well-Architected Framework
      CAF perspectives
      Economics & TCO
    Domain 2 Security 30%
      Shared Responsibility
      IAM Users Roles Policies
      Security Groups vs NACLs
      GuardDuty Inspector Shield WAF
      Compliance Artifact Config
    Domain 3 Technology 34%
      Compute EC2 Lambda Fargate
      Storage S3 EBS EFS Glacier
      Database RDS DynamoDB Aurora
      Networking VPC Route53 CloudFront
      AI/ML SageMaker Rekognition Athena
    Domain 4 Billing 12%
      Pricing models Spot Reserved Savings
      Cost Explorer Budgets CUR
      Organizations Consolidated Billing
      Support plans
      Free Tier
```

## Core Decision Flows

```mermaid
flowchart TD
    A[What do you need?] --> B{Compute?}
    B -->|Virtual servers| C[EC2]
    B -->|Serverless event-driven| D[Lambda]
    B -->|Containers no servers| E[Fargate]
    A --> F{Storage?}
    F -->|Object durable cheap| G[S3]
    F -->|Block for EC2| H[EBS]
    F -->|Shared file| I[EFS]
    A --> J{Security access?}
    J -->|Instance firewall| K[Security Group]
    J -->|Subnet firewall| L[NACL]
    J -->|Who can do what| M[IAM]
```

## Shared Responsibility Quick View

```mermaid
flowchart LR
    AWS[AWS Responsibility<br>Infrastructure<br>Hypervisor<br>Physical security] --- SR[Shared Responsibility Model]
    Customer[Customer Responsibility<br>Data<br>IAM<br>OS/app config<br>Encryption] --- SR
```

## S3 + Lambda Event Pattern

```mermaid
sequenceDiagram
    participant User
    participant S3
    participant Lambda
    participant Dest as Destination
    User->>S3: Upload object
    S3->>Lambda: Event notification
    Lambda->>Dest: Process and write result
```

## Simple VPC Layout

```mermaid
flowchart TB
    Internet((Internet)) --> IGW[Internet Gateway]
    IGW --> Public[Public Subnet]
    Public --> NAT[NAT Gateway]
    NAT --> Private[Private Subnet]
    Private --> Endpoint[VPC Endpoint to S3]
```

See the [study guide](study-guide.md#mind-maps-of-services-by-domain) for more detailed service mind maps for each domain.

See `comparisons.md` for detailed tables, domain notes for service-specific diagrams, and `must-know-concepts.md` for high-frequency items.
