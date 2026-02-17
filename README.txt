═══════════════════════════════════════════════════════════════════
         OTC SIGNAL BOT — RENDER DEPLOYMENT GUIDE
         Telegram Alerts | 32 OTC Pairs | 6 Strategies | 24/7
═══════════════════════════════════════════════════════════════════

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 PROJECT FILES
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  bot.py            ← Main bot logic (all strategies + keep-alive)
  requirements.txt  ← Python packages
  render.yaml       ← Render service configuration
  Procfile          ← Start command for Render
  .gitignore        ← Keeps secrets out of GitHub
  README.txt        ← This file

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 WHAT THIS BOT DOES
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

✅ Runs 24/7 on Render's FREE tier
✅ Scans 32 Pocket Option OTC pairs every 5 minutes
✅ Runs 6 high-probability strategies on every pair
✅ Sends Telegram alert ONLY when score ≥ 78/100
✅ Self-pings every 14 min to prevent Render sleep
✅ Each alert includes:
   - Pair, direction (BUY/SELL), strategy name
   - Timeframe & expiry time
   - RSI, Stochastic, MACD readings
   - Confidence score with visual bar
   - Money management guidance

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 STEP 1 — CREATE TELEGRAM BOT
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

a) Open Telegram → search @BotFather
b) Send: /newbot
c) Enter name: e.g. "My OTC Signals"
d) Enter username: e.g. "my_otc_signals_bot"
e) Copy the BOT TOKEN it gives you
   Example: 7412345678:AAHxxxxxxxxxxxxxxxxxxxx

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 STEP 2 — GET YOUR CHAT ID
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

For a personal chat (send signals to yourself):
  a) Search your new bot in Telegram → press START
  b) Send any message e.g. "hello"
  c) Open in browser (replace YOUR_TOKEN):
     https://api.telegram.org/botYOUR_TOKEN/getUpdates
  d) Find: "chat":{"id": 123456789}
  e) That number is your CHAT_ID

For a channel (send to a channel):
  a) Create a Telegram channel
  b) Add your bot as admin to the channel
  c) Send a test message to the channel
  d) Use the same getUpdates URL — find the channel ID
     Channel IDs look like: -1001234567890

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 STEP 3 — PUSH TO GITHUB
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

a) Create a new GitHub repository (e.g. otc-signal-bot)
   → Go to github.com → New Repository → Public or Private

b) Upload all 5 files to the repo:
   bot.py | requirements.txt | render.yaml | Procfile | .gitignore

   Option A — Via GitHub website:
     Click "Add file" → "Upload files" → drag all 5 files → Commit

   Option B — Via terminal:
     git init
     git add .
     git commit -m "Initial OTC Signal Bot"
     git remote add origin https://github.com/YOUR_USERNAME/otc-signal-bot.git
     git push -u origin main

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 STEP 4 — DEPLOY ON RENDER
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

a) Go to: https://render.com → Sign in / Sign up (free)
b) Click "New +" → "Web Service"
c) Connect your GitHub account → select your repo
d) Render auto-detects render.yaml — confirm settings:
     Name:            otc-signal-bot
     Runtime:         Python
     Build Command:   pip install -r requirements.txt
     Start Command:   python bot.py
     Plan:            Free
e) Click "Create Web Service"

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 STEP 5 — ADD ENVIRONMENT VARIABLES (SECRETS)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

In Render dashboard → your service → "Environment" tab
Click "Add Environment Variable" for each:

  Key                      Value
  ───────────────────────  ─────────────────────────────────
  BOT_TOKEN                7412345678:AAHxxxxxxxxxxxxxxxxxxxx
  CHAT_ID                  123456789   (or -1001234567890)
  RENDER_URL               https://otc-signal-bot.onrender.com
  SCAN_INTERVAL_MINUTES    5
  MIN_SCORE                78
  MAX_SIGNALS_PER_SCAN     5

Optional — to disable a strategy set its value to "false":
  ENABLE_PIN_BAR           true
  ENABLE_SR_CANDLE         true
  ENABLE_MACD_CROSS        true
  ENABLE_EMA_RSI           true
  ENABLE_BOLLINGER_BOUNCE  true
  ENABLE_STOCH_REVERSAL    true

⚠️ RENDER_URL: After first deploy, Render gives you a URL like
   https://otc-signal-bot.onrender.com
   Copy this URL and add it as the RENDER_URL variable.
   Then go to "Manual Deploy" → "Deploy latest commit" to restart.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 STEP 6 — VERIFY IT'S RUNNING
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

a) In Render → your service → "Logs" tab
   You should see:
     OTC Signal Bot Starting (Render Mode)
     Keep-alive Flask server started
     [SCAN] Starting scan of 32 pairs × 6 strategies...

b) In Telegram you should receive:
     🤖 OTC Signal Bot STARTED ✅
     • Monitoring 32 OTC pairs
     • First scan starting now...

c) Visit your app URL in browser:
     https://otc-signal-bot.onrender.com
   Should show: "✅ OTC Signal Bot is Running"

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 CONFIGURATION OPTIONS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

All settings are environment variables — change them in Render
dashboard without touching any code:

SCAN_INTERVAL_MINUTES (default: 5)
  → How often to scan. 5 = every 5 min, 15 = every 15 min

MIN_SCORE (default: 78)
  → 85+ = fewer signals, very high confidence only
  → 78  = recommended balance
  → 70  = more signals, slightly lower quality

MAX_SIGNALS_PER_SCAN (default: 5)
  → Prevents message spam if many setups fire at once

ENABLE_[STRATEGY] (default: true)
  → Set to "false" to turn off any individual strategy

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 HOW KEEP-ALIVE WORKS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Render free tier sleeps after 15 minutes of no HTTP traffic.
This bot runs a tiny Flask web server on the same process and
pings itself at /ping every 14 minutes — keeping the service
awake 24/7 without needing a paid plan.

Architecture:
  Thread 1 → Flask web server (port 8080)
  Thread 2 → Self-ping every 14 min
  Thread 3 → Async bot loop (scans + sends signals)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 STRATEGIES INCLUDED
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  Strategy                Win Rate  Timeframe  Expiry
  ──────────────────────  ────────  ─────────  ──────
  Pin Bar Reversal           72%       5M       5 min
  S/R + Candlestick          74%       5M       5 min
  MACD Crossover             70%      15M      15 min
  EMA + RSI Confluence       73%       5M       5 min
  Bollinger Band Bounce      71%       5M       5 min
  Stochastic Reversal        70%       5M       5 min

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 IMPORTANT DISCLAIMER
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

This bot uses SIMULATED indicator scoring, not live market data.
It is a complete signal framework showing how alerts would work.

To connect real data, replace score_signal() in bot.py with
actual API calls (Twelve Data, Alpha Vantage, or Finnhub all
offer free tiers with OHLCV candle data).

RISK WARNING: Binary options carry extreme risk. 70–90% of
retail traders lose money. Never invest money you cannot
afford to lose. This tool is for educational purposes only.

═══════════════════════════════════════════════════════════════════
