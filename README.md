# n8n Email Summariser (with scam-job detection)

I'm job hunting, so my inbox is full of recruiter mails, newsletters and the occasional "pay a fee to get hired" scam.
I built a small AI agent that reads every new email, summarises it, tells me if it needs a reply, and flags red flags. The result lands in Slack.

![Cover](images/01-cover.png)

## How it works

![Workflow](images/02-workflow.png)

1. **Gmail Trigger**: fires when a new email arrives.
2. **Google Gemini (Message a model)**: summarises the email and checks for red flags (advance fees, requests for personal or bank details, urgency pressure).
3. **Slack (Send a message)**: posts the summary to a channel.

Output format:

```
📌 Summary: ...
💬 Needs reply: Yes / No
🚩 Red flags: None / ...
```

## Example output

![Slack summaries](images/03-slack-summaries.png)

For a fake job offer asking for an advance fee, the agent replied:

> The sender is requesting that you pay them an advance fee in order to be hired. This is a classic red flag for a job scam, as legitimate employers do not ask for money from candidates.
> Needs a reply: No. Do not send any money or personal information.

## Run it yourself

1. Install n8n (cloud or self-hosted: `npx n8n` or Docker).
2. In n8n, open **Workflows → Import from File** and select `workflow.json`.
3. Add your own credentials:
   - Gmail (OAuth2)
   - Google Gemini API key (free from Google AI Studio)
   - Slack (OAuth2), then pick your channel in the Slack node
4. Run **Execute workflow** to test, then activate it.

No credentials are stored in this repo. You connect your own.

## Tech

n8n · Gmail API · Google Gemini · Slack API

## What I'd add next

- Label or archive emails automatically based on the summary
- A daily digest instead of one message per email
- Run it on self-hosted n8n with Docker
