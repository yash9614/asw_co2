# CLF-C02 Practice Questions

**Source**: Analyzed and cleaned from the 8 practice sets in the shared Google Drive folder (set-1.pdf through set-8.pdf). Approximately 245 questions total across the sets.

These are **practice-style questions** with explanations. They are not official AWS exam questions. Always verify against the official exam guide.

Questions are grouped by primary domain for study. Full raw extracts can be regenerated from the PDFs if needed.

---

## Domain 1 & 3: Cloud Concepts / Global Infrastructure / Technology

### Question (Data Sovereignty)
You work for a highly regulated organization. The hosting country enforces compliance with data regulations that mandate data to remain within specific country borders for any workload hosted in that country. Which AWS feature addresses this data sovereignty requirement?

**Answer: AWS Region Selection**

Data sovereignty rules require that data stay within a country’s borders. AWS Regions are geographic locations (with multiple Availability Zones) where you choose to run workloads. Selecting a Region that is physically located inside the required country keeps storage, processing, and related data inside those borders.

- Security Groups only control network traffic.
- IAM manages access, not physical location.
- S3 Cross-Region Replication can move data outside the required borders.

### Question (Right-sizing)
An online retail company is performing multiple measures to reduce the operation cost. Which actions are examples of a company's effort to right size its AWS resources to control cloud costs? (Select TWO)

**Answer:**
- Base the selection of Amazon EC2 instance types on past utilization patterns.
- Use Amazon S3 Lifecycle policies to move objects that users access infrequently to lower-cost storage tiers.

Right-sizing means matching the size, type, and configuration of resources to actual workload needs so you stop paying for unused capacity.

---

## Domain 2: Security and Compliance

### Question (Cross-account Access)
An organization wants to allow its employees to access AWS resources across multiple AWS accounts without sharing credentials. Which AWS feature can facilitate this by providing temporary credentials?

**Answer: IAM Cross-account Roles**

IAM cross-account roles let users in one AWS account assume a role in another account. When the role is assumed, AWS STS issues temporary security credentials that expire automatically, so long-term credentials never need to be shared across accounts.

### Question (Instance-level Firewall)
An organization wants to ensure that its Amazon EC2 instances are securely accessed over the internet. Which AWS service allows the company to create instance-level firewall rules to control inbound and outbound traffic to EC2?

**Answer: Security Groups**

Security Groups act as virtual firewalls that are attached directly to EC2 instances (or their network interfaces). They let you define stateful rules that control inbound and outbound traffic at the instance level.

- WAF is application-layer (Layer 7).
- Network Firewall is VPC-level.
- CloudFront is a CDN.

### Question (Secrets Management)
An organization wants to store API keys and database credentials securely in AWS and automatically rotate them without any manual intervention. Which AWS service provides a centralized location for storing, managing, and retrieving sensitive information with automatic rotation?

**Answer: AWS Secrets Manager**

AWS Secrets Manager is purpose-built for securely storing, managing, and retrieving secrets. It supports automatic, scheduled rotation (often via Lambda) with no manual intervention required.

- Parameter Store can store encrypted values but lacks the same built-in rotation for secrets.
- DynamoDB and Macie are unrelated to secrets management.

---

## Domain 4: Billing, Pricing, and Support

### Question (Cost Separation)
A company wants to launch multiple workloads on AWS. Each workload is related to a different business unit. The company wants to separate and track costs for each business unit. Which solution will meet these requirements with the LEAST operational overhead?

**Answer: Use AWS Organizations and create one account for each business unit.**

AWS Organizations with a dedicated account per business unit provides automatic cost separation through consolidated billing. Each account’s costs are isolated and can be easily tracked without continuous manual tagging or record-keeping.

### Question (Large Event Support)
A company is preparing to launch a new product. The company expects a large increase in traffic to its website. The website is hosted on Amazon EC2 instances. Which action should the company take to assess its readiness to scale for this launch?

**Answer: Use AWS Infrastructure Event Management (IEM) support.**

AWS Infrastructure Event Management (IEM) is a benefit included with Enterprise Support. Current AWS Support documentation also describes event support under **AWS Countdown**. It provides proactive planning, architecture guidance, and operational support to help customers prepare for large-scale events.

---

For more practice, try the [80 scenario questions](practice-questions-scenarios.md).

## How to Use These Questions

1. Attempt each question before reading the explanation.
2. Map every question back to the official domain and task statement.
3. For deeper practice, review the full sets in the original Drive folder.
4. Combine with the domain notes and cheatsheet for maximum retention.

**Note**: The original PDFs contain hundreds of additional questions covering all four domains. The examples above are representative high-yield items extracted and cleaned for the repository.

Last updated: December 2026
