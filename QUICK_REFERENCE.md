# Smart Expense Tracker - Quick Reference Card

## 🎯 What This Does

```
Receipt Screenshot → Google Drive → OCR Extraction → AI Categorization → Google Sheets + Telegram Alerts
```

---

## ⚡ 5-Minute Setup Checklist

- [ ] Have Google account with Drive & Sheets
- [ ] Have Telegram app installed
- [ ] Create Mindee account (mindee.com)
- [ ] Get Anthropic API key (console.anthropic.com)
- [ ] Create Telegram bot via @BotFather
- [ ] Copy `.env.example` → `.env` and fill credentials
- [ ] Import workflow JSON to n8n/Make
- [ ] Create Google Sheets with headers
- [ ] Test with a sample receipt screenshot

---

## 🔐 Credential Hierarchy (Easiest → Complex)

### 1. Telegram Bot & Chat ID (5 min)
```
1. Open Telegram
2. Search: @BotFather
3. /newbot → name your bot → get TOKEN
4. Message your bot
5. Visit: https://api.telegram.org/bot{TOKEN}/getUpdates
6. Find "id" field = CHAT_ID
```

### 2. Google Sheets (5 min)
```
1. Create spreadsheet at sheets.google.com
2. Copy ID from URL: docs.google.com/spreadsheets/d/{ID}
3. Create folder in Drive: "expense-receipts"
4. Copy folder ID from Drive URL
5. Share spreadsheet with service account email
```

### 3. Google APIs (10 min)
```
1. console.cloud.google.com
2. Create new project
3. Enable: Google Drive API + Google Sheets API
4. Create OAuth 2.0 Service Account
5. Download JSON key
6. In n8n: Add credentials with JSON
```

### 4. Mindee API Key (5 min)
```
1. mindee.com → Sign up
2. Verify email
3. Dashboard → API Keys
4. Copy key (keep secret)
```

### 5. Anthropic API Key (2 min)
```
1. console.anthropic.com → Sign in
2. API Keys section
3. Create new key
4. Copy to .env
```

---

## 📋 Workflow Execution Timeline

```
User uploads receipt screenshot
    ↓ (30 sec)
n8n detects new file in Google Drive
    ↓ (5 sec)
Download file from Drive
    ↓ (15 sec)
Send to Mindee OCR → Extract merchant, date, amount
    ↓ (5 sec)
Send extracted data to Claude AI → Categorize
    ↓ (10 sec)
Log to Google Sheets
    ↓ (5 sec)
Send Telegram notification
    ↓ (Instant)
User sees alert on phone with merchant + category

TOTAL: ~70 seconds from upload to notification
```

---

## 📊 Google Sheets Structure

### Expenses Sheet
```
Column A | Column B         | Column C    | Column D | Column E    | Column F      | Column G     | Column H
Date     | Trans Date       | Merchant    | Amount   | Category    | Description   | Confidence   | Link
---------|------------------|-------------|----------|-------------|---------------|--------------|----------
2024-01-15| 2024-01-15      | Starbucks   | 5.50     | Food        | Coffee        | high         | [Drive link]
2024-01-15| 2024-01-15      | Uber       | 12.30    | Transport   | Ride home     | high         | [Drive link]
```

### Summary Sheet (auto-populated)
```
Week Ending | Total    | Food  | Transport | Shopping | Top Category
2024-01-21  | $487.50  | $125  | $65       | $200     | Shopping
```

---

## 🆘 Common Issues & Fixes

| Problem | Cause | Fix |
|---------|-------|-----|
| Workflow doesn't trigger | Wrong folder ID | Check folder ID matches exactly |
| "File not found" error | Image format | Ensure JPG/PNG, not WEBP/GIF |
| Mindee returns empty | Bad image quality | Crop to receipt area, ensure clear |
| Claude error | API key invalid | Regenerate key at console.anthropic.com |
| Telegram silent | Wrong chat ID | Run `/getUpdates` again, verify ID matches |
| "Rate limit" error | Too many requests | Mindee has 500/month free. Upgrade plan. |
| Wrong category | AI confusion | Edit prompt in Claude node to be more specific |
| Empty Google Sheets | Auth issue | Re-authorize, ensure service account has access |

