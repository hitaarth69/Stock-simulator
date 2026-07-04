# 📊 ULTIMATE Stock Simulator

![Version](https://img.shields.io/badge/version-3.0-brightgreen)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-yellow)
![License](https://img.shields.io/badge/license-MIT-blue)

A **feature-packed, browser-based stock market simulator** built entirely with vanilla HTML, CSS, and JavaScript. 

Get **$100,000 in virtual cash** and start trading with **real-time market data**—without risking a single dollar. Practice professional strategies, master advanced order types, and learn everything about the stock market, all in one place.

🔗 **Live Demo:** [https://yourusername.github.io/repo-name/](https://yourusername.github.io/repo-name/)

---

## 🚀 Key Features

### 💰 Trading Engine
- **Market Orders** – Buy/Sell instantly at the current price.
- **Limit Orders** – Set a specific price; the system auto-executes when the market hits it.
- **Stop-Loss (SL) & Take-Profit (TP)** – Automatically sell to cap losses or lock in gains.
- **Fractional Shares** – Toggle between trading by **Shares** or by **Dollar Amount** (e.g., invest $500 instead of 1 share).

### 📈 Advanced Analytics
- **Equity Curve** – Visualize your Net Worth over time to track your trading performance.
- **Win Rate & P&L Stats** – Real-time metrics including Total Trades, Wins, Losses, Win Rate %, and Realized Profit/Loss.
- **Detailed Holdings Table** – View your positions, average cost, current price, and P&L percentage.

### 👁️ Customizable Watchlist
- Add or remove any stock ticker.
- Click any watchlist item to instantly load it into the trading panel.
- Automatically refreshes with live prices.

### 📰 Live News Feed
- Fetches the latest 5 headlines for the ticker you are currently viewing.
- Click any news link to read the full article.

### 🧠 Learn the Market (Built-in Education)
- **Basics** – Understand what stocks are and how the market works.
- **Order Types** – Detailed explanations of Market, Limit, SL, TP, and Trailing Stops.
- **Glossary** – 20+ essential terms (P&L, Market Cap, Volatility, etc.). Click "Highlight" to flash the corresponding UI element.
- **Strategies** – Learn Day Trading, Swing Trading, Value Investing, DCA, and more.

### 💾 Persistent Storage
- All your portfolio data, transaction history, watchlist, and equity curve are saved automatically in your browser's `localStorage`. 
- Refresh the page or close the browser—your progress is saved.

### 📡 Real-Time Data
- Powered by **Yahoo Finance** (free, no API key required).
- Smart **fallback/mock engine** ensures the simulator never breaks if the API rate-limits your requests.

---

## 🛠️ Tech Stack

- **Frontend:** Vanilla HTML5, CSS3, JavaScript (ES6+)
- **Charting:** Chart.js (CDN)
- **Icons:** Font Awesome (CDN)
- **Data Source:** Yahoo Finance API (query1.finance.yahoo.com)
- **Persistence:** Browser localStorage

*(Zero dependencies, no build tools, no backend required!)*

---

## 📂 Project Structure

This project is contained in a **single file** for ultimate simplicity:
