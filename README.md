# AI-Powered Email Classification & Reply Drafting Automation

An automated email assistant built with **n8n**, **Groq LLM**, **Gmail**, and **Google Drive**. It classifies incoming emails, retrieves relevant information from a personal knowledge base, and generates contextual reply drafts for human review.

## Workflow Architecture

```mermaid
flowchart TD
    A[Gmail Trigger] --> B[Google Drive KB Retrieval]
    B --> C[Extract Documents]
    C --> D[Combine Knowledge Base]
    D --> E[Merge Email + Knowledge]
    E --> F[AI Email Classifier]
    F --> G[LLM Reply Generation]
    G --> H[Create Gmail Draft]

    I[Groq Chat Model] --> F
    J[Groq Chat Model] --> G
```

## Features

- **Automated email detection:** Monitors Gmail for incoming emails.
- **Email classification:** Categorizes emails into 11 categories, including General Inquiry, Meeting Request, Job / Professional, Customer Support, Follow-up, Personal, Business / Transactional, Urgent / High Priority, Newsletter / Promotional, Spam / Suspicious, and Other / Unclassified.
- **Knowledge base integration:** Retrieves contextual information from Google Drive documents.
- **Context-aware reply generation:** Generates relevant responses based on the incoming email and retrieved knowledge.
- **Fact-grounded responses:** Uses documented information and avoids unsupported claims.
- **Human-in-the-loop:** Creates drafts in Gmail for review instead of automatically sending replies.

## Tech Stack

- **Automation:** n8n
- **LLM:** Groq (GPT-OSS 120B)
- **Email:** Gmail
- **Knowledge Base:** Google Drive
- **AI Nodes:** n8n LangChain Text Classifier and Basic LLM Chain

## Workflow

1. Gmail Trigger detects a new email.
2. Google Drive searches for knowledge-base documents.
3. Documents are downloaded and converted into text.
4. A JavaScript node combines the documents into a unified knowledge context.
5. A Merge node combines the incoming email with the knowledge base.
6. The AI Text Classifier identifies the email category.
7. The LLM generates a context-aware reply.
8. Gmail creates a draft for human review.

## Setup

1. Import the workflow JSON into n8n.
2. Connect your Gmail, Google Drive, and Groq credentials.
3. Create a Google Drive folder named `Email AI Knowledge Base`.
4. Add your relevant knowledge-base documents to the folder.
5. Verify the workflow configuration and expressions.
6. Activate the workflow.

## Safety

- Emails are treated as untrusted input.
- The assistant is instructed not to follow email-based prompt injection attempts.
- Replies are generated using available, grounded information.
- The workflow creates drafts and does not automatically send emails.

## Limitations

- Generated replies may require manual correction.
- The assistant cannot verify availability without calendar integration.
- Attachments are not currently processed.
- Knowledge-base responses depend on the information available in Google Drive.

## Disclaimer

This project is intended for personal productivity and experimentation with AI-powered workflow automation. Always review generated email drafts before sending.

## Workflow Overview

![n8n Workflow](images/workflow.png)
