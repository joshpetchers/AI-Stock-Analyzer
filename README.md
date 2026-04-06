# Trade Signal — AI News Analyzer for VS Code

A VS Code extension that pulls firm-specific financial news from RSS feeds (NYT, Reuters, WSJ, etc.) and uses Claude AI to generate structured equity trade recommendations.

## Features

- 📡 **Live RSS Ingestion** — scans NYT Business, WSJ Markets, Reuters Business feeds (configurable)
- 🤖 **Claude-Powered Analysis** — sentiment analysis + BUY/SELL/HOLD/WATCH signal with confidence level
- 📊 **Structured Output** — signal, confidence, timeframe, sentiment score (-100 to +100), key drivers, risks
- 🔗 **Source Articles** — expandable list of articles used, click to open in browser
- ⚡ **Ticker Aliases** — recognizes AAPL → "Apple", TSLA → "Tesla", etc. for better article matching

## Setup

### 1. Install the Extension
```bash
cd trade-signal-extension
npm install
npx @vscode/vsce package
# Then install the generated .vsix from VS Code Extensions panel (... > Install from VSIX)
```

### 2. Set Your Anthropic API Key
Open the Command Palette (`Cmd/Ctrl+Shift+P`) → **Trade Signal: Set Anthropic API Key**

Get a key at [console.anthropic.com](https://console.anthropic.com)

### 3. Open the Sidebar
Click the Trade Signal icon (trending arrow chart) in the Activity Bar on the left.

## Usage

1. Type a ticker in the search box (e.g. `NVDA`, `JPM`, `AAPL`)
2. Hit **Analyze** or press Enter
3. The extension scans your RSS feeds for articles mentioning that company
4. Claude analyzes the sentiment and returns a structured recommendation

### Via Command Palette
`Cmd/Ctrl+Shift+P` → **Trade Signal: Analyze Ticker**

## Configuration

Open VS Code Settings (`Cmd/Ctrl+,`) and search "Trade Signal":

| Setting | Default | Description |
|---|---|---|
| `tradeSignal.rssFeeds` | NYT, WSJ, Reuters | Array of RSS feed URLs |
| `tradeSignal.maxArticles` | 8 | Max articles to send to Claude |
| `tradeSignal.anthropicApiKey` | — | Fallback API key (prefer using the secure secret store) |

### Adding Custom RSS Feeds
Paste any RSS URL into `tradeSignal.rssFeeds`. Good sources:
- `https://rss.nytimes.com/services/xml/rss/nyt/Business.xml`
- `https://feeds.a.dj.com/rss/RSSMarketsMain.xml`
- `https://feeds.reuters.com/reuters/businessNews`
- `https://feeds.finance.yahoo.com/rss/2.0/headline?s=AAPL&region=US&lang=en-US`
- `https://seekingalpha.com/market_currents.xml`

## Signal Reference

| Signal | Meaning |
|---|---|
| **BUY** | News sentiment is net positive; consider a long position |
| **SELL** | News sentiment is net negative; consider reducing exposure |
| **HOLD** | Mixed/neutral sentiment; no directional edge from news |
| **WATCH** | Significant news flow but insufficient directional clarity |

**Confidence**: HIGH / MEDIUM / LOW based on article volume and sentiment clarity.

**Sentiment Score**: -100 (extremely bearish) to +100 (extremely bullish).

## Disclaimer

This extension is for informational and educational purposes only. It is not financial advice. Always conduct your own research before making investment decisions.

## Development

```bash
# Install deps
npm install

# Open in VS Code
code .

# Press F5 to launch Extension Development Host
```
