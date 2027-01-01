# Deep Dive: Billing, Pricing, Cost Management, and Support

Summary notes: [Domain 4](../domains/04-billing-pricing-and-support.md) · Compute purchase details: [compute and serverless](compute-and-serverless.md#purchasing-options).

## What AWS charges for

- **Compute**: instance time, Lambda requests and duration, or container resources.
- **Storage**: amount stored, storage class, requests, and retrievals.
- **Data transfer**:

| Transfer | General pricing rule |
|----------|----------------------|
| Into AWS from the internet | No charge |
| Out of AWS to the internet | Charged after any free monthly allowance; usually decreases with volume |
| Between Regions | Charged, typically for data leaving the source Region |
| Between AZs in the same Region | Usually charged in each direction for private traffic |
| Within the same AZ using private IPs | Generally free |

Exact prices vary by Region and service, so use the [AWS Pricing Calculator](https://calculator.aws/) for estimates.

Other pricing points: pay as you go, save when you commit (Reserved Instances, Savings Plans), and pay less by using more (volume-based tiers, for example in S3 Standard). AWS also lowers prices over time through economies of scale.

## Cost management tools

| Question | Tool |
|----------|------|
| How much would a planned architecture cost? | **AWS Pricing Calculator** (no account required) |
| How much could we save by migrating existing servers? | **Migration Evaluator** |
| Alert me when spending or usage reaches or is forecast to reach a limit | **AWS Budgets** |
| Show and forecast my past and current costs in charts | **AWS Cost Explorer** |
| Give me the most detailed line-item billing data | **AWS Cost and Usage Reports**, delivered through **AWS Data Exports** to S3; query with Athena |
| Warn me about unusual spending | **AWS Cost Anomaly Detection** |
| Which resources are oversized? | **AWS Compute Optimizer**, Trusted Advisor |
| Which resources are idle or unprotected? | **AWS Trusted Advisor** |
| Notify me when estimated charges cross a threshold | CloudWatch **billing alarm** (billing metrics are stored in US East (N. Virginia)) |

### Budgets details

- Budget types include cost, usage, Savings Plans, and Reserved Instance utilization and coverage.
- Alerts can be based on **actual** or **forecasted** amounts.
- **Budget actions** can apply an IAM policy or SCP, or stop specific EC2 or RDS instances.
- A budget alert by itself does **not** stop resources, and billing data is not instantaneous.

### Tags and consolidated billing

- **User-defined cost allocation tags** (for example, `Project=churn-model`) must be **activated** in the Billing console before they appear in cost reports. AWS-generated tags, such as `aws:createdBy`, can also be activated.
- **AWS Organizations consolidated billing**: one bill paid by the management account; combined usage helps reach volume discounts; shared Reserved Instance and Savings Plans discounts apply across accounts.
- Member accounts remain separate for security and resource isolation. IAM users need permission to access billing information.

## AWS Free Tier

| Account situation | What applies |
|-------------------|--------------|
| New customers (accounts created on or after July 15, 2025) | Up to 200 USD in credits: 100 USD at sign-up and up to 100 USD more for completing activities. The **Free plan** lasts up to 6 months and ends when credits run out or 6 months pass; upgrade to a **Paid plan** to keep using all services |
| Legacy accounts created before July 15, 2025 | Older model: 12 months free for selected services from account creation, plus always-free offers and trials |
| All customers | **Always free** offers within monthly limits, and short-term free trials |

Check the [AWS Free Tier page](https://aws.amazon.com/free/) and the Free Tier page in the Billing console for your own account.

## AWS Support plans

Current plans, as named in the CLF-C02 exam guide:

| Plan | Intended for | Key features |
|------|--------------|--------------|
| **Basic Support** | All customers, free | Account and billing support, documentation, whitepapers, AWS re:Post, core Trusted Advisor checks, AWS Health Dashboard |
| **AWS Business Support+** | Production workloads | 24/7 access to Cloud Support Engineers by phone, web, and chat; contextual generative AI help; full set of Trusted Advisor checks; Support API; third-party software support |
| **AWS Enterprise Support** | Business-critical workloads | Everything in Business Support+, a designated Technical Account Manager (TAM), faster critical-case response, AWS Security Incident Response, strategic reviews, AWS Countdown event support |
| **AWS Unified Operations** | Mission-critical workloads | Designated TAM and Domain Specialist Engineers, continuous proactive monitoring, critical workload reviews, event management |

**Retired plans**: Developer Support, Business Support, and Enterprise On-Ramp were discontinued on **January 1, 2027**, except in AWS GovCloud (US). Older question banks still refer to them. Enterprise On-Ramp customers were upgraded to Enterprise Support; Developer and Business customers were directed to Business Support+.

**Exam tip**: Designated TAM → Enterprise Support or Unified Operations. Free help with a bill → Basic Support. Basic is the only free support plan.

## Technical resources and the AWS ecosystem

| Resource | Use |
|----------|-----|
| AWS documentation and whitepapers | Official technical reference |
| AWS Knowledge Center | Answers to common questions |
| AWS re:Post | Community Q&A |
| AWS Prescriptive Guidance | Strategies, guides, and patterns for migration and modernization |
| AWS Support Center | Open and track support cases |
| AWS Professional Services | AWS experts help implement projects and migrations |
| AWS Solutions Architects | Help design solutions on AWS |
| AWS Skill Builder | Online training |
| AWS Partner Network | Independent software vendors (ISVs) and system integrators; partners receive training, technical support, and business benefits |
| AWS Marketplace | Catalog of third-party software and services; purchases are billed through AWS, with centralized license and entitlement management |
| AWS Trust & Safety | Report abuse originating from AWS resources |

**Official sources**: [AWS Support plans](https://docs.aws.amazon.com/awssupport/latest/user/aws-support-plans.html) · [AWS Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html) · [Free Tier](https://aws.amazon.com/free/)
