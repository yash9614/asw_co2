# CLF-C02 Practice Questions (Original)

These questions are original and aligned to official task statements. They are **not** real exam questions.

### Question 1 (Domain 2.1)
A company is running a web application on Amazon EC2. Who is responsible for patching the guest operating system?

A. AWS  
B. The customer  
C. Shared equally  
D. Amazon Inspector

**Answer: B**  
On EC2 the customer manages the operating system, including patching. AWS manages the underlying infrastructure.

### Question 2 (Domain 3.7 / Data)
A data team wants to run ad-hoc SQL queries on data stored in Amazon S3 without provisioning or managing servers. Which service should they use?

A. Amazon Redshift  
B. Amazon Athena  
C. Amazon EMR  
D. AWS Glue

**Answer: B**  
Amazon Athena is a serverless query service that lets you analyze data in S3 using standard SQL.

### Question 3 (Domain 4.1)
A machine learning team runs large training jobs that can be interrupted and restarted. They want the lowest possible cost. Which EC2 purchasing option is most appropriate?

A. On-Demand Instances  
B. Reserved Instances  
C. Spot Instances  
D. Dedicated Hosts

**Answer: C**  
Spot Instances offer the deepest discounts and are suitable for fault-tolerant or interruptible workloads such as ML training.

### Question 4 (Domain 3.2)
An organization must keep certain data within a specific country for regulatory reasons. Which AWS feature directly addresses this requirement?

A. Security Groups  
B. AWS Region selection  
C. IAM policies  
D. Amazon S3 Cross-Region Replication

**Answer: B**  
Choosing an AWS Region located inside the required country keeps data and processing within those borders.

### Question 5 (Domain 2.3)
A company wants employees in Account A to access resources in Account B without sharing long-term credentials. Which approach is recommended?

A. Create IAM users in both accounts and share access keys  
B. Use IAM cross-account roles  
C. Use the root user of Account B  
D. Enable S3 Cross-Region Replication

**Answer: B**  
Cross-account IAM roles allow users to assume a role and receive temporary credentials via AWS STS.

---

*Add more questions over time. Focus practice on Domains 2 and 3.*
