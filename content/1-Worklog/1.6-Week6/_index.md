---
title: "Week 6 Worklog"
date: 2026-10-19
weight: 6
chapter: false
pre: " <b> 1.6 </b> "
---
### Week 6 Objectives:

- Design the system prompt and context rules for the chatbot.
- Design the data schema for the legal knowledge base.
- Prepare a test question set to evaluate answer quality.


### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | ---- | ---------- | --------------- | ------------------ |
| 02 | - Read the structure of Decree 13/2023 and mark the articles on personal data, sensitive data, consent, data subject rights, and violations. <br> - List priority articles for the chatbot, with each article's topic and the questions users commonly ask. | 19/10/2026 | 19/10/2026 | https://hcm-rules.awsfcaj.com/ |
| 03 | - Create a Groq account, get an API key, try models in the Playground, and assess latency and Vietnamese quality. <br> - Draft the first system prompt: role, answer in Vietnamese, cite article numbers, and include a disclaimer. | 20/10/2026 | 20/10/2026 | Groq Docs (console and API) |
| 04 | - Add rules to use only the provided context and a standard refusal when there is no legal basis. <br> - Test with out-of-scope questions (tax, labor) and questions that try to push the bot outside the context, and record the results to adjust the prompt. | 21/10/2026 | 21/10/2026 | Groq Docs (console and API) |
| 05 | - Design the LegalArticles table with id, law_name, article_number, content, and keywords, and think about choosing keywords that match naturally written questions. <br> - Decide how to assemble the prompt and limit the number of articles per call to control length and token cost. | 22/10/2026 | 22/10/2026 | AWS Docs: DynamoDB Developer Guide |
| 06 | - Write a test question set in three groups: in scope, out of scope, and real-life situations; run it in the Playground. <br> - Adjust the prompt based on the results and save the final template. | 23/10/2026 | 23/10/2026 | Groq Docs (console and API) |


### Week 6 Achievements:

- Understand the main structure of Decree 13/2023 and select the priority articles.
- Write a system prompt with a role, citation rules, and a refusal when the legal basis is missing.
- Finish the LegalArticles schema and the prompt assembly rules with length limits.
- Have a three-group test question set to reuse in later weeks.