# 🚀 Web3 Leads Intelligence (Portfolio Demo)

> AI-powered lead generation for Web3 marketing agencies — **demo/portfolio edition**.

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue.svg)](https://www.python.org/downloads/)
[![CI](https://github.com/padma02-drmn/web3-leads-intelligence/actions/workflows/ci.yml/badge.svg)](https://github.com/padma02-drmn/web3-leads-intelligence/actions/workflows/ci.yml)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

## 📌 What this repo is

This repository contains a **simplified demo** that showcases the architecture and flow of a Web3 leads pipeline:

- multi-source data collection (integration points)
- AI analysis (integration points)
- tier-based scoring/classification
- export pipeline

The production-grade implementation (full scrapers + business logic + keys) is intentionally **not included**.

## ▶️ Run

```bash
python3 demo_scraper.py
```

## 🧠 What it demonstrates

- Clean pipeline structure (fetch → analyze → classify → export)
- Extensible scoring logic
- Where to plug in APIs (Dexscreener/CoinGecko/Apify) + LLM providers (Groq/Gemini)

## 🔐 Notes on keys & security

- This demo does **not** require API keys.
- In production, keys should be loaded via environment variables and never committed.

## 📄 License

MIT
