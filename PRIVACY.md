# HubDesk privacy policy

Last updated: December 12, 2026

HubDesk is a desktop application that runs on your own computer. It has **no server**: the developer of HubDesk
does not receive, collect, store or see any of your data.

## Data HubDesk handles

- **Mail.** When you connect a Gmail account, HubDesk uses the Gmail API (`gmail.modify` scope) to download your
  messages, show them, send the messages you write, and apply the labels, read state and archiving you choose.
  Messages are stored in a local database on your computer.
- **Google sign-in tokens** and any passwords or API keys you enter are encrypted with your operating system's
  secure storage (Windows DPAPI / macOS Keychain, through Electron `safeStorage`) and stored on your computer only.
- **Tasks, notes, reminders and settings** are stored in the same local database, which HubDesk backs up
  automatically to a folder on your computer.

## Data sent to third parties

HubDesk sends data only to the services you configure yourself, and only to do what you ask:

- **Google (Gmail API)**, to read and send your mail.
- **The AI provider you choose** (for example Google Gemini, Anthropic, OpenAI, or a local Ollama), only when you
  use the AI assistant or an agent. The text you send, and any mail content you ask the assistant to work on, is
  sent to that provider under its own terms. Nothing is sent to an AI provider unless you set one up.

HubDesk contains no analytics, advertising or tracking. Gmail data is not sold, not used for advertising, and not
transferred to anyone else.

## Google API Services User Data Policy

HubDesk's use and transfer of information received from Google APIs adheres to the
[Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy),
including the Limited Use requirements.

## Removing your data

- Remove a Gmail account in HubDesk: this deletes its local mail and tokens and revokes HubDesk's access at
  Google. HubDesk's automatic local backups (the 14 most recent, on your computer) keep older copies until they
  are replaced.
- Revoke HubDesk's access at any time at <https://myaccount.google.com/permissions>.
- Uninstalling HubDesk and deleting its data folder (`%APPDATA%\HubDesk` on Windows) removes everything.

## Contact

Questions about this policy: open an issue at <https://github.com/omarhmounna/hubdesk-releases/issues>.
