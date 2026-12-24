English | [繁體中文](README.zh-TW.md)

# CryptoCurrencyDataAPI
This is a demo project. It shows how to get historical and live cryptocurrency prices from the public Bitfinex API (no API key needed) and display them in `dashboard.html`, an interactive page that runs entirely in the browser.

This is a personal student project for practice and learning. It is not for commercial use.

**Light mode**

![Dashboard in light mode showing a BTC/USD candlestick chart](docs/screenshot.png)

**Dark mode**

![Dashboard in dark mode showing a BTC/USD candlestick chart](docs/screenshot-dark.png)

`DataAPI.ipynb` also has examples for CoinAPI and CryptoCompare. Both require your own API keys.

## Disclaimer
- This project is for technical demonstration and educational purposes only. It is not investment advice.
- All price data comes from third-party APIs (such as Bitfinex). It is not guaranteed to be timely, accurate, or complete.
- You bear all risk for any decision you make based on information from this project.
- The project maintainers are not liable for data errors, API outages, or any losses.
- This project is not affiliated with or endorsed by Bitfinex, and is not an official Bitfinex product.

## Dashboard
Live demo: https://minkuanishere.github.io/CryptoCurrencyDataAPI/dashboard.html

Open `dashboard.html` directly in a browser. It needs an internet connection, but no API key or server.

Features:
- Live candlestick chart and prices from the public Bitfinex API, with no API key needed
- Multiple candle intervals, from 1 minute to 1 week
- Interactive zoom and pan
- CSV export of the loaded candles for a chosen date range
- Three interface languages: English, Traditional Chinese, and Japanese
- Manual switch between light and dark mode

## API key setup (DataAPI.ipynb)
Run `pip install python-dotenv`, then create a `.env` file in the project root. It is excluded by gitignore; do not commit it.

```
COINAPI_KEY=your_key
CRYPTOCOMPARE_API_KEY=your_key
```
