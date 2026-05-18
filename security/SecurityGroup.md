- only allow rules
- refrence ip or other sg
- essential a firewall
- access to ports
- autherized ip ranges
- inbound and outbound
- one group to many instances
- vpc and region bound
- is not on the ec2 but before
- use seperate sg for ssh access
- time out usually means sg issue
- connection refused application or server error
- default all inbound is blocked all outbound allowed
- stateful, if traffic is allowed out its allowed back in

## Hands-on Lab: Create a Security Group for Web and SSH Access

### Goal
Create a security group that allows SSH from your IP and HTTP from the internet.

### Prerequisites
- You can sign in to the AWS Console.
- You have a VPC in the selected Region.
- Use this security group only for a test EC2 web server.

### AWS Console Steps
1. Open **EC2** in the AWS Console.
2. In the left menu, choose **Security Groups**.
3. Choose **Create security group**.
4. For **Security group name**, enter `saa-web-ssh-lab-sg`.
5. Add a description, for example `Lab web server access`.
6. Choose the same VPC where your EC2 instance will run.
7. Under **Inbound rules**, add:
   - Type: `SSH`, Source: `My IP`
   - Type: `HTTP`, Source: `Anywhere-IPv4`
8. Keep outbound rule as **All traffic** to `0.0.0.0/0` for this beginner lab.
9. Choose **Create security group**.

### Verify
- The security group exists in the correct VPC.
- Inbound rules include SSH from your IP and HTTP from the internet.
- Outbound allows the instance to reach package repositories and external services.

### Cleanup
1. Detach the security group from any EC2 instances or network interfaces.
2. Delete the security group.

### Common Mistakes
- Creating the security group in the wrong VPC.
- Allowing SSH from `0.0.0.0/0`.
- Forgetting security groups are stateful.
- Troubleshooting a timeout as an app issue when it is often a security group or route issue.

### Exam Tip
Security groups are stateful and only have allow rules. NACLs are stateless and support allow and deny rules.
