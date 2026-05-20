# XAUUSD Hourly Engine Auto MT5 Bridge V8

This build uses the uploaded Hourly Engine strategy as the scanner logic and adds automatic MT5 execution.

## What it does
- Runs the Hourly Engine scan server-side on Netlify every 5 minutes.
- Uses Twelve Data 1-minute candles and builds synthetic M3 candles, matching the uploaded engine.
- Creates trade ideas only when the admin dashboard is ON and current UK time is inside your chosen scan window.
- Sends confirmed ideas to `bridge_trade_ideas` for the MT5 EA.
- MT5 EA polls the bridge and automatically executes from the broker live Bid/Ask price.
- Logs wins/losses in `hourly_engine_ideas` using the existing Hourly Engine outcome tracking.
- Logs execution status/errors in `bridge_trade_ideas` and `bridge_execution_logs`.

## Supabase
Run:
`supabase/schema.sql`

This adds:
- scanner ON/OFF
- scan start/finish times
- RR 0.5 to 1.1
- cooldown settings
- bridge trade queue
- execution logs

## Netlify environment variables
Required:
- SUPABASE_URL
- SUPABASE_ANON_KEY
- SUPABASE_SERVICE_ROLE_KEY
- TWELVEDATA_API_KEY
- BRIDGE_API_KEY
- APP_TIMEZONE=Europe/London
- DEFAULT_SYMBOL=XAU/USD

## MT5
Use only:
`mt5/SemiAutoBridgeEA.mq5`

Compile it in MetaEditor and attach it to XAUUSD.

MT5 inputs:
- BridgeBaseUrl = your Netlify site URL
- BridgeApiToken = BRIDGE_API_KEY value
- AutoExecute = true
- FixedLot = 0.01 by default

Also allow WebRequest in MT5:
Tools > Options > Expert Advisors > Allow WebRequest for listed URL > add your Netlify URL.
