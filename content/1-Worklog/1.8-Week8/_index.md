---
title: "Week 8 Worklog"
date: 2026-11-02
weight: 8
chapter: false
pre: " <b> 1.8 </b> "
---
### Week 8 Objectives:

- Build and test the backend: Lambda, Groq API, and API Gateway.
- Standardize error handling and review backend security.


### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | ---- | ---------- | --------------- | ------------------ |
| 02 | - Build the skeleton first: create the Lambda legal-ai-chat-lambda (Python 3.12) with a 30-second timeout and the role attached, returning a mock response to check the request path. <br> - Create the HTTP API LegalChatAPI with the route POST /chat, enable CORS, deploy stage v1, and test with curl. | 02/11/2026 | 02/11/2026 | AWS Docs: API Gateway Developer Guide |
| 03 | - Write retrieve_legal_context: extract keywords from the question, score the match against the keywords in the table, and pick the highest-scoring articles. <br> - Try many ways of phrasing questions to tune the scoring. | 03/11/2026 | 03/11/2026 | AWS Docs: Lambda Developer Guide |
| 04 | - Write the prompt assembly (system + context + question) and call the Groq API with GROQ_API_KEY from an environment variable. <br> - Handle Groq timeouts and errors and return a friendly message to the user. | 04/11/2026 | 04/11/2026 | Groq Docs (console and API) |
| 05 | - Add input validation (empty or overly long questions) and standardize the error codes 400, 429, 502, 504, and 500 with clear messages. <br> - Test with curl: a valid question, an empty one, an out-of-scope one, and a simulated wrong key. | 05/11/2026 | 05/11/2026 | AWS Docs: Lambda Developer Guide |
| 06 | - Read the CloudWatch logs, find and fix issues, and observe response times. <br> - Review security: do not log question content, do not expose the API key, keep least privilege; note improvements for the next phase. | 06/11/2026 | 06/11/2026 | AWS Well-Architected Framework |


### Week 8 Achievements:

- Build the complete path from API Gateway to Lambda and Groq.
- Finish the keyword-based retrieval logic and prompt assembly.
- Handle and standardize the main error codes, verified with curl.
- Review security: no user data in logs, protected API key, least privilege.