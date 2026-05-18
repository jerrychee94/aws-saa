# Bastion Server And Private Access

A bastion server is a controlled jump box used to access private servers that are not exposed to the public internet.

## Simple Mental Model

```text
Your laptop
   -> Bastion server in public subnet
   -> Private EC2 instance in private subnet
```

The private server has no public IP. You reach it through the bastion.

```mermaid
flowchart TD
    LAPTOP[Your Laptop] -->|SSH from trusted IP| BASTION[Bastion EC2 Public Subnet]
    BASTION -->|SSH private IP| APP[Private EC2 App Server]
    APP --> DB[(Private Database)]
```

## Purpose

You use a bastion when your real application servers, worker servers, or databases are inside private subnets.

Bad pattern:

```text
Internet
   -> App server public IP
   -> Database public endpoint
```

Better pattern:

```text
Internet
   -> Bastion only
   -> Private app/database servers
```

This reduces the attack surface.

## Typical AWS Setup

```text
VPC
├── Public Subnet
│   └── Bastion EC2
│       └── Public IP
│
└── Private Subnet
    ├── App EC2
    └── Database
```

```mermaid
flowchart TB
    subgraph VPC[VPC]
        subgraph PUB[Public Subnet]
            B[Bastion EC2]
            ALB[Public ALB]
        end
        subgraph PRIV[Private Subnet]
            APP1[App EC2 1]
            APP2[App EC2 2]
            RDS[(RDS Database)]
        end
    end

    ADMIN[Admin Laptop] --> B
    USERS[Users] --> ALB
    ALB --> APP1
    ALB --> APP2
    B --> APP1
    B --> APP2
    APP1 --> RDS
    APP2 --> RDS
```

## Security Group Design

Bastion security group:

```text
Inbound:
  SSH 22 from your office IP / VPN IP only

Outbound:
  SSH 22 to private server security group
```

Private app security group:

```text
Inbound:
  SSH 22 from bastion security group only
  App port from ALB security group only

Outbound:
  Required app dependencies only
```

Database security group:

```text
Inbound:
  DB port from app security group only

No public access
```

## Real Scenario

You run an ecommerce app:

```text
CloudFront
   -> ALB
   -> App EC2 instances in private subnet
   -> RDS database in private subnet
```

The app is broken in production and you need to inspect logs on one private EC2 instance.

Without a bastion or SSM:

```text
You cannot SSH in because the instance has no public IP.
```

With a bastion:

```text
ssh ec2-user@bastion-public-ip
ssh ec2-user@private-app-ip
```

Or using SSH jump:

```bash
ssh -J ec2-user@bastion-public-ip ec2-user@private-app-ip
```

```mermaid
sequenceDiagram
    participant Admin
    participant Bastion
    participant PrivateEC2
    participant RDS

    Admin->>Bastion: SSH using key or certificate
    Bastion->>PrivateEC2: SSH to private IP
    PrivateEC2->>RDS: App connects to database
    RDS-->>PrivateEC2: Database response
```

## Modern Alternative: SSM Session Manager

For many modern AWS setups, prefer AWS Systems Manager Session Manager instead of a bastion.

```text
Your laptop
   -> AWS Systems Manager
   -> Private EC2 instance
```

Benefits:

- No inbound SSH port required
- No public IP required
- Access controlled by IAM
- Sessions can be logged to CloudWatch or S3
- Easier auditing
- Less server maintenance

```mermaid
flowchart TD
    ADMIN[Admin Laptop] --> IAM[IAM Auth]
    IAM --> SSM[AWS Systems Manager Session Manager]
    SSM --> AGENT[SSM Agent on Private EC2]
    AGENT --> EC2[Private EC2 No Public IP]
    SSM --> LOGS[CloudWatch or S3 Session Logs]
```

## Bastion vs SSM

| Option | When To Use |
|---|---|
| Bastion server | You need traditional SSH workflows or legacy tooling |
| SSM Session Manager | You want stronger default security and IAM-based access |
| VPN | Many engineers need private network access |
| Public SSH on every server | Avoid this |

## Hardening A Bastion

If you use a bastion:

- Allow SSH only from trusted IPs
- Disable password login
- Use SSH keys or short-lived certificates
- Patch it regularly
- Log access
- Use MFA where possible
- Keep it minimal, with no app code or secrets
- Do not use it as a general-purpose server

## Rule Of Thumb

Best modern default:

```text
Use SSM Session Manager
```

Acceptable:

```text
Use one locked-down bastion
```

Avoid:

```text
Public SSH on every server
```

## Common Mistake

Opening SSH from anywhere:

```text
0.0.0.0/0 -> port 22
```

This invites constant scanning and brute-force attempts.

At minimum, restrict SSH to your known IP or VPN range.

## Practical Decision

For a new AWS project, choose this order:

1. Use [[SystemsManager]] Session Manager if [[EC2]] access is needed.
2. Use a bastion only if SSH tooling or legacy workflows require it.
3. Use [[VPN]] if many private services need network-level access.
4. Avoid exposing private servers directly to the internet.

## Related vault notes

[[VPC]], [[NAT]], [[SecurityGroup]], [[EC2]], [[ELB]], [[RDS]], [[Cloudfront]], [[SystemsManager]], [[IAM]], [[CloudWatch]], [[S3]], [[VPN]], [[CLI]], [[EC2InstanceConnect]].
