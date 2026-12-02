# n8n Automation Hub

A collection of 8 importable [n8n](https://n8n.io) workflows that combine AI models (Google Gemini, OpenAI, Mistral) with Gmail, Google Drive, Google Sheets, Google Calendar, Telegram and other services to automate everyday admin work: a personal Telegram assistant, invoice processing, lead generation, email outreach and support, a document Q&A bot and an AI phone-call flow.

## Workflows

Each workflow is a single `.json` file in the repo root. Descriptions below come from the nodes in each file.

| # | File | What it does |
|---|---|---|
| 1 | `Talha Agent GIT.json` | Telegram personal assistant (the largest workflow). A Telegram trigger passes messages through a chat-ID `Switch` check, then to an AI agent (Gemini, with window-buffer memory). Photos are fetched from Telegram and described through the Mistral chat completions API before being passed to the agent. Tools: Google Calendar (get, get many, create, update, delete), Gmail (read, draft, send, label, delete draft), Google Contacts (get, create, update, delete), Slack message, Google Sheets append and Airtable record creation (logging), plus MCP client and server nodes. Replies are escaped for Telegram MarkdownV2 and sent back. |
| 2 | `Smart Invoice-to-Sheet Automation Pipeline.json` | Google Drive trigger on new files. Skips files already listed in the sheet, sends the file to Mistral (upload, signed URL, OCR; separate image and PDF paths), then a Gemini-based "Field Extractor" agent fills a schema read from a Google Sheet. The result is appended to Google Sheets with the Drive file ID. |
| 3 | `AI-Driven Invoice Intake & Approval Orchestration System.json` | Three intake paths (Drive folder monitor, Gmail attachment trigger, upload form), each extracting PDF text. An OpenAI (`gpt-4o-mini`) agent with a structured output parser extracts invoice number, dates, vendor, total, currency, items, tax and category. The row is appended to Google Sheets, then a Gmail "send and wait" form asks an approver to approve or reject. Rejections trigger an alert email. |
| 4 | `Google Maps Lead Finder.json` | Runs on a 15-minute schedule or manually. Reads categories and zip codes from Google Sheets, loops over them and calls the Google Places API (Text Search) with a field mask (name, address, phone, rating, website and more). Results are de-duplicated and written back to Sheets, with status tracking and exponential-backoff retries. |
| 5 | `Gmail Auto Outreach & Follow-Up System.json` | Hourly schedule that skips weekends. Reads leads from Google Sheets, fills `{placeholders}` in a multi-step email sequence (each step has a `send_on_day`), checks existing Gmail threads to work out the next step, and sends the first email or a threaded follow-up through a send sub-workflow. Updates the "last contacted" time in the sheet. |
| 6 | `AI Knowledge Assistant for Company Files.json` | RAG chatbot. Google Drive triggers (file created or updated) download files, split the text, embed it with Google Gemini embeddings and store it in a Pinecone index (`company-files`). A chat trigger feeds an agent (Gemini, window-buffer memory) that has a vector-store tool and a prompt to answer only from the documents. |
| 7 | `AI-Powered Email Support Assistant with Backup Intelligence.json` | Gmail trigger starts an AI agent with a customer-support system prompt. The primary model is OpenAI (`gpt-4.1-mini`) with Gemini as the fallback model. The agent can log requests to Google Sheets and replies in the same Gmail thread. |
| 8 | `AI Phone Agent with RetellAI.json` | Two flows. A web form (name, number, requirements) triggers an outbound call through the Retell AI `create-phone-call` API. A separate webhook (`n8n_rag_function`) serves as a function for the Retell agent: it runs a Gemini agent over a Pinecone knowledge base (the prompt is an Italian-language electronics-store assistant) and answers the webhook. A Google Calendar "get event" tool is also attached. |

## Screenshots

<img width="1210" height="619" alt="Telegram agent workflow" src="https://github.com/user-attachments/assets/30048408-657f-406b-9b8b-edc39039c8da" />
<img width="1334" height="721" alt="Telegram agent workflow detail" src="https://github.com/user-attachments/assets/46fddaef-7cc4-4aea-9b9d-a0d6d59ffc30" />
<img width="1339" height="809" alt="Telegram agent workflow detail" src="https://github.com/user-attachments/assets/fea8da59-d770-4272-89b8-f784afce0201" />
<img width="1907" height="865" alt="Workflow screenshot" src="https://github.com/user-attachments/assets/9ef47c23-847b-432a-99d0-b4fc1fc061a4" />
<img width="655" height="459" alt="Workflow screenshot" src="https://github.com/user-attachments/assets/be661551-34f2-4120-8ab7-b02d06149f54" />
<img width="814" height="186" alt="Invoice-to-sheet workflow" src="https://github.com/user-attachments/assets/c571e15e-2260-4eb3-82d0-2983b3ec34df" />
<img width="750" height="323" alt="Invoice approval workflow" src="https://github.com/user-attachments/assets/fa41b5b5-0e7c-49ac-adf4-0fd50ef777cc" />
<img width="807" height="341" alt="Google Maps lead finder workflow" src="https://github.com/user-attachments/assets/946460f0-9969-451a-b5fe-7027b16b5c5e" />
<img width="779" height="372" alt="Gmail outreach workflow" src="https://github.com/user-attachments/assets/439b28c3-52a9-4bbf-8e0a-ee9be44f954e" />
<img width="732" height="305" alt="Knowledge assistant workflow" src="https://github.com/user-attachments/assets/ba4cb8a5-bb31-4c5b-8b53-780dc344fb65" />
<img width="543" height="264" alt="Email support workflow" src="https://github.com/user-attachments/assets/3241e8da-2e78-423a-890b-3e6902c30327" />

## Tech stack

n8n (with its LangChain/AI agent nodes), Google Gemini, OpenAI, Mistral (OCR and vision), Pinecone, Retell AI, Telegram Bot API, Gmail, Google Drive, Google Sheets, Google Calendar, Google Contacts, Airtable, Slack, MCP.

## Setup

1. In n8n, choose **Import from file** and load the `.json` workflow you want.
2. Create and attach credentials to the nodes that need them. Credentials are not included in the exports. Depending on the workflow these are: Google OAuth2 (Drive, Sheets, Gmail, Calendar, Contacts), Gemini API, OpenAI API, Mistral API (used in HTTP Request nodes), Pinecone API, Telegram bot token (from BotFather), Airtable token, Slack, and a Retell AI API key.
3. Replace placeholders with your own values:
   - Telegram agent: set your own Telegram `chat_id` in the `Switch` node that authorizes the sender, and fill in the MCP Client `endpointUrl` fields.
   - Phone agent: set `from_number` and the `Authorization: Bearer` header on the Retell HTTP Request node, and point Retell's custom function at your n8n webhook URL.
   - Google Sheets, Drive folders, calendars and the Pinecone index name (`company-files`): choose your own.
   - Outreach: update the `Settings` node (sheet URL, subject, sender name, email column) and the test contact in `Set message template`.
   - Maps lead finder: update `Settings` (spreadsheet URL, category sheet and zip-code sheet names).
4. Test each workflow manually before activating it.

## Notes

- These workflows process personal data such as emails and contacts. Restrict who can trigger them (especially the Telegram bot) and secure your logs.
- Never commit exported credentials or API keys to a public repo.
- Some workflows contain the author's personal email address and a Google Sheet URL as sample values; replace them with your own.

## Author

Talha Shaikh
