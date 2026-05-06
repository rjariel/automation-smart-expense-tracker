# Smart Expense Tracker from Screenshots - Setup Guide

A fully automated expense tracking system that extracts receipt data from screenshots using OCR and AI categorization.

## 📋 Features

- ✅ Automatic receipt extraction via OCR (Mindee)
- ✅ AI-powered expense categorization (Claude)
- ✅ Google Drive → Google Sheets pipeline
- ✅ Instant Telegram notifications
- ✅ Weekly spending summary with insights
- ✅ Full audit trail with links to original receipts

---

## 🚀 Quick Start

### Prerequisites
- n8n instance (self-hosted or cloud)
- Google Account with Google Drive & Sheets API access
- Telegram account with bot token
- Mindee API account (free tier available)
- Anthropic API key (Claude)

### Step 1: Install & Import Workflow

```bash
# Clone this repo
git clone <your-repo>
cd expense-tracker

# Import workflow in n8n:
# 1. Go to n8n → Workflows
# 2. Click "+ New"
# 3. Click menu → Import from file
# 4. Select expense_tracker_workflow.json
```

---

## 🔑 Environment Variables Setup

Create a `.env` file in your n8n environment or set credentials in n8n UI:

```env
# Google API
GOOGLE_SHEETS_ID=your_spreadsheet_id_here
GOOGLE_DRIVE_FOLDER_ID=your_folder_id_here

# APIs
MINDEE_API_KEY=your_mindee_key_here
ANTHROPIC_API_KEY=your_anthropic_key_here

# Telegram
TELEGRAM_CHAT_ID=your_chat_id_here
TELEGRAM_BOT_TOKEN=your_bot_token_here
```

### How to Get Each Credential

