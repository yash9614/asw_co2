# Deep Dive: Shared Responsibility, IAM, and Security

Summary notes: [Domain 2: Security and Compliance](../domains/02-security-and-compliance.md).

## Shared responsibility by service type

AWS secures **the cloud itself**; the customer secures **what they put in the cloud**. The more managed the service, the more of the underlying stack AWS operates.

| Service type | AWS handles | Customer still handles |
|--------------|-------------|------------------------|
| **Amazon EC2** (IaaS) | Facilities, physical hardware, host networking, hypervisor | Guest OS patches, installed software, application security, instance firewalls (security groups), user access to the OS |
| **Containers on ECS with EC2** | AWS infrastructure | EC2 container hosts patching, container images, application code, task permissions |
| **Containers on Fargate** | AWS infrastructure and the compute platform that runs containers | Container images, application code, access permissions, network configuration |
| **Amazon RDS / Aurora** | Hardware, OS, database engine patching (customer controls scheduling), infrastructure for backups | Database users and permissions, schemas, data, public accessibility settings, encryption and backup configuration |
| **Amazon S3** | Storage infrastructure, durability, disposal of retired storage devices | Bucket policies, Block Public Access, data classification, choice of encryption keys, versioning and retention settings |
| **AWS Lambda** | Servers, runtime infrastructure and scaling | Function code and dependencies, execution role permissions, input/output data |
| **Amazon DynamoDB** | Provisioning the underlying database service, patching, disk encryption | Who can access tables, key choices, backup and retention settings |
| **On-premises / hybrid** | AWS-side infrastructure | Customer facilities and devices, plus the customer side of any gateway or VPN |

**Controls AWS inherits** for the customer: physical and environmental controls. **Controls the customer performs alone**: data classification, application security. **Shared controls**: patching (AWS patches infrastructure, customer patches guest OS and apps), configuration management, training and awareness, encryption (AWS provides the capabilities, customer configures them).

**Exam tip**: Moving to a managed service never transfers ownership of customer data or of who is allowed to access it. Guest OS patching is AWS's job on RDS and the customer's job on EC2.

## IAM users, groups, roles, and policies

IAM is a **global** service. IAM entities have unique Amazon Resource Names (ARNs).

| Component | Description |
|-----------|-------------|
| Root user | The identity created with the AWS account. Has complete access. Protect with MFA, avoid daily use, and do not create root access keys |
| IAM user | A long-term identity for one person or application. Can have a console password and/or access keys for CLI, SDK, and API |
| IAM group | A collection of users. Attach policies to the group to manage permissions for many users. Groups cannot contain other groups |
| IAM role | An identity that a trusted user, service, or account **assumes** to get temporary credentials from AWS STS. No permanent password or access keys |
| Policy | A JSON document that allows or denies actions on resources |

Tasks that require the root user include closing the AWS account and changing certain root account settings (such as the root email). AWS Organizations can centrally manage root access for member accounts.

