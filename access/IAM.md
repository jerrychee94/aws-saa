![[Pasted image 20221030213328.png]]
# Identity and Access Mangment

## TLDR
AWS IAM is a global service. Its used in nearly all other services to control permissions and interaction boundaries in regards to resources and services in your account. Its also required to manage users in your AWS Account or [[AWSOrganisations]]. Permissions come in the form of groups, role and policies.

### Best Practices
- Dont use your root account for anything but account setup
- One physical users should also be one AWS user
- Assign users to groups and assign permissions to groups
- Use a password policy to prevent weak passwords
- Use and enforce MFA
- Use roles for services
- Use access keys for accessing services 
- Audit permissons with IAM Credential Report
- Never share keys or user 
- Use least privilege principle

## Users
- Real persons
- Can have multiple or no groups
## Groups
- Collection of users
- One group can have multiple users
## Roles
- intended to be used by AWS Services
- can be used to access cross account resources

## Permission Boundary
- maximum permission employees can grant to other entities
- uses managed policies
- is attached to principal (which is the AWS Account)
- can only be set on users and roles

## Policies
- Handles permissions
- Attached to group, user or role as a json document.
- Should use least privilege principle
- If a user has multiple groups his permissions will be the composition of all policies of all groups
- Deny always overwrites any alow
```json
{
    "Version":"date", //required
    "Id":"string", //optional
    "Statement": [ // atleast 1 required
        {
            "Sid": "", // statement id optional
            "Effect" : "", // Allow | Deny
            "Principal" : "", // which account/user/role this should be applied to (only if used to attach to a resource)
            "Action": [ // list of actions to deny or allow 
                "s3:putObject"
            ],
            "Resource":["mybucket/*"], // list of resource for which the actions are applied to
            "Condition": []//list of conditions for when this policy is applied, optional
        }
    ]
}
```
### IAM Policy Conditions
```json
"Condition": { "NumericLessThanEquals": {"aws:MultiFactorAuthAge": "3600"} }
```
- restrict by client IP
- restrict by target region
- restrict by tag(user and ressouce)
- force mfa
- account org
### Trust Policy
- Defines/Limits which resource an asume the IAM role

## Password Policy

### Password limitations
- minimum length
- include uppercase
- include lowercase
- include non alphanumeric
- numbers
- no reuse
### Other Features
- deny or allow pw change by user himself
- expiration date 

## MFA

### Virtual MFA Device
- Google Auth
- Authy

### U2F (Universal 2nd Factor Security Key)
- 3rd Party device
- support multiple users for one device

### Hardware Key FOB MFA Device
- 3rd Party

### Hardware Key FOB MFA Device for US Gov Cloud
- 3rd Party

## IAM Security Tools

### IAM Credentials Report
- Report of all  Accounts Users and credential status (pw, accesskeys, mfa etc)

### IAM Access Advisor
- target a single user or resource and get the info of all service permissions and when that service was lastly accessed
- can be used to revise policies and roles

## Roles vs Resource Based Policies
- when you assume a role, you give up all previous persmissions
- Resource based if a Iam entity needs to do multiple things on diffrent accounts

### [[EventBride]]
- when [[EventBride]] runs any task it needs access for the target service
- some service support iam some use resource based policies

### Cross Account
- attach policy to a resouce ([[S3]])
- use a role as a proxy (give role access)

## Hands-on Lab: Create an Admin User and Enable MFA

### Goal
Create a daily-use IAM user with administrator access, enable MFA, and stop using the root account for normal work.

### Prerequisites
- You can sign in to the AWS account as root or as an existing administrator.
- You have an authenticator app, such as Google Authenticator, Authy, Microsoft Authenticator, or 1Password.

### AWS Console Steps
1. Sign in to the AWS Console.
2. Open **IAM**.
3. In the left menu, choose **Users**.
4. Choose **Create user**.
5. Enter a user name, for example `admin-jerry`.
6. Select **Provide user access to the AWS Management Console**.
7. Choose **I want to create an IAM user**.
8. Choose an auto-generated password or set a custom password.
9. Keep **Users must create a new password at next sign-in** enabled if another person will use the account.
10. Choose **Next**.
11. Choose **Add user to group**.
12. Choose **Create group**.
13. Name the group `Administrators`.
14. Attach the `AdministratorAccess` policy.
15. Create the group, select it, then create the user.
16. Save the console sign-in URL and temporary password in a secure password manager.
17. Sign out from root and sign in as the new IAM user.
18. Open **IAM** > **Users** > your user > **Security credentials**.
19. Under **Multi-factor authentication**, choose **Assign MFA device**.
20. Choose **Authenticator app**, scan the QR code, enter two consecutive MFA codes, then assign the device.

### Verify
- You can sign in with the IAM user.
- The IAM user has MFA enabled.
- The root account is no longer needed for normal console work.

### Cleanup
- Do not delete the admin user if this is your only administrator.
- Store the root account password and MFA recovery codes securely.

### Common Mistakes
- Using root for daily work.
- Creating access keys when you only need console access.
- Giving every user `AdministratorAccess` instead of using groups and least privilege.
- Forgetting MFA on both root and administrator users.

### Exam Tip
For the exam, prefer roles for AWS services and temporary access. IAM users are for human or legacy long-term access, and root should be locked down with MFA.
