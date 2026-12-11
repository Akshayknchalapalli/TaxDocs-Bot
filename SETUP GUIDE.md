# TaxDocs Bot: setup guide

The app is ready. The workflows, Google Sheet and message texts are in this folder. What's left is connecting it to *your* accounts. Only you can do that, because Meta, Google and Hostinger ask for your identity, OTPs and payment.

**Your time:** about 2–3 hours, spread over 2 days because Meta takes time to approve templates. Send me a screenshot whenever you get stuck.

## What's in this folder
| File | What it is |
|---|---|
| n8n-workflows/1 - Requests and Reminders.json | Every day at 11 AM: creates a Drive folder for each new client, sends document requests, sends reminders every 3 days (max 4) |
| n8n-workflows/2 - WhatsApp Inbox.json | When a client sends a photo or PDF: asks "which document is this?", saves it to their Drive folder, updates the sheet, replies "Received ✅, still pending: …" |
| n8n-workflows/3 - Daily Summary.json | Every day at 7 PM: sends the CA one WhatsApp message with today's numbers and who to call |
| TaxDocs Bot Sheet Template.xlsx | The CA's dashboard: Clients tab, Log tab, How to use tab |
| WhatsApp Templates.md | The 3 message templates to submit to Meta |

---

## Step 1: Google Sheet and Drive folder (15 min)
1. Sign in to Google Drive with your business Gmail.
2. Upload **TaxDocs Bot Sheet Template.xlsx**, open it, then **File → Save as Google Sheets**.
3. Copy the sheet ID from the address bar: `docs.google.com/spreadsheets/d/`**THIS-PART**`/edit`.
4. In Drive, create a folder called **TaxDocs Client Files**, open it and copy its ID: `drive.google.com/drive/folders/`**THIS-PART**.
5. In the Clients tab, row C001: put **your own** WhatsApp number (e.g. 919876543210). That's your test client.

## Step 2: Meta / WhatsApp (30 min)
1. Go to **developers.facebook.com → My Apps → Create App → Business type**, and link your Meta Business account.
2. Add the **WhatsApp** product, then open **WhatsApp → API Setup**.
3. Note down the **Phone number ID** and the API version shown in the sample code (e.g. v24.0).
4. Under "To", add and verify your own number (the test number can only message verified numbers).
5. Copy the **temporary access token**. It lasts 24 hours, which is fine for testing. For real customers we make a permanent token together (Business Settings → System Users).
6. Submit the 3 templates from **WhatsApp Templates.md**.

## Step 3: n8n server (30 min, about ₹600–1,000)
1. Buy **Hostinger KVM 1** with the **n8n** template, then open n8n at the address Hostinger gives you and create your login.
2. Write down your n8n address, e.g. `https://n8n.yourdomain.com`.

## Step 4: Connect Google to n8n (30 min, the fiddliest part)
1. In n8n: **Credentials → New → Google Sheets OAuth2 API**. Copy the **OAuth Redirect URL** it shows.
2. Go to **console.cloud.google.com** → create a project "TaxDocs" → **APIs & Services → Library**, then enable **Google Sheets API** and **Google Drive API**.
3. Go to **OAuth consent screen**: External, app name TaxDocs, your email, and add your Gmail as a test user.
4. Go to **Credentials → Create credentials → OAuth client ID → Web application**, and paste the redirect URL from n8n.
5. Copy the Client ID and Client Secret back into n8n, then click **Sign in with Google** and allow access.
6. Repeat for a **Google Drive OAuth2 API** credential, using the same client ID and secret.

## Step 5: WhatsApp token in n8n (5 min)
1. In n8n: **Credentials → New → Header Auth**. Name it `WhatsApp Token`.
2. Set **Name** to `Authorization` and **Value** to `Bearer ` followed by your token (with a space after Bearer).

## Step 6: Import the 3 workflows (20 min)
1. In n8n: **Workflows → Import from file**, and import the 3 JSON files one by one.
2. In each workflow, open the **Config** node and fill in: firm name, CA WhatsApp, sheet ID, folder ID, phone number ID and API version. Use the same values in all 3.
3. Open every Google Sheets / Google Drive node and select your credential. Open every HTTP Request node and select **WhatsApp Token**.
4. In workflow 2, open **Answer Meta** and replace `CHANGE_ME_VERIFY_TOKEN` with any secret word, e.g. `taxdocs2027`.
5. Save each one. Turn **workflow 2 ON** (Active).

## Step 7: Connect Meta to n8n (10 min)
1. In workflow 2, open **Incoming Message** → copy the **Production URL** (ends in `/webhook/taxdocs-wa`).
2. In Meta: **WhatsApp → Configuration → Webhook → Edit**. Paste that URL, and use the same secret word as the verify token. Click **Verify and save**.
3. Under webhook fields, **subscribe to `messages`**.

## Step 8: Test it (15 min)
1. Once the templates are approved, open workflow 1 and click **Test workflow**. You should get the document request on WhatsApp, and a folder should appear in Drive.
2. Send a photo to that WhatsApp number, pick "Form 16" from the list, and check that it lands in Drive, the sheet updates and you get "Received ✅".
3. Open workflow 3 and click **Test workflow**. The summary goes to the CA number.
4. If everything works, turn **workflows 1 and 3 ON**.

## For each real CA customer (later)
- V1 runs one copy per office: duplicate the 3 workflows, change the Config values, and use their Sheet, their Drive folder and their WhatsApp number.
- Their WhatsApp number needs Meta business verification. We'll do the first one together.
- Ask before using an existing number. A number on the WhatsApp Business app needs Meta's "coexistence" option, otherwise use a new SIM.

## If something breaks
- In n8n, open **Executions**, click the red run and screenshot the red node. Send it to me.
- If a message didn't send, check the **last_error** column in the sheet: it shows Meta's reason.
