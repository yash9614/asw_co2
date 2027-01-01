# Key Comparison Tables (High-Yield for CLF-C02)

These tables appear frequently in practice questions and real-exam scenarios.

## Security Groups vs Network ACLs

| Feature | Security Groups | Network ACLs |
|---------|-----------------|--------------|
| Level | Instance / ENI | Subnet |
| State | Stateful (return traffic auto-allowed) | Stateless (must allow both directions) |
| Default | Deny all inbound, allow all outbound | Allow all inbound & outbound |
| Rules | Allow rules only | Allow and Deny rules |
| Best for | Primary instance-level control | Additional subnet-level filtering |

**More detail**: New security groups deny inbound traffic and allow outbound traffic; the default network ACL allows all traffic, whereas a newly created custom network ACL denies all traffic. See [Security groups vs network ACLs in detail](deep-dives/networking-and-global-infrastructure.md#security-groups-vs-network-acls).

## S3 Storage Classes (Common Exam Distinctions)

| Class | Access Frequency | Retrieval | Cost | Typical Use |
|-------|------------------|-----------|------|-------------|
| Standard | Frequent | Instant | Highest | Active data, websites |
| Standard-IA | Infrequent | Instant | Lower | Backups, older data |
| One Zone-IA | Infrequent | Instant | Lower | Non-critical, single AZ OK |
| Intelligent-Tiering | Unknown / changing | Instant | Auto-optimized | Unpredictable access |
| Glacier Instant | Rare | Milliseconds | Low | Archive needing fast access |
| Glacier Flexible | Rare | Minutes to hours | Very low | Long-term archive |
| Glacier Deep Archive | Rare | Hours | Lowest | Compliance / long retention |

## EC2 Pricing Models

| Model | Commitment | Discount | Interruptible? | Best For |
|-------|------------|----------|----------------|----------|
| On-Demand | None | None | No | Variable / unpredictable |
| Reserved Instances | 1 or 3 years | Up to ~72% | No | Steady-state |
| Savings Plans | 1 or 3 years (compute) | Similar to RI | No | Flexible compute |
| Spot | None | Up to ~90% | Yes | Fault-tolerant, batch, ML training |
| Dedicated | Various | Varies | No | Compliance / licensing |

## Shared Responsibility Examples by Service Type

| Service Type | AWS Owns | Customer Owns |
|--------------|----------|---------------|
| IaaS (EC2) | Hardware, hypervisor, physical security, network | OS, apps, data, IAM, firewalls, patches |
| PaaS (RDS, Elastic Beanstalk) | OS, patching, managed engine | Data, schema, access control, some config |
| Serverless (Lambda, DynamoDB, S3) | Infrastructure, scaling, most patching | Data, IAM permissions, application logic, encryption choices |

## Database Quick Selector

| Need | Prefer |
|------|--------|
| Relational, managed MySQL/PostgreSQL | RDS or Aurora |
| Serverless key-value / document at scale | DynamoDB |
| In-memory caching | ElastiCache |
| Data warehouse / analytics | Redshift |
| Graph relationships | Neptune |

These tables complement the domain notes. Always cross-check current AWS documentation for the latest limits and features.

## Further Comparison Details

- [S3 storage classes, encryption, and replication](deep-dives/storage.md)
- [EC2 purchasing options, including capacity reservations](deep-dives/compute-and-serverless.md#purchasing-options)
- [Shared responsibility across more service types](deep-dives/security-and-iam.md#shared-responsibility-by-service-type)
