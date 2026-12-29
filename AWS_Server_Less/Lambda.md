<img width="1001" height="845" alt="image" src="https://github.com/user-attachments/assets/49989431-9ece-491f-a6cb-3410862fdbdb" />AWS Lambda – DevOps learning roadmap:
--------------------------------------

* AWS Lambda is a serverless compute service. You upload your code, configure its runtime and permissions, and AWS runs it when an event triggers it.

What is an execution environment?

* An execution environment is the isolated environment where your Lambda code runs.

Cold start: Lambda initializes a new execution environment before running your handler. This adds startup latency.

Warm start: Lambda reuses an available initialized environment, avoiding the normal initialization work.

Real-world example:

Imagine an e-commerce application.

    - First customer opens the application and invokes Lambda: a cold start may occur.
    • Environment A stays idle: Lambda keeps it alive in the background for a short time.
    - Another customer invokes it while an initialized environment is available: Lambda may reuse that environment.
    - Traffic increases: Lambda creates more environments to handle concurrent requests.
Important: Never depend on an execution environment retaining application state between invocations. Lambda can recycle environments.

<img width="806" height="190" alt="image" src="https://github.com/user-attachments/assets/7efe716e-c0d7-44ea-b565-68d7587f92d9" />


#What is concurrency?

* Concurrency means the number of Lambda function executions running at the same time.
* Lambda can create multiple execution environments to process requests concurrently.

How to calculate concurrency?

<img width="972" height="522" alt="image" src="https://github.com/user-attachments/assets/d5456689-1e66-4971-8a14-df1aa773337f" />

<img width="972" height="522" alt="image" src="https://github.com/user-attachments/assets/59bf8094-1446-48fe-82c2-b7474ade084a" />
<img width="808" height="343" alt="image" src="https://github.com/user-attachments/assets/4617a100-9c08-4e8e-916f-af3da5695b80" />


What is account-level concurrency?

* By default, AWS Lambda provides an account-level concurrency quota of 1,000 concurrent executions per Region. This is shared across Lambda functions in that account and Region. Actual quotas can differ by account. 
AWS Lambda+1


<img width="987" height="747" alt="image" src="https://github.com/user-attachments/assets/7487f5cf-d76c-4b74-b549-820976399d3b" />

What is unreserved concurrency?

* Unreserved concurrency is the shared concurrency pool available to functions that do not have reserved concurrency.
* For the default quota of 1,000, AWS generally keeps 100 units available for functions without explicitly reserved concurrency.
* That means you can allocate up to 900 units as reserved concurrency across functions

What if 1,000 concurrency is not enough?

* Suppose your production application requires 2,500 concurrent executions.

You can request a quota increase:

    1. Open AWS Console.
    2. Navigate to Service Quotas.
    3. Select AWS Lambda.
    4. Find Concurrent executions.
    5. Request a quota increase.
    6. AWS reviews and approves or rejects the request.
The quota is Regional. Increasing it in one Region does not automatically increase it in another.

6. Important additional concept: Requests per second quota

* Concurrency and requests per second are different limits.

* Lambda also enforces a requests-per-second quota related to concurrency. For standard synchronous invocation, the account-level requests-per-second limit is generally 10 times the concurrency quota.

For example, with 1,000 concurrency, the associated limit is generally 10,000 requests per second. 

#AWS Lambda Reserved Concurrency

* Reserved concurrency protects a Lambda function from being starved of capacity by other functions and sets a maximum limit on its concurrent executions.

* Reserved concurrency does two things:

1. Guarantees the function access to its reserved concurrency capacity, subject to the account quota and applicable limits.
2. Prevents that function from scaling above its configured reserved concurrency.

Important: Reserved concurrency does not create a queue. It limits concurrency. Whether failed or throttled requests are retried depends on the invocation source.

For example:

    - Synchronous API Gateway invocation: caller receives a throttling/error response and may need to retry.
    - Asynchronous invocation: Lambda has its own retry and event handling behavior.
    - SQS event source mapping: messages remain in SQS and can be retried according to the event source mapping behavior.

3. Configure reserved concurrency using AWS Console
Follow these steps:

        1. Open AWS Console → Lambda.
        2. Select your Lambda function.
        3. Open Configuration.
        4. Select Concurrency.
        5. Click Edit.
        6. Select Reserve concurrency.
        7. Enter 400.
        8. Save.
<img width="1240" height="657" alt="image" src="https://github.com/user-attachments/assets/829d676c-ed2b-4f3e-bed6-eb31ff8b754a" />

4. Configure using AWS CLI