---

## 🛠️ Customization Quick Wins

### Add Monthly Budget Alert
In n8n, add node after "Log to Google Sheets":
```
IF amount > $50 THEN send alert
IF monthly_category_total > $200 THEN notify
```

### Change Weekly Report Day
Edit "Weekly Summary Trigger" node:
- Change "triggerAtDayOfWeek" from "monday" to "friday"
- Change "triggerAtHour" from 9 to 18 (6 PM)

### Add Slack Instead of Telegram
Replace "Send Telegram Notification" with:
- Add Slack node
- Post to #expenses channel
- Format same as Telegram message

### Modify Categories
Edit Claude prompt:
```
Find line: "one of: Food, Transport, Shopping..."
Replace with your categories
```

### Add Multiple Trackers
Create separate workflows for:
- Personal expenses
- Business expenses
- Team expenses
Each sends to different Telegram chat or Slack channel

---

## 📈 Expected Results (First Month)

After 1 week:
- ✅ 15-20 tracked expenses
- ✅ Clear category breakdown
- ✅ Spending patterns visible

After 1 month:
- ✅ 60-80 tracked expenses
- ✅ Confident on where money goes
- ✅ Budget insights
- ✅ Tax categorization ready

---

## 🚀 Advanced Moves

### 1. Integration with Bank Reconciliation
Link Google Sheets to YNAB or Mint API for auto-reconciliation

### 2. Tax Report Generation
Use Claude to auto-generate tax reports monthly:
```
Read all "Healthcare" + "Education" entries
Generate tax-deductible summary PDF
Email to accountant
```

### 3. Smart Budgeting
Add logic to reduce daily limits if approaching monthly cap:
```
IF (week_spent / week_budget) > 0.8
THEN reduce daily allowance alert
```

### 4. Receipt Image OCR Enhancement
Store receipt images in a linked Google Drive folder:
- Keeps audit trail
- Easy reference later
- Supports tax filing

### 5. Integrate with Google Home
Add voice command:
- "Hey Google, what did I spend this week?"
- Reads summary from Sheets via Smart Home API

---

## 📞 Getting Help

**n8n Issues:**
- Docs: docs.n8n.io
- Community: community.n8n.io
- Discord: discord.gg/n8n

**Make.com Issues:**
- Docs: make.com/en/help
- Community: community.make.com

**API Issues:**
- Mindee: support.mindee.com
- Anthropic: support.anthropic.com
- Google: support.google.com

---

## 🎓 Learning Path (If You Want to Extend)

1. **Understand n8n basics** (1 hour)
   - Learn node types
   - Test simple workflows
   - Try HTTP requests

2. **Explore OCR APIs** (30 min)
   - Test Mindee with sample receipts
   - See what data is extracted
   - Compare with Google Vision

3. **Master Claude API** (1 hour)
   - Learn prompt engineering
   - Test categorization logic
   - Experiment with JSON parsing

4. **Scale to teams** (2 hours)
   - Add multiple users
   - Create role-based sheets
   - Build admin dashboard

---

## 💾 Backing Up Your Data

```bash
# Export Google Sheets as CSV monthly
# File → Download → CSV

# Export workflow from n8n
# Workflow → Settings → Export

# Commit to git (never commit .env)
git add expense_tracker_workflow.json SETUP_GUIDE.md
git commit -m "expense tracker v1.0"
git push
```

---

## 📱 Pro Usage Tips

### Take Better Receipt Photos
- ✅ Straight-on angle
- ✅ Good lighting (no glare)
- ✅ Crop to receipt area only
- ✅ High contrast background
- ❌ Don't use blurry/angled shots

### Organize Receipts in Drive
```
expense-receipts/
├── 2024-01/
├── 2024-02/
└── 2024-03/
```

### Review Weekly
Every Monday, read summary, note unusual spends.

### Reconcile Monthly
Compare Sheets totals with bank statement.

---

**Version:** 1.0 | **Last Updated:** Jan 2024 | **Tested on:** n8n v1.20+, Make 2024
