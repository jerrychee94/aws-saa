# Amazon FsX for Windows File Server
- fully managed
- highly reliaable
- SMB protocol
- AD Integration
- supports SMB (Windows)

## TLDR

Managed Windows file system using SMB. Use it for Windows applications that need shared file storage.

## Use When

- Windows workloads need SMB file shares.
- Applications require NTFS permissions.
- Integration with Microsoft Active Directory is required.
- You are migrating Windows file servers to AWS.

## Do Not Use When

- Linux workloads need NFS/POSIX shared storage: use [[EFS]].
- HPC needs a parallel file system: use [[FSxLustre]].
- Object storage is enough: use [[S3]].

## Features

- Supports Multi-AZ deployments.
- Supports backups.
- Integrates with AWS Managed Microsoft AD or self-managed AD.
- Can be accessed from EC2, WorkSpaces, and on-prem clients over VPN or Direct Connect.

## Exam Clues

- "Windows file share", "SMB", "Active Directory", "NTFS" = FSx for Windows File Server.
