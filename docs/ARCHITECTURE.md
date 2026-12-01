# How the Stock Portfolio Suggestion Engine Works

This document explains the architecture of the project: what each part does, how the parts talk to each other, and how a dollar amount becomes a portfolio with a live value and a 5-day trend. The diagrams use [Mermaid](https://mermaid.js.org/) and render directly on GitHub.

## Contents

1. [The big picture](#1-the-big-picture)
2. [Project files](#2-project-files)
3. [Architecture diagrams](#3-architecture-diagrams)
4. [Class diagrams](#4-class-diagrams)
5. [Request flows](#5-request-flows)
6. [How the money is divided](#6-how-the-money-is-divided)
7. [Live value and gain / loss](#7-live-value-and-gain--loss)
8. [Weekly trend](#8-weekly-trend)
9. [Where data is stored](#9-where-data-is-stored)
10. [Testing and offline mode](#10-testing-and-offline-mode)

---

## 1. The big picture

The application is a server-rendered Flask web app written in Python.

1. The user types an amount (minimum $5,000) and picks one or two strategies.
2. The **engine** checks the input, splits the money between the strategies, then between each strategy's stocks and ETFs.
3. The **market** layer gets live prices from Yahoo Finance (through the `yfinance` package) and the engine buys fractional shares at those prices.
4. The portfolio is saved in the user's session and the browser is redirected to the results page.
5. The results page shows the current value, the gain or loss, the allocation chart, the holdings table and the 5-day trend.
6. JavaScript in the page asks the server for a fresh value every 15 seconds and updates the numbers in place.

There is no database. The only external services are Yahoo Finance (prices), cdnjs (Chart.js) and Adobe Fonts (the typeface).

## 2. Project files

| Path | Role |
|---|---|
| `app.py` | Flask application factory `create_app()`. Defines all web routes and the JSON API. |
| `portfolio/strategies.py` | The `STRATEGIES` table: each strategy's name, description and holdings with weights. |
| `portfolio/engine.py` | Business logic: input validation, money division, share purchase, current value, per-strategy gain/loss and weekly history. |
| `portfolio/market.py` | Market data. `LiveMarket` (Yahoo Finance) and `OfflineMarket` (fixed sample prices). |
| `templates/base.html` | Page shell: top bar, main area, footer disclaimer, font stylesheet. |
| `templates/index.html` | Home page: amount field, strategy cards, money split slider, client-side "max two" rule. |
| `templates/portfolio.html` | Results page: key values, charts, tables, auto-refresh script. |
| `static/style.css` | All styles (warm paper minimal design, light and dark mode). |
| `tests/test_engine.py` | Unit and web tests. They use `OfflineMarket`, so they need no internet. |
| `render.yaml` | Render deployment blueprint (Gunicorn start command, Python version, secret key). |

## 3. Architecture diagrams

### 3.1 System context and deployment

```mermaid
flowchart LR
    user(["User / grader"])

    subgraph browser["Web browser"]
        html["HTML pages<br/>(Jinja2 output)"]
        js["Page JavaScript<br/>auto refresh every 15 s"]
        chart["Chart.js<br/>trend line + doughnut"]
    end

    subgraph render["Render web service (or local machine)"]
        gunicorn["Gunicorn<br/>2 workers x 4 threads"]
        flask["Flask app<br/>app.py"]
        engine["portfolio package<br/>engine / strategies / market"]
    end

    yahoo[("Yahoo Finance<br/>via yfinance")]
    cdn[("cdnjs<br/>Chart.js library")]
    fonts[("Adobe Fonts<br/>Neue Haas Unica")]

    user --> html
    html <-->|"HTTP: forms, redirects"| gunicorn
    js <-->|"HTTP: /api/value (JSON)"| gunicorn
    gunicorn --> flask --> engine
    engine -->|"live prices + daily closes"| yahoo
    html -.->|"script"| cdn
    html -.->|"stylesheet"| fonts
    chart --- html
```

### 3.2 Layers inside the application

Each layer only calls the layer below it. The engine never knows whether prices are live or sample data. It only calls `market.live_prices()` and `market.daily_closes()`.

```mermaid
flowchart TB
    subgraph presentation["Presentation layer"]
        templates["templates/<br/>base.html, index.html, portfolio.html"]
        css["static/style.css"]
    end

    subgraph web["Web layer (app.py)"]
        routes["HTML routes<br/>/ · /suggest · /portfolio · /portfolio.csv · /reset"]
        api["JSON API<br/>/api/suggest · /api/value · /api/history · /api/strategies"]
        session[("Flask session<br/>signed cookie")]
    end

    subgraph domain["Domain layer (portfolio/)"]
        engine["engine.py<br/>validate · build_portfolio · current_value<br/>strategy_breakdown · weekly_history"]
        strategies["strategies.py<br/>STRATEGIES table"]
    end

    subgraph data["Data layer (portfolio/market.py)"]
        live["LiveMarket"]
        offline["OfflineMarket"]
    end

    yahoo[("Yahoo Finance")]

    templates --> routes
    routes --> engine
    api --> engine
    routes <--> session
    api <--> session
    engine --> strategies
    engine --> live
    engine --> offline
    live --> yahoo
```

### 3.3 Pages and routes

```mermaid
flowchart LR
    home["GET /<br/>Make a portfolio"]
    suggest{{"POST /suggest"}}
    results["GET /portfolio<br/>Results page"]
    csv["GET /portfolio.csv<br/>Download CSV"]
    reset{{"POST /reset"}}

    home -->|"Suggest portfolio"| suggest
    suggest -->|"input OK: redirect"| results
    suggest -->|"InputError / MarketDataError:<br/>flash message + redirect"| home
    results -->|"Download CSV"| csv
    results -->|"Change input (form is kept)"| home
    results -->|"New portfolio"| reset
    reset -->|"clear session, redirect"| home
    home -->|"View last portfolio"| results
```

## 4. Class diagrams

Python modules that only hold functions are shown as classes with the `<<module>>` stereotype, so the diagram can show every public function and constant.

### 4.1 Code structure

```mermaid
classDiagram
    direction LR

    class app_py {
        <<module>>
        +REFRESH_SECONDS: int = 15
        +create_app(market) Flask
        +index() GET /
        +suggest() POST /suggest
        +show_portfolio() GET /portfolio
        +download_csv() GET /portfolio.csv
        +reset() POST /reset
        +api_suggest() POST /api/suggest
        +api_value() GET /api/value
        +api_history() GET /api/history
        +api_strategies() GET /api/strategies
    }

    class engine_py {
        <<module>>
        +MIN_AMOUNT: float = 5000
        +MAX_STRATEGIES: int = 2
        +SHARE_DECIMALS: int = 4
        +MIN_SPLIT: int = 10
        +MAX_SPLIT: int = 90
        +validate(amount, strategy_keys, split) tuple
        +floor_to(value, decimals) float
        +build_portfolio(amount, strategy_keys, split, market) Portfolio
        +current_value(portfolio, market) ValueSnapshot
        +strategy_breakdown(portfolio, prices) list~StrategyValue~
        +weekly_history(portfolio, market, days) History
        -_strategy_shares(portfolio, holding) dict
    }

    class strategies_py {
        <<module>>
        +STRATEGIES: dict~str, Strategy~
        +get_strategy(key) Strategy
        +all_symbols() list~str~
    }

    class market_py {
        <<module>>
        +HISTORY_DAYS: int = 5
        +SAMPLE_PRICES: dict~str, float~
        +default_market() Market
        +now_utc() datetime
        -_last_weekdays(count) list~str~
    }

    class Market {
        <<interface>>
        +source: str
        +live_prices(symbols) dict~str, float~
        +daily_closes(symbols, days) tuple
    }

    class LiveMarket {
        +source: str
        +live_prices(symbols) dict~str, float~
        +daily_closes(symbols, days) tuple
        -_last_price(symbol) float
    }

    class OfflineMarket {
        +source: str
        +live_prices(symbols) dict~str, float~
        +daily_closes(symbols, days) tuple
    }

    class InputError {
        <<exception>>
    }
    class MarketDataError {
        <<exception>>
    }
    class ValueError
    class Exception

    note for LiveMarket "source = Yahoo Finance (live)"
    note for OfflineMarket "source = Offline sample data (not live)"

    Market <|.. LiveMarket : implements
    Market <|.. OfflineMarket : implements
    ValueError <|-- InputError
    Exception <|-- MarketDataError

    app_py ..> engine_py : calls
    app_py ..> market_py : default_market()
    app_py ..> strategies_py : STRATEGIES for the home page
    engine_py ..> strategies_py : reads holdings and weights
    engine_py ..> Market : uses (dependency injection)
    engine_py ..> InputError : raises
    LiveMarket ..> MarketDataError : raises
    OfflineMarket ..> MarketDataError : raises
    market_py ..> LiveMarket : creates
    market_py ..> OfflineMarket : creates
```

`Market` is not a real Python class. Python uses duck typing, so any object with `source`, `live_prices()` and `daily_closes()` works. `create_app(market)` accepts a market object. The tests pass `OfflineMarket()`, and production uses `default_market()`, which returns `LiveMarket` unless `PORTFOLIO_OFFLINE=1`.

### 4.2 Data model

The engine passes plain dictionaries (so they can go straight into JSON and the session). The diagram shows their shape.

```mermaid
classDiagram
    direction LR

    class Strategy {
        +name: str
        +description: str
        +holdings: list~StrategyHolding~
    }
    class StrategyHolding {
        +symbol: str
        +name: str
        +type: "Stock" | "ETF"
        +weight: float
    }

    class Portfolio {
        +amount: float
        +strategies: list~StrategyAllocation~
        +holdings: list~Holding~
        +invested: float
        +cash: float
        +created: ISO time
        +source: str
    }
    class StrategyAllocation {
        +key: str
        +name: str
        +description: str
        +percent: int
        +amount: float
    }
    class Holding {
        +symbol: str
        +name: str
        +type: str
        +strategies: list~str~
        +target: float
        +by_strategy: dict~str, float~
        +price: float
        +shares: float
        +cost: float
        +percent: float
    }

    class ValueSnapshot {
        +time: ISO time
        +holdings: list~HoldingValue~
        +strategies: list~StrategyValue~
        +total: float
        +change: float
        +change_percent: float
        +source: str
    }
    class HoldingValue {
        +symbol: str
        +price: float
        +value: float
        +change: float
    }
    class StrategyValue {
        +key: str
        +name: str
        +invested: float
        +value: float
        +change: float
        +change_percent: float
    }

    class History {
        +dates: list~str~
        +values: list~float~
    }

    Strategy "1" *-- "3..*" StrategyHolding
    Portfolio "1" *-- "1..2" StrategyAllocation
    Portfolio "1" *-- "3..*" Holding
    StrategyAllocation ..> Strategy : copied from
    Holding ..> StrategyHolding : built from
    ValueSnapshot "1" *-- "*" HoldingValue
    ValueSnapshot "1" *-- "1..2" StrategyValue
    ValueSnapshot ..> Portfolio : computed from
    History ..> Portfolio : computed from
```

## 5. Request flows

### 5.1 Making a portfolio

```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant B as Browser
    participant A as Flask app (app.py)
    participant E as engine.py
    participant M as LiveMarket
    participant Y as Yahoo Finance

    U->>B: Types $15,000, picks Growth + Quality, split 60/40
    B->>A: POST /suggest (amount, strategies, split)
    A->>A: session["last_form"] = form
    A->>E: build_portfolio(amount, keys, split, market)
    E->>E: validate() (min $5,000, 1-2 strategies, split 10-90%)
    alt input is not correct
        E-->>A: raise InputError
        A-->>B: flash message, redirect to /
    else input is correct
        E->>E: plan dollars per symbol
        E->>M: live_prices(8 symbols)
        par one thread per symbol (max 8)
            M->>Y: Ticker(symbol).fast_info["last_price"]
            Y-->>M: price
        end
        M-->>E: {symbol: price}
        E->>E: shares = floor(dollars / price, 4 dp), cost, cash
        E-->>A: Portfolio dict
        A->>A: session["portfolio"] = portfolio
        A-->>B: 302 redirect to /portfolio
    end

    B->>A: GET /portfolio
    A->>E: current_value(portfolio, market)
    E->>M: live_prices(symbols)
    M->>Y: latest prices
    A->>E: weekly_history(portfolio, market)
    E->>M: daily_closes(symbols, 5)
    M->>Y: yf.download(period="1mo", interval="1d")
    A-->>B: portfolio.html (values, tables, chart data as JSON)
    B->>B: Chart.js draws trend + doughnut (after the web font loads)
```

### 5.2 Live update every 15 seconds

```mermaid
sequenceDiagram
    autonumber
    participant B as Browser (portfolio.html script)
    participant A as Flask app
    participant E as engine.py
    participant M as Market

    loop every 15 s, or when the user clicks "Update now"
        B->>B: status dot turns grey (busy)
        B->>A: GET /api/value (session cookie)
        A->>E: current_value(session["portfolio"], market)
        E->>M: live_prices(symbols)
        M-->>E: prices
        E->>E: value per holding, per strategy, total, change
        alt prices received
            E-->>A: ValueSnapshot
            A-->>B: 200 JSON
            B->>B: update Current value, Gain / loss, table, strategy P/L
            B->>B: number flashes if it changed, dot turns green
        else market data error
            A-->>B: 503 {"error": ...}
            B->>B: dot turns red, error in tooltip
        end
    end
```

## 6. How the money is divided

`build_portfolio()` divides the money in two levels, then buys fractional shares.

```mermaid
flowchart TD
    start(["amount, strategy keys, split"]) --> v{"validate()"}
    v -->|"error"| err(["InputError: flash message"])
    v -->|"OK"| s1["Level 1: strategy share<br/>1 strategy = 100%<br/>2 strategies = split% and (100 - split)%"]
    s1 --> s2["Level 2: for each holding in each strategy<br/>dollars = amount x strategy share x holding weight"]
    s2 --> merge["Merge by symbol<br/>(a symbol in both strategies gets both amounts)"]
    merge --> price["Get one live price per symbol"]
    price --> buy["shares = floor(dollars / price) to 4 decimals<br/>cost = shares x price"]
    buy --> cash["cash = amount - sum of costs<br/>(the money that rounding down leaves)"]
    cash --> done(["Portfolio"])
```

**Worked example** (the portfolio in the screenshot): $15,000, Growth 60%, Quality 40%.

| Step | Growth Investing (60%) | Quality Investing (40%) |
|---|---|---|
| Strategy amount | $15,000 x 0.60 = **$9,000** | $15,000 x 0.40 = **$6,000** |
| Per holding (weight 0.25 each) | $9,000 x 0.25 = **$2,250** for NVDA, MSFT, AMZN, VUG | $6,000 x 0.25 = **$1,500** for JNJ, V, COST, QUAL |
| Percent of total | 2,250 / 15,000 = **15%** each | 1,500 / 15,000 = **10%** each |
| NVDA at $152.55 | shares = floor(2250 / 152.55, 4) = **14.7492**, cost = **$2,249.99** | |

Rounding the shares down means the engine never spends more than the plan. The few cents left over from all holdings show as **Cash not used** ($0.13 in the screenshot). The strategy weights live in `portfolio/strategies.py`, and every strategy has at least 3 holdings (the spec requires 3), which a test checks.

## 7. Live value and gain / loss

`current_value()` gets a fresh price for every symbol and computes:

- **Holding value** = shares x live price
- **Holding gain / loss** = holding value - cost (cost = shares x buy price)
- **Current value** = sum of holding values + cash not used
- **Gain / loss** = current value - amount invested, also as a percent
- **Per strategy** (`strategy_breakdown()`): each strategy's cost and live value. A symbol that is in both strategies is shared by the dollars each strategy put into it (`by_strategy`).

The live price is `yfinance`'s `fast_info["last_price"]`: the close of the latest daily bar of the **regular trading session**. While the market is open, this is the latest traded price. Pre-market and after-hours trades are not included.

**Why the gain / loss can be $0.00 (0.00%).** The gain is measured against the **buy price**, and the buy price is the live price at the moment the portfolio was made. Two things together make it zero:

1. The portfolio was just made, so buy price = live price for every holding.
2. When the market is closed (weekdays before 9:30 a.m. or after 4:00 p.m. Eastern time, weekends and holidays), the regular-session price does not change. Every refresh returns the same price, so the gain stays at exactly $0.00.

During trading hours, the values start to move within seconds of making the portfolio. To see a non-zero gain while the market is closed, make the portfolio and look at it again after the next market open (the portfolio stays in the session).

## 8. Weekly trend

`weekly_history()` asks the market for the daily closing prices of all symbols (`yf.download(period="1mo", interval="1d")`), keeps the last 5 trading days, and computes:

> value on day *d* = cash + sum over holdings of (shares x close on day *d*)

It uses the shares bought today for every day. So the chart answers the question: "What would this exact portfolio have been worth at each of the last 5 closes?" Market holidays have no close and are skipped (for example, 2026-11-26, Thanksgiving, is not in the chart). The page shows the 5 values as a line chart, plus the daily values and changes in the "Show daily values" drop-down.

## 9. Where data is stored

| Data | Where | Lifetime |
|---|---|---|
| Strategy definitions | `portfolio/strategies.py` (code) | Permanent |
| The user's portfolio (`session["portfolio"]`) | Flask session: a cookie that the server signs with `SECRET_KEY` | Until the browser closes or the user clicks **New portfolio** |
| The last form input (`session["last_form"]`) | Same session cookie | So **Change input** shows the same values again |
| Live prices and history | Not stored. Fetched from Yahoo Finance on every request | Per request |

Because the portfolio is in the cookie, the server keeps no state. Any Gunicorn worker can answer any request, and a server restart does not lose portfolios. Render generates `SECRET_KEY` (`render.yaml`), so users cannot change the cookie contents.

## 10. Testing and offline mode

- `OfflineMarket` returns fixed sample prices (`SAMPLE_PRICES`) and a fixed 5-day pattern of moves. Start the app with `PORTFOLIO_OFFLINE=1 python app.py` to use it when there is no internet.
- The tests (`python -m pytest -q`) build the app with `create_app(OfflineMarket())`. They check the strategy table (3+ holdings, weights add up to 1), input validation, money division, that shares never cost more than the plan, current value, history, per-strategy gain/loss, and the web and JSON endpoints.
