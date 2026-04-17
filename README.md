# TELES ADS — One-Click Deployment

**TELES ADS** is a full-stack Telegram Mini App SaaS platform for selling advertising services to Forex, Crypto, and Binary trading Telegram channels.

---

## 🚀 Deploy on Railway (Recommended)

1. **Create a new Railway project** at [railway.app](https://railway.app)
2. **Add a PostgreSQL database** service in your project
3. **Deploy this project** by uploading this folder or pushing to GitHub
4. **Set environment variables** (see table below) in the Railway dashboard
5. **Run the database setup** in Railway's shell:
   ```bash
   node setup-db.js
   ```
6. **Register the Telegram webhook:**
   ```bash
   APP_URL=https://your-app.up.railway.app node setup-webhook.js
   ```
7. **Open your Mini App** by starting a chat with your bot!

---

## 🔧 Environment Variables

| Variable | Required | Description |
|---|---|---|
| `DATABASE_URL` | ✅ | PostgreSQL connection string (Railway provides this automatically) |
| `TELEGRAM_BOT_TOKEN` | ✅ | Your bot token from [@BotFather](https://t.me/BotFather) |
| `PORT` | ✅ | Port to listen on (Railway sets this automatically) |
| `ADMIN_TELEGRAM_ID` | Optional | Your Telegram user ID for admin access (default: 7049127887) |
| `APP_URL` | Optional | Your deployed app URL (needed for webhook setup script) |

---

## 🐳 Deploy with Docker

```bash
# Build the image
docker build -t teles-ai .

# Run with environment variables
docker run -p 3000:3000 \
  -e DATABASE_URL="postgresql://user:pass@host/db" \
  -e TELEGRAM_BOT_TOKEN="your_bot_token" \
  -e PORT=3000 \
  teles-ai
```

---

## 📱 Bot Commands

**User Commands:**
- `/start` — Open the TELES ADS platform
- `/status` — Check your campaign status
- `/packages` — View advertising packages
- `/support` — Get help and support

**Admin Commands (Admin only):**
- `/teles` — Open admin panel
- `/broadcast <message>` — Send message to all users

---

## 💳 Payment Wallets

- **USDT TRC20:** `TDhNivo7HsfKu2jmxyjKBWXgkR9pn8dJPf`
- **USDT/BTCB BEP20:** `0x0fa48b8d8379e1ac7f6b8c5cff3d8d8c419492a9`

---

## 🔗 Links

- **Agency Telegram:** [@TelesAds](https://t.me/TelesAds)

---

*Built with Express.js, React, PostgreSQL, and the Telegram Bot API.*
