---
title: "Week 2 Worklog"
date: 2026-09-21
weight: 2
chapter: false
pre: " <b> 1.2 </b> "
---
### Week 2 Objectives:

- Understand the AWS IAM permission model and apply the least-privilege principle for each type of user.
- Launch, connect to, and terminate an EC2 instance within the Free Tier limits.
- Get hands-on with Amazon S3: buckets, objects, and versioning.
- Build the habit of cleaning up resources after each lab and checking costs.
- Attend the talkshow and collect ideas for the team's chatbot topic.


### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | ---- | ---------- | --------------- | ------------------ |
| 02 | - Read the IAM documentation and distinguish users, groups, roles, and policies, and how AWS evaluates an access request (Allow/Deny). <br> - Review the security recommendations for the root account: enable MFA and avoid using root for daily work. <br> - Note the difference between AWS managed policies and customer managed policies. | 21/09/2026 | 21/09/2026 | AWS Docs: IAM User Guide |
| 03 | - Create a test group and user, attach a policy that only allows viewing S3, then sign in as that user to check which actions are blocked. <br> - Write a custom JSON policy limited to specific resources and verify it with the IAM Policy Simulator before applying it. <br> - Enable MFA for the test user. | 22/09/2026 | 22/09/2026 | AWS Docs: IAM User Guide |
| 04 | - Learn about IAM roles and temporary credentials, and compare them with long-term access keys. <br> - Configure an AWS CLI profile for an IAM user and run read-only commands (list buckets) to confirm permissions. <br> - Note key-handling rules: never commit keys to Git and rotate them regularly. | 23/09/2026 | 23/09/2026 | AWS Docs: IAM User Guide |
| 05 | - Learn EC2 concepts: instance types, AMIs, key pairs, security groups, and EBS volumes. <br> - Launch a Free Tier instance, open SSH only to my own IP, and connect successfully. <br> - Create an EBS snapshot, then terminate the instance and delete the unused volume and key pair. | 24/09/2026 | 24/09/2026 | AWS Docs: EC2 User Guide |
| 06 | - Create an S3 bucket, upload a file, enable versioning, and overwrite the file to view earlier versions. <br> - Check Block Public Access and read a sample bucket policy. <br> - Review Free Tier usage and the Budget alert, then review and delete all resources created this week. | 25/09/2026 | 25/09/2026 | AWS Docs: S3 User Guide |
| 07 | - Attend the talkshow “The Thinking Behind Building The Bot” (09:00, 26th Floor, Bitexco Tower, Ho Chi Minh City). <br> - Note how the speakers define the problem and the limits of a bot before choosing technology, and compare it with the team's chatbot idea. | 26/09/2026 | 26/09/2026 | Event: Talkshow “The Thinking Behind Building The Bot” |



### Week 2 Achievements:

- Understand how IAM grants permissions and can write and test policies with the Policy Simulator.
- Protect the account with MFA and manage access keys properly when using the AWS CLI.
- Launch, connect via SSH, snapshot, and terminate EC2 safely without leaving extra resources.
- Create an S3 bucket, enable versioning, and understand how to restore earlier object versions.
- Attend the talkshow and record ideas that can be applied to the team's chatbot.