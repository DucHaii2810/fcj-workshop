---
title: "Event 3"
date: 2026-10-31
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---
# Event Report: “AWS Cloud Architecture, Software Factories, and Career Growth”

### Event Objectives

- Introduce modern cloud architecture, focusing on serverless computing and asynchronous processing, alongside lessons from building "software factories" at scale.
- Provide an opportunity to connect with industry practitioners on career preparation, internships, and open-source contributions.

### Speakers List

- **Thinh Nguyen** – SYL Solution
- **Henry Duc Bui** – CloudThinker
- **Hung Tran** – NAB
- **Dao Luong** – FCAJ
- **Khang Duong** – FCAJ
- **Tuan Tran** – FCAJ

### Key Highlights

- **Software factory:** developing software at scale requires standardized workflows, automation, and lessons learned from teams with real production experience.
- **From university to enterprise:** academic knowledge must be paired with practical skills to meet workplace demands.
- **Lambda Web Functions:** supports direct HTTP requests, handles multiple concurrent requests (128), removes the adapter layer, and bills based on active CPU time, backed by benchmarks comparing it with Docker on EC2/ECS.
- **Amazon SQS:** decouples services using queues for asynchronous processing and flexible scaling, along with common architectural design patterns.
- **Career:** insights into a 3-month AWS internship and how to start and maintain open-source contributions.

### Key Takeaways

- **Technical:** Lambda is advancing rapidly in performance and cost efficiency, while SQS helps prevent system bottlenecks under increasing load.
- **Design:** each task should be evaluated to decide whether it should run synchronously or be placed in a queue.
- **Career:** internships and open-source contributions are two of the most effective ways for newcomers to stand out.

### Applying to the FCAJ Project

Our team's backend uses the `legal-ai-chat-lambda` function to receive requests via API Gateway, and legal documents are stored in the `fcaj-raw-docs` bucket before chunking. From this session, I noted two potential directions to consider: re-measuring Lambda execution time and cost when multiple users send queries simultaneously, and placing an SQS queue between S3 and the processing step if we later ingest large batches of legal documents at once. These are future improvement ideas rather than features already implemented.

### Event Experience

Hearing engineers who have built large-scale systems explain why and when to choose a technology—supported by live benchmark numbers—made the concepts much easier to grasp than simply reading documentation.

### Most Important Lesson

A good system requires choosing the right processing model (synchronous vs. asynchronous), and cloud practitioners need to keep learning continuously through real-world projects and the community.

#### Some event photos
![alt text](Event3_FCAJComunityday_1.jpg) 
![alt text](Event3_FCAJComunityday_2.jpg) 
![alt text](Event3_FCAJComunityday_3.jpg) 
![alt text](Event3_FCAJComunityday_4.jpg)