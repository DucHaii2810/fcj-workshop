---
title: "Week 9 Worklog"
date: 2026-11-09
weight: 9
chapter: false
pre: " <b> 1.9 </b> "
---
### Week 9 Objectives:

- Test answer quality and resistance to prompt injection.
- Harden the system and set up monitoring.
- Estimate operating costs and propose optimizations.


### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | ---- | ---------- | --------------- | ------------------ |
| 02 | - Rerun the whole test question set against the real API and build a results table (correct, incorrect, unclear). <br> - Run the prompt-injection group: asking the bot to ignore instructions, reveal the system prompt, or answer out of scope; note the questions that shook the bot. | 09/11/2026 | 09/11/2026 | Groq Docs (console and API) |
| 03 | - Adjust the system prompt and add keywords based on the errors found, then rerun to confirm the fixes. <br> - Cross-check the articles in DynamoDB against the official text once more. | 10/11/2026 | 10/11/2026 | https://hcm-rules.awsfcaj.com/ |
| 04 | - Configure throttling (rate/burst) for stage v1 and send many consecutive requests to confirm the API returns 429. <br> - Review CORS and allow only the necessary origin. | 11/11/2026 | 11/11/2026 | AWS Docs: API Gateway Developer Guide |
| 05 | - Set log retention and create alarms for Lambda errors and high duration that send SNS email, and trigger an error to confirm the email arrives. <br> - Read about the 2025 Personal Data Protection Law and note its impact on the data in use. | 12/11/2026 | 12/11/2026 | AWS Docs: CloudWatch User Guide |
| 06 | - Use the AWS Pricing Calculator to estimate cost by monthly request count, reading the input units carefully. <br> - List optimizations: limit tokens, limit the number of articles per prompt, and keep log retention short. | 13/11/2026 | 13/11/2026 | AWS Pricing Calculator |


### Week 9 Achievements:

- Have a test results table and improve the prompt based on the errors found.
- The bot stays in scope better when facing prompt-injection questions.
- Configure throttling and confirm the API returns 429 when called too fast.
- Set up alarms and receive email alerts when Lambda fails.
- Complete the cost estimate and the list of optimization measures.