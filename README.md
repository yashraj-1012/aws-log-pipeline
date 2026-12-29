# AWS Serverless Log Analyzer Pipeline

An event-driven AWS reference project that demonstrates how application logs can be uploaded to Amazon S3, processed by AWS Lambda, and summarized in Amazon DynamoDB.

## Architecture

![AWS Serverless Log Analyzer Pipeline](architecture.png)

~~~text
EC2 instance
    |
    | Upload application log
    v
Amazon S3
    |
    | ObjectCreated event
    v
AWS Lambda — LogAnalyzer
    |
    | Count ERROR / WARNING / INFO
    v
Amazon DynamoDB — LogAnalysis

CloudWatch captures Lambda logs, metrics, and invocation details.
~~~

## AWS services

| Service | Responsibility |
|---|---|
| Amazon EC2 | Generates a log file and uploads it to S3 using AWS CLI |
| Amazon S3 | Stores uploaded log files and emits object-created events |
| AWS Lambda | Reads and analyzes the uploaded file |
| Amazon DynamoDB | Stores the analysis summary |
| AWS IAM | Grants service-to-service permissions |
| Amazon CloudWatch | Provides execution logs and Lambda metrics |

## Processing flow

1. An application log file is generated on an EC2 instance.
2. The EC2 instance uploads the file to the configured S3 bucket.
3. An S3 ObjectCreated event invokes the LogAnalyzer Lambda function.
4. Lambda reads the uploaded object and counts ERROR, WARNING, and INFO entries.
5. Lambda writes the counts and metadata to the LogAnalysis DynamoDB table.
6. Execution details can be reviewed in CloudWatch Logs and metrics.

## Example input

~~~text
INFO: server started
ERROR: disk full
INFO: request ok
ERROR: timeout
WARNING: high memory
INFO: backup done
~~~

## Example analysis result

~~~json
{
  "filename": "app.log",
  "error_count": 2,
  "warning_count": 1,
  "info_count": 3,
  "total_lines": 6
}
~~~

## DynamoDB data model

**Table:** LogAnalysis

**Partition key:** filename (String)

| Attribute | Description |
|---|---|
| filename | S3 object key used for the uploaded log |
| timestamp | Time the analysis was recorded |
| error_count | Number of ERROR entries |
| warning_count | Number of WARNING entries |
| info_count | Number of INFO entries |
| total_lines | Number of lines processed |

## Example Lambda logic

The following is an illustrative handler for the described flow. It expects an S3 event and access to the target S3 bucket and DynamoDB table.

~~~python
import boto3
import json
from datetime import datetime, timezone

s3 = boto3.client("s3")
dynamodb = boto3.resource("dynamodb")
table = dynamodb.Table("LogAnalysis")

def lambda_handler(event, context):
    record = event["Records"][0]["s3"]
    bucket = record["bucket"]["name"]
    key = record["object"]["key"]

    response = s3.get_object(Bucket=bucket, Key=key)
    content = response["Body"].read().decode("utf-8")

    counts = {"ERROR": 0, "WARNING": 0, "INFO": 0}
    lines = content.splitlines()

    for line in lines:
        for level in counts:
            if level in line:
                counts[level] += 1

    table.put_item(Item={
        "filename": key,
        "timestamp": datetime.now(timezone.utc).isoformat(),
        "error_count": counts["ERROR"],
        "warning_count": counts["WARNING"],
        "info_count": counts["INFO"],
        "total_lines": len(lines)
    })

    print(f"Analyzed {key}: {counts}")
    return {"statusCode": 200, "body": json.dumps(counts)}
~~~

## Upload a log from EC2

After configuring the bucket and an EC2 IAM role with the required upload permission:

~~~bash
aws s3 cp app.log s3://YOUR_BUCKET_NAME/app.log
~~~

Example log generation:

~~~bash
printf "INFO: server started\nERROR: disk full\nINFO: request ok\nERROR: timeout\nWARNING: high memory\nINFO: backup done\n" > app.log
~~~

## IAM permissions

Use IAM roles rather than hardcoded access keys.

At a high level:

- EC2 needs permission to upload objects to the intended S3 bucket path.
- Lambda needs permission to read objects from that bucket and write items to the intended DynamoDB table.
- Restrict each policy to the specific resources and actions required.

## Monitoring

Review the Lambda function's CloudWatch log group:

~~~text
/aws/lambda/LogAnalyzer
~~~

Useful signals include invocations, execution duration, errors, and printed analysis results.

## Repository contents

~~~text
aws-log-pipeline/
├── README.md
└── architecture.png
~~~

The repository currently contains the architecture image and this implementation guide. The Lambda handler above is documented example code, not a committed deployable Lambda source file.

## Future improvements

- Add the deployable Lambda source and infrastructure configuration.
- Add support for multiple log formats and safer parsing.
- Add CloudWatch alarms for elevated error counts.
- Add SNS notifications for critical events.
- Add CI/CD deployment automation.
- Add a dashboard for analysis results.

---

**Author:** Yashraj Maddi  
[GitHub](https://github.com/yashraj-1012) · [LinkedIn](https://www.linkedin.com/in/yashraj-maddi00/)
