# 💰 Smart Expense Tracker from Screenshots

> Zero-friction expense tracking. Take a photo of your receipt. Get instant categorization, logging, and spending insights.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![n8n](https://img.shields.io/badge/Built%20with-n8n-blue)](https://n8n.io)
[![Make](https://img.shields.io/badge/Works%20with-Make-purple)](https://make.com)

---

## 🎯 Features

- 📸 **Automatic Receipt OCR** — Extract merchant, date, amount from receipt screenshots
- 🤖 **AI Categorization** — Claude automatically categorizes expenses (Food, Transport, Shopping, etc.)
- 📊 **Google Sheets Integration** — All data logged with full audit trail
- 📱 **Instant Notifications** — Telegram alerts on every expense
- 📈 **Weekly Insights** — Automated spending summary + trends analysis
- 🔐 **Privacy-First** — Data stays in your Google Drive, no third-party storage
- ⚡ **Fast** — Real-time processing, ~70 seconds from upload to notification
- 🛠️ **Fully Customizable** — Modify categories, alerts, schedules, formats

---

## 🚀 Quick Start

### Option 1: n8n (Recommended)

```bash
# 1. Clone this repo
git clone https://github.com/yourusername/smart-expense-tracker.git
cd smart-expense-tracker

# 2. Copy env template
cp .env.example .env
# Fill in your credentials (see SETUP_GUIDE.md)

# 3. In n8n, import the workflow
# Workflows → New → Import from file → expense_tracker_workflow.json

# 4. Test with a receipt screenshot in Google Drive
```

### Option 2: Make.com

```bash
# 1. Clone this repo
git clone https://github.com/yourusername/smart-expense-tracker.git

# 2. Copy env template and fill credentials
cp .env.example .env

# 3. In Make.com, create new scenario
# Import JSON from: expense_tracker_make.json

# 4. Test with a receipt
```

---

## 📋 Requirements

### APIs & Services
- **Google Account** — Drive + Sheets API access
- **Mindee API** — Free tier: 500 receipts/month
- **Anthropic Claude** — ~$0.003 per request
- **Telegram** — Free bot creation
- **n8n or Make** — Cloud or self-hosted

### Time to Set Up
- Easy path: 15 minutes
- Full setup with custom categories: 30 minutes
- Integration with existing tools: 1 hour

---

## 📖 Documentation

| File | Purpose |
|------|---------|
| [`SETUP_GUIDE.md`](./SETUP_GUIDE.md) | Complete step-by-step setup with credential guides |
| [`QUICK_REFERENCE.md`](./QUICK_REFERENCE.md) | Troubleshooting, customization, pro tips |
| [`expense_tracker_workflow.json`](./expense_tracker_workflow.json) | n8n workflow (import this) |
| [`expense_tracker_make.json`](./expense_tracker_make.json) | Make.com scenario (import this) |
| [`.env.example`](./.env.example) | Environment variables template |

---

## 💡 How It Works

```mermaid
graph LR
    A["📸 Receipt Screenshot"] -->|Upload to Drive| B["Google Drive"]
    B -->|n8n Detects| C["Download File"]
    C -->|Send Image| D["Mindee OCR"]
    D -->|Extract Data| E["Claude AI"]
    E -->|Categorize| F["Parse Response"]
    F -->|Log Entry| G["Google Sheets"]
    F -->|Send Alert| H["📱 Telegram"]
    G -->|Weekly Trigger| I["Generate Summary"]
    I -->|Send Report| H
```

### Data Flow
1. **Upload** receipt screenshot to `expense-receipts` folder in Google Drive
2. **Detect** — n8n workflow automatically detects new image
3. **Extract** — Mindee OCR reads merchant, date, amount
4. **Categorize** — Claude AI assigns category + description
5. **Log** — Entry appended to Google Sheets with full details
6. **Notify** — Instant Telegram message with transaction summary
7. **Weekly** — Monday 9 AM: automated spending analysis email

---

## 📊 Example Output

### Instant Notification (Telegram)
```
💰 Expense Tracked!

📍 Merchant: Starbucks
💵 Amount: $5.50
🏷️ Category: Food
📝 Description: Coffee and pastry
⭐ Confidence: high

🔗 Receipt: [Link to Drive]
```

### Weekly Summary (Telegram)
```
📊 Weekly Spending Summary

💰 Total Spent: $487.50
🏆 Top Categories:
  1. Shopping: $200.00
  2. Food: $125.00
  3. Transport: $65.00
  4. Utilities: $50.00
  5. Entertainment: $47.50

💳 Highest Transaction: $180.00 (Nike shoes)

📈 Insights:
- Spending 12% above average
- Food category up 23% vs last week
- Recommendation: Review entertainment purchases

📅 Next review: Next Monday 9:00 AM
```

### Google Sheets Tracking
```
Upload Date      | Transaction Date | Merchant    | Amount | Category    | Description    | Confidence | Receipt Link
2024-01-15 14:32 | 2024-01-15      | Starbucks   | 5.50   | Food        | Coffee         | high       | [Drive URL]
2024-01-15 15:12 | 2024-01-15      | Uber        | 12.30  | Transport   | Ride home      | high       | [Drive URL]
2024-01-15 18:45 | 2024-01-15      | Nike Store  | 180.00 | Shopping    | Running shoes  | high       | [Drive URL]
```

---

## 🔧 Customization

### Change Categories
Edit the Claude prompt in the "Categorize with Claude AI" node:
```javascript
"category": "one of: Groceries, Dining, Commute, Gas, Shopping, Entertainment, Subscriptions, Utilities, Health, Other"
```

### Change Notification Channel
Replace Telegram with:
- **Slack** — Use Slack webhook
- **Email** — Use Gmail/SMTP node
- **Discord** — Use Discord webhook

### Modify Weekly Report Schedule
In "Weekly Summary Trigger" node:
```javascript
"triggerAtDayOfWeek": "friday",  // Change day
"triggerAtHour": 18,            // Change time (6 PM)
```

### Add Budget Alerts
Insert conditional node:
```javascript
IF amount > $100 THEN send alert
IF monthly_category_total > $500 THEN notify
```

---

## 📈 Costs

| Service | Free Tier | Typical Cost |
|---------|-----------|--------------|
| Google Drive/Sheets | Unlimited | Free |
| Mindee OCR | 500/month | $0.05 per doc after |
| Claude API | Pay-per-use | ~$0.003 per request |
| Telegram | Unlimited | Free |
| n8n Cloud | Limited | $10/month (unlimited self-hosted) |
| Make | Limited | $0.99–99/month |

**Monthly estimate for moderate use:** $10–20

---

## 🤔 FAQ

**Q: What image formats work?**
A: JPG, PNG, WEBP. Ideally 1200x1600px or larger.

**Q: Does it work with digital receipts?**
A: Yes! Screenshot emails, PDFs, or browser receipts.

**Q: Can I use it for business expenses?**
A: Absolutely. Add custom categories like "Client Meeting" or "Office Supplies".

**Q: Is my data private?**
A: Yes. All data stays in your Google Drive. Mindee sees only image. Claude sees only extracted text.

**Q: Can multiple people use this?**
A: Yes. Create separate Telegram chat IDs or Slack channels per user.

**Q: What if OCR misreads the receipt?**
A: Edit the entry directly in Google Sheets. Add manual corrections.

---

## 🐛 Troubleshooting

| Issue | Solution |
|-------|----------|
| Workflow doesn't trigger | Verify folder ID and file format (JPG/PNG) |
| "Empty OCR response" | Ensure receipt is clear, well-lit, straight-on photo |
| Claude API error | Check ANTHROPIC_API_KEY is valid and has quota |
| Telegram not sending | Verify TELEGRAM_CHAT_ID and ensure bot is active |
| Google Sheets not updating | Re-authorize service account, check permissions |

For detailed troubleshooting, see [`QUICK_REFERENCE.md`](./QUICK_REFERENCE.md).

---

## 🛣️ Roadmap

- [ ] Multi-currency support
- [ ] Receipt image OCR enhancement (store images in Drive)
- [ ] Budget forecasting with ML
- [ ] Integration with YNAB/Mint APIs
- [ ] Tax report auto-generation
- [ ] Mobile app for quick logging
- [ ] Receipt duplicate detection
- [ ] Expense splitting between users

---

## 🤝 Contributing

Improvements welcome! Please:

1. Fork the repo
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit changes (`git commit -m 'Add amazing feature'`)
4. Push to branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

## 📜 License

MIT License — See [`LICENSE`](./LICENSE) file for details.

---

## 🙏 Acknowledgments

- Built with [n8n](https://n8n.io/) and [Make.com](https://make.com)
- OCR powered by [Mindee](https://mindee.com)
- AI categorization via [Anthropic Claude](https://anthropic.com)
- Infrastructure by Google & Telegram

---

## 📞 Support

- **Issues & Bug Reports** → [GitHub Issues](https://github.com/yourusername/smart-expense-tracker/issues)
- **Discussions** → [GitHub Discussions](https://github.com/yourusername/smart-expense-tracker/discussions)
- **Questions** → See [`QUICK_REFERENCE.md`](./QUICK_REFERENCE.md) FAQ section

---

## 🎓 Learn More

- [n8n Documentation](https://docs.n8n.io/)
- [Make.com Help Center](https://www.make.com/help)
- [Mindee API Guide](https://mindee.com/docs)
- [Claude API Documentation](https://docs.anthropic.com/)

---

<div align="center">

**Made with ❤️ for people who hate manual expense tracking**

[⭐ Star this repo if it helps you!](https://github.com/yourusername/smart-expense-tracker)

</div>
