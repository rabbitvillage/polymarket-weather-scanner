# polymarket-weather-scanner

A **read-only** scanner for Polymarket daily-high-temperature markets. It never places real orders.

For each supported city it reads the market's temperature buckets, pulls live METAR observations
for the settlement station, converts them the same way the resolution source displays them, and flags
buckets that are already "dead" (the observed high has passed the bucket) while the losing side can
still be bought below a price cap. A capital allocator then sizes a plan against order-book depth and
risk limits; `--paper` records that plan in a local simulated ledger.

**Authors:** originally written by [takahashiyosuke](https://github.com/takahashiyosuke);
co-maintained by [rabbitvillage](https://github.com/rabbitvillage). This is a joint work.

> Research code. Backtests show the edge is thin and that METAR can disagree with the official
> settlement value (see `results/SUMMARY.md`). Nothing here is financial advice.

## Architecture

| Module | Role |
| --- | --- |
| `weather_bot/cities.py` | 49 city modules (station, time zone, unit, rule quirks), one row per city |
| `weather_bot/polymarket.py` | Gamma market listing, rule parsing, CLOB order books |
| `weather_bot/observations.py` | METAR observations, converted to the value the settlement source shows |
| `weather_bot/detector.py` | Finds dead buckets and estimates profit after taker fees |
| `weather_bot/allocator.py` | Capital caps, ranking, depth-based sizing, paper ledger |
| `weather_bot/scan.py` | Entry point: run all city modules in parallel → allocate → print plan |
| `weather_bot/backtest.py`, `bt_report.py` | Historical replay against Polymarket trades and archived METAR |
| `weather_bot/config.py` | Endpoints and tunable thresholds |

## Requirements

Python 3.10+, standard library only — no `pip install` needed.

Outbound HTTPS access to: `gamma-api.polymarket.com`, `clob.polymarket.com`, `data-api.polymarket.com`,
`aviationweather.gov`, `mesonet.agron.iastate.edu`, `data.weather.gov.hk`.

## Environment variables

None. The scanner uses only public, unauthenticated endpoints and needs no API keys or wallet.
Tunable values live in `weather_bot/config.py` and command-line flags.

## Usage

```bash
python3 -m weather_bot.scan                               # one pass over all 49 cities
python3 -m weather_bot.scan --loop 30                     # repeat every 30 seconds
python3 -m weather_bot.scan --city tokyo --city taipei    # selected cities only
python3 -m weather_bot.scan --bankroll 2000 --paper       # paper-trade into ledger.json
python3 -m unittest discover -s tests                     # offline tests
```

Backtest (needs network):

```bash
python3 -m weather_bot.backtest --days 14 --out results/bt14
python3 -m weather_bot.bt_report results/bt14
```

The backtest compares Polymarket trade history (data-api) with archived METAR (Iowa State Mesonet):
for every city and day, how much traded below 99¢ after a bucket was already dead, how soon, and by
how many wallets. Raw output is git-ignored; a written summary of one 14-day run is in `results/SUMMARY.md`.

## License

MIT — see [LICENSE](LICENSE).

---

## 繁體中文簡介

Polymarket 每日最高溫盤口的**唯讀**掃描器，不下真單。每個城市模組讀取盤口的溫度區間與結算測站的 METAR 觀測，
找出「觀測最高溫已超過、確定不會贏」但輸的一邊仍有低於上限價格可買的區間；資金調度模組依盤口深度與風險上限
試算計畫，`--paper` 只記在本機模擬帳本。

原作者為 takahashiyosuke，rabbitvillage 共同維護，屬於共同作品。不需要任何金鑰或環境變數，只用 Python 標準函式庫。
回測顯示利潤很薄，且 METAR 可能與官方結算值不一致（見 `results/SUMMARY.md`），不構成投資建議。