### Reading a policy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["s3:GetObject"],
      "Resource": "arn:aws:s3:::example-ml-data/processed/*",
      "Condition": {
        "Bool": { "aws:SecureTransport": "true" }
      }
    }
  ]
}
```

This allows reading objects under one prefix only over HTTPS.

- **AWS managed policies**: created and maintained by AWS, reusable across accounts.
- **Customer managed policies**: created by the customer, reusable within the account.
- **Inline policies**: embedded in a single user, group, or role.
- **Resource-based policies**: attached to a resource (S3 bucket policy, KMS key policy); they include a `Principal`.
- **Trust policy**: the resource-based policy on a role that says who may assume it. The role's **permissions policies** say what the assumed role may do.
- **Permissions boundaries**: set the maximum permissions an identity can receive.
- **Evaluation order**: everything starts as an implicit deny. An explicit **Deny** anywhere overrides any Allow. With no Deny, at least one Allow is needed.

### MFA and credentials

- MFA combines something you know (password) with something you have: a virtual authenticator app, a hardware TOTP token, a FIDO security key, or a passkey.
- An IAM password policy sets minimum length and complexity requirements for IAM users.
- If an access key leaks: deactivate or delete it immediately, review CloudTrail, and issue a replacement through a safer method.
- **IAM credential report**: account-wide list of users and the status of their passwords, access keys, and MFA.
- **IAM Access Analyzer**: finds resources shared with entities outside the account or organization, and helps generate least-privilege policies.
- **IAM Policy Simulator**: tests what a policy allows before or after deployment.

## Choosing an identity solution

| Who needs access | Use |
|------------------|-----|
| Employees working across several AWS accounts | **AWS IAM Identity Center** (formerly AWS SSO). Connect your identity source, then assign permission sets to users or groups |
| Applications running on EC2, Lambda, or ECS | Service roles (an **instance profile** delivers the role to EC2) |
| A user in another AWS account | Cross-account IAM role |
| Customers signing in to your web or mobile app | **Amazon Cognito** user pools (sign-in) and identity pools (temporary AWS credentials) |
| Existing corporate identity provider using SAML or OIDC | Identity federation; federated users receive temporary credentials |
| Applications that need Microsoft Active Directory | **AWS Directory Service** |

**Exam tip**: Identity Center = your **workforce**. Cognito = the **end users of your application**. Roles = temporary credentials for workloads and cross-account access.

## Encryption and key management

| Service | Use |
|---------|-----|
| AWS KMS | Managed creation and control of encryption keys; integrates with most AWS services; key use is logged in CloudTrail. Keys can be AWS owned, AWS managed, or customer managed |
| AWS CloudHSM | Dedicated hardware security modules under the customer's control |
| AWS Certificate Manager (ACM) | Provision and renew public TLS certificates for HTTPS on services such as load balancers and CloudFront |
| AWS Secrets Manager | Store secrets and rotate them automatically |
| Systems Manager Parameter Store | Store configuration values and encrypted SecureString parameters |

Encryption in transit uses TLS. With client-side encryption, the customer encrypts data before sending it to AWS.

## Security services and where logs live

| Question | Service or log |
|----------|----------------|
| Is anyone behaving suspiciously (unusual API calls, crypto-mining, communication with malicious hosts)? | Amazon GuardDuty analyzes sources such as CloudTrail, VPC Flow Logs, and DNS logs; agentless and managed |
| Which EC2 instances, container images, or Lambda functions have software vulnerabilities? | Amazon Inspector |
| Show security findings from many services in one place | AWS Security Hub |
| Investigate and graph the root cause of a security incident | Amazon Detective |
| Find personal data stored in S3 | Amazon Macie |
| Block SQL injection, cross-site scripting, or abusive web requests | AWS WAF, attached to CloudFront, Application Load Balancer, API Gateway, and other supported services |
| Absorb DDoS attacks | AWS Shield Standard (included automatically) or Shield Advanced (paid, with expanded protection and a response team) |
| Apply firewall rules consistently across many accounts | AWS Firewall Manager |
| Set permission guardrails for accounts | Service control policies (SCPs) in AWS Organizations |
| Create a governed multi-account landing zone | AWS Control Tower |
| Obtain third-party audit reports or sign agreements | AWS Artifact |
| See which traffic was accepted or rejected in a VPC | VPC Flow Logs |
| Assess object-level requests to a bucket | CloudTrail data events or S3 server access logs |

- **SCPs** limit maximum permissions; they do not grant permissions. They do not restrict the management account.
- AWS provides security information through the AWS Security Center, AWS Knowledge Center, and AWS Security Blog. Third-party security products are available in **AWS Marketplace**.
- Report abusive use of AWS resources (spam, attacks) to the **AWS Trust & Safety** team.
- Customers may perform certain security tests on permitted services without prior approval; other tests require following AWS testing policies.

**Exam tip**: GuardDuty **detects threats**, Inspector **finds vulnerabilities**, Macie **finds sensitive data**, Detective **investigates**, Security Hub **aggregates**.

**Official sources**: [Shared Responsibility Model](https://aws.amazon.com/compliance/shared-responsibility-model/) · [IAM user guide](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html) · [IAM Identity Center](https://docs.aws.amazon.com/singlesignon/latest/userguide/what-is.html)
