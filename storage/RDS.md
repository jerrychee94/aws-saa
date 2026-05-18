![[Pasted image 20221101124548.png]]
# RDS

## TLDR
Various  relational databases, manged by aws.

## Features
- scaling capacity (up to set maximum storage, every 6h max, 5 mins needs to be low storage which is less than 10% remaining) this needs to be enabled.
- os patching
- no ssh
- monitoring dashboards
- multi az
- scaling capability

## Read replicas
- up to 5 read replicas
- eventually async replication
- can be promoted to their own database
- no cross az network cost
- cross region cost per network traffic
- can be multi AZ

## Multi AZ
- can be upgraded without downtime
- one dns name
- automatic failover to standby database by switching target ip or dns name
- sync replication
- one db will be standby
- deactive automation mode and take snapshot before modify
- automated backups will be multi region

## RDS Custom
- only for oracle and mssql
- access to underlying database and os
- ssh possible

## Security
- if you need encrpt in transit use ssl/tls by launching the client with the --ssl_ca flag
- can use [[KMS]] to encrypt data at rest

### Option

#### RDS Custom for Oracle
- allows customization to host and os

## Maintenance
- maintenence causes downtime even if the db is multi AZ

## Backups
- daily full backup during maintence window
- transactions logs are backed up by rds every 5 mins
- restory any point in time (5 mins ago)
- 1 to 35 days of retention
- if multi az backups span multi region

### Manual Snapshot
- manual trigger
- retention as log as you want
- pay for the space occupied

### Savings
- take snapshot and delete database
- if you want rds back just restore with snapshot

### Restore
- restore mysql rds database from [[S3]]

## Security
- encrypt at rest with [[KMS]], must be defined at launch time
- if master is not encrypted, read replicas can not be encrypted
- to change from and to encypt use snapshot
- encrypt in flight with tls root certificates client side
- can use [[IAM]] roles to connect to database instead of username and pw on mySQL-compatible DBs
- can use [[SecurityGroup]]
- audit logs can be enabled and be send to [[CloudWatch]]


## RDS Proxy
- fully manged database proxy 
- allows apps to pool and share connection established with the database which allows less connections to database
- improves database performance
- severless
- autoscalling
- high available (multi az)
- reduces rds and aurora failover time by 66%
- enforces iam auth for db and store creds in aws secrets manager
- RDS Proxy is never public and can only be used from within the vpc

## Enhanced Monitoring
[[CloudWatch]] feature for RDS
- RDS child processes
- RDS processes
- OS Processes

## Hands-on Lab: Create a Small RDS Database

### Goal
Create a small RDS database for learning, understand the main settings, then delete it to avoid charges.

### Prerequisites
- You can sign in to the AWS Console.
- You have a VPC with at least 2 Availability Zones.
- You understand RDS can create charges while running and for retained snapshots.

### AWS Console Steps
1. Open **RDS** in the AWS Console.
2. Choose the Region you want to use.
3. Choose **Databases**.
4. Choose **Create database**.
5. Choose **Standard create** if you want to see the important options.
6. Choose an engine such as **MySQL** or **PostgreSQL**.
7. Choose a free-tier or dev/test template if available in your account.
8. For **DB instance identifier**, enter `saa-rds-lab`.
9. Set a master username and password. Store the password securely.
10. For **Instance configuration**, choose a small burstable class for a lab.
11. For **Storage**, keep the minimum practical storage and avoid provisioned IOPS for this lab.
12. Under **Connectivity**, choose your VPC.
13. Choose **Do not connect to an EC2 compute resource** unless you already have an EC2 client instance ready.
14. Set **Public access** to **No** for normal best practice.
15. Choose or create a database security group.
16. Keep backups enabled only if you want to learn backup settings.
17. Choose **Create database**.

### Verify
- The DB status becomes `Available`.
- The database has an endpoint.
- The database is in your selected VPC.
- The security group only allows database access from approved clients, not the whole internet.

### Cleanup
1. Select the DB instance.
2. Choose **Actions** > **Delete**.
3. For a lab, disable final snapshot only if you are sure you do not need it.
4. Confirm deletion.
5. Delete unused subnet groups, security groups, and snapshots if you created them only for the lab.

### Common Mistakes
- Making a database publicly accessible for convenience.
- Forgetting RDS keeps charging while the instance is running.
- Keeping final snapshots you no longer need.
- Opening MySQL or PostgreSQL ports to `0.0.0.0/0`.

### Exam Tip
Use Multi-AZ for high availability, read replicas for read scaling, and backups or snapshots for recovery. Multi-AZ is not the same thing as a read replica.
