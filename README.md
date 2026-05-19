# Email Campaign Tool

A self-hosted email campaign system powered by **n8n**. Upload a CSV or Excel file with recipient data, optionally get AI-powered template suggestions, and send personalized emails in bulk.

## Architecture

```
┌──────────────────────────────────────────────────────────────────────┐
│                         index.html (Frontend)                        │
│                                                                      │
│  ┌──────────────┐  ┌──────────────────┐  ┌───────────────────────┐  │
│  │ Sender email  │  │ Email template   │  │ Recipient file upload │  │
│  │ Subject       │  │ ({{placeholders}})│  │ (.csv/.xlsx/.xls)    │  │
│  │ Format select │  │ AI toggle        │  │                       │  │
│  └──────┬───────┘  └────────┬─────────┘  └──────────┬────────────┘  │
│         │                   │                        │               │
│         └───────────────────┼────────────────────────┘               │
│                             │                                        │
│              POST /demoai   │   POST /upload                         │
│                             ▼                                        │
└─────────────────────────────┼────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────────┐
│                          n8n Workflows                               │
│                                                                      │
│  Webhook: /demoai                    Webhook: /upload                │
│      │                                   │                           │
│      ▼                                   ▼                           │
│  ┌────────────┐                     ┌────────────┐                  │
│  │ Use AI?    │                     │ Is CSV?    │                  │
│  └────┬───┬───┘                     └──┬──┬──────┘                  │
│    yes│   │no                      yes │  │ no → XLSX? → XLS?       │
│       │   │                            │  │                          │
│       │   └─► Respond Skip AI         │  └─► Unsupported (400)      │
│       │                               │                              │
│       ▼                               ▼                              │
│  ┌────────────┐                ┌──────────────┐                     │
│  │ Is CSV?    │                │ Extract file  │                     │
│  └──┬──┬──────┘                └──────┬───────┘                     │
│     │  │ ─► XLSX? ─► XLS?            │                              │
│     │  │                              ▼                              │
│     │  │                   ┌────────────────────┐                   │
│     │  └─► Extract file    │ Render template     │                   │
│     │         │            │ (replace {{cols}})  │                   │
│     ▼         ▼            └────────┬───────────┘                   │
│  ┌─────────────────┐               │                                │
│  │ Prepare AI      │               ▼                                │
│  │ Summary         │         ┌──────────────┐                       │
│  └───────┬─────────┘         │ Send email    │                      │
│          ▼                   │ (SMTP)        │                      │
│  ┌─────────────────┐         └──────┬───────┘                       │
│  │ AI Agent        │                │                                │
│  │ (Gemini/etc)    │                ▼                                │
│  │                 │         ┌──────────────┐                       │
│  │ • Find columns  │         │ Respond 200  │                       │
│  │ • Validate tmpl │         └──────────────┘                       │
│  │ • Suggest better│                                                │
│  └───────┬─────────┘                                                │
│          ▼                                                          │
│  ┌─────────────────┐                                                │
│  │ Respond with    │                                                │
│  │ suggestions     │                                                │
│  └─────────────────┘                                                │
└─────────────────────────────────────────────────────────────────────┘
```

## Step-by-Step Setup

### 1. Install n8n with Docker

Pull and run the official n8n Docker image:

```bash
docker run -d \
  --name n8n \
  -p 5678:5678 \
  -v n8n_data:/home/node/.n8n \
  n8nio/n8n
```

This starts n8n at `http://localhost:5678`. The `-v n8n_data` flag persists your data (workflows, credentials) across container restarts.

