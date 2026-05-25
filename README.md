# Swiggy Offer Finder Bot

Production-ready Telegram bot that finds real-time Swiggy offers, coupons, best deals, budget filters, restaurant search, and pincode-based offers across 190+ Indian cities.

## Features

- **190+ Cities** with multi-location scanning
- **Real-time offers** from Swiggy API
- **Best Deals** — highest discounts first
- **Budget Filter** — per-person budget matching
- **Restaurant Search** — find specific brand offers
- **Pincode Offers** — any 6-digit Indian pincode
- **Split Bill Calculator** — divide cart amount among friends
- **Force Subscribe** — verify channel membership before use
- **Admin Panel** — users, channels, maintenance mode, health dashboard
- **Broadcast** — mass message all registered users
- **Anti-ban** — rate limiting, caching, FloodWait handling

## Deployment

### Replit (Default)
1. Import/upload project
2. Run `python main.py`
3. Bot auto-starts with polling

### Render / Koyeb / Railway / VPS

**Environment Variables:**
```bash
BOT_TOKEN=your_bot_token_from_botfather
ADMIN_ID=your_telegram_user_id
DEPLOY_MODE=polling          # or "webhook" for Koyeb/Render
WEBHOOK_URL=https://your-app.koyeb.app   # required for webhook mode
PORT=8080                    # health server port
```

**Deploy Steps:**
```bash
pip install -r requirements.txt
python main.py
```

## Commands

| Command | Description |
|---------|-------------|
| `/start` | Main menu with city selection |
| `/help` | Full usage guide |
| `/offers <city>` | Instant offers for any city |
| `/top <city>` | Best deals only |
| `/coupons <city>` | Coupon codes |
| `/budget <amount> <city>` | Budget filter |
| `/search <city> <brand>` | Search restaurant |
| `/admin` | Admin panel (admin only) |
| `/addchan` | Add force channel (admin only) |
| `/broadcast <msg>` | Mass message (admin only) |

## Admin Panel Sections

1. **Total Users** — registered, active (1h/24h/7d), requests, top cities
2. **Force Subscribe** — manage required channels, add/remove
3. **Maintenance Mode** — toggle bot on/off for all non-admin users
4. **Health Dashboard** — RAM, CPU, API ping, uptime, rate limits
5. **Broadcast** — send message to all users with flood-safe batching

## Persistent Storage

- `channels.json` — force-subscribe channels (survives restart/redeploy)
- `config.json` — maintenance mode toggle (survives restart/redeploy)

## Architecture

- **max_workers=200** ThreadPoolExecutor for Swiggy API calls
- **512 concurrent_updates** for Telegram
- **15-min city cache** + **5-min restaurant cache**
- **Health server** on port 8080 for deployment checks
- **Global error handler** catches all Telegram exceptions
- **Crash-recovery loop** — bot auto-restarts on failure
- **Memory cleanup** every ~24 min (expired cache + stale users)

## Files

- `main.py` — single-file bot (~4800 lines, everything included)
- `requirements.txt` — Python dependencies
- `Procfile` — platform process definition
- `runtime.txt` — Python version
- `.env.example` — environment variable template

## License

Private use only.
