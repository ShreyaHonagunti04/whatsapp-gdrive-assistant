# WhatsApp-Driven Google Drive Assistant (n8n Workflow)

## Project Overview
This project is an n8n workflow that listens to WhatsApp messages via the Twilio WhatsApp Sandbox and performs Google Drive actions such as listing files, deleting, moving, and summarising documents. It uses OpenAI GPT-4o to generate concise document summaries and maintains an audit log for safety and tracking.

## Prerequisites
- Twilio account with WhatsApp Sandbox enabled
- Google Cloud Project with Google Drive API enabled and OAuth2 credentials created
- OpenAI API key (GPT-4o or equivalent)
- n8n installed locally or running via Docker
- Git (optional, for version control)

## Setup Instructions

### 1. Twilio WhatsApp Sandbox
- Log into Twilio Console → Messaging → Try it out → Send a WhatsApp message
- Note the sandbox number (usually +14155238886)
- From your WhatsApp, send the join code (e.g., `join your-sandbox-name`) to the sandbox number

### 2. Google Drive OAuth2 Credentials
- Create a Google Cloud Project and enable Google Drive API
- Create OAuth 2.0 Client ID credentials (Web application)
- Add `http://localhost:5678/rest/oauth2-credential/callback` as an authorized redirect URI
- Use these credentials in n8n’s Google Drive OAuth2 credential setup

### 3. OpenAI API Key
- Get your API key from https://platform.openai.com/account/api-keys
- Add it as a credential in n8n

### 4. Import Workflow
- Open n8n UI
- Go to Workflows → Import
- Select the `workflow.json` file provided

### 5. Configure Environment Variables / Credentials
- Add Twilio Account SID and Auth Token in n8n credentials
- Add Google OAuth2 credentials
- Add OpenAI API key

## Command Syntax

| Command           | Description                          | Example                         |
|-------------------|------------------------------------|--------------------------------|
| LIST /FolderName   | List files in a Google Drive folder | `LIST /ProjectX`                |
| DELETE /Path      | Delete a file or folder             | `DELETE /ProjectX/report.pdf`   |
| MOVE /Source /Target | Move file to another folder        | `MOVE /ProjectX/file.txt /Archive` |
| SUMMARY /FolderName| Summarise documents in a folder    | `SUMMARY /ProjectX`             |

## Usage
Send commands as WhatsApp messages to the Twilio sandbox number. The workflow will respond with the requested information or confirmation.

## Safety Features
- DELETE commands require confirmation if targeting multiple files or folders
- Logs all actions with timestamps and user info in a Google Sheet

## Running with Docker

Sample `docker-compose.yml` snippet:

```yaml
version: "3"
services:
  n8n:
    image: n8nio/n8n
    ports:
      - "5678:5678"
    environment:
      - N8N_BASIC_AUTH_ACTIVE=true
      - N8N_BASIC_AUTH_USER=user
      - N8N_BASIC_AUTH_PASSWORD=pass
      - GOOGLE_CLIENT_ID=your_google_client_id
      - GOOGLE_CLIENT_SECRET=your_google_client_secret
      - OPENAI_API_KEY=your_openai_api_key
      - TWILIO_ACCOUNT_SID=your_twilio_sid
      - TWILIO_AUTH_TOKEN=your_twilio_auth_token
    volumes:
      - ./n8n_data:/home/node/.n8n
