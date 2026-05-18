![[Pasted image 20221031105646.png]]
# Direct Connect

## TLDR
Direct connect is a dedicated connection from on premise to aws, which does goes over the internet. 
It is expensive to setup and charged for GB out and in of AWS. It also takes at least a month to setup.

## Use When

- You need consistent network performance from on premises to AWS.
- You need private dedicated connectivity.
- Large amounts of data move regularly between a data center and AWS.
- VPN performance over the public internet is not enough.

## Do Not Use When

- You need a quick setup: use [[VPN]].
- You need encrypted traffic by default: use VPN, or run VPN over Direct Connect.
- You only need private access from VPC to AWS services: use VPC endpoints.

## Components

- Dedicated connection: physical Ethernet port at a Direct Connect location.
- Hosted connection: provisioned through an AWS Direct Connect Partner.
- Virtual interface: logical interface over the connection.
- Private VIF: access private VPC resources.
- Public VIF: access public AWS service endpoints without traversing the public internet from your network.
- Transit VIF: connect to Transit Gateway for many VPCs.

## Resilience

- For production, use redundant Direct Connect connections in separate locations when possible.
- Use VPN as backup if cost or requirements do not justify duplicate Direct Connect.
- Direct Connect Gateway helps connect to VPCs in multiple Regions.

## Exam Clues

- "Consistent bandwidth, dedicated private connection, long setup acceptable" = Direct Connect.
- "Encrypted connection needed quickly" = Site-to-Site VPN.
- "Many VPCs through one hybrid hub" = Direct Connect + Transit Gateway.
