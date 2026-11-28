---
title: "Week 11 Worklog"
date: 2026-11-23
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---
### Week 11 Objectives:

- Complete the Proposal and Workshop with the architecture diagram, service rationale, and cost estimate.
- Study improvements for security, retrieval, and monitoring of the system.
- Do a final review and complete all internship deliverables.


### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | ---- | ---------- | --------------- | ------------------ |
| 02 | - Update the Proposal: add the latest architecture diagram, a service table with reasons, and a more detailed risk table. <br> - Add the AWS Pricing Calculator estimate and adjust the cost statements to match the figures. | 23/11/2026 | 23/11/2026 | AWS Pricing Calculator |
| 03 | - Update the Workshop: add the Well-Architected mapping and cost optimization section, and attach CloudWatch logs, metrics, and alarm screenshots as evidence. <br> - Redo the steps from scratch to be sure others can reproduce them, and fix inconsistencies such as Region and resource names. | 24/11/2026 | 24/11/2026 | AWS Well-Architected Framework |
| 04 | - Study Amazon Bedrock Knowledge Bases compared with the current keyword retrieval: pros, cons, and cost. <br> - Study VPC endpoints for DynamoDB and a CloudWatch dashboard that gathers the key metrics; write the future-work section for the Workshop. | 25/11/2026 | 25/11/2026 | AWS Docs: Amazon Bedrock |
| 05 | - Study safer ways to store the Groq API key than an environment variable: Systems Manager Parameter Store (SecureString) or Secrets Manager. <br> - Study API Gateway API keys and usage plans and how to restrict CORS to the website domain; add these points to the Workshop's security section. | 26/11/2026 | 26/11/2026 | AWS Docs: Systems Manager Parameter Store |
| 06 | - Go through the final checklist: attendance, check-in photos for events, and the worklog for every week. <br> - Check Billing and Free Tier to confirm no resources are still running. | 27/11/2026 | 27/11/2026 | AWS Docs: Billing and Cost Management |


### Week 11 Achievements:

- Complete the Proposal with the diagram, service rationale, risk table, and cost estimate.
- Complete the Workshop with Well-Architected mapping, cost optimization, and CloudWatch evidence, with reproducible steps.
- Understand the improvement directions: safer secret storage, API access limits, Knowledge Bases retrieval, and dashboard monitoring.
- Confirm no resources are running and no charges are incurred.