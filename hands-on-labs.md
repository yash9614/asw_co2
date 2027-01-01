# Hands-on Lab Checklist (Free Tier)

Short labs that reinforce the CLF-C02 domains. None of them require real or sensitive data. For longer portfolio work, continue with the [ML/AI projects](projects-for-ml-ai-aspirants.md).

## Cost-safety rules

- [ ] Check which [AWS Free Tier](https://aws.amazon.com/free/) offer applies to your account. New customers get a credit-based Free plan for up to 6 months; older accounts may have the legacy 12-month offers. **Always free** limits still apply only up to a monthly amount.
- [ ] **Create a budget before creating any resources** (Lab 0). Budget alerts are delayed and do not stop spending unless you configure an action.
- [ ] Choose one Region for all labs and write it down. Most resources are Regional, and resources left in another Region are easy to forget.
- [ ] Tag every resource with `Project=clf-lab` so you can find it later.
- [ ] Use small files and the smallest eligible instance types. Clean up at the end of each lab rather than at the end of the course.
- [ ] Avoid or only read about expensive resources: **NAT gateways**, provisioned databases, load balancers, SageMaker endpoints and notebooks, GPU instances, and idle public IPv4 addresses.
- [ ] Remember that **stopping** an EC2 instance does not stop charges for its EBS volumes, snapshots, or Elastic IP addresses.
- [ ] Never share root credentials or commit access keys to GitHub. Use synthetic data only.
- [ ] If a service is unavailable on your Free plan, read its console pages without creating anything, or skip that lab.

## Lab 0: Secure the account and set spending alerts

- [ ] Enable MFA on the root user; do not create root access keys.
- [ ] Create an administrative user through **IAM Identity Center** and use it for daily work. If you practice with an IAM user, give it only the permissions needed and enable MFA.
- [ ] In **AWS Budgets**, create a monthly cost budget (for example, 5 USD, or a zero-spend budget template) with email alerts for actual and forecasted costs.
- [ ] Optional: create a CloudWatch billing alarm in US East (N. Virginia), where estimated billing metrics are reported.
- [ ] Activate the `Project` tag as a cost allocation tag (optional; activation can take time to appear).
- [ ] Review **Free Tier** usage in the Billing console.

## Lab 1: Identity and CLI access (Domain 2)

- [ ] Review IAM policies: read an AWS managed policy and identify `Effect`, `Action`, and `Resource`.
- [ ] Create an IAM group with read-only access to S3. Optionally add a test user to it and verify that the user cannot upload files. Delete the test user afterward.
- [ ] Use the IAM Policy Simulator to test an allowed and a denied action.
- [ ] Configure the AWS CLI with `aws configure sso` (or temporary credentials) and run:

```bash
aws sts get-caller-identity
aws s3 ls
aws ec2 describe-instances
```

## Lab 2: S3 storage (Domain 3)

- [ ] Create a bucket with a unique name. Keep **Block Public Access** on and leave default encryption enabled.
- [ ] Enable **versioning**, upload a small CSV twice under the same key, and view both versions.
- [ ] Delete the object, observe the delete marker, then restore the object by removing that marker.
- [ ] Add a lifecycle rule that expires old noncurrent versions, and another that aborts incomplete multipart uploads.
- [ ] Generate a short-lived **presigned URL** and open the file in a private browser window.
- [ ] Cleanup: keep the bucket if you continue to Lab 4; otherwise empty all object versions and delete the bucket.

## Lab 3: EC2 and VPC inspection (Domains 2 and 3)

- [ ] Open the default VPC and identify its subnets, route tables, internet gateway, security groups, and network ACLs.
- [ ] Launch one Free Tier-eligible EC2 instance. Prefer **Systems Manager Session Manager** for access; if you allow SSH, restrict it to your own IP address.
- [ ] Attach no extra security group rules to the world (`0.0.0.0/0`), except optionally HTTP for a short test.
- [ ] Inspect the attached EBS volume and note its Availability Zone.
- [ ] View CPU metrics in **CloudWatch** and create a CPU alarm (CloudWatch alarms can have a small cost; delete it afterward).
- [ ] Cleanup: **terminate** the instance and confirm its EBS volume was deleted. Release any Elastic IP addresses.

## Lab 4: Serverless processing (Domain 3)

- [ ] Create a Lambda function with an execution role limited to reading `incoming/` and writing `processed/` in your lab bucket, plus writing logs.
- [ ] Add an S3 event notification for object creation under `incoming/` only, to avoid recursive triggers.
- [ ] Upload a small CSV and check the output and the function's **CloudWatch Logs**.
- [ ] Cleanup: remove the S3 notification, delete the function and its log group, and delete the role if you no longer need it.

## Lab 5: DynamoDB (Domain 3)

- [ ] Create a table with **on-demand** capacity and a simple partition key.
- [ ] Add, read, update, and delete a few items.
- [ ] Cleanup: delete the table (turn off deletion protection first if enabled).

## Lab 6: Query data with Athena (Domain 3)

- [ ] Upload a small CSV to S3 and create a table in Athena, either with SQL or with a Glue crawler (crawlers are billed by run time; delete the crawler afterward).
- [ ] Run a few `SELECT` queries and note the amount of data scanned.
- [ ] Set a separate prefix for Athena query results.
- [ ] Cleanup: delete the Athena results, table, and Glue resources.

## Lab 7: Auditing and monitoring (Domain 2)

- [ ] In **CloudTrail → Event history**, find the events from Labs 2–6. Identify the user, time, source IP, and event name.
- [ ] Open **AWS Health Dashboard**, **Trusted Advisor**, and **IAM Access Analyzer** and read what each shows.
- [ ] Optional: explore AWS Config, GuardDuty, or Inspector in read-only fashion. Enabling them can create charges; disable anything you enable for the lab.

## Lab 8: Infrastructure as code (Domain 3)

- [ ] Create a CloudFormation stack from a template that defines one private S3 bucket, or reuse an AWS sample template.
- [ ] Review the stack's resources and events.
- [ ] Cleanup: delete the stack and confirm the bucket is gone.

## Lab 9: Pretrained AI services (Domain 3)

- [ ] Try a small sample in **Amazon Comprehend** (sentiment analysis) or **Amazon Transcribe** (a short audio clip), within the service's free allowance.
- [ ] Optional: send one short prompt in **Amazon Bedrock** and check token usage.
- [ ] Cleanup: delete any input files, output files, or transcription jobs.

## Lab 10: Cost review (Domain 4)

- [ ] Use the **AWS Pricing Calculator** to estimate the cost of a small web app with two EC2 instances and an S3 bucket.
- [ ] Enable and open **Cost Explorer** and group costs by service. Enabling Cost Explorer for the first time may take up to 24 hours to show data.
- [ ] Compare the estimate with your actual bill.

## Final cleanup checklist

- [ ] Check every Region you used for running instances, EBS volumes, snapshots, Elastic IPs, load balancers, NAT gateways, and database instances.
- [ ] Empty and delete S3 buckets, including all object versions and delete markers.
- [ ] Delete Lambda functions, CloudWatch log groups and alarms, DynamoDB tables, and CloudFormation stacks.
- [ ] Remove test IAM users, unused roles, and any access keys created for practice.
- [ ] Use **AWS Resource Explorer** or the tag search to find resources tagged `Project=clf-lab`.
- [ ] Keep your budget alert active and check the bill again the next day.

**Official sources**: [AWS Free Tier](https://aws.amazon.com/free/) · [Creating a budget](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-create.html) · [IAM Identity Center](https://docs.aws.amazon.com/singlesignon/latest/userguide/what-is.html)
