---
title: "Week 5 Worklog"
date: 2026-10-12
weight: 5
chapter: false
pre: " <b> 1.5 </b> "
---
### Week 5 Objectives:

- Finalize the workshop project topic and scope with the team.
- Choose an architecture and AWS services that fit the Free Tier budget, with clear reasons.
- Complete the first draft of the Proposal.


### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | ---- | ---------- | --------------- | ------------------ |
| 02 | - Team meeting to settle the idea: a chatbot for looking up Decree 13/2023/ND-CP, aimed at small businesses and people in charge of data. <br> - Define the scope: answer only within the selected articles and do not replace legal advice. <br> - List functional and non-functional requirements such as low cost, fast responses, and safety. | 12/10/2026 | 12/10/2026 | https://hcm-rules.awsfcaj.com/ |
| 03 | - Learn RAG: the retrieve-then-generate steps and the risk of the model “inventing” legal articles. <br> - Compare LLM options (Bedrock and Groq) on price, latency, and free quota. <br> - Weigh keyword retrieval against vector search and choose keywords because the data is small and no extra paid service is needed. | 13/10/2026 | 13/10/2026 | Groq Docs (console and API) |
| 04 | - Put two architectures side by side: EC2 + RDS + ALB and serverless (API Gateway, Lambda, DynamoDB); build a comparison table for cost, operations, scalability, and maintenance effort. <br> - Choose serverless and write the reason for each service. | 14/10/2026 | 14/10/2026 | AWS Well-Architected Framework |
| 05 | - Draw the architecture diagram and number the data flow from the user's question to the answer. <br> - Write the Executive Summary and Problem Statement of the Proposal. | 15/10/2026 | 15/10/2026 | https://hcm-rules.awsfcaj.com/ |
| 06 | - Write the Technical Implementation, Timeline, Budget, Risks, and Expected Outcomes sections. <br> - Send the draft to mentors and teammates and note the feedback to address. | 16/10/2026 | 16/10/2026 | https://hcm-rules.awsfcaj.com/ |


### Week 5 Achievements:

- Settle on the Decree 13/2023 chatbot topic with its scope and target users.
- Choose keyword-based RAG with Groq as the LLM, with comparisons against other options.
- Build a comparison table of EC2 + RDS + ALB versus serverless and explain why serverless was chosen.
- Complete the architecture diagram, data flow, and first Proposal draft.