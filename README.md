# Stock Market News Alert

A Python script that watches a stock's daily price move and, when the move is large enough, pulls the latest news headlines about the company so you can see what is behind it. It is configured for Tesla (`TSLA`) by default.

## How it works

1. **Price check.** Fetches daily prices from the Alpha Vantage API, takes yesterday's close and the close of the day before, and computes the percentage difference.
2. **News lookup.** If the move is above the threshold (1% in the code), it queries NewsAPI for articles with the company name in the title and keeps the first three.
3. **Formatting.** Each article is turned into a short message: `Headline: … Brief: …`.
4. **Delivery.** The messages are printed. Sending each one as an SMS through Twilio is written in the script but commented out.

## Setup

```bash
git clone https://github.com/TanmayAgarwal123/stock-market.git
cd stock-market
pip install requests python-decouple
```

Create a `.env` file next to `main.py` that defines:

| Variable | Where to get it |
|---|---|
| `STOCK_API_KEY` | alphavantage.co |
| `NEWS_API_KEY` | newsapi.org |

Keep `.env` out of version control.

## Run it

```bash
python main.py
```

## Customising

- Change `STOCK_NAME` and `COMPANY_NAME` at the top of `main.py` to follow a different company.
- Change the `diff_percent > 1` condition to set how big a move triggers the news lookup.
- To get text messages, install `twilio`, add your Twilio credentials, and uncomment the Twilio block at the end of the script.

## Tech

Python, `requests`, `python-decouple`, Alpha Vantage API, NewsAPI.

## License

See [LICENSE](LICENSE).
