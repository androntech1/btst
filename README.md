# 📈 Daily NSE Momentum Scanner & AI Engine

[![Daily Screener](https://github.com/androntech1/btst/actions/workflows/fetch_data.yml/badge.svg)](https://github.com/androntech1/btst/actions/workflows/fetch_data.yml)
[![Live Web Dashboard](https://img.shields.io/badge/Live_Dashboard-androntech1.github.io%2Fbtst-06b6d4?style=flat&logo=googlechrome)](https://androntech1.github.io/btst/)

Automated daily BTST momentum scanner for Indian NSE equities: 52-week-high breakout filtering, daily technicals, event gap-risk flags, and an optional AI ranking layer oriented toward a favorable next-day move.

---

**[Live dashboard](https://androntech1.github.io/btst/)** | [NIFTY open interest dashboard](https://androntech1.github.io/eod-oi-analysis/)

## ⚡ Latest scan: 16 December 2026

Scanned at 2026-12-17 01:07:45 IST. 21 stocks passed the momentum filter and 14 of them are within 10% of their 52-week high.

- **Top Rule-Based Pick:** **Grand Oak Canyons Distillery** (Composite: **75.0/100**)

| # | Stock | Price | Day | RSI | From 52W high | Score |
| ---: | :--- | ---: | ---: | ---: | ---: | ---: |
| 1 | Grand Oak Canyons Distillery (`GRANDOAK`) | 41.12 | +19.99% | 74 | 0.00% | 75.0 |
| 2 | Ajax Engineering (`AJAXENGG`) | 675.60 | +1.50% | 76 | -5.91% | 71.4 |
| 3 | Solara Active Pharma Sciences (`SOLARA`) | 740.55 | +6.85% | 71 | -4.32% | 68.0 |
| 4 | Karnika Industries (`KARNIKA`) | 174.05 | +6.78% | 74 | 3.91% | 67.8 |
| 5 | BLS E-Services (`BLSE`) | 170.28 | +3.29% | 77 | -2.25% | 66.0 |

_AI ranking was unavailable for this scan; the table is the rule-based ranking._

Check the scan time before acting on it: GitHub can start scheduled runs hours late.

---

## 🏗️ Scanner Architecture & Methodology

```text
ScanX NSE Equity Universe
       │
       ▼
[1] Mechanical Momentum Filter
    • Volume ≥ 2× 10-day SMA Volume
    • Positive Open Action (Open > BcOpen)
    • Positive Close Action (LTP > BcClose)
    • Momentum confirmation: RSI(14) ≥ 65
       │
       ▼
[2] 52-Week High Proximity + Enrichment (yfinance)
    • Current LTP within 10% of 52-Week High
    • Daily technicals: pivot/R1/S1, 20D overextension, ATR%, volume surge
    • yfinance event (ex-div/earnings) gap-risk flags
       │
       ├──► Rule-Based Top 5 (equal-weight composite: proximity + surge + RSI-health + not-overextended, × fundamentals gate)
       │
       ▼
[3] AI Quantitative & News Ranking (OpenRouter / Gemini) — toggle via AI_ENABLED
    • Blends technicals + catalyst/events for a next-day move
    • Output: AI Top 5 with Score (0-100), catalyst, strengths, risks & event flags
       │
       ▼
[4] Exports
    • data/raw/<date>.json (audit) + data/processed/<date>.json (flat)
    • data/data_latest.json + data/manifest.json (date index)
    • Interactive index.html on GitHub Pages
```

---

## ⚙️ Setup & Configuration

### Running Locally
```bash
git clone https://github.com/androntech1/btst.git
cd btst
pip install -r requirements.txt
cp .env.example .env   # then fill in OPENROUTER_API_KEY (or set AI_ENABLED=false)
python run_screener.py
```
This writes `data/raw/<date>.json`, `data/processed/<date>.json`, `data/data_latest.json`,
`data/manifest.json`, updates `README.md`, and re-embeds the latest scan into `index.html`
(open `index.html` directly in a browser to preview it offline). No API key is needed if
you set `AI_ENABLED=false` — the rule-based composite still runs standalone.

### Running via GitHub Actions
The [`fetch_data.yml`](.github/workflows/fetch_data.yml) workflow runs the same
`python run_screener.py` entry point in CI:
- **Scheduled:** automatically **Monday to Friday at 3:10 PM IST** (`10 15 * * 1-5`,
  `Asia/Kolkata`), 20 minutes before market close. GitHub often starts it later than that.
- **Manual:** open the repo's **Actions** tab → *Fetch and Filter ScanX Data* →
  **Run workflow** (`workflow_dispatch`) to trigger an off-schedule scan.
- **Secret required:** add `OPENROUTER_API_KEY` under **Settings → Secrets and
  variables → Actions** so the AI ranking step can run in CI (skip it and the workflow
  still runs rule-based only). `AI_PROVIDER` / `AI_MODEL` can be overridden as repo
  Actions **variables** if you don't want the defaults below.
- On success the workflow commits the refreshed `data/`, `README.md`, and `index.html`
  back to `main` as `github-actions[bot]` and GitHub Pages redeploys the dashboard.

### Environment Variables / Secrets
| Variable | Description | Default |
|:---|:---|:---|
| `OPENROUTER_API_KEY` | OpenRouter API Key (Required only when AI is enabled) | - |
| `AI_ENABLED` | Turn the AI ranking layer on/off (`false` runs rule-based only) | `true` |
| `AI_PROVIDER` | AI Provider (`openrouter` or `openai`) | `openrouter` |
| `AI_MODEL` | AI Model slug | `google/gemini-2.5-flash` |

---

> ⚠️ **Disclaimer:** This tool is for educational, screening, and research purposes only, not personalized investment advice. Scores are quantitative ranking signals, not guarantees of profit.