#### Google Drive & Sheets ID
1. Open [Google Cloud Console](https://console.cloud.google.com)
2. Create a new project or select existing
3. Enable APIs:
   - Google Drive API
   - Google Sheets API
4. Create OAuth 2.0 credentials (Service Account)
5. Download JSON key
6. Spreadsheet ID: Copy from URL `docs.google.com/spreadsheets/d/{SHEET_ID}`

#### Folder ID for Screenshots
1. Open Google Drive
2. Create folder "expense-receipts"
3. Right-click → Share
4. URL: `drive.google.com/drive/folders/{FOLDER_ID}`

#### Mindee API Key
1. Sign up at [mindee.com](https://mindee.com)
2. Create account (free tier: 500 requests/month)
3. Get API key from dashboard
4. Use: "Expense Receipts" model (v5)

#### Anthropic API Key
1. Get key from [console.anthropic.com](https://console.anthropic.com)
2. Set in n8n credentials

#### Telegram Bot & Chat ID
```bash
# Create bot
# 1. Message @BotFather on Telegram
# 2. /newbot → follow prompts
# 3. Get bot token

# Get Chat ID
# 1. Message your new bot anything
# 2. Visit: https://api.telegram.org/bot{TOKEN}/getUpdates
# 3. Find your "id" in response
```

---

## 📊 Google Sheets Setup

Create a spreadsheet with two sheets:

### Sheet 1: "Expenses"
Headers:
```
A: Upload Date
B: Transaction Date
C: Merchant
D: Amount
E: Category
F: Description
G: Confidence
H: Receipt Link
```

### Sheet 2: "Summary"
(auto-populated by workflow)
```
A: Period
B: Total Spent
C: Top Category
D: Transaction Count
```

**Template:** Copy [this template](https://docs.google.com/spreadsheets/d/example) and update GOOGLE_SHEETS_ID in .env

---

## 🔌 Node-by-Node Configuration

### 1. Google Drive Trigger
- **Trigger type:** Watch folder
- **Folder:** expense-receipts (where you upload receipt screenshots)
- **File types:** Images (.jpg, .png)

### 2. Download File
- Retrieves binary image data from Google Drive

### 3. Extract Receipt Data (Mindee OCR)
- **API Endpoint:** `https://api.mindee.com/v1/products/expense_receipts/v5/predict`
- **Model:** Expense Receipts v5
- **Extracts:** merchant, amount, date, line items
- **Headers:** `Authorization: Token {{ MINDEE_API_KEY }}`

### 4. Categorize with Claude AI
- **Model:** claude-3-5-sonnet-20241022
- **Prompt:** Categorizes expense using receipt data
- **Categories:** Food, Transport, Shopping, Entertainment, Utilities, Healthcare, Education, Other
- **Output format:** JSON with category, description, confidence, notes

### 5. Log to Google Sheets
- Appends expense row to "Expenses" sheet
- Includes OCR data + AI categorization

### 6. Send Telegram Notification
- Instant notification on your phone
- Shows merchant, amount, category, receipt link

### 7. Weekly Summary (Scheduled)
- **Trigger:** Monday 9:00 AM
- **Reads:** Last 7 days of expenses from Sheets
- **AI Analysis:** Generates spending insights
- **Output:** Markdown-formatted summary

---

## 🛠️ Customization

### Change Notification Channel
Replace Telegram node with:
- **Slack:** Use Slack webhook for team notifications
- **Email:** Use Gmail or SMTP node
- **Discord:** Use Discord webhook

### Modify Categories
Edit Claude prompt in "Categorize with Claude AI" node:
```
"category": "one of: Custom, Categories, Here"
```

### Change Weekly Report Time
Edit "Weekly Summary Trigger" node:
- Trigger frequency
- Day of week
- Hour (in UTC)

### Add Budget Alerts
Insert conditional node after "Log to Google Sheets":
```
IF amount > $50 THEN send alert
IF category spending > monthly_budget THEN notify
```

---

## 📱 Usage

1. **Take receipt screenshot** → Save to Google Drive "expense-receipts" folder
2. **Workflow triggers automatically**
   - Extracts merchant, date, amount via OCR
   - Categorizes via AI
   - Logs to Sheets
   - Sends Telegram notification
3. **View weekly summary** → Monday 9:00 AM Telegram message

---

## 🐛 Troubleshooting

| Issue | Solution |
|-------|----------|
| Mindee returns empty | Ensure image quality is good, receipt is clear and flat |
| Claude API error | Check ANTHROPIC_API_KEY is valid in credentials |
| Telegram not sending | Verify TELEGRAM_CHAT_ID and BOT_TOKEN match |
| Google Sheets permission denied | Ensure service account email is shared in spreadsheet |
| Workflow doesn't trigger | Check folder ID is correct, image is in right format |

### Debug Mode
In n8n:
1. Click workflow → Settings → Debug
2. Enable "Save execution history"
3. Test nodes individually with sample data

---

## 💡 Pro Tips

### 1. Batch Upload
Upload multiple receipts at once—workflow processes each automatically.

### 2. Manual Corrections
Edit category/amount directly in Google Sheets. Use for retraining insights.

### 3. Export Reports
Use Google Sheets built-in charts on Summary sheet for visual spending trends.

### 4. Integrate with Banks
Add conditional logic to flag high-value transactions for reconciliation.

### 5. Tax-Deductible Tagging
Add column in Sheets for tax categorization, use for annual reports.

---

## 📈 Performance & Costs

| Service | Free Tier | Cost |
|---------|-----------|------|
| Google Drive/Sheets | Unlimited | Free* |
| Mindee OCR | 500/month | $0.05 per doc after |
| Claude API | Pay-as-you-go | ~$0.003/request |
| Telegram | Unlimited | Free |
| n8n Cloud | 1 workflow | $10/mo (unlimited self-hosted) |

*Google Workspace may apply if using business account

---

## 📄 License

MIT - Use and modify freely. Please credit original workflow.

---

## 🤝 Contributing

Found a bug? Have an improvement?
1. Fork this repo
2. Create feature branch
3. Submit pull request

---

## 📚 Resources

- [n8n Docs](https://docs.n8n.io/)
- [Mindee API](https://mindee.com/docs)
- [Claude API](https://docs.anthropic.com/)
- [Google Sheets API](https://developers.google.com/sheets/api)
- [Telegram Bot API](https://core.telegram.org/bots/api)

---

## FAQ

**Q: Can I use Make instead of n8n?**
A: Yes! The workflow translates 1:1. Use Make's modules instead of n8n nodes.

**Q: What about privacy?**
A: All data stays in your Google Drive/Sheets. Mindee sees only receipt image. Claude sees only extracted text.

**Q: Can I add multiple users?**
A: Yes! Create separate Telegram chat IDs in the workflow, or use n8n Teams feature.

**Q: Does it work with digital receipts?**
A: Yes! Screenshots of emails, PDF renders, or browser receipts all work.

---

Last updated: 2024-Q1 | Tested on n8n v1.20+
