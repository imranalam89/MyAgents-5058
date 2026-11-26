# MyAgents-5058 — Final Verified 3-Asset L2 + 24H Multi-Broker Live Engine (Port 5058)

Production 24/7 trading engine and full-control `live_journal_multibroker.html` command desk running all **3 Final Verified `#1` Strategies** simultaneously on **Port `5058`** with **zero third-party Python dependencies** (100% Python 3 Standard Library):

1. **Gold (`XAUTUSD`) — `MASTER_24H_ASIA_NY_PEAK`:**
   - 16 Floor Agents (`PF >= 1.05`, `DAVID >= 48%`) + `L2_JUDAS_4H_SWEEP` (`ADX < 48` Parabolic Shield) + Peak Asia/NY 24-Hour SL-Hunt Patterns (`24H_TREND_PB_L2` & `24H_2H_SWEEP_L2OF`, London muted) + `0.68x` ATR SL `[3.20–7.00]` + `0.85R` Fast Breakeven + `92%` Live-Wallet Margin Cap.
2. **Bitcoin (`BTCUSD`) — `MASTER_BTC_24H_L2_UPGRADED`:**
   - Strictly causal chronological priority: `24H_BTC_TREND_PB_KZ` (`00–04` & `13–17 UTC` 15m EMA50/200 + ADX>=20 + >=0.25% Pullback SL-Hunt + `5.0R` Runner) + `MERGE_1_VPS_EXACT_MASTER` with IS-only `14, 15, 22 UTC` fade mute.
3. **Ethereum (`ETHUSD`) — `MASTER_ETH_L2_SHIELDED`:**
   - Strictly causal chronological `MERGE_1` (`10, 22 UTC` muted) + `MERGE_6` (`5, 13, 20, 22 UTC` muted) — zero OOS snooping, G3P Router + Wick Shield + Co-Fire Multi-SL.

---

## Multi-Broker Control Desk (`live_journal_multibroker.html`)

- **Public View (Logged Out):** Displays **ONLY** your **Default `DELTA` Account** (live 1s prices, KPIs, equity curve, open positions, calendar, and trade ledger).
- **Admin View (After Password Login):** Add, edit, pause/resume, test, and inspect dedicated trade journals for unlimited accounts:
  - **Delta Exchange (`DELTA`)** — Direct REST API (`MAKER_CHASER` or `MARKET`, `RISK_USD` or `FIXED_LOT`)
  - **PickMyTrade V2 Webhook (`PICKMYTRADE`)** — Tradovate / Prop Futures (`MGC`, `MBT`, `MET`)
  - **Universal Outbound Webhook (`WEBHOOK`)** — Standard JSON, TradersPost, PineConnector, or Custom Template
  - **MetaTrader 5 (`MT5_API`)** — HTTP REST / EA Poll Queue
  - **Direct Tradovate API (`TRADOVATE_API`)**
  - **Inbound Signal Webhook & Telegram Alerts**

---

## Strict VPS Port & Repo Isolation

- Dedicated Folder: `/var/www/agents_team_5058`
- Dedicated Systemd Service: `agents_team_5058.service`
- Dedicated TCP Port: **`5058` ONLY**
- **Ports `5050`, `5055`, `5056`, and `5057` (and their GitHub repos / services) remain 100% untouched.**

---

## 1-Minute Hostinger VPS Deployment

SSH into your Hostinger VPS and run:

```bash
mkdir -p /var/www && cd /var/www
git clone https://github.com/imranalam89/MyAgents-5058.git agents_team_5058
cd /var/www/agents_team_5058
cp .env.example .env
nano .env   # Set a strong ADMIN_PASSWORD (and optional DELTA_API_KEY / SECRET, or add via Web UI)
chmod +x setup_hostinger_5058.sh
./setup_hostinger_5058.sh
```

Then open:
- **Live Journal & Multi-Broker Admin Desk:** `http://YOUR_VPS_IP:5058/`
- **16-Agent Strategy Architecture:** `http://YOUR_VPS_IP:5058/agents`

### Useful Service Commands

```bash
systemctl status agents_team_5058
journalctl -u agents_team_5058 -f
cd /var/www/agents_team_5058 && git pull && systemctl restart agents_team_5058
```