* Set reserved concurrency to 400:

        aws lambda put-function-concurrency \
          --function-name payment-lambda \
          --reserved-concurrent-executions 400

In terrafrom how we can add resurved_concurrency ?

* To Add: reserved_concurrent_executions = 400
* To Remove: reserved_concurrent_executions = -1

AWS Lambda Provisioned Concurrency

* Provisioned concurrency keeps a specified number of Lambda execution environments initialized and ready to handle requests. Its main purpose is to reduce cold-start latency.

<img width="785" height="475" alt="image" src="https://github.com/user-attachments/assets/5c06542b-4342-4f22-b23f-7adc1b980316" />

<img width="958" height="807" alt="image" src="https://github.com/user-attachments/assets/52a858e1-79ba-4621-af5d-5a61c159e512" />

<img width="1003" height="797" alt="image" src="https://github.com/user-attachments/assets/27d9da37-c24a-4a89-bb9f-24a56f373503" />

<img width="767" height="316" alt="image" src="https://github.com/user-attachments/assets/904228a5-a767-4b8d-8783-25f2bd912fb2" />

Remember this sentence for interviews:

" $LATEST is the mutable development version, published versions provide immutable releases, aliases provide stable names that point to versions, and provisioned concurrency pre-initializes execution environments for a published version or alias."


Topic 6: Lambda with SQS, API Gateway and EventBridge:
------------------------------------------------------

1. Lambda with SQS

* Key point: SQS does not directly push messages to Lambda. Lambda uses an event source mapping to poll the SQS queue.

<img width="1000" height="420" alt="image" src="https://github.com/user-attachments/assets/2c2c7679-c46f-4ebe-97be-3775e804840b" />

How it works

    1. An application sends messages to an SQS queue.
    2. Lambda's event source mapping polls the queue.
    3. It receives a batch of messages.
    4. Lambda executes your handler with that batch.
    5. If processing succeeds, messages are deleted from the queue.
    6. If processing fails, messages can become visible again after the visibility timeout and be retried.

Example: Order processing

* Imagine an e-commerce application receives 1,000 orders.

* Instead of invoking Lambda directly for every order:

        Application
            |
            v
        SQS Queue
            |
            v
        Lambda polls messages
            |
            v
        Process order batch
            |
            v
        Save results to database


Why use SQS?

    - Buffers messages during traffic spikes.
    - Decouples the application from Lambda.
    - Supports retries when processing fails.
    - Helps control how quickly Lambda processes messages.

<img width="922" height="426" alt="image" src="https://github.com/user-attachments/assets/44282284-fcb0-4675-98cf-a09c62dd3c87" />


* An SQS batch contains 10 messages. Lambda successfully processes 9 messages, but 1 message fails.

What happens?

Without partial batch failure reporting:

    1. Lambda receives 10 messages.
    2. It processes 9 successfully.
    3. One message fails.
    4. The batch is considered failed.
    5. After the visibility timeout, the messages can become visible again for retry.

Production solution: Enable **ReportBatchItemFailures** in the SQS event source mapping. Lambda can then report only the failed message, allowing successful messages to be deleted.

Remember:

    - Default batch failure: the whole batch can be retried.
    - Partial batch failure reporting: only failed messages are retried.

2. Lambda with API Gateway

* Key point: API Gateway invokes Lambda synchronously and waits for its response.

<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/6fcff087-3adf-419b-ad47-2255febfcba6" />

How it works

        Client / Browser
               |
               v
        API Gateway
               |
               v
        Lambda Function
               |
               v
        Database
               |
               v
        Lambda response
               |
               v
        API Gateway
               |
               v
        Client receives HTTP response

Example: Payment API

A customer clicks Pay Now.

    1. Client sends an HTTP POST request.
    2. API Gateway receives the request.
    3. API Gateway invokes the payment Lambda.
    4. Lambda validates the payment and processes it.
    5. Lambda returns a response.
    6. API Gateway sends the HTTP response to the client.

Production consideration: If Lambda reaches its concurrency limit, API Gateway can return an HTTP 429 throttling response. The client should have an appropriate retry strategy.

3. Lambda with EventBridge

* Key point: EventBridge routes events to Lambda based on rules. Lambda is invoked asynchronously.

<img width="1461" height="621" alt="image" src="https://github.com/user-attachments/assets/3fa02022-558c-459f-a505-f662d78a513b" />

Example: Daily report generation

    EventBridge Scheduler
            |
            v
    EventBridge Rule
            |
            v
    Lambda Function
            |
            v
    Generate daily report
            |
            v
    Upload report to S3


Other examples:

    - Trigger Lambda when an EC2 instance changes state.
    - Run a scheduled cleanup job.
    - Process events from other AWS services.
    - Start a notification workflow when an order is created.

