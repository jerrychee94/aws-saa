# Amazon FSx for Lustre
- high performance file system
- usage, mashine lerning, hpc, video processing and financial modeling
- integrates with S3
- cold data storage to S3
- hot data paralell and distributed

## TLDR

FSx for Lustre is a high-performance parallel file system for workloads such as HPC, machine learning, media processing, and financial modeling.

## Use When

- You need very high throughput and low-latency file access.
- Many compute nodes need parallel access to the same data.
- Data starts in [[S3]] and needs fast file-system processing.
- Workload is temporary and performance-focused.

## Do Not Use When

- You need general Linux shared storage: use [[EFS]].
- You need Windows SMB shares: use [[FSxWindowsFileServer]].
- You need object storage: use [[S3]].

## Exam Clues

- "HPC", "ML training", "parallel file system", "integrates with S3" = FSx for Lustre.
- "Windows file share with Active Directory" = FSx for Windows File Server.