For full Docker setup options (custom port, environment variables, Docker Compose), refer to the [n8n Docker documentation](https://docs.n8n.io/hosting/installation/docker/).

### 2. Access n8n and Import the Template

1. Open `http://localhost:5678` in your browser.
2. Complete the initial n8n setup (create an account).
3. Go to **Settings > Import from File** (or use **Ctrl+O**).
4. Select `n8n_templeate.json` from this project.
5. The imported workflow contains two webhooks:
   - **POST `/demoai`** - AI analysis endpoint (column detection, template validation, suggestions).
   - **POST `/upload`** - Email sending endpoint (renders template and sends via SMTP).

### 3. Configure SMTP Credentials

The workflow uses an SMTP node to send emails. You need to set up SMTP credentials in n8n.

#### Option A: Gmail SMTP

1. In n8n, go to **Credentials > Add Credential > SMTP**.
2. Set:
   - **Host**: `smtp.gmail.com`
   - **Port**: `465` (SSL) or `587` (TLS)
   - **User**: Your full Gmail address (e.g. `you@gmail.com`)
   - **Password**: An **App Password** (not your regular password).
3. To generate a Gmail App Password:
   - Go to [Google Account Security](https://myaccount.google.com/security).
   - Enable **2-Step Verification** if not already enabled.
   - Go to **App passwords** (search for it in account settings).
   - Select **Mail** and **Other (Custom name)**, name it `n8n`.
   - Copy the 16-character password and paste it into the n8n credential.

> **Note**: Regular Gmail passwords will NOT work. You must use an App Password.

#### Option B: Outlook / Microsoft 365 SMTP

1. In n8n, add an **SMTP** credential with:
   - **Host**: `smtp.office365.com`
   - **Port**: `587`
   - **User**: Your Outlook email (e.g. `you@outlook.com`)
   - **Password**: Your account password (or App Password if 2FA is enabled).
2. For accounts with 2FA, generate an App Password at [Microsoft Security](https://account.live.com/proofs/manage/additional).

#### Option C: Any Other SMTP Provider

Use any SMTP provider (SendGrid, Mailgun, Amazon SES, your own mail server). In n8n SMTP credentials, enter the host, port, username, and password provided by your email service. Refer to your provider's SMTP documentation for the exact values.

#### Wiring the Credential to the Workflow

After creating the SMTP credential in n8n:

1. Open the imported workflow.
2. Click on each **Send email** node (there are two: `Send email` and `Send email1`).
3. Under **Credential to connect with**, select the SMTP credential you just created.
4. Save the workflow.

### 4. Configure an AI Provider (Optional)

The `/demoai` webhook uses an AI agent to analyze your CSV columns, validate your email template, and suggest improvements. The template is configured with **Google Gemini** by default, but you can use any supported provider.

#### Default: Google Gemini

1. Get an API key from [Google AI Studio](https://aistudio.google.com/apikey).
2. In n8n, go to **Credentials > Add Credential > Google Gemini (PaLM) API**.
3. Paste your API key.
4. Open the workflow and click the **Google Gemini Chat Model** node.
5. Confirm the credential is linked.
6. You can change the model (e.g. `gemini-2.0-flash`, `gemini-1.5-pro`) in the node parameters.

#### Alternative: OpenAI

1. Get an API key from [OpenAI Platform](https://platform.openai.com/api-keys).
2. In n8n, add a credential under **OpenAI**.
3. In the workflow, delete the **Google Gemini Chat Model** node connection.
4. Add an **OpenAI Chat Model** node instead, link it to the **AI Agent** node's `ai_languageModel` input.
5. Select your model (e.g. `gpt-4o`, `gpt-4o-mini`).

#### Alternative: Any Provider with an API

n8n's AI Agent node supports many language model providers including:

- **Anthropic** (Claude) - Add the Anthropic Chat Model node.
- **Azure OpenAI** - Add the Azure OpenAI Chat Model node.
- **Groq** - Add the Groq Chat Model node.
- **Ollama (local models)** - Add the Ollama Chat Model node and run [Ollama](https://ollama.com/) locally.
- **LM Studio (local models)** - Use the OpenAI-compatible Chat Model node pointing to your local LM Studio server.
- **Any OpenAI-compatible API** - Use the **OpenAI Chat Model** node with a custom base URL.

To swap the AI provider: open the workflow, disconnect the existing language model node from the **AI Agent**, and connect your preferred provider node instead. Refer to the [n8n AI agent documentation](https://docs.n8n.io/advanced-ai/examples/understand-ai-agents/) for details.

#### Using Local Models

If you prefer to run models locally (no API key needed):

1. Install [Ollama](https://ollama.com/) and pull a model: `ollama pull llama3`.
2. In n8n, add an **Ollama Chat Model** node.
3. Set the base URL to `http://host.docker.internal:11434` (if n8n runs in Docker) or `http://localhost:11434` (if n8n runs locally).
4. Connect it to the AI Agent node.
5. Alternatively, use **LM Studio** or any server that exposes an OpenAI-compatible `/v1/chat/completions` endpoint.

#### Disabling AI Entirely

You can skip AI completely. Use the **"Send without AI"** button on the frontend, or call the `/upload` webhook directly with `useAI: false`. The workflow will still detect file type, extract data, and send emails without any AI processing.

### 5. Activate the Workflow

1. In n8n, open the imported workflow.
2. Toggle the workflow to **Active** (top-right switch).
3. Both webhooks will now accept requests.

### 6. Set Up the Frontend

1. Open `index.html` in a browser (double-click or serve it with any static file server).
2. The frontend expects n8n at `http://localhost:5678` by default.
3. If your n8n runs on a different host/port, update these constants in the `<script>` section at the bottom of `index.html`:

```javascript
const UPLOAD_URL = "http://localhost:5678/webhook/demoai";
const SEND_URL = "http://localhost:5678/webhook/upload";
```

## How to Use

1. **Enter sender email** - The "From" address for outgoing emails.
2. **Enter subject** - Supports `{{placeholders}}` (e.g. `Opportunity at {{company}}`).
3. **Choose format** - HTML or plain text.
4. **Write your email template** - Use `{{column_name}}` placeholders that match your file's column headers.
5. **Toggle AI enhancement** (optional) - Provides an AI-improved template suggestion.
6. **Upload your recipient file** - CSV, XLSX, XLSM, or XLS. Must have columns for email addresses and names.
7. **Review** - In step 2, review detected columns, edit templates, preview the email, then send.

## Supported File Formats

| Format | Extension |
|--------|-----------|
| CSV    | `.csv`    |
| Excel  | `.xlsx`, `.xlsm`, `.xls` |

## Webhook API

You can also call the webhooks directly (e.g. from curl, another app, or a different frontend):

### POST `/webhook/demoai` (AI Analysis)

Send a multipart form with:

| Field | Description |
|-------|-------------|
| `senderEmail` | Sender email address |
| `subject` | Email subject line |
| `template` | Email body template with `{{placeholders}}` |
| `context` | Description of the campaign (helps AI) |
| `emailFormat` | `html` or `text` |
| `useAI` | `true` or `false` |
| `data0` | The CSV/Excel file |

Returns JSON with `emailColumn`, `nameColumn`, `extraColumn`, `correctedTemplate`, `suggestedTemplate`, and validation info.

### POST `/webhook/upload` (Send Emails)

Send the same multipart form plus:

| Field | Description |
|-------|-------------|
| `chosenTemplate` | The final template to use (after review) |
| `emailColumn` | Column name containing email addresses |
| `nameColumn` | Column name containing recipient names |
| `extraColumn` | Additional personalization column (optional) |

Returns `{ sent: true, message: "Emails sent successfully" }` on success.

## Project Structure

```
email_campaign/
  index.html           - Frontend UI
  n8n_templeate.json   - n8n workflow template (import into n8n)
  README.md            - This file
```

## Troubleshooting

- **"Failed to reach the n8n AI webhook"** - Make sure n8n is running and the workflow is active. Check that the webhook URLs in `index.html` match your n8n instance.
- **SMTP delivery errors** - Verify your SMTP credentials in n8n. For Gmail, ensure you're using an App Password, not your regular password.
- **AI not working** - Check that your AI provider credential is configured and linked to the AI Agent node. You can also skip AI by clicking "Send without AI".
- **File not parsing** - Ensure your file has a header row with column names. The email column should contain valid email addresses.
