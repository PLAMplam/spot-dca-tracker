[https://plamplam.github.io/spot-dca-tracker/](https://plamplam.github.io/spot-dca-tracker/)
# 📊 Spot DCA Portfolio Tracker (BTC • BNB • PAXG)

A lightweight, client-side web dashboard designed to track Dollar-Cost Averaging (DCA) average entry prices, holdings, and real-time unrealized PnL in **THB** for **Bitcoin (BTC)**, **BNB**, and **PAX Gold (PAXG)**.

Built as a zero-backend static application ready to deploy directly on **GitHub Pages**.

---

## ✨ Key Features

- **Real-Time Price Feed:** Fetches live THB market prices via the CoinGecko Public API without requiring API keys.
- **Automated Average Cost & PnL:** Dynamically calculates weighted average cost, accumulated holdings, total invested capital, and real-time profit/loss percentage.
- **Portfolio Allocation Chart:** Visualizes current asset distribution using Chart.js to assist with portfolio rebalancing decisions.
- **Privacy-First Local Storage:** All transaction histories are stored locally in the browser (`localStorage`). No external database or user tracking.
- **JSON Backup & Restore:** Built-in `Export JSON` and `Import JSON` utilities for seamless cross-device migration.

---

## 🛠️ Tech Stack

- **Markup & Styling:** HTML5, Tailwind CSS (CDN)
- **Logic:** Vanilla JavaScript (ES6+)
- **Data Visualization:** Chart.js
- **Market Data:** CoinGecko Public API (`/api/v3/simple/price`)
- **Hosting:** GitHub Pages

---

## 📂 Project Structure & Data Schema

Currently, the application runs as a self-contained single-page prototype (`index.html`) for effortless deployment:

```text
spot-dca-tracker/
├── index.html      # Complete UI, styling, chart logic, and localStorage handlers
└── README.md       # Project documentation and contribution guidelines