<img width="973" height="350" alt="image" src="https://github.com/user-attachments/assets/c1e9307c-42ea-4a1a-b7db-eba6f33c8d64" />



Project: Build an order-processing system using SQS and Lambda:
----------------------------------------------------------------

<img width="614" height="325" alt="image" src="https://github.com/user-attachments/assets/f0730dfc-b8d4-4d26-b328-a3740272b6b1" />

Request flow

    1. An application sends an order message to SQS.
    2. SQS stores the message.
    3. Lambda event source mapping polls SQS.
    4. Lambda receives a batch of messages.
    5. Lambda processes the orders.
    6. Successful messages are deleted.
    7. Failed messages are retried.
    8. Messages exceeding the configured receive limit move to the DLQ.

<img width="1011" height="337" alt="image" src="https://github.com/user-attachments/assets/7c5287ba-9057-4be2-9294-6ac0ad3e4e7b" />

Terraform configuration

Create sqs.tf:

    resource "aws_sqs_queue" "orders_dlq" {
      name                      = "orders-dlq"
      message_retention_seconds = 1209600
    }
    
    resource "aws_sqs_queue" "orders" {
      name = "orders-queue"
    
      # Lambda timeout = 30 seconds
      # Visibility timeout = 6 × Lambda timeout
      visibility_timeout_seconds = 180
    
      message_retention_seconds = 345600
    
      redrive_policy = jsonencode({
        deadLetterTargetArn = aws_sqs_queue.orders_dlq.arn
        maxReceiveCount     = 3
      })
    }

<img width="928" height="603" alt="image" src="https://github.com/user-attachments/assets/7bc37d49-9019-4cca-89eb-e487cc0eb5e0" />

* AWS recommends setting the SQS visibility timeout to at least 6 times the Lambda function timeout when using an SQS event source mapping.

<img width="1001" height="845" alt="image" src="https://github.com/user-attachments/assets/2f41b64e-c607-45a9-98bf-02ef2efcda0b" />

2. Understand the SQS event structure

* When SQS invokes Lambda, it sends a batch of messages inside event["Records"].

Example:

    {
      "Records": [
        {
          "messageId": "msg-101",
          "body": "{\"order_id\":\"ORD101\",\"amount\":1500}"
        },
        {
          "messageId": "msg-102",
          "body": "{\"order_id\":\"ORD102\",\"amount\":2500}"
        }
      ]
    }


Important:

    - event["Records"] contains the batch.
    - record["messageId"] identifies a message.
    - record["body"] contains the actual message as a string.
    - json.loads() converts the JSON string into a Python dictionary.
   

3. Important production issue

* Our current code uses raise when one message fails.
* That means the entire batch can fail, causing successfully processed messages to be retried too.
* Later we'll improve this using partial batch failure reporting.

<img width="962" height="711" alt="image" src="https://github.com/user-attachments/assets/94708328-5334-4be0-ba21-003382691233" />

<img width="995" height="573" alt="image" src="https://github.com/user-attachments/assets/9a446f7f-00ae-4b0a-b3de-a2e08ae0e4f8" />

<img width="906" height="568" alt="image" src="https://github.com/user-attachments/assets/2e62bf55-85a5-499a-8584-15595a438bf1" />

Example:

        import json
        
        def lambda_handler(event, context):
        
            batch_item_failures = []
        
            for record in event["Records"]:
        
                try:
                    order = json.loads(record["body"])
        
                    order_id = order["order_id"]
        
                    print(f"Processing {order_id}")
        
                    # Process order here
        
                except Exception as error:
        
                    print(f"Failed: {error}")
        
                    batch_item_failures.append({
                        "itemIdentifier": record["messageId"]
                    })
        
            return {
                "batchItemFailures": batch_item_failures
            }


Now Lambda reports only the failed messages for retry. Successfully processed messages can be deleted.


Add this IAM policy:

    resource "aws_iam_role_policy" "lambda_sqs_policy" {
      name = "lambda-sqs-access"
      role = aws_iam_role.lambda_role.id
    
      policy = jsonencode({
        Version = "2012-10-17"
        Statement = [{
          Effect = "Allow"
          Action = [
            "sqs:ReceiveMessage",
            "sqs:DeleteMessage",
            "sqs:GetQueueAttributes"
          ]
          Resource = aws_sqs_queue.orders.arn
        }]
      })
    }

Add this dependency to the event source mapping:

    depends_on = [
      aws_iam_role_policy.lambda_sqs_policy
    ]


This ensures the polling permissions are created before the event source mapping.
