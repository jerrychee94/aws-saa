![[Pasted image 20221030233208.png]]
# AWS Lambda

## TLDR
AWS Lambda means you dont care about any infrastructure, you just upload a function to aws. You can than use that function from other services like  [[APIGateway]], [[SNS]] or even [[CLI]]. You upload Lambda code as a zip.

## Features
- Run code serverless
- Pay per compute time
- Scaling is automated
- No charge if not running
- Operates from AWS owned[[VPC]]
- By default only public traffic
- You can enable function [[VPC]] access if you need private resources from your [[VPC]]
- Scale up based on request amount
- Can set custom function timeout
- Can be packaged and deployed as container images

## Drawbacks
- Limited by time SHORT EXECUTIONS
- if you need both private and public resources, you will have to enable [[VPC]] access and use a nat gateway to access the internet

## Security

### Lambda authorizer
- Send additonal info based of bearer token or request context
- Is useful because you can skip having to lookup users inside of your function (you pass the user data)
- Dont pass credentials! (Though you could)

## Compute Power
- Relative to memory allocation which can be manually set

## Lambda Layer
- Zip archive which contains librarties, custom runtime and other dependecies
- A single function can use up to 5 layers
- Can use self created layers or already published ones
- Unzipped size cannot exeed 250mb for a function and all layers which it depends on

## Container Image
- If using an image the image must implement the [[Lambda]] runtime api
- [[ECS]] and Fargate are prefered for this use case

## Price
- Pay per call first 1 mill are free
- 0.20 cent per one million request after
- Pay per duration 400000GB-Seconds per month free (1)
- Price scales up after that depending on gbseconds (more will be cheaper per gbsecond)

(1): GBs = amount of ram multiplied by execution time

## Limits Per Region

### Memory 
- 128MB to 10GB in 1mb increments

### Max Exec Time
- 900 seconds/ 15 mins

### ENV vars
- 4kb for all vars together

### Disk
- 512MB to 10GB

### Concurrency
- 1000 but can be increased

### Deployment

#### Zip Size
- 50 MB

#### Uncompressed With Dependencies
- 250 MB

#### TMP
- can use /tmp to load other files after/on startup

## Hands-on Lab: Create and Test a Lambda Function

### Goal
Create a simple Lambda function in the console, run a test event, and view logs.

### Prerequisites
- You can sign in to the AWS Console.
- Your user or role can create Lambda functions and IAM execution roles.

### AWS Console Steps
1. Open **Lambda** in the AWS Console.
2. Choose **Create function**.
3. Choose **Author from scratch**.
4. For **Function name**, enter `saa-lambda-lab`.
5. For **Runtime**, choose a current Python or Node.js runtime.
6. For **Architecture**, keep the default unless you have a reason to change it.
7. Under **Permissions**, choose **Create a new role with basic Lambda permissions**.
8. Choose **Create function**.
9. In the code editor, keep the default sample code.
10. Choose **Test**.
11. Create a new test event named `hello-test`.
12. Use a simple JSON event:

```json
{
  "name": "Jerry"
}
```

13. Choose **Save**, then **Test**.
14. Open the **Monitor** tab.
15. Choose **View CloudWatch logs**.

### Verify
- The test invocation succeeds.
- The response appears in the console.
- A CloudWatch log stream is created for the function.

### Cleanup
1. Open the Lambda function.
2. Choose **Actions** > **Delete function**.
3. Open **IAM** > **Roles**.
4. Delete the generated Lambda execution role if it is not used by anything else.
5. Open **CloudWatch** > **Log groups** and delete the `/aws/lambda/saa-lambda-lab` log group if you do not need it.

### Common Mistakes
- Forgetting that Lambda needs an execution role.
- Expecting Lambda in a VPC to still have internet access without NAT.
- Increasing memory changes CPU allocation too.
- Leaving CloudWatch log groups around after deleting test functions.

### Exam Tip
Lambda is good for short event-driven work. The max execution time is 15 minutes, so long-running jobs usually need ECS, Batch, Step Functions, or another compute pattern.
