# n8n Gmail Demo

This workflow demonstrates sending emails using n8n with Gmail.

## How to Use

1. Import Email Demo Workflow.json into n8n.
2. Connect your Gmail account.
3. Execute the workflow to send a test email.

   # 📧 n8n Gmail Demo

This workflow demonstrates how to **send emails using Gmail in n8n**.

---

## ✅ Features

- Sends an email through your Gmail account.
- Easy to test and modify.
- Works with Gmail OAuth2 authentication.

---

## 🛠️ Prerequisites

Before using this workflow:

1. An n8n instance (local or cloud).
2. A Google (Gmail) account.
3. Gmail API access with OAuth2 credentials in Google Cloud Console.

---

## 🚀 How to Use

1. **Import** the file `Email Demo Workflow.json` into n8n.
2. **Connect your Gmail account** using OAuth2:
   - Go to `Credentials` in n8n.
   - Add new `Gmail` credential.
   - Use OAuth2 method (client ID & secret from Google Cloud).
3. **Open the workflow** and test it by clicking "Execute Node".
4. Check your Gmail inbox or sent folder for the test email.

---

## ✏️ Modify the Email

You can customize:
- **To:** recipient email address
- **Subject:** your email subject
- **Text or HTML:** body of the email

Edit these fields in the **Gmail node** of your workflow.

---

## 🔐 Gmail API Setup (OAuth2)

1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Create a project and enable **Gmail API**
3. Go to **APIs & Services > Credentials**
4. Create **OAuth2 Client ID**
   - App type: Web application
   - Add `http://localhost:5678/rest/oauth2-credential/callback` as redirect URI
5. Copy **Client ID** and **Client Secret** to n8n Gmail credentials

---

## 📁 Files Included

- `Email Demo Workflow.json`: n8n workflow file for sending Gmail emails

---

## 🧪 Example Use Case

> Automate email reminders:
> - Triggered every morning at 8AM using Cron node
> - Sends summary to your Gmail
> - Can include dynamic data from Airtable, Notion, etc.

---

## 📘 Resources

- [n8n Docs – Gmail Node](https://docs.n8n.io/integrations/builtin/app-nodes/n8n-nodes-base.gmail/)
- [n8n Community](https://community.n8n.io/)
- [Google OAuth2 Setup Guide](https://developers.google.com/identity/protocols/oauth2)

---

## ✅ Done!

You’re ready to send automated emails using n8n + Gmail 🎉
