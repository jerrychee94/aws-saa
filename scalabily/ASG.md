![[Pasted image 20221101113842.png]]
# Auto Scaling Group

## TLDR
A Group of [[EC2]] Instances scaled horizontally, can use an [[ELB]] or work without it if there is no incomming traffic. Can use [[ELB]] or [[EC2]] health checks. Can also be used for [[ECS]] in which case it uses a ecs service as target.

## Features
- scale horizontaly
- scale out and in
- ensure maximum and minimum ec2s
- automaticly register EC2 with load balancer
- if instance is unhealthy it will be terminated and recreated
- set desired capacity

## Launch template
- similar to launch config
- specifies same stuff
- allows for multiple versions of a template
- can mix on demand and spot instances

## Launch configuration
- defines instace configuration (size etc)
- AMI
- instance Type
- key pair
- [[SecurityGroup]]
- block device mapping
- can not be modified but must be swaped if already in use

### [[EC2]] Tencacy
- dedicated before other configs
- Take [[VPC]] tenacy config into account

## Instance States

### Standby
- used for maintance
- wont be terminated if health check fails
- wont recieve traffic

## Termination Order
1. Cost (Spot vs on-demand)
2. oldest launch configuration
3. oldest launch template
4. closest to next billig hour

## Scaling Policies

### Simple
- scale by threshhold values
- must wait for scaling and health check to complete to scale again
- must wait for cooldown period expide to scale again

### Step
- scale by multiple threshold values to diffrent configs

### Scheduled
- scale on predefined time window

### Target Tracking
- scale to match the defined metric (e.g. 50% cpu)
- must not wait for cooldown period

## Scaling Actions

### Rebalancing
Happens when an instance is missing or AZ is changed or Spot schenanigans.
1. Launch new instances
2. Terminate old instances

### Scaling
Happens for health checks
1. Terminate
2. Launch new

## Hands-on Lab: Create an Auto Scaling Group

### Goal
Create an Auto Scaling group from a launch template so EC2 instances can be replaced automatically.

### Prerequisites
- You have a VPC with at least 2 subnets.
- You have a security group for the instances.
- You understand that ASG can launch chargeable EC2 instances.

### AWS Console Steps
1. Open **EC2** in the AWS Console.
2. In the left menu, choose **Launch Templates**.
3. Choose **Create launch template**.
4. Enter name `saa-asg-lt`.
5. Choose an Amazon Linux AMI.
6. Choose a small free-tier eligible instance type if available.
7. Choose a key pair only if you need SSH.
8. Choose a security group that allows the access your app needs.
9. Add user data if you want the instance to install a web server automatically.
10. Create the launch template.
11. In the left menu, choose **Auto Scaling Groups**.
12. Choose **Create Auto Scaling group**.
13. Enter name `saa-asg-lab`.
14. Select the launch template `saa-asg-lt`.
15. Choose the VPC and at least 2 subnets.
16. For a first lab, skip load balancer integration unless you already created an ALB.
17. Set desired capacity `1`, minimum `1`, maximum `2`.
18. For scaling policy, choose no policy for the simplest lab or target tracking if you want to test scaling.
19. Create the Auto Scaling group.

### Verify
- The Auto Scaling group shows desired capacity `1`.
- One EC2 instance launches from the launch template.
- If you terminate the instance manually, the ASG launches a replacement.

### Cleanup
1. Edit the Auto Scaling group and set desired capacity `0`, minimum `0`, maximum `0`.
2. Wait for instances to terminate.
3. Delete the Auto Scaling group.
4. Delete the launch template if it was only for the lab.

### Common Mistakes
- Deleting an instance and being surprised when ASG replaces it.
- Forgetting to set capacity to zero before cleanup.
- Creating the launch template security group in a different VPC.
- Using only one subnet, which reduces availability.

### Exam Tip
ASG maintains desired capacity and replaces unhealthy instances. Use it with ELB for scalable web applications across multiple Availability Zones.
