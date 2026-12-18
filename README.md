# AI Teacher Assistant — Student Rank Card & MCQ Quiz Automation (n8n)

![Workflow Overview](./Screenshot%202026-12-18%20131140.png)

## Overview

An n8n chat-triggered AI automation workflow (**"Gandhi Sir's AI Agent"**) built for educators and schools. Based on the incoming chat message, it routes between two automated pipelines:

1. **Automated Student Rank Card Generator & Emailer** (triggered when the chat message is `rank card`)
2. **AI-Powered 10-Question MCQ Quiz & Google Forms Publisher** (triggered by any topic or paragraph prompt)

---

## Workflow Architecture

### Trigger & Routing
- **`When chat message received`** (`@n8n/n8n-nodes-langchain.chatTrigger`): Public chat webhook trigger.
- **`If`** (`n8n-nodes-base.if`): Checks if `chatInput.trim().toLowerCase() === "rank card"`.

### Branch 1: Student Rank Card PDF Generation & Distribution (`true`)
1. **`Get row(s) in sheet`** (`Google Sheets`): Reads student records from the `Rank card` spreadsheet (`Sheet1`).
2. **`Filter`**: Filters out rows without a student `Email`.
3. **`Copy file`** (`Google Drive`): Copies the master Google Docs rank card template as `Rank Card - <Roll No.> - <Student Name>`.
4. **`Update a document`** (`Google Docs`): Populates 30+ template placeholders including student metadata (`{{Student_Name}}`, `{{Roll_No}}`, `{{Class_Section}}`, `{{DOB}}`, `{{Term}}`, `{{School_Name}}`), attendance (`{{Days_Att}}`, `{{Total_Days}}`), overall scores (`{{Total}}`, `{{Percentage}}`, `{{Overall_Grade}}`, `{{Result}}`), and subject-wise marks, grades, and remarks (English, Mathematics, Science, Social Studies, Computer Science, Second Language).
5. **`Download file`** (`Google Drive`): Exports the populated Google Doc as a PDF (`application/pdf`).
6. **`Send a message`** (`Gmail`): Emails the PDF rank card attachment directly to each student.
7. **`Respond to Webhook`**: Returns confirmation that rank cards were generated and emailed.

### Branch 2: AI MCQ Quiz Generator & Google Forms Publisher (`false`)
1. **`AI Agent`** (`@n8n/n8n-nodes-langchain.agent`) + **`Groq Chat Model`** (`openai/gpt-oss-120b`) + **`Structured Output Parser`**: Generates a structured 10-question, 4-option MCQ quiz from the user's topic or paragraph and extracts the teacher's email address (with a configured fallback).
2. **`HTTP Request`**: Creates a new Google Form via `POST https://forms.googleapis.com/v1/forms`.
3. **`Code in JavaScript`**: Builds a Google Forms `batchUpdate` payload enabling quiz mode (`quizSettings.isQuiz = true`) and adding all 10 required graded radio-button questions.
4. **`HTTP Request1`**: Populates the quiz questions via `POST https://forms.googleapis.com/v1/forms/{formId}:batchUpdate`.
5. **`Send a message1`** (`Gmail`): Emails the teacher both the public student responder link and the Google Forms edit/responses link.
6. **`Respond to Webhook1`**: Replies in chat with the generated public student quiz link.

---

## Files

- `Student Rankcard generator.json` — Exported n8n workflow definition.
- `Screenshot 2026-12-18 131140.png` — Visual snapshot of the n8n workflow canvas.

## Setup

1. Import `Student Rankcard generator.json` into your n8n instance.
2. Configure the required credentials in n8n:
   - Google Service Account (Google Sheets)
   - Google Drive OAuth2
   - Google Docs OAuth2
   - Google OAuth2 (`https://www.googleapis.com/auth/forms.body` for Google Forms API)
   - Gmail OAuth2
   - Groq API
3. Update the Google Sheet ID, Google Docs template URL, and default fallback teacher email as needed.
4. Activate the workflow.
