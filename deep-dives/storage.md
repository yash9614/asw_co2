# Deep Dive: Amazon S3 and Other Storage Services

Summary notes: [Domain 3](../domains/03-cloud-technology-and-services.md#task-36-identify-aws-storage-services) · Quick tables: [comparisons.md](../comparisons.md#s3-storage-classes-common-exam-distinctions).

## Amazon S3 fundamentals

- S3 stores **objects** in **buckets**. An object = data + key (its name) + metadata + optional tags. Prefixes such as `raw/2027/` organize keys but are not real folders.
- You create a bucket in one Region. General purpose bucket names are unique across AWS accounts in the global namespace (newer account-regional naming options also exist).
- S3 is designed for **11 nines (99.999999999%)** durability. Durability is about not losing data; **availability** is about being able to read it when requested.
- Writes and deletes are strongly consistent: after a successful write, a read returns the latest data.
- Use **multipart upload** for large files. **S3 Transfer Acceleration** speeds up transfers over long distances by routing uploads through CloudFront edge locations.
- S3 can host **static websites** (HTML, CSS, JavaScript). It does not run server-side code. Put CloudFront in front to serve a private bucket.

## Storage classes in detail

| Class | Availability zones | Access | Minimum storage duration | Notes |
|-------|--------------------|--------|--------------------------|-------|
| S3 Standard | 3 or more | Milliseconds | None | Default class; frequent access |
| S3 Intelligent-Tiering | 3 or more | Milliseconds for automatic tiers | None | Moves objects based on usage; small monitoring fee; no retrieval charges |
| S3 Standard-IA | 3 or more | Milliseconds | 30 days | Lower storage price, retrieval fee |
| S3 One Zone-IA | 1 | Milliseconds | 30 days | Cheaper; data is lost if that AZ is lost. Use for re-creatable data |
| S3 Glacier Instant Retrieval | 3 or more | Milliseconds | 90 days | Archive accessed occasionally, such as once a quarter |
| S3 Glacier Flexible Retrieval | 3 or more | Minutes to hours; restore first | 90 days | Expedited, standard, and bulk retrieval options |
| S3 Glacier Deep Archive | 3 or more | Up to 12 hours standard, up to 48 hours bulk; restore first | 180 days | Lowest-cost archive for long-term retention |
| S3 Express One Zone | 1 | Single-digit milliseconds | Not a main exam focus | High-performance class using directory buckets |

Some IA and Glacier classes charge for a minimum object size, so storing many tiny objects there may not save money.

**Exam tip**: Unknown or changing access pattern → Intelligent-Tiering. Predictable aging → lifecycle rules. Archive that must open instantly → Glacier Instant Retrieval. Cheapest storage for data rarely accessed over many years → Deep Archive.

## Lifecycle rules

A lifecycle configuration automates two kinds of actions, filtered by prefix or tags:

- **Transition**: move objects to another storage class (for example, Standard → Standard-IA after 30 days → Glacier Flexible Retrieval after 90 days).
- **Expiration**: delete objects after a set time, remove old noncurrent versions, or abort incomplete multipart uploads.

```mermaid
flowchart LR
    U[Upload: S3 Standard] -->|30 days| IA[S3 Standard-IA]
    IA -->|90 days| G[S3 Glacier Flexible Retrieval]
    G -->|365 days| DA[S3 Glacier Deep Archive]
    DA -->|7 years| E[Expire]
```

The schedule above is an illustrative example; the timings are whatever the bucket owner chooses.

## Versioning, retention, and replication

| Feature | Behavior |
|---------|----------|
| Versioning | Once enabled, keeps every version of an object. Protects against accidental overwrite and deletion. Can be **suspended** but not fully turned off; existing versions remain |
| Delete marker | A normal delete in a versioned bucket adds a delete marker. Removing that marker restores the previous version. Deleting a specific version ID removes it permanently |
| MFA Delete | Requires root user MFA to permanently delete versions or change versioning state |
| S3 Object Lock | Write-once-read-many (WORM) retention or legal hold. **Governance** mode can be overridden by users with special permission; **compliance** mode cannot be overridden by anyone, including root, until retention ends |
| Same-Region Replication (SRR) | Asynchronous automatic copy to a bucket in the same Region, useful for aggregating logs or separating test and production |
| Cross-Region Replication (CRR) | Asynchronous automatic copy to another Region, useful for disaster recovery, lower latency, or compliance copies |

Replication notes:
- Versioning must be enabled on both the source and destination buckets, and S3 needs an IAM role with permission.
- By default, replication copies objects written after it is configured. Use **S3 Batch Replication** for objects that already existed.
- Destination buckets can belong to a different account.
- Each stored version and each replica incurs storage charges; CRR also incurs data transfer charges.

**Exam tip**: Replication is not a substitute for retention rules, and CRR conflicts with requirements to keep all data inside one country unless the destination Region is in that country.

## Encryption and access control

| Option | Who manages the keys | When to choose |
|--------|----------------------|----------------|
| SSE-S3 | Amazon S3 | Default for all new object uploads; no additional charge |
| SSE-KMS | AWS KMS | Need control over key policies, separate permissions, or a CloudTrail audit of key use |
| DSSE-KMS | AWS KMS | Apply two independent layers of server-side encryption |
| SSE-C | Customer supplies keys with each request | Customer keeps the keys outside AWS |
| Client-side encryption | Customer, before upload | Data must be encrypted before it reaches S3 |

- New buckets have **S3 Block Public Access** enabled, and **Object Ownership** set to bucket owner enforced, which disables ACLs.
- Access can come from IAM identity policies, **bucket policies**, and access points. A bucket policy can deny any request that does not use HTTPS.
- A **presigned URL** gives time-limited permission to download or upload a specific object without making the bucket public.
- **S3 Inventory** lists objects and their metadata. **Storage Lens** and **S3 Storage Class Analysis** help analyze usage.

## Block and file storage

| Service | Type | Scope and sharing | Persistence | Typical use |
|---------|------|-------------------|-------------|-------------|
| **Amazon EBS** | Block | Tied to one AZ; normally attached to one instance in that AZ (Multi-Attach is limited to certain volume types) | Persists independently of the instance, depending on delete-on-termination settings | Boot volumes, databases |
| **EC2 instance store** | Block, physically on the host | Only the instance it belongs to | **Temporary**: data is lost when the instance stops, hibernates, or terminates | Cache, buffers, scratch data |
| **Amazon EFS** | Managed NFS file system | Many Linux clients across multiple AZs in a Region; grows and shrinks automatically | Persists independently | Shared web content, containers, Lambda file access |
| **Amazon FSx** | Managed third-party file systems | Shared by compatible clients | Persists independently | Windows File Server (SMB, Active Directory), Lustre (high-performance computing and ML), NetApp ONTAP, OpenZFS |

EBS details:
- **gp3 / gp2**: general purpose SSD. **io2**: provisioned IOPS SSD for demanding databases.
- **st1**: throughput optimized HDD for big data and logs. **sc1**: cold HDD for infrequent access. HDD volumes cannot be boot volumes.
- **EBS snapshots** are incremental and stored in S3-managed storage. A snapshot can be copied to another Region or used to restore a volume in another AZ.
- You are billed for provisioned EBS capacity, whether or not it is full. EFS bills for the storage used.

**Exam tip**: "Shared by many Linux instances" → EFS. "Windows / SMB" → FSx for Windows File Server. "Data disappears on stop" → instance store. The exam guide lists Amazon FSx as in scope but names **FSx for Lustre** as out of scope, so treat Lustre details as optional.

## AWS Storage Gateway

Storage Gateway connects on-premises applications to AWS cloud storage through a virtual or hardware appliance.

| Gateway | Protocol presented on-premises | Where data goes |
|---------|--------------------------------|-----------------|
| Amazon S3 File Gateway | NFS or SMB | Objects in S3, with a local cache; lifecycle rules can archive to Glacier |
| Amazon FSx File Gateway | SMB | Amazon FSx for Windows File Server |
| Volume Gateway: cached volumes | iSCSI block | Primary data in S3; frequently used blocks cached locally |
| Volume Gateway: stored volumes | iSCSI block | Full data stored locally; asynchronous backups to S3 as EBS snapshots |
| Tape Gateway | iSCSI virtual tape library | Virtual tapes in S3 and Glacier, replacing physical tape backups |

## AWS Backup

**AWS Backup** centrally schedules and audits backups across services such as EBS, RDS, DynamoDB, EFS, and FSx using backup plans. Backup Vault Lock helps protect backups from deletion.

## AWS Snow Family (retired for most customers)

Snow devices were physical appliances shipped to customers for offline bulk transfer and edge computing. Snowcone was the smallest, Snowball Edge transferred large datasets and ran local compute, and Snowmobile was a truck-sized service.

- AWS ended support for Snowball in **commercial Regions after December 31, 2026**. Some existing GovCloud (US) and ADC customers with active jobs were excepted.
- AWS recommends **AWS DataSync** for online transfers, **AWS Data Transfer Terminal** for physical transfers, and **AWS Outposts** for local edge computing.
- Older study material may still answer "limited network bandwidth + huge dataset" with Snowball. Recognize that historical meaning, but note that the Snow Family does not appear in the current in-scope services list.

**Official sources**: [S3 storage classes](https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-class-intro.html) · [S3 user guide](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html) · [Storage Gateway](https://aws.amazon.com/storagegateway/) · [Snowball](https://aws.amazon.com/snowball/)
