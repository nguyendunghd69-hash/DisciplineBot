<h1 align="center">🧘 DisciplineBot — Trading Discipline Enforcer for MT5</h1>

<p align="center">
  <strong>Lot Limits · Automatic SL/TP · Daily Trade Cap</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/MQL5--Expert%20Advisor-FF6D00?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/MetaTrader--5-0078D7?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Risk%20Control-00897B?style=for-the-badge"/>
</p>

---

## 📖 Overview

An assistant for manual traders: it does not look for entries, it **enforces your own rules** on XAUUSD and US30.

### 🎯 What It Does

1. 👀 **Watches** open positions on a timer
2. 📏 **Limits** lot size per symbol
3. 🎯 **Sets** take-profit and stop-loss automatically
4. 🔒 **Moves** the stop to break-even and trails it
5. 🚦 **Caps** the number of trades per day

---

## 🏗️ System Architecture

```
Manual order → DisciplineBot (timer) → check lot / daily count
                                     → set SL & TP
                                     → break-even and trailing
```

---

## ✨ Key Features

### 🛡️ Rules
| Feature | Description |
|---------|-------------|
| **XAUUSD** | Own lot, SL, TP and trailing settings |
| **US30** | Own lot, SL, TP and trailing settings |
| **Daily cap** | 2 trades by default |
| **Unknown symbols** | Warns when a symbol is not configured |

---

## 🛠️ Tech Stack

| Component | Technology |
|-----------|-----------|
| **Language** | MQL5 |
| **Platform** | MetaTrader 5 |

---

## 📂 Project Structure

```
DisciplineBot.mq5    # Expert Advisor
```

---

## ⚠️ Disclaimer

> This is a **showcase repository**. Source code is not included.  
> Trading involves risk of loss. This tool does not guarantee results.

---

## 📄 License

All rights reserved.

---

<p align="center">
  <strong>Nguyễn Mạnh Dũng</strong>
  <br/>
  <a href="https://github.com/nguyendunghd69-hash">github.com/nguyendunghd69-hash</a>
</p>
