# Cryptoverse

A React dashboard for exploring cryptocurrencies: live prices, market stats, price history charts and crypto news.

![Cryptoverse](https://i.ibb.co/8gh5Jc8/image.png)

## Features

- **Home:** global crypto market stats, plus the top coins and latest news
- **Cryptocurrencies:** list of coins, with search
- **Coin details:** price, market cap, volume, supply and a **price history line chart** over different time periods
- **Exchanges:** list of crypto exchanges
- **News:** latest crypto news articles

## Tech Stack

| Area | Tech |
|---|---|
| UI | React, Ant Design, React Router |
| State & data fetching | Redux Toolkit + **RTK Query** (`cryptoApi`, `cryptoNewsApi`) |
| Charts | Chart.js, react-chartjs-2 |
| Data | Coin and news APIs via RapidAPI |
| Utils | millify (number formatting) |

## Run Locally

```bash
npm install
cp .env.example .env    # add your RapidAPI key and hosts
npm start
```

## Credits

Built while following the [JavaScript Mastery](https://www.youtube.com/@javascriptmastery) Cryptoverse tutorial, as practice with Redux Toolkit, RTK Query and third-party APIs.
