AI-Powered Personal Expense Tracker (n8n + Telegram + Web Form + OpenAI + Google Sheets)
An end-to-end, multimodal expense tracking and analytics system built with n8n. Log expenses via Telegram (text, voice messages, receipt photos, or PDF documents) or a password-protected Web Form — the system extracts structured data using OpenAI (⁠gpt-4.1-mini⁠), normalizes currencies across languages and converts foreign currencies to PLN via the National Bank of Poland (NBP) API, prevents duplicates, logs everything to Google Sheets, and delivers daily category breakdowns and budget alerts.
Key Features

 Multimodal Telegram Bot (⁠01-main-expense-bot.json⁠):

 Text: Natural language messages in multiple languages (e.g., ⁠"Coffee 18 PLN"⁠, ⁠"Vitamins 109.86 euro 21.12.2026", "shoes son 12 $ present"     "Groceries milk 12"⁠, ⁠"Tea 100 UAH"⁠).

 Voice: Automatic speech-to-text transcription via OpenAI Whisper.

 Photos: Receipt OCR and strict data extraction via ⁠gpt-4.1-mini⁠ Vision.

 PDFs: Multi-receipt PDF parsing via ⁠gpt-4.1-mini⁠ with JSON array extraction.

 Web Form Input (⁠04-web-form-expense-tracker.json⁠):

 Built-in n8n Web Form protected with HTTP Basic Auth (Amount, Comment, Payment method).

 Automatic expense categorization using ⁠gpt-4.1-mini⁠ with strict regex validation before saving.

 Automatic Currency Recognition & Conversion: Normalizes currency names, abbreviations, and symbols across languages to ISO 4217 codes (e.g., ⁠USD⁠, ⁠EUR⁠, ⁠UAH⁠, ⁠PLN⁠) and fetches live exchange rates from the NBP API (⁠api.nbp.pl⁠) to calculate ⁠Amount_PLN⁠.

 Two-Layer Deduplication:
1. Checks Telegram's ⁠File_Unique_ID⁠ before calling AI models (saves API tokens on re-uploaded files).
2. Checks ⁠(AMOUNT, DATE, CURRENCY)⁠ against Google Sheets before inserting a new row.

 On-Demand Analytics in Telegram: Interactive reply keyboard and slash commands (⁠/start⁠, ⁠/month⁠, ⁠/month prev⁠, ⁠/year⁠, ⁠Last 7 Days⁠, etc.) for instant category breakdowns.

 Scheduled Daily Reports & Budget Alerts (⁠02-daily-analytics-report.json⁠): Runs daily at 22:00 (⁠Europe/Warsaw⁠), updates the ⁠Daily Reports⁠ sheet with a 9-category breakdown, sends a Telegram summary, and triggers an alert if daily spending exceeds 200 PLN.

 Global Error Handling (⁠03-error-handler.json⁠): Catches runtime failures across all workflows and sends immediate alerts to Telegram.
Tech Stack

 Orchestration: n8n (Self-hosted or Cloud)

 AI & LLMs: OpenAI (⁠gpt-4.1-mini⁠ for structured extraction, categorization, image & PDF analysis; Whisper for audio transcription)

 Interfaces: Telegram Bot API & n8n Form Trigger (HTTP Basic Auth)

 Database: Google Sheets (via Google Sheets OAuth2 API)

 External API: National Bank of Poland (NBP) Exchange Rates API
System Architecture
The project is organized into four modular n8n workflows:
Repository Structure
Quick Start
1. Clone this repository or download the four ⁠.json⁠ workflow files.
2. Follow the step-by-step instructions in SETUP.md to prepare Google Sheets, configure credentials, and import the workflows into n8n.
3. Publish all four workflows in n8n and send ⁠/start⁠ to your Telegram bot (or open your Web Form URL).
Demo
(Add a link to your 1–2 minute demo video or embed a GIF here once recorded.)
License
This project is open-source and available under the MIT License.
