
![[Pasted image 20221030110733.png]]
## TLDR
AWS Cloudshell can be used to gain quick access to a command line with AWS [[CLI]] preinstalled and Access Keys preconfigured. 
This shell is launched from the AWS Console inside of the web browser.

## Hands-on Lab: Open CloudShell and Check Your Identity

### Goal
Use AWS CloudShell to run AWS CLI commands without installing the CLI locally.

### Prerequisites
- You can sign in to the AWS Console.
- Your IAM user or role has permission to use CloudShell and call basic identity APIs.

### AWS Console Steps
1. Sign in to the AWS Console.
2. Choose a Region in the top navigation bar.
3. Choose the CloudShell icon in the top navigation bar. It looks like a terminal prompt.
4. Wait for the CloudShell environment to start.
5. Run:

```bash
aws sts get-caller-identity
```

6. Run:

```bash
aws configure list
```

### Verify
- `aws sts get-caller-identity` returns your account ID, user ARN, or role ARN.
- `aws configure list` shows that credentials are coming from the CloudShell environment.

### Cleanup
- No AWS resource cleanup is normally required.
- Delete any test files you created inside CloudShell if you do not need them.

### Common Mistakes
- Expecting CloudShell files to behave like permanent application storage.
- Forgetting that CloudShell is Region-specific.
- Running commands in the wrong AWS account because the console is signed in to a different account.

### Exam Tip
CloudShell is useful for quick CLI access from the console. It avoids local access key setup for basic administrative work.
