---
title: "Week 4 Worklog"
date: 20226-10-05
weight: 4
chapter: false
pre: " <b> 1.4 </b> "
---
### Week 4 Objectives:

- Understand how Lambda, API Gateway, DynamoDB, and CloudWatch work together.
- Build a small serverless API that works end to end.
- Understand how to monitor the system and get alerts when errors occur.
- Compare serverless with traditional scaling using a load balancer.


### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | ---- | ---------- | --------------- | ------------------ |
| 02 | - Study Lambda: handler, event/context, Python runtime, environment variables, memory, timeout, and cold starts. <br> - Write a function that receives JSON and returns a result; change memory and timeout to see the effect on run time. | 05/10/2026 | 05/10/2026 | AWS Docs: Lambda Developer Guide |
| 03 | - Create a small DynamoDB table and practice put, get, query, and scan in the console and with boto3. <br> - Learn why scan costs more than query and how to choose a good partition key. <br> - Create an IAM role for Lambda with permissions only on this table. | 06/10/2026 | 06/10/2026 | AWS Docs: DynamoDB Developer Guide |
| 04 | - Compare REST API and HTTP API in features and price, and choose HTTP API for the lab. <br> - Create a route integrated with Lambda and deploy a stage; understand CORS and why browsers block some requests. <br> - Call the route with curl and compare the results. | 07/10/2026 | 07/10/2026 | AWS Docs: API Gateway Developer Guide |
| 05 | - View the Lambda log group, set log retention, and read the Invocations, Errors, Duration, and Throttles metrics. <br> - Create an alarm on Lambda errors that sends an SNS email; trigger an error on purpose to confirm the alert works. | 08/10/2026 | 08/10/2026 | AWS Docs: CloudWatch User Guide |
| 06 | - Combine Lambda, API Gateway, and DynamoDB into a complete lab: POST to save data and GET to read it back. <br> - Read about Elastic Load Balancing and EC2 Auto Scaling to understand traditional scaling and compare it with serverless. <br> - Clean up all resources for the week. | 09/10/2026 | 09/10/2026 | AWS Docs: Elastic Load Balancing |


### Week 4 Achievements:

- Understand how Lambda settings (memory, timeout, environment variables) work and affect behavior.
- Create an HTTP API integrated with Lambda and understand routes, stages, and CORS.
- Read and write DynamoDB with boto3 using least privilege, and know the difference between query and scan.
- Set up a CloudWatch alarm and receive an email alert when errors occur.
- Complete the serverless API lab and understand when serverless fits better than a load balancer with EC2.