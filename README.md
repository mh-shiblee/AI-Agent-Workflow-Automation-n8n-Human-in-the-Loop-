# AI Agent Workflow Automation (n8n + Human-in-the-Loop)

An AI-driven automation workflow that generates brand-consistent social media posts, routes them through human review, and publishes to mock Facebook and Instagram endpoints — built entirely on n8n cloud.

---

## Workflow Overview

```
Form Trigger → LLM Content Generation → Image Card Compositing → Gmail HITL Review → Mock Publishing
```

1. **Input** — User submits a post topic and scheduled date/time via an n8n hosted form
2. **Content Generation** — Groq LLM (llama-3.1-8b-instant) generates a 90–150 word social media post
3. **Image Compositing** — A branded image card is programmatically generated using hcti.io with a fixed template (logo top-right, topic title lower-center)
4. **Human-in-the-Loop** — The post text and image are sent to a reviewer via Gmail. The workflow pauses until the reviewer edits, approves, or rejects the content
5. **Publishing** — On approval, the post is published to mock Facebook and Instagram endpoints via HTTP POST

---

## Tools & Services

| Tool                            | Purpose                                          |
| ------------------------------- | ------------------------------------------------ |
| n8n Cloud                       | Workflow orchestration                           |
| Groq API (llama-3.1-8b-instant) | LLM text generation                              |
| hcti.io                         | HTML-to-image conversion for brand card          |
| Gmail (n8n HITL node)           | Human review notification and response           |
| RequestBin                      | Mock Facebook and Instagram publishing endpoints |

---

## Workflow Nodes

| Node               | Type         | Description                                       |
| ------------------ | ------------ | ------------------------------------------------- |
| On Form Submission | Trigger      | Accepts post topic and scheduled date from user   |
| Groq LLM           | HTTP Request | Calls Groq API to generate 90–150 word post copy  |
| Build Image Card   | Code         | Generates branded HTML with logo and topic title  |
| hcti.io            | HTTP Request | Converts HTML to PNG image card                   |
| Gmail HITL         | Human Review | Sends post + image to reviewer, pauses workflow   |
| IF                 | Logic        | Branches on Approve or Reject decision            |
| Mock Facebook      | HTTP Request | POSTs approved content to mock Facebook endpoint  |
| Mock Instagram     | HTTP Request | POSTs approved content to mock Instagram endpoint |
| Stop and Error     | Stop         | Halts workflow if content is rejected             |

---

## Image Card Template

The image card is programmatically generated on every run using a fixed template structure:

- **Brand logo** — positioned top-right corner
- **Post topic title** — positioned lower-center
- **Accent line** — decorative line beneath the title
- **Background** — consistent brand gradient (white → light blue → deep blue)

This approach guarantees brand consistency on every run without relying on unpredictable AI image generation.

---

## Human-in-the-Loop Flow

1. Workflow generates post text and image card
2. Gmail node sends the reviewer an email with the image and a review link
3. Reviewer clicks the link → opens an n8n hosted form
4. Form shows the generated post text (editable), image URL, and an Approve/Reject dropdown
5. On submission the workflow resumes automatically
6. IF node checks the decision and routes accordingly

---

## Setup Instructions

### Prerequisites

- n8n Cloud account (free tier)
- Groq API key — [console.groq.com](https://console.groq.com)
- hcti.io account — [htmlcsstoimage.com](https://htmlcsstoimage.com)
- Gmail account connected to n8n
- RequestBin URLs for mock endpoints — [requestbin.com](https://requestbin.com)

### Steps

1. **Import the workflow**
   - Open n8n Cloud
   - Go to Workflows → Import
   - Upload `workflow.json`

2. **Add credentials**
   - Groq API key → add as HTTP Request header `Authorization: Bearer YOUR_KEY`
   - hcti.io → add User ID and API Key as Basic Auth on the hcti HTTP Request node
   - Gmail → connect via n8n OAuth

3. **Set mock endpoints**
   - Go to requestbin.com and create two endpoints
   - Paste the URLs into the Mock Facebook and Mock Instagram HTTP Request nodes

4. **Activate and test**
   - Click the workflow URL to open the input form
   - Submit a topic and scheduled date
   - Check your Gmail for the review email
   - Approve the post and verify the mock endpoints received the data

---

## Screenshots

| Screenshot                       | Description                                     |
| -------------------------------- | ----------------------------------------------- |
| `screenshots/01-form.png`        | Input form with topic and scheduled date fields |
| `screenshots/02-workflow.png`    | Full workflow canvas                            |
| `screenshots/03-email.png`       | HITL review email received in Gmail             |
| `screenshots/04-review-form.png` | Reviewer edit and approve/reject form           |
| `screenshots/05-image-card.png`  | Generated branded image card                    |
| `screenshots/06-mock-api.png`    | RequestBin showing published post data          |

---

## Project Structure

```
├── workflow.json          # Exported n8n workflow
├── README.md              # This file
└── screenshots/
    ├── 01-form.png
    ├── 02-workflow.png
    ├── 03-email.png
    ├── 04-review-form.png
    ├── 05-image-card.png
    └── 06-mock-api.png
```

---
