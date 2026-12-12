# Nifty 50 Assistant - setup guide (about 15 minutes, once)

This makes a web page you can open on your phone. Every weekday at about 4:15 PM IST (after the market closes) GitHub downloads fresh prices, scores all Nifty 50 stocks for short term and long term, and updates the page. It is free.

It does NOT update every second, does NOT place orders, and its scores are NOT a chance of profit. You place trades yourself in Zerodha.

## Steps (use a laptop or desktop browser, not the phone)

1. Make a free account at github.com.
2. Click **New repository**. Name it `nifty-assistant`. Choose **Public** (free GitHub Pages needs public), leave everything else empty, and click **Create repository**.
3. Click **uploading an existing file**. Drag in `scanner.py`, `template.html`, `tickers.txt`, `requirements.txt` and the `docs` folder. Click **Commit changes**.
4. Add the schedule file: click **Add file > Create new file**. In the name box type `.github/workflows/daily.yml` (typing the slashes makes the folders). Paste in the contents of `daily.yml` from this package. Click **Commit changes**.
5. Go to **Settings > Actions > General > Workflow permissions**, choose **Read and write permissions**, and Save.
6. Go to the **Actions** tab, click **Update Nifty 50 Assistant**, then **Run workflow**. Wait 2-3 minutes for a green tick.
7. Go to **Settings > Pages**. Under "Branch" choose `main` and folder `/docs`. Save. After a minute the page link appears at the top (looks like `https://YOURNAME.github.io/nifty-assistant/`).
8. Open that link on your phone and add it to your home screen.

## If something goes wrong
- Red cross in Actions: open it and send me the error text.
- "Only got data for N stocks": Yahoo Finance may be limiting requests. Run it again later.
- A stock is missing: its symbol in `tickers.txt` may have changed. The Nifty 50 list changes twice a year and I wrote this list from memory, so please check it at niftyindices.com.

## How to use the page
- **Short term tab:** stocks scoring 70+ are marked BUY. Each card shows an entry, a stop-loss and a target. If the price falls to the stop-loss, sell. Do not move the stop-loss lower.
- **Long term tab:** stocks scoring 70+ are marked ACCUMULATE. Buy in small parts over months, and hold for years.
- The "history" line on each short-term card shows how the same rule did on that stock's own past. If it is not clearly better than a random day, do not trust the signal.
- Start with fake (paper) trades for a few weeks, and never risk more than 1% of your money on one trade.

Educational tool only. Not licensed investment advice.
