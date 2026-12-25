# Setup & Installation Guide

Follow these steps to deploy and configure the **AI-Powered Personal Expense Tracker** in your n8n instance.

---

## 1. Prerequisites

Before importing the workflows, ensure you have:

1. **n8n Instance:** Self-hosted (Docker / VPS) or n8n Cloud.
   - *Note:* Telegram Triggers and Web Forms require an HTTPS webhook URL. For local testing, use a tunnel (e.g., `ngrok`); for 24/7 operation, deploy n8n on a cloud VPS.
2. **Telegram Bot:** Created via [@BotFather](https://t.me/BotFather) (you will need the **Bot Token** and your personal numeric **Telegram User/Chat ID**, available via [@userinfobot](https://t.me/userinfobot)).
3. **OpenAI API Key:** With access to `gpt-4.1-mini` and Whisper audio transcription.
4. **Google Account:** For Google Sheets OAuth2 integration.

---

## 2. Google Sheets Preparation

Create a new Google Spreadsheet and copy its **Spreadsheet ID** from the URL:
`[https://docs.google.com/spreadsheets/d/](https://docs.google.com/spreadsheets/d/)<YOUR_SPREADSHEET_ID>/edit`

Create **two tabs (sheets)** with the exact names and column headers below:

### Tab 1: `Sheet1`
| AMOUNT | DATE | CATEGORY | CURRENCY | NOTE | ACCOUNT | STATUS | Amount_PLN | File_Unique_ID |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |

### Tab 2: `Daily Reports`
| DATE | TOTAL | CURRENCY | TRANSACTIONS | CAFE | GROCERIES | TRANSPORT | OTHER | FUEL | ENTERTAINMENT | HEALTH | HOUSING | SHOPPING |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |

---

## 3. Configure Credentials in n8n

In n8n, go to **Credentials → Add Credential** and create:

1. **Telegram Bot API** — paste your Bot Token from `@BotFather`.
2. **OpenAI API** — paste your OpenAI API Key.
3. **Google Sheets OAuth2 API** — authenticate with your Google account.
4. **HTTP Basic Auth** *(for Workflow 04)* — set a username and password to protect your Web Form.

---

## 4. Import & Configure Workflows

Import the four JSON files into n8n (**Workflows → Import from File**) in the following order:

### Step A: `03-error-handler.json` (Global Error Handler)
1. Open the **Send Error Alert to Telegram** node.
2. Select your **Telegram Bot API** credential.
3. Replace `YOUR_TELEGRAM_CHAT_ID` with your numeric Telegram Chat ID.
4. Save and **Publish** the workflow.

### Step B: `02-daily-analytics-report.json` (Daily Analytics & Budget Alert)
1. Open **Workflow Settings** (three dots menu → *Settings*) and set **Error Workflow** to `03 - Global Error Handler`.
2. In **Fetch Expenses from Sheet1** and **Upsert Daily Reports Sheet**:
   - Select your **Google Sheets OAuth2** credential.
   - Replace `YOUR_SPREADSHEET_ID` with your actual Spreadsheet ID.
3. In **Send Daily Report** and **Send Budget Exceeded Alert**:
   - Select your **Telegram Bot API** credential.
   - Replace `YOUR_TELEGRAM_CHAT_ID` with your numeric Telegram Chat ID.
4. *(Optional)* Adjust the daily budget threshold (default: `200` PLN) in **Exceeds Daily Budget**, or the trigger hour (default: `22:00`) in **Daily 22-00 Schedule Trigger**.
5. Save and **Publish** the workflow.

### Step C: `01-main-expense-bot.json` (Main Expense Bot)
1. Open **Workflow Settings** and set **Error Workflow** to `03 - Global Error Handler`.
2. **User Authorization (`Check Authorized User` node):**
   - Open the **`Check Authorized User`** node (right after `Telegram Trigger`).
   - Replace the right-hand value `0` with your numeric **Telegram User ID** so only you can interact with the bot.
   - *Important:* Leave `rightValue: 0` unchanged in **`Is Valid Amount`** (that node validates that the expense amount is greater than `0`).
3. **Credentials & Spreadsheet ID:**
   - Assign your **Telegram Bot API** credential to all Telegram nodes (`Telegram Trigger`, `Download Voice File`, `Download Receipt Image`, `Download PDF Document`, `Notify *`, `Send Period Report and Menu`).
   - Assign your **OpenAI API** credential to `OpenAI Chat Model`, `Transcribe Voice Audio`, `Analyze Receipt Image`, and `Extract PDF Receipts`.
   - Assign your **Google Sheets OAuth2** credential to all Google Sheets nodes (`Fetch Expenses for Report`, `Check File Duplicate in Sheets`, `Check Expense Duplicate in Sheets`, `Append Expense to Sheet1`, `Fetch All Expenses for Summary`, `Upsert Daily Reports Sheet`) and replace `YOUR_SPREADSHEET_ID` with your actual Spreadsheet ID.
4. Save and **Publish** the workflow.

### Step D: `04-web-form-expense-tracker.json` (Web Form Expense Tracker)
1. Open **Workflow Settings** and set **Error Workflow** to `03 - Global Error Handler`.
2. In **Expense Web Form Trigger**:
   - Select your **HTTP Basic Auth** credential.
3. In **OpenAI Chat Model**:
   - Select your **OpenAI API** credential.
4. In **Append Expense to Sheet1**:
   - Select your **Google Sheets OAuth2** credential and replace `YOUR_SPREADSHEET_ID` with your actual Spreadsheet ID.
5. In **Notify Expense Recorded** and **Notify Invalid Amount**:
   - Select your **Telegram Bot API** credential and replace `YOUR_TELEGRAM_CHAT_ID` with your numeric Telegram Chat ID.
6. Save and **Publish** the workflow, then copy the **Production Form URL** from the `Expense Web Form Trigger` node.

---

## 5. Required Variables & Placeholders Reference

| Placeholder / Parameter | Where to Update | Description |
| :--- | :--- | :--- |
| `YOUR_SPREADSHEET_ID` | Google Sheets nodes (Workflows 01, 02, 04) | ID of your Google Spreadsheet |
| `YOUR_TELEGRAM_CHAT_ID` | Telegram nodes (Workflows 02, 03, 04) | Numeric Telegram Chat ID for reports & alerts |
| `Check Authorized User` (`rightValue: 0`) | `Check Authorized User` node (Workflow 01) | Your numeric Telegram User ID for access control |
| `YOUR_TELEGRAM_CREDENTIAL_ID` | All Telegram nodes | Re-select your Telegram Bot API credential in n8n UI |
| `YOUR_OPENAI_CREDENTIAL_ID` | OpenAI nodes (Workflows 01 & 04) | Re-select your OpenAI API credential in n8n UI |
| `YOUR_GOOGLE_SHEETS_CREDENTIAL_ID` | All Google Sheets nodes | Re-select your Google Sheets OAuth2 credential in n8n UI |
| `YOUR_BASIC_AUTH_CREDENTIAL_ID` | `Expense Web Form Trigger` (Workflow 04) | Re-select your HTTP Basic Auth credential in n8n UI |
| `YOUR_ERROR_WORKFLOW_ID` | Workflow Settings (Workflows 01, 02, 04) | Select `03 - Global Error Handler` in Settings |

---

## 6. Verification Checklist

- [ ] Send `/start` to your Telegram bot — it should reply with the period selection keyboard.
- [ ] Send a text expense (e.g., `Coffee 15 PLN`) — verify it appears in `Sheet1` and updates `Daily Reports`.
- [ ] Send a foreign currency expense (e.g., `Lunch 10 EUR` or `Tea 100 UAH`) — verify `Amount_PLN` is calculated via NBP API.
- [ ] Re-send the same receipt photo — verify the bot replies with *"Duplicate expense or file ignored."*
- [ ] Submit a test expense via the Web Form URL — verify AI categorization, `Sheet1` logging, and Telegram confirmation.
- [ ] Confirm all four workflows show **Published / Active** status in n8n.
