---
title: "Week 7 Worklog"
date: 2026-10-26
weight: 7
chapter: false
pre: " <b> 1.7 </b> "
---
### Week 7 Objectives:

- Prepare accurate legal content for the knowledge base.
- Build the DynamoDB table and load data with a script.
- Configure least-privilege IAM for Lambda and verify the permissions.


### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | ---- | ---------- | --------------- | ------------------ |
| 02 | - Review the Budget and Free Tier usage and agree on the team's shared Region. <br> - Prepare the article content: short summaries that keep the meaning, split by article, and checked against the official text. | 26/10/2026 | 26/10/2026 | AWS Docs: DynamoDB Developer Guide |
| 03 | - Add keywords for each article, including everyday phrasing such as “consent”, “advertising”, and “data leak”. <br> - Create the LegalArticles table in on-demand mode to avoid paying for unneeded reserved capacity. | 27/10/2026 | 27/10/2026 | AWS Docs: DynamoDB Developer Guide |
| 04 | - Write a Python script using boto3 to load data from a JSON file into the table, run it, and verify with Explore table items. <br> - Run the script a second time to confirm data is overwritten correctly and not duplicated. | 28/10/2026 | 28/10/2026 | AWS Docs: DynamoDB Developer Guide |
| 05 | - Design the Lambda policy: only GetItem, Query, and Scan on the LegalArticles table plus CloudWatch log permissions. <br> - Create the role legal-ai-chat-role, attach the policy, and check it with the IAM Policy Simulator. | 29/10/2026 | 29/10/2026 | AWS Docs: IAM User Guide |
| 06 | - Use the AWS CLI to read the table; try write and delete operations and confirm they are denied. <br> - Remove unneeded permissions and note the standard resource names for the whole team to use consistently. | 30/10/2026 | 30/10/2026 | AWS Docs: IAM User Guide |


### Week 7 Achievements:

- Prepare the article content and check it against the official text.
- Create the LegalArticles table (on-demand) and load data with a script that is safe to rerun.
- Create a least-privilege IAM policy and role for Lambda.
- Confirm by testing that Lambda can only read data and write operations are denied.