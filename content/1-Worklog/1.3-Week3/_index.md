---
title: "Week 3 Worklog"
date: 2026-09-28
weight: 3
chapter: false
pre: " <b> 1.3 </b> "
---
### Week 3 Objectives:

- Understand how to build a private network on AWS with Amazon VPC.
- Compare relational (RDS) and NoSQL (DynamoDB) databases to choose the right one for a problem.
- Run the first AWS Lambda function and get familiar with serverless thinking.
- Join AWS community events and learn from the speakers.


### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | ---- | ---------- | --------------- | ------------------ |
| 02 | - Learn VPC components: CIDR, public/private subnets, route tables, and Internet Gateway; redraw the network diagram by hand to remember it. <br> - Create a custom VPC with two subnets in two Availability Zones, attach an Internet Gateway, and configure routes for the public subnet. <br> - Place a test instance in the public subnet and check connectivity from outside. | 28/09/2026 | 28/09/2026 | AWS Docs: VPC User Guide |
| 03 | - Attend AWS Cloud Day and AI Day Hanoi – Watch Party (08:00, 26th Floor, Bitexco Tower, Ho Chi Minh City). <br> - Note the sessions on AI and serverless and pick a few ideas that can be used for the chatbot, such as RAG and cost control. | 29/09/2026 | 29/09/2026 | Event: AWS Cloud Day and AI Day Hanoi – Watch Party |
| 04 | - Compare security groups (stateful) and network ACLs (stateless) through an example for each. <br> - Learn about NAT Gateway for private subnets and note that it is billed hourly, so only build it briefly; use Reachability Analyzer to check the path between two resources. <br> - Delete the VPC and related components after practicing. | 30/09/2026 | 30/09/2026 | AWS Docs: VPC User Guide |
| 05 | - Read about RDS (engines, Multi-AZ, automated backups) and compare it with DynamoDB in data model, pricing, and scalability. <br> - Learn DynamoDB concepts: partition key, items, and on-demand vs. provisioned capacity. <br> - Draw an initial conclusion: looking up legal articles by key fits DynamoDB well. | 01/10/2026 | 01/10/2026 | AWS Docs: RDS User Guide |
| 06 | - Attend the Fireside Chat with Dr. Werner (08:30, 26th Floor, Bitexco Tower, Ho Chi Minh City) and note ideas on system design: keep it simple, fault-tolerant, and operations-minded. <br> - Afternoon: create the first Lambda function in Python, run it with a test event, view its logs in CloudWatch, and read the default execution role. | 02/10/2026 | 02/10/2026 | AWS Docs: Lambda Developer Guide |


### Week 3 Achievements:

- Build a basic VPC with subnets, route tables, and an Internet Gateway, and understand the difference between public and private subnets.
- Distinguish security groups from network ACLs and understand the role and cost of NAT Gateway.
- Know when to choose RDS or DynamoDB, and lean toward DynamoDB for the team's project.
- Run the first Lambda function successfully and read its logs.
- Attend AWS Cloud Day – AI Day Hanoi Watch Party and the Fireside Chat with Dr. Werner.