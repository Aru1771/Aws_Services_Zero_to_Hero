AWS Lambda – DevOps learning roadmap:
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
