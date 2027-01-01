# Deep Dive: Global Infrastructure, VPC, and Network Security

Summary notes: [Domain 3: global infrastructure](../domains/03-cloud-technology-and-services.md#task-32-define-the-aws-global-infrastructure) · [Domain 3: networks](../domains/03-cloud-technology-and-services.md#task-35-identify-aws-network-services).

## Global infrastructure

| Component | Description |
|-----------|-------------|
| **Region** | A separate geographic area, such as `ap-south-1` (Mumbai) or `eu-west-1` (Ireland). Most services and data are Regional; customers choose where to store content |
| **Availability Zone (AZ)** | One or more discrete data centers with independent power, cooling, and networking. AZs in a Region are connected by low-latency links and separated so that one disaster is unlikely to affect all of them |
| **Edge location / point of presence** | Widely distributed sites used by CloudFront, Global Accelerator, and Route 53 to serve users close to them |
| **Local Zones** | Extension of a Region that places compute and storage near a large city or user population for very low latency |
| **AWS Outposts** | AWS-managed hardware installed in the customer's own facility, using the same AWS APIs |
| **AWS Wavelength** | AWS compute inside 5G telecom networks for ultra-low-latency mobile applications. Listed as out of scope in the current exam guide |

AZ names can map to different physical zones in different accounts; **AZ IDs** identify the same physical zone across accounts.

### Choosing a Region

1. **Compliance and data residency**: legal requirements come first.
2. **Latency**: place workloads near users.
3. **Service availability**: not every service or feature exists in every Region.
4. **Cost**: prices differ between Regions.

### Scope of AWS services

- **Global**: IAM, Route 53, CloudFront, AWS Organizations (and some others).
- **Regional**: S3 buckets, DynamoDB tables, VPCs, Lambda functions.
- **Zonal**: EC2 instances, EBS volumes, subnets.

### High availability versus disaster recovery

- Spread resources across **multiple AZs** to survive the failure of one data center.
- Use **multiple Regions** for disaster recovery from a Regional event, business continuity, or serving users worldwide.
- Disaster recovery strategies, from lowest cost and slowest recovery to highest cost and fastest recovery: **backup and restore → pilot light → warm standby → multi-site active/active**.
- **RTO** = how long recovery may take. **RPO** = how much recent data loss is acceptable.

## VPC components

A VPC is a logically isolated network in one Region with an IP range defined by CIDR blocks (for example, `10.0.0.0/16`). Each account has a **default VPC** in each Region.

| Component | Purpose |
|-----------|---------|
| Subnet | A subdivision of the VPC located in **one AZ** |
| Route table | Rules that decide where subnet traffic goes |
| Internet gateway | Regionally redundant gateway that allows inbound and outbound internet traffic. A subnet is **public** when its route table sends traffic to an internet gateway |
| NAT gateway | Lets instances in a **private** subnet start outbound internet connections (for example, to download patches) while blocking unsolicited inbound connections. Usually placed in a public subnet. NAT is zonal; use one per AZ for resilience |
| Egress-only internet gateway | Outbound-only internet access for IPv6 |
| VPC endpoint | Private connection to AWS services without using the internet. **Gateway endpoints** support S3 and DynamoDB at no additional charge; **interface endpoints** use AWS PrivateLink |
| VPC peering | Private one-to-one connection between two VPCs. Non-transitive: if A peers with B and B with C, A cannot reach C through B |
| AWS Transit Gateway | Hub that connects many VPCs and on-premises networks |
| AWS PrivateLink | Expose or consume a specific service privately across VPCs without exposing the whole network |
| VPC Flow Logs | Capture metadata about accepted and rejected IP traffic; deliver to CloudWatch Logs, S3, or Firehose |

```mermaid
flowchart TB
    Net[Internet] --> IGW[Internet Gateway]
    subgraph VPC["VPC in one Region"]
      subgraph AZ["Availability Zone"]
        subgraph PUB["Public subnet"]
          LB[Load balancer]
          NAT[NAT gateway]
        end
        subgraph PRIV["Private subnet"]
          APP[Application instances]
          DB[(Database)]
        end
      end
      EP[Gateway endpoint]
    end
    IGW --> LB --> APP --> DB
    APP -->|outbound updates| NAT
    NAT -.-> IGW
    APP -->|private access| EP --> S3[(Amazon S3)]
```

## Security groups vs network ACLs

| Aspect | Security group | Network ACL |
|--------|----------------|-------------|
| Applies to | Elastic network interfaces of instances, RDS databases, load balancers, and other resources | Every resource in each associated subnet |
| State | Stateful: replies to allowed traffic are permitted automatically | Stateless: inbound and outbound traffic are checked separately |
| Rule types | Allow only | Allow and deny |
| Evaluation | All rules are evaluated together | Rules are checked in ascending number order; the first match wins |
| New resource default | New security group: no inbound rules, all outbound allowed | Default network ACL: allows all inbound and outbound. Custom network ACL: denies everything until rules are added |
| References | Can reference another security group, for example allow the database only from the application tier | Uses CIDR ranges |
| Blocking a specific IP | Cannot add a deny rule | Add a low-numbered deny rule |

Example exchange: a client connects to a web server on HTTPS (443).
1. Inbound network ACL must allow the client to reach port 443.
2. Inbound security group must allow port 443.
3. The security group automatically allows the response.
4. The outbound network ACL must allow the response to the client's ephemeral port (commonly 1024–65535).

Every network ACL ends with an uneditable default rule (`*`) that denies traffic not matched earlier.

**Exam tip**: To block one malicious IP address, use a **network ACL** (or AWS WAF for web traffic), because security groups cannot deny. A database security group that allows traffic from the **web server's security group** keeps working as web servers scale.

## Hybrid connectivity

| Option | Description | Choose when |
|--------|-------------|-------------|
| **AWS Site-to-Site VPN** | Encrypted IPsec tunnels over the public internet between an on-premises network and AWS | Need a fast, lower-cost setup |
| **AWS Client VPN** | Managed VPN for individual users connecting to AWS or on-premises networks | Remote employees |
| **AWS Direct Connect** | Dedicated private physical connection from a customer location to AWS | Consistent performance, high bandwidth, private connectivity; takes longer to establish |

A Site-to-Site VPN can serve as a backup for Direct Connect.

## DNS and content delivery

**Amazon Route 53** provides DNS, domain registration, and health checks.

| Routing policy | Behavior |
|----------------|----------|
| Simple | One resource or a single set of values |
| Weighted | Split traffic by proportion, useful for canary releases |
| Latency-based | Send users to the Region with the lowest latency |
| Failover | Active-passive; switch when a health check fails |
| Geolocation | Route based on where the user is, for example localized content |
| Geoproximity | Route based on location, with an adjustable bias |
| Multivalue answer | Return several healthy records |

| Service | Main job |
|---------|----------|
| **Amazon CloudFront** | CDN that caches content at edge locations; supports HTTPS, signed URLs, and private S3 origins through origin access control |
| **AWS Global Accelerator** | Provides static anycast IP addresses and routes TCP/UDP traffic over the AWS global network to healthy endpoints; does not cache content |
| **Amazon Route 53** | Resolves domain names and directs DNS queries |

**Official sources**: [AWS global infrastructure](https://aws.amazon.com/about-aws/global-infrastructure/) · [VPC user guide](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html) · [Compare security groups and network ACLs](https://docs.aws.amazon.com/vpc/latest/userguide/infrastructure-security.html)
