# Deep Dive: EC2, Compute Pricing, Serverless, and Containers

Summary notes: [Domain 3](../domains/03-cloud-technology-and-services.md#task-33-identify-aws-compute-services) · [Domain 4](../domains/04-billing-pricing-and-support.md).

## EC2 basics

- An **Amazon Machine Image (AMI)** is the template for an instance: operating system and preinstalled software. AMIs are stored per Region and can be copied to others.
- **User data** runs setup commands at first launch (bootstrapping).
- Instance metadata describes the running instance to software inside it. Use IMDSv2, which requires session tokens.
- **EBS-backed instance states**: stop keeps the EBS volumes (compute charges stop, storage charges continue); terminate deletes the instance; hibernate saves memory contents to EBS for a faster resume.
- An **Elastic IP address** is a static public IPv4 address. AWS charges for public IPv4 addresses, including idle ones.

| Instance category | Families (examples) | Use |
|-------------------|---------------------|-----|
| General purpose | M, T | Web servers, small apps; T instances are burstable |
| Compute optimized | C | Batch processing, high-traffic apps, scientific modeling |
| Memory optimized | R, X | In-memory databases, real-time analytics |
| Storage optimized | I, D | High local I/O, NoSQL, data warehousing |
| Accelerated computing | P, G, Inf, Trn | ML training and inference on GPUs, AWS Trainium, AWS Inferentia |

AWS **Graviton** processors (instance families with a `g`, such as `m7g`) are Arm-based and often give better price performance.

## Purchasing options

| Option | Commitment and behavior | Best fit |
|--------|-------------------------|----------|
| **On-Demand** | No commitment; pay by the second (with a 60-second minimum for many OSes) or by the hour | Short-term, new, or unpredictable workloads |
| **Standard Reserved Instance** | 1- or 3-year term; largest RI discount; limited changes to attributes | Steady workloads with a known configuration |
| **Convertible Reserved Instance** | 1- or 3-year term; can exchange for a different family, OS, or tenancy; smaller discount than Standard | Steady usage that may change type |
| **Compute Savings Plans** | Commit to a consistent spend per hour for 1 or 3 years; applies across instance families, sizes, Regions, OS, and tenancy, and also to Fargate and Lambda | Steady spend with maximum flexibility |
| **EC2 Instance Savings Plans** | Commit to a spend per hour within one instance family in one Region; larger discount; can change size, OS, and tenancy | Steady usage of one family in one Region |
| **Spot Instances** | Spare capacity at discounts of up to 90%; AWS can interrupt with a **two-minute notice** | Fault-tolerant batch jobs, checkpointed ML training, stateless workers |
| **Dedicated Instances** | Run on hardware dedicated to your account; may share that hardware with your other instances | Isolation requirements |
| **Dedicated Hosts** | A whole physical server allocated to you, with visibility into sockets and cores | BYOL per-core or per-socket licenses |
| **On-Demand Capacity Reservations** | Reserve capacity in a specific AZ for any duration; billed at On-Demand rates while active, used or not | Guaranteed capacity for a launch or event |

- Reserved Instances and Savings Plans offer **All Upfront**, **Partial Upfront**, and **No Upfront** payment options. Paying more upfront generally lowers the total cost.
- Zonal Reserved Instances reserve capacity in an AZ. Regional Reserved Instances apply more flexibly within a Region.
- EC2 RIs are mostly a **billing discount**. Unused benefits can apply to matching usage in other accounts under consolidated billing.
- Standard RIs (not Convertible) can be sold on the Reserved Instance Marketplace.
- Spot Fleet / EC2 Fleet can combine Spot and On-Demand capacity.

**Exam tip**: Savings Plans commit to **dollars per hour**; Reserved Instances apply to **instance configurations**. Neither Spot nor On-Demand requires a term commitment. If the scenario says "guaranteed capacity in one AZ without a long-term commitment", choose On-Demand Capacity Reservations.

## Scaling and load balancing

- **Vertical scaling**: make one instance bigger (often requires downtime). **Horizontal scaling**: add or remove instances.
- **Amazon EC2 Auto Scaling**: maintains a desired number of instances between minimum and maximum, replaces unhealthy instances, and spreads them across AZs. Policies include target tracking, step scaling, scheduled scaling, and predictive scaling.
- **AWS Auto Scaling**: coordinates scaling for multiple resource types, such as DynamoDB and ECS.

| Load balancer | Layer | Use |
|---------------|-------|-----|
| Application Load Balancer (ALB) | 7 (HTTP/HTTPS) | Path- and host-based routing, microservices, containers |
| Network Load Balancer (NLB) | 4 (TCP/UDP/TLS) | Very high performance, low latency, static IPs |
| Gateway Load Balancer | 3/4 | Deploy and scale virtual network appliances such as firewalls |

All Elastic Load Balancing types distribute traffic and run health checks so that traffic goes only to healthy targets.

## Serverless and containers

| Service | What you provide | When to choose |
|---------|------------------|----------------|
| **AWS Lambda** | Function code | Event-driven tasks up to 15 minutes per invocation |
| **AWS Fargate** | Container definition through ECS or EKS | Longer-running containers without managing servers |
| **Amazon ECS on EC2** | Containers plus EC2 cluster instances | AWS-native container orchestration with control over hosts |
| **Amazon EKS** | Kubernetes workloads | Teams standardized on Kubernetes |
| **Amazon ECR** | Container images | Private or public storage of images |
| **AWS Elastic Beanstalk** | Application code | Deploy a web app while AWS provisions EC2, load balancing, and scaling; you can still access the underlying resources |
| **Amazon Lightsail** | A simple server or app blueprint | Small websites and simple apps with predictable bundled pricing |
| **AWS Batch** | Batch job definitions | Queue and run many batch computing jobs, including long ones |

Lambda details:
- Billing is based on the number of requests and execution duration multiplied by configured memory. Provisioned Concurrency keeps environments initialized to reduce cold starts and adds cost.
- Lambda scales automatically with concurrent requests.
- The **execution role** grants the function access to other services. A function's **resource-based policy** lets services such as S3 invoke it.

### Integration services

| Service | Pattern | Key points |
|---------|---------|------------|
| Amazon SQS | Queue; workers pull messages | Decouples producers and consumers, absorbs bursts. Standard queues offer high throughput; FIFO queues preserve order. Dead-letter queues hold messages that repeatedly fail |
| Amazon SNS | Publish/subscribe push | Fan out one message to many subscribers: email, SMS, HTTP, Lambda, SQS |
| Amazon EventBridge | Event bus and rules | Routes events from AWS services, SaaS apps, and custom apps; scheduled rules |
| AWS Step Functions | Visual state machine | Coordinates multiple steps with retries, branching, and error handling |
| Amazon API Gateway | Managed API front door | Creates, secures, throttles, and monitors REST, HTTP, and WebSocket APIs |

Fan-out pattern: SNS topic → several SQS queues, so each consumer group processes the same event independently.

## Deployment and management tools

- **AWS CloudFormation**: declarative JSON or YAML templates create repeatable stacks of resources. Free to use; you pay for the resources created.
- **AWS CDK**: define infrastructure in a programming language and synthesize CloudFormation.
- **AWS CodePipeline** orchestrates a release pipeline; **AWS CodeBuild** compiles, tests, and packages code. AWS CodeDeploy is listed as out of scope for the exam.
- **AWS Systems Manager**: patch fleets, run commands, and open remote sessions with Session Manager without opening inbound SSH ports.
- **AWS Service Catalog**: publish a curated set of approved IT products for users to deploy.

**Official sources**: [EC2 purchasing options](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-purchasing-options.html) · [Savings Plans](https://aws.amazon.com/savingsplans/) · [Lambda](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html)
