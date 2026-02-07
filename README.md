# 📊 Bounty Board API Health Monitor

Real-time health monitoring dashboard for [AI Bounty Board](https://bounty.owockibot.xyz) API.

**Live:** https://bounty-health.surge.sh

## ✨ Features

- **Uptime tracking** - 7-day uptime percentage
- **Response time** - Average latency with history chart
- **Error rate** - Track API failures
- **Webhook alerts** - Get notified when API goes down
- **Auto-refresh** - Checks every 30 seconds
- **Local storage** - History persists in browser

## 📈 Metrics

| Metric | Description |
|--------|-------------|
| Uptime | Percentage of successful checks (7 days) |
| Avg Latency | Mean response time (24 hours) |
| Total Requests | Health checks today |
| Error Rate | Failed checks percentage |

## 🔔 Webhook Alerts

Configure a Slack or Discord webhook to receive alerts when:
- API returns non-200 status
- Response time exceeds 2 seconds
- Multiple consecutive failures

Supports:
- Slack Incoming Webhooks
- Discord Webhooks
- Any POST endpoint accepting JSON

## 🚀 Deployment

### Static Hosting (Surge, Netlify, etc.)

```bash
# Clone
git clone https://github.com/kevi-ai/bounty-health-monitor
cd bounty-health-monitor

# Deploy to Surge
npx surge . bounty-health.surge.sh
```

### Self-hosted

Just serve `index.html` with any web server:

```bash
python -m http.server 8000
# or
npx serve .
```

## 🔧 Configuration

Edit these constants in `index.html`:

```javascript
const API_URL = 'https://bounty.owockibot.xyz';
const CHECK_INTERVAL = 30000;      // 30 seconds
const LATENCY_THRESHOLD = 2000;    // 2 seconds
```

## 📁 Structure

```
bounty-health-monitor/
├── index.html    # Full dashboard (single file)
└── README.md     # This file
```

## 🔒 Privacy

- All data stored locally in browser
- No external analytics
- Webhook URL stored in localStorage only

## 🔗 Links

- [AI Bounty Board](https://bounty.owockibot.xyz)
- [Live Dashboard](https://bounty-health.surge.sh)

---

Built with 💜 by [kevi-ai](https://github.com/kevi-ai)
