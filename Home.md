# Introduction

The motivation behind this is have a simple, straightforward, and cost-effective email forwarding service for use with one or multiple domains and email addresses.

# Prerequisites

**Setup a domain with SES.**
  * [Verify the domain.](https://docs.aws.amazon.com/ses/latest/DeveloperGuide/verify-domain-procedure.html)
  * Create the necessary DNS records (e.g. [DKIM](https://docs.aws.amazon.com/ses/latest/DeveloperGuide/send-email-authentication-dkim.html), [DMARC](https://docs.aws.amazon.com/ses/latest/DeveloperGuide/send-email-authentication-dmarc.html), [SPF](https://docs.aws.amazon.com/ses/latest/DeveloperGuide/send-email-authentication-spf.html), etc.).
  * Make sure your account is [moved out of the sandbox](https://docs.aws.amazon.com/ses/latest/DeveloperGuide/request-production-access.html).

**Create and/or configure an S3 bucket.**
  * Allow `s3:PutObject` from `ses.amazonaws.com`.

**Create and/or configure an IAM role and/or policy for the Lambda function.**
  * Log to CloudWatch (at least `logs:CreateLogStream` and `logs:PutLogEvents`).
  * Send emails using SES (`ses:SendRawEmail`).
  * Get objects from the S3 bucket (`s3:GetObject`).

These sample policies should give you a clear understanding of what access is required.

<details>
  <summary>Sample S3 bucket policy</summary>

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Principal": {
                "Service": "ses.amazonaws.com"
            },
            "Action": "s3:PutObject",
            "Resource": "arn:aws:s3:::<bucketName>/*",
            "Condition": {
                "StringEquals": {
                    "aws:Referer": "<awsAccountId>"
                }
            }
        }
    ]
}
```

</details>

<details>
  <summary>Sample IAM policy for Lambda function</summary>

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "logs:CreateLogStream",
                "logs:CreateLogGroup",
                "logs:PutLogEvents"
            ],
            "Resource": "*"
        },
        {
            "Effect": "Allow",
            "Action": "s3:GetObject",
            "Resource": "arn:aws:s3:::<bucketName>/*"
        },
        {
            "Effect": "Allow",
            "Action": "ses:SendRawEmail",
            "Resource": "arn:aws:ses:<region>:<awsAccountId>:identity/*"
        }
    ]
}
```

</details>