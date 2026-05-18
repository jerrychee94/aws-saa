![[Pasted image 20221101210003.png]]
# VPC Virtual Private Cloud

## TLDR
A stack of AWS resources, more clearly the connectivity and setup options for and between these resources.

## Console Wizard

### Options

#### VPC with public subnet
- single public subnet
- internet gateway
- recommended for simple public facing application

#### VPC withg public and private subnets
- public subnet
- private subnet
- internet gateway
- recommended for 2 tier application

#### VPC with public, private subnets and AWS Site-to-Site [[VPN]]
- public subnet
- private subnet
- virtual private gatway
- internet gateway
- recommended to extend network into the cloud and some resource are internet facing

#### VPC with private subnet and AWS Site-to-Site [[VPN]]
- private subnet
- virtual private gateway
- recommended to extend private network into the cloud

## VPC Endpoint
- privatly connect a VPC to supported services 
- does not require an internet gateway, [[NAT]], [[VPN]] or [[DirectConnect]]
- instances dont require public ip adresses
- uses AWS Private Link as connection Line
- data does not leave AWS while communicatiing
- doesn not support inter region communication

### Interface Endpoint
- eni with private ip adress in the target subnet

### Gateway Endpoint
- only for [[S3]] and [[DynamoDB]]
- gateway which you set as a route target 

## VPC Peering
- connection between 2 VPCs using private adresses
- not transitive
- need to setup route tables

### Transit Gatway
- hub for multiple peering connections
- attach options are, vpc, direct connect gateway or another transit gateway either as peering or vpn
- MTU = max package size
- MTU 85kbs if direct connect or peering vpc
- MTU 15kbs if [[VPN]]
- has a route table
- route propagation
- gives double throughput of virtual private gateway by using ECMP support

## VPC Sharing
- share one or more subnets within other accounts beloning to the same [[AWSOrganisations]]
- every account can only work with the resources they created

## VPC Flow Logs
- Capture Information about IP traffic through your interfacines
- VPC Flow Logs
- Subnet Flow Logs
- ENI Flow Logs

### Other Sources
- [[ELB]]
- [[RDS]]
- [[ElastiCache]]
- [[Redshift]]
- WorkSpaces 
- NATGW
- Transit Gateway
...


### Targets
- [[S3]]
- [[CloudWatch]] Logs
### Information
- ip information
- port information
- action (accept/reject)

### Query
- [[S3]] Athena
- [[CloudWatch]] Logs Insights

## NACL
- not stateful
- firewall on subnet level
- for outbound traffic allow ephemeral ports 32768-65535 (all ports for diffrent services to listen for outbound traffic)

## VPC Traffic Mirroring
- capture and inspect network traffic
- unintrusive
- traffic gets direct to security applicance fleet
- fleet redicet traffic back

## Hands-on Lab: Create a Basic Public and Private VPC

### Goal
Create a VPC with public and private subnets so you can understand where internet-facing and internal resources belong.

### Prerequisites
- You can sign in to the AWS Console.
- Choose one Region and stay in that Region for the whole lab.
- This lab can create chargeable resources if you add a NAT gateway. For a beginner lab, skip the NAT gateway unless you need private subnet internet access.

### AWS Console Steps
1. Open **VPC** in the AWS Console.
2. Choose **Create VPC**.
3. For **Resources to create**, choose **VPC and more**.
4. For **Name tag auto-generation**, enter `saa-vpc-lab`.
5. For **IPv4 CIDR block**, use `10.0.0.0/16`.
6. Choose **No IPv6 CIDR block** for a simple first lab.
7. Set **Number of Availability Zones** to `2`.
8. Set **Number of public subnets** to `2`.
9. Set **Number of private subnets** to `2`.
10. For **NAT gateways**, choose **None** for a no-cost beginner lab.
11. For **VPC endpoints**, choose **None**.
12. Keep DNS options enabled.
13. Choose **Create VPC**.

### Verify
- The VPC exists with CIDR `10.0.0.0/16`.
- There are 2 public subnets and 2 private subnets.
- Public subnet route tables have a route to an internet gateway.
- Private subnet route tables do not have a route to the internet gateway.

### Cleanup
1. Delete any EC2 instances, load balancers, NAT gateways, or endpoints created inside the VPC.
2. Open **VPC** > **Your VPCs**.
3. Select `saa-vpc-lab`.
4. Choose **Actions** > **Delete VPC**.
5. Confirm deletion.

### Common Mistakes
- Creating a NAT gateway for a lab and forgetting it is chargeable.
- Putting a database in a public subnet.
- Thinking a public subnet automatically gives an instance a public IP. The instance still needs public IP assignment.
- Forgetting that route tables decide whether a subnet is public or private.

### Exam Tip
A public subnet has a route to an internet gateway. A private subnet does not. Private subnet outbound internet access usually uses a NAT gateway in a public subnet.
