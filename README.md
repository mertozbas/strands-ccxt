# strands-ccxt

[![Awesome Strands Agents](https://img.shields.io/badge/Awesome-Strands%20Agents-00FF77?style=flat-square&logo=data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iMjkwIiBoZWlnaHQ9IjQ2MyIgdmlld0JveD0iMCAwIDI5MCA0NjMiIGZpbGw9Im5vbmUiIHhtbG5zPSJodHRwOi8vd3d3LnczLm9yZy8yMDAwL3N2ZyI+CjxwYXRoIGQ9Ik05Ny4yOTAyIDUyLjc4ODRDODUuMDY3NCA0OS4xNjY3IDcyLjIyMzQgNTYuMTM4OSA2OC42MDE3IDY4LjM2MTZDNjQuOTgwMSA4MC41ODQzIDcxLjk1MjQgOTMuNDI4MyA4NC4xNzQ5IDk3LjA1MDFMMjM1LjExNyAxMzkuNzc1QzI0NS4yMjMgMTQyLjc2OSAyNDYuMzU3IDE1Ni42MjggMjM2Ljg3NCAxNjEuMjI2TDMyLjU0NiAyNjAuMjkxQy0xNC45NDM5IDI4My4zMTYgLTkuMTYxMDcgMzUyLjc0IDQxLjQ4MzUgMzY3LjU5MUwxODkuNTUxIDQxMS4wMDlMMTkwLjEyNSA0MTEuMTY5QzIwMi4xODMgNDE0LjM3NiAyMTQuNjY1IDQwNy4zOTYgMjE4LjE5NiAzOTUuMzU1QzIyMS43ODQgMzgzLjEyMiAyMTQuNzc0IDM3MC4yOTYgMjAyLjU0MSAzNjYuNzA5TDU0LjQ3MzggMzIzLjI5MUM0NC4zNDQ3IDMyMC4zMjEgNDMuMTg3OSAzMDYuNDM2IDUyLjY4NTcgMzAxLjgzMUwyNTcuMDE0IDIwMi43NjZDMzA0LjQzMiAxNzkuNzc2IDI5OC43NTggMTEwLjQ4MyAyNDguMjMzIDk1LjUxMkw5Ny4yOTAyIDUyLjc4ODRaIiBmaWxsPSIjRkZGRkZGIi8+CjxwYXRoIGQ9Ik0yNTkuMTQ3IDAuOTgxODEyQzI3MS4zODkgLTIuNTc0OTggMjg0LjE5NyA0LjQ2NTcxIDI4Ny43NTQgMTYuNzA3NEMyOTEuMzExIDI4Ljk0OTIgMjg0LjI3IDQxLjc1NyAyNzIuMDI4IDQ1LjMxMzhMNzEuMTcyNyAxMDMuNjcxQzQwLjcxNDIgMTEyLjUyMSAzNy4xOTc2IDE1NC4yNjIgNjUuNzQ1OSAxNjguMDgzTDI0MS4zNDMgMjUzLjA5M0MzMDcuODcyIDI4NS4zMDIgMjk5Ljc5NCAzODIuNTQ2IDIyOC44NjIgNDAzLjMzNkwzMC40MDQxIDQ2MS41MDJDMTguMTcwNyA0NjUuMDg4IDUuMzQ3MDggNDU4LjA3OCAxLjc2MTUzIDQ0NS44NDRDLTEuODIzOSA0MzMuNjExIDUuMTg2MzcgNDIwLjc4NyAxNy40MTk3IDQxNy4yMDJMMjE1Ljg3OCAzNTkuMDM1QzI0Ni4yNzcgMzUwLjEyNSAyNDkuNzM5IDMwOC40NDkgMjIxLjIyNiAyOTQuNjQ1TDQ1LjYyOTcgMjA5LjYzNUMtMjAuOTgzNCAxNzcuMzg2IC0xMi43NzcyIDc5Ljk4OTMgNTguMjkyOCA1OS4zNDAyTDI1OS4xNDcgMC45ODE4MTJaIiBmaWxsPSIjRkZGRkZGIi8+Cjwvc3ZnPgo=&logoColor=white)](https://github.com/cagataycali/awesome-strands-agents)

Universal CCXT tool for [Strands Agents](https://github.com/strands-agents/sdk-python) - trade on 100+ cryptocurrency exchanges.

## Installation

```bash
pip install strands-ccxt

# With WebSocket support (ccxt.pro)
pip install strands-ccxt[pro]
```

## Quick Start

```python
from strands import Agent
from strands_ccxt import use_ccxt

agent = Agent(tools=[use_ccxt])

# Fetch BTC price
agent("What's the current BTC/USDT price on Bybit?")

# Compare prices across exchanges
agent("Compare BTC/USDT orderbooks on Binance, Bybit, and OKX")
```

## Configuration

Set credentials via environment variables:

```bash
# Generic (works for any exchange)
export CCXT_EXCHANGE=bybit
export CCXT_API_KEY=your_api_key
export CCXT_SECRET=your_secret

# Or exchange-specific
export BYBIT_API_KEY=your_api_key
export BYBIT_API_SECRET=your_secret

# Optional
export CCXT_DEFAULT_TYPE=swap    # spot, swap, future
export CCXT_SANDBOX=true         # Enable testnet
export CCXT_TIMEOUT=30000        # Request timeout (ms)
```

## Actions

### Discovery

| Action | Description |
|--------|-------------|
| `list_exchanges` | List all 100+ supported exchanges |
| `describe` | Get exchange capabilities and info |
| `list_methods` | List available API methods |
| `load_markets` | Load trading pairs/symbols |

### Market Data

| Action | Description |
|--------|-------------|
| `fetch_ticker` | Get ticker for a symbol |
| `fetch_tickers` | Get all tickers |
| `fetch_orderbook` | Get order book |
| `fetch_ohlcv` | Get OHLCV candles |
| `fetch_trades` | Get recent trades |

### Trading

| Action | Description |
|--------|-------------|
| `create_order` | Create buy/sell order |
| `cancel_order` | Cancel an order |
| `fetch_order` | Get order details |
| `fetch_orders` | Get all orders |
| `fetch_open_orders` | Get open orders |
| `fetch_closed_orders` | Get closed orders |

### Account

| Action | Description |
|--------|-------------|
| `fetch_balance` | Get account balance |
| `fetch_positions` | Get open positions |
| `fetch_my_trades` | Get trade history |

### Multi-Exchange

| Action | Description |
|--------|-------------|
| `multi_orderbook` | Compare orderbooks across exchanges |

### WebSocket (requires `[pro]`)

| Action | Description |
|--------|-------------|
| `watch_ticker` | Stream ticker updates |
| `watch_orderbook` | Stream orderbook updates |
| `watch_trades` | Stream trade updates |
| `watch_ohlcv` | Stream OHLCV updates |

### Generic

| Action | Description |
|--------|-------------|
| `call` | Call any exchange method directly |

## Examples

### Fetch Ticker

```python
use_ccxt(
    action="fetch_ticker",
    exchange="bybit",
    symbol="BTC/USDT"
)
```

### Fetch OHLCV Candles

```python
use_ccxt(
    action="fetch_ohlcv",
    symbol="BTC/USDT",
    timeframe="1h",
    limit=100
)
```

### Create Order

```python
use_ccxt(
    action="create_order",
    symbol="BTC/USDT",
    side="buy",
    order_type="limit",
    amount=0.001,
    price=50000
)
```

### Compare Orderbooks

```python
use_ccxt(
    action="multi_orderbook",
    exchanges='["binance", "bybit", "okx"]',
    symbol="BTC/USDT"
)
```

### Stream via WebSocket

```python
use_ccxt(
    action="watch_ticker",
    symbol="BTC/USDT",
    max_messages=10,
    max_seconds=30
)
```

### Call Any Method

```python
use_ccxt(
    action="call",
    method="fetch_funding_rate",
    args='["BTC/USDT:USDT"]'
)
```

## Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `action` | str | Operation to perform (required) |
| `exchange` | str | Exchange ID (e.g., "bybit") |
| `symbol` | str | Trading pair (e.g., "BTC/USDT") |
| `method` | str | Method name for `call` action |
| `args` | str | JSON array of positional arguments |
| `kwargs` | str | JSON object of keyword arguments |
| `config` | str | JSON object for exchange config |
| `side` | str | Order side: "buy" or "sell" |
| `order_type` | str | Order type: "market", "limit" |
| `amount` | float | Order quantity |
| `price` | float | Order price (limit orders) |
| `order_id` | str | Order ID for cancel/fetch |
| `exchanges` | str | JSON array of exchange IDs |
| `timeframe` | str | OHLCV timeframe (default: "1m") |
| `limit` | int | Number of results (default: 100) |
| `max_messages` | int | WebSocket message limit (default: 5) |
| `max_seconds` | int | WebSocket time limit (default: 15) |

## Supported Exchanges

100+ exchanges including:

- Binance, Binance US, Binance Futures
- Bybit (spot, derivatives)
- OKX (OKEx)
- Coinbase, Coinbase Pro
- Kraken, Kraken Futures
- KuCoin, KuCoin Futures
- Gate.io
- Bitget
- MEXC
- HTX (Huobi)
- Bitfinex
- Gemini
- Bitstamp
- And many more...

Use `use_ccxt(action="list_exchanges")` for the full list.

## Security

- API credentials are never logged or returned in responses
- Sensitive data is automatically redacted from output
- Supports exchange sandbox/testnet modes

## License

Apache-2.0
