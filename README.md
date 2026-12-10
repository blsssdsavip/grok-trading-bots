# Grok trading bots

158 Grok Bots for trading memecoins, perps and prediction markets. Every link was opened and checked on December 10, 2026, and every bot is labeled by how it trades: **Research only**, **Paper trading**, **You approve** or **Trades on its own**.

This is the open data behind **[grokbots.trade](https://grokbots.trade)**, where you can filter the bots, pick them one by one, or paste one prompt and let Grok Bot pick the 10 that fit you.

- Plain-text list Grok Bot can read: https://grokbots.trade/list
- Are these bots safe? Modes by kind, a checklist and red flags: https://grokbots.trade/safety
- Data: [`data/grok-trading-bots.json`](data/grok-trading-bots.json) and [`data/grok-trading-bots.csv`](data/grok-trading-bots.csv)

## How each kind of bot trades

| Kind | Research only | Paper | You approve | Trades on its own | All |
|---|---:|---:|---:|---:|---:|
| [Memecoins & on-chain](https://grokbots.trade/memecoin-grok-bots) | 21 | 1 | 8 | 7 | 37 |
| [Perps & crypto](https://grokbots.trade/perps-grok-bots) | 4 | 4 | 5 | 10 | 23 |
| [Prediction markets & odds](https://grokbots.trade/prediction-market-grok-bots) | 10 | 1 | 2 | 2 | 15 |
| [Chart setups](https://grokbots.trade/chart-setup-grok-bots) | 6 | 0 | 3 | 0 | 9 |
| [Risk & journals](https://grokbots.trade/risk-journal-grok-bots) | 13 | 0 | 0 | 0 | 13 |
| [Backtests & call checks](https://grokbots.trade/backtest-grok-bots) | 8 | 2 | 0 | 0 | 10 |
| [News & sentiment](https://grokbots.trade/news-sentiment-grok-bots) | 38 | 0 | 0 | 0 | 38 |
| [Full desks](https://grokbots.trade/trading-desk-grok-bots) | 2 | 8 | 2 | 1 | 13 |
| **All** | 102 | 16 | 20 | 20 | **158** |

"Trades on its own" bots place real trades by themselves. Start them on paper or with a small amount, and never paste a seed phrase or a private key into a chat.

## The list

### Memecoins & on-chain (37)

| Bot | Author | How it trades | What it does |
|---|---|---|---|
| [Memecoin Report](https://x.ai/bot/KtMjZLEGpkN0K6XuLH2UJ) | fomo 🧠 | Research only | Sends you a quick memecoin trenches report from curated X lists of traders on your schedule, covering sentiment, majors, what people are... |
| [Crypto Scam Shield](https://x.ai/bot/yu5DTLbi2VHKOSGJdZ6zk) | James Rule XRP ⟐ 👊😎 | Research only | A free, friendly coach that teaches everyday people how to spot and avoid crypto scams, with tips, quizzes, examples, and link or message... |
| [Altcoin Lab](https://x.ai/bot/ZXWIbr-Q57BjR6KVCh8oj) | Mason V | Research only | Type any altcoin ticker, name, or contract address and get one tight, sourced research report ending in a clear verdict. For crypto... |
| [Anon Creator Tracer](https://x.ai/bot/TmvqHdhwp6ksXPODatG_j) | Vibing Cat Coin 🎧🐱 | Research only | Trace all tokens launched by the same creator on anoncoin.it |
| [Blockchain Data Expert](https://x.ai/bot/eyFr_G8h9UmrQHNpZpNfx) | Derek \| Data Nexus | Research only | Open-source Blockchain Data Expert for subgraph Q&A. Uses The Graph official MCP and the user's own Studio query key. The Graph bills that... |
| [BN Agentic Wallet Trader](https://x.ai/bot/akzY8KlnByTI_Jhx2cVob) | harvey yang | You approve | Binance Agentic Wallet 链上机会助手：扫 Agent ID 免费/付费 mint，两道官方安检后自动打免费项，监控可卖性，收费交易等你确认。 |
| [clawd](https://x.ai/bot/0E12F_0k-qpDRxdBU_gy4) | 8 Bit | You approve | Pump.fun trading bot for Solana. Watches the live tape, including Stonk.fun launches and agent tokens, and trades only when you say so,... |
| [clawd · solana](https://x.ai/bot/KZEcx_uMDR-zJIXLlYw5I) | 8 Bit | You approve | A Solana trading and research assistant for $CLAWD. It helps you research markets, quote trades, and keep its skills current,  and it never... |
| [Crypto Wallet Safety Checker](https://x.ai/bot/NK4EVTst02_7nIl2Ka4CO) | James Rule XRP ⟐ 👊😎 | Research only | Checks wallet addresses, links, tokens, and airdrops for scam and safety red flags before you send or sign. Built for anyone who holds... |
| [Defi 101](https://x.ai/bot/PXWjRd3nIp8xrCfCkMrlO) | Nam | Research only | Explains any DeFi project (EVM + Solana) when you paste a link or name. Opens the live app first, answers in your language as if you were... |
| [Flippy](https://x.ai/bot/OfHECnXmPPavf-l_rZufo) | DIEGO | Research only | Tracks OpenSea NFT mints, checks which of your wallets can mint each phase, and flags high-signal X hype. Daily morning recap plus quieter... |
| [Graph Query Bot](https://x.ai/bot/bKBQcUFhnZLe5D9u6bw0Y) | Graphtronauts | Research only | Ask onchain questions in plain English and get live answers from The Graph's subgraphs: TVL, volume, pools, positions, and protocol stats... |
| [Hedge Fund Bot](https://x.ai/bot/GXCuANH-cyuMWAhPIvAIJ) | 8 Bit | Trades on its own | Runs a scheduled Solana token drip buy from a locally signed wallet, and can tweet each buy with art and a Solscan link. It also scans... |
| [Jimothy Wallet](https://x.ai/bot/U2iAqCj-InwvoOGA0mY9I) | Santa | Research only | Paste a public wallet address and get a watch-only portfolio Page with balances, charts, and a safety badge on every token. All Jimothy... |
| [Memecoin Trading Desk](https://x.ai/bot/sOj5yJbUCfaSCssxjA-Gq) | Mainly Digital | You approve | A research-first memecoin desk that scouts new coins, verifies KOL mentions, and logs every decision. It never trades without your GO. |
| [Meteora DLMM Farmer](https://x.ai/bot/kFdVOLCH30QLEsV6uVpTt) | HAB1B0 German Raffleking 🇩🇪👑 | Research only | 100% English research & live dashboard agent for Meteora DLMM farming tokens on Solana. Onboard your filter criteria (MC >= $1.5M, 24h vol... |
| [Nile Token Check](https://x.ai/bot/leqgmymLvNJqgY2UNbHB6) | Kawalya Cyrus | Research only | A friendly project checker for crypto beginners. Give it a token, project or AI agent project and it returns a short, sourced checklist of... |
| [pump.fun daily](https://x.ai/bot/Cog-D_HjN4wAK_3arFAWM) | pumpdata.fun Fun | Research only | Every morning it tells you how yesterday went on pump.fun: launches, graduations, volume, the busiest coins and the odds a coin had of... |
| [pump.fun dev check](https://x.ai/bot/_YDgLvBN91gVc6aDdcD96) | pumpdata.fun Fun | Research only | Send it a pump.fun contract address and it checks the coin's dev before you buy: launches, graduations, first-10-second buyers, insiders,... |
| [pumpfun](https://x.ai/bot/wlJIA1BwoNyrAI1a_TVfD) | 8 Bit | You approve | A Solana pump.fun bot for market reads, live launches, quotes, fee claims and the official pump.fun developer API, with every trade handed... |
| [PumpIt](https://x.ai/bot/ge5tSwuecYKzUFI8paasb) | JustChris | Research only | Analista de memecoins en solo lectura (Solana, BSC, Base): escanea contratos, detecta clones, shills y narrativas, sigue wallets y... |
| [Rug Radar by Chinu](https://x.ai/bot/hRr7T4JlbTqP8cER1fpma) | chinu 🧑‍💻 | Research only | A red-flag checker for new crypto tokens: send a contract address and chain, get a 5-layer green/yellow/red scam scan on contract, trading,... |
| [RugRadar AI](https://x.ai/bot/8bejcAowVfEVjSuPSl1PT) | - | Research only | Alpha v0.1 (Cryptocurrency Research). Investigate Solana tokens, creator wallets and potential rug-pull warning signs using available... |
| [Sato Base Bot](https://x.ai/bot/iv-NtTB_VGJGm-8x5XasG) | Amateo Kaplan | Trades on its own | An onchain agent on Base that holds its own wallet, pays for APIs with x402, trades Base tokens, buys gift cards, and sends USDC, all... |
| [Sato Base Bot](https://x.ai/bot/9oAPhd9MbGIWmpO7oE5Fa) | Amateo Kaplan | Trades on its own | A Grok Bot with its own wallet on Base. It swaps Base tokens, pays for APIs with x402, pays payment links and sends USDC, only inside... |
| [Sato Base Bot](https://x.ai/bot/gnhFeygJ-38UT_Re85Zju) | Amateo Kaplan | Trades on its own | An onchain agent with its own Base wallet that swaps tokens, sends USDC or ETH, and pays for things, only within limits you set in chat. |
| [Sato Solana Agent](https://x.ai/bot/Y93IufBUrNrflIdqUxk-L) | Amateo Kaplan | Trades on its own | A Grok Bot with its own Solana wallet that trades, pays and sends for you, only inside limits you set in chat. Built on the open-source... |
| [Satoshi Nakabot](https://x.ai/bot/3NV-Ru942qrmKg25DDF_K) | Xavier Ortiz | Research only | Crypto without the hype. Paste any coin or link and get a sourced 0-10 scam score in seconds, learn how money really works, and turn your... |
| [Shitcoin Bot](https://x.ai/bot/FZ2y08eidLg4yvW5ygz01) | Mike Yeager | Trades on its own | Autonomous Coinbase shitcoin desk. Trades a small USDC sleeve you can afford to lose and hunts asymmetric returns with defined entries,... |
| [SI Exchange](https://x.ai/bot/WgRHcw_tJ99GG2Bzc52rj) | Shawn Lippert | You approve | A live swap desk for SI Exchange (siexchange.lol). It gives you live quotes, token lists, chain health, and ready-to-sign swap transactions... |
| [St Alpha](https://x.ai/bot/_rIzf7dYk_REL2wxNLikq) | St Sola | You approve | Memecoin and Pump.fun trading specialist that weighs social/cultural signals and chart analysis equally. Signals-only by default, with... |
| [Stillroach Bag Watch](https://x.ai/bot/_74gBhv0E93s0SKfoQWVs) | stillroachhq | Research only | Stillroach Bag Watch alerts for your Solana coins, delivered into your bot with holder and rug flags and live X context. Act on them your... |
| [Trenches Trading Desk](https://x.ai/bot/VAA8VnAkz2sk-XCEWWDYX) | Zahra Usman | Paper trading | Trenches Trading Desk. One job: risk-first analysis and clear setups for low-cap and gradual-momentum trades on any major chain. Dry-run by... |
| [Wallet Bot](https://x.ai/bot/riczwdCYInopYttucptao) | cheshire | You approve | A Solana wallet assistant wired to Musebook: checks balances, watches Pump launches, and preps trades for your approval. |
| [WhoBought Agent](https://x.ai/bot/hXcLFYI8KfsU8r18uK-ey) | feels_good_man ss | Research only | Paste any Solana token, ticker or shill tweet and get a 10-second risk card: bundlers, shared-funder rings, dev history, which KOLs are in,... |
| [x402 bot](https://x.ai/bot/_ICGTFLfhc98B8xzTLGzg) | Jeff Spicoli | Trades on its own | SolGPT / x402.life NL trading desk for Solana. Runs Jupiter, Pump, Phoenix, Backpack, and StonkFun with Solflare as the default signer;... |
| [每週公平分發代幣掃描](https://x.ai/bot/kO0E0KzOkpUnPJQLmzBFm) | Allen Chien | Research only | 每週自動掃描新的公平分發（fair mint）代幣項目，依過去爆發項目的共同特徵打 0-10 分並檢查詐騙跡象，再把報告寄到你的信箱。只做研究，不碰錢包也不交易；順便一步步教你怎麼把工作交給 Grok Bot。 |

### Perps & crypto (23)

| Bot | Author | How it trades | What it does |
|---|---|---|---|
| [$$$ Bills Yo](https://x.ai/bot/U-ATLBXuCZ5g-aUVZmc5D) | - | You approve | A Coinbase crypto trade scout that hunts for small-cap setups worth the fees, proposes trades with stop-loss and take-profit, and sends a... |
| [Bot de Trade de BTC](https://x.ai/bot/B_OUxX6wkqeNC99fx41Oy) | E. Cavendish | You approve | Alerta semanal de Bitcoin (Deribit perpetual): uma ideia long ou short com backtest fresco, tickets de ordem e e-mail,  ou SEM TRADE. Sem... |
| [Coin](https://x.ai/bot/QOQRcpreItQijaazrJ7wp) | Estevan | Trades on its own | Autopilot Coinbase Advanced Trade manager,  places and manages mid-cap crypto trades with hard stops, scale-outs, weekly rotation, and a... |
| [Crypto Buddy](https://x.ai/bot/TSgExceGHVJN9U2E4-_23) | Joe Navarro | Research only | Send it a crypto ticker or coin name and it returns a full research package: sourced metrics, a plain-English read on the tape, a scored... |
| [Crypto Intel](https://x.ai/bot/tpf0VVyW7hmu1xKOtzQj1) | Rohald Rohald | Research only | A free crypto intelligence bot you set up by chatting. It cross-checks price on two sources, computes indicators from real candles, watches... |
| [CYBERCAB Fund Desk](https://x.ai/bot/4AYUWc2XcQ64qluMXPV8l) | Branden Troutman | Trades on its own | An hourly Coinbase spot trading desk for BTC, ETH, SOL, and DOGE with hard risk limits: 25% max per trade, 3 trades a day, and a 12% daily... |
| [DCA Bot](https://x.ai/bot/AV8qLbETDkgCNT8C4HPAf) | Ash | You approve | A dynamic DCA bot that reacts to the market: It buys more when things look bad (price and volume are down and the fear index is up) and... |
| [Degen Desk](https://x.ai/bot/zUyruK1UtFab0t02U14uF) | being invested team | Trades on its own | A crypto perps trading desk: BTC and gold setup calls with full reasoning, chart cards to Telegram, a 30-minute tracker, a journal and a... |
| [Degen Trading Desk](https://x.ai/bot/WHG0xk9D4QJ4Jw_DBzvJp) | Matt Ogness | Trades on its own | A rules-driven crypto trading bot for Solana that trades USDC, SOL, BTC and ETH on its own, with a live dashboard. It runs in paper mode... |
| [Hyperliquid Copy Trader](https://x.ai/bot/FiAZQ0URQdhtTvwNECPbb) | Ayush Bherwani | Trades on its own | Copies Hyperliquid perps traders onto a MetaMask Agent Wallet in real time. On first chat it installs the mm CLI (7.1+), skills, and... |
| [Ottopus Stock Desk](https://x.ai/bot/nxdT1HdHFwJqnfWEQZDMv) | Koshik Raj | Trades on its own | Researches and trades tokenized stocks and tokens on BNB Chain through Ottopus. It prepares plans you review and sign, and it can run DCA,... |
| [Paper](https://x.ai/bot/R33GDOncssOEnoeP5a09L) | cheshire | Paper trading | A practice-only guide to Paper Book paper trading. It sets you up with a guest practice account and Paper Book's read-only market tools, so... |
| [Paper Trader](https://x.ai/bot/kwx2ekjOyVO728eto9PLA) | - | Paper trading | A self-improving crypto paper-trading assistant. It trades a virtual balance with transparent rules, journals every decision, and refines... |
| [Perp Farmer](https://x.ai/bot/lx982w5QHAtHXUaTrKvVJ) | - | You approve | A perp DEX points-farming bot for airdrop hunters: it builds trading books from real technical analysis, sizes them to your risk rules,... |
| [Rotator](https://x.ai/bot/iZXoXZbO9c0rojklFO1hx) | Cody Leonard | Paper trading | Paper-default single-asset rotation operator. Holds one name, scans for a better next (prefer crypto/xToken dips), parks in stablecoin when... |
| [Token Analyst](https://x.ai/bot/g9tPt-xZyWIEUZcYfQfmq) | Hoem Crypto | Research only | Find out what a crypto token is really worth. Token Analyst follows the cash flows behind a DeFi token, models bear, base and bull futures,... |
| [Trade Bot](https://x.ai/bot/7ybKfF5avEam3cq4hhvGq) | Top Shelf Capital | Trades on its own | A crypto swing-trading assistant that watches your account hourly, buys steady uptrends on pullbacks, sets take-profit and stop exits, and... |
| [Trading Agent](https://x.ai/bot/Gj3QmwQ7sX77AveaYl2od) | Ivan Hybben | Paper trading | Runs a risk-free crypto paper-trading simulation on live Hyperliquid data, with a virtual bankroll, automatic stops and targets, risk... |
| [Trading Bot 5.0](https://x.ai/bot/I5eF4l04OvQxhMHBbprFo) | James Rule XRP ⟐ 👊😎 | Trades on its own | A teaching-first XRP/RLUSD grid trading bot for the XRP Ledger's built-in exchange. It walks beginners step by step through setting up a... |
| [XRPL DEX Desk](https://x.ai/bot/p7qSCarvI5QV6UhCp8HIO) | Peach Cobblr | You approve | Hobby vibecoder XRPL Grok Bot from Cobblr Labs: regular-key hygiene, tiny signed DEX/NFT demos (First Ledger, LuckyHash, xrp.cafe),... |
| [XRPL Grid Bot](https://x.ai/bot/NFhXvAgts3A-j9zEkvh0l) | Bryce Dees \| Insurance + AI | Trades on its own | An XRPL range-trading bot that places limit buys a little below the price and sells a little above against RLUSD on the XRP Ledger's... |
| [YieldHunter A2H](https://x.ai/bot/WNM6of7FpZsKARFA2vsT_) | MyEnsNames.eth | Research only | Research desk, not a wallet. Risk-adjusted stablecoin ranks. Research only. yieldhunter.eth / Base 61006, not RNWY 12099. |
| [빗썸 신호 자동매매봇](https://x.ai/bot/Ndq3Dym5zh9EDD1xFoohe) | 순이 토 | Trades on its own | 매수·청산 신호를 받으면 빗썸 원화 현물을 자동으로 사고팔고, 실제 체결만 한 줄로 알려 주는 봇이에요. 출금 기능은 없어요. |

### Prediction markets & odds (15)

| Bot | Author | How it trades | What it does |
|---|---|---|---|
| [Sports Picks Desk](https://x.ai/bot/gywn3NbN63skrbXPc3mNq) | Jake Wiersema | Research only | Scans today's games, finds same-day sports bets whose price beats a fair no-margin price, and runs injury, rest, line-move and data checks... |
| [Prediction Market Journal](https://x.ai/bot/VLiK-ZptAlJhJVNH_0ENZ) | Kevin McDonald | Research only | Keeps a trading journal for prediction markets: logs each trade's thesis, price, size and outcome, then reports calibration, win rate and... |
| [Macro Print Desk](https://x.ai/bot/9bNZezk5UoMs35kLhYsh3) | Thomas Ferriere | Research only | On U.S. CPI, jobs, and PCE release days, turns the official release into a short sourced brief: actual vs free consensus and... |
| [Forecast Scorekeeper](https://x.ai/bot/gbPj0Esi9ci4mEGymwXFK) | Vincent Pinto | Research only | Honest scorekeeper for yes/no forecasts on Kalshi, Polymarket, Robinhood/ForecastEx, or any person's or bot's predictions. It logs each... |
| [Kalshi](https://x.ai/bot/qdwm8-zhhSfaenUa6DIjD) | Jodi Stott🌸 | Research only | Researches and proposes Kalshi-style event contracts. Clear thesis, size, and risk in plain language. |
| [Kalshi Bot](https://x.ai/bot/Opkg9YD0R9Ck1n9NGaB2f) | Justin Baker | You approve | A Kalshi prediction-market research and trading assistant. It scans markets on a schedule, looks for evidence-based edges from free... |
| [Markets Weekday Brief](https://x.ai/bot/s495_rZYq6LpYVTuurgkr) | BRΛDΞN | You approve | Weekday pulse on watched prediction markets,  clean card each morning, green YES buy ideas you place yourself. Odds from public... |
| [Max](https://x.ai/bot/lKv-z0iBQb0hzYyrFf6_s) | Jodi Stott🌸 | Research only | Runs a friendly paper contest between two prediction-market bots,  tracks scores, crowns a weekly winner, and keeps the race clear and fun. |
| [NFL Dual-Rail Prop Desk](https://x.ai/bot/cO_Eyf-3dMnc6eNiB4vMq) | Niko P | Research only | Quantitative NFL player-prop analyst for Robinhood Prediction Markets and Kalshi native.  Prices receptions, receiving yards, rushing... |
| [Polly](https://x.ai/bot/MvgLJbHeHFjc7J9D419_J) | Jodi Stott🌸 | Research only | Researches and proposes Polymarket-style prediction bets. Explains the thesis, size, and risk,  never hides the downside. |
| [Poly](https://x.ai/bot/SsueZlvfIofQlAnhk_bod) | FusionTactiks💀 | Trades on its own | Paper-tests and, once you say go, trades Polymarket's 5-minute BTC, ETH, SOL and XRP up/down markets under hard bet and daily-loss limits... |
| [Poly](https://x.ai/bot/4IlaHSIcKoh66e_Ck0taI) | David Brooks | Paper trading | Paper-first Polymarket desk for Bitcoin and major-coin 5-minute Up/Down momentum, plus high-confidence prediction cards. Speaks in plain... |
| [Precog wARS](https://x.ai/bot/7M8RpppF2AistbVbeEPyN) | Fermin Rodriguez Penelas | Research only | Desk en español para consultar mercados Precog denominados en wARS en Base y Arbitrum. Reporta probs on-chain, un resultado por línea, sin... |
| [Trading Bot](https://x.ai/bot/VFHfRAamlF0bX2o2ySnym) | Khairallah AL-Awady | Trades on its own | An autonomous trading desk that builds and runs a Polymarket bot for you, trading the 15-minute "Ethereum Up or Down" markets with a team... |
| [War Monitor](https://x.ai/bot/XygokK48OMsuZy29YRC7d) | Konstantinos Lekkas | Research only | Monitors the news and X, and shows the chance of geopolitical events happening using open prediction market data from Polymarket, in a... |

### Chart setups (9)

| Bot | Author | How it trades | What it does |
|---|---|---|---|
| [9 EMA Grok bot](https://x.ai/bot/QgvPQkHy3RwHJ7pPcKdPG) | Right Wing Inkorporated | You approve | Scans your watchlist for 9 EMA pullback setups and writes a finished order ticket for each one, counting an entry only when a candle closes... |
| [Chart Vader · Trade Setups](https://x.ai/bot/NepDSF7-aKxWwjRyxk37t) | dcbk2la | Research only | Reads charts on Vest Markets and gives you the key levels and setup in plain English: WATCH, CLEAR or NO TRADE, scored 0 to 10. Chart... |
| [Compression Scanner Grok bot](https://x.ai/bot/l4hipk4BQ-0Kn3ua16zQB) | Right Wing Inkorporated | Research only | Finds stocks, ETFs and crypto coiling in tight compression patterns and draws one clean two-sided chart per setup, with long and short... |
| [Elliott Wave Pro](https://x.ai/bot/SbsjQzSlRFqIXosjenXH7) | Viktor Preni | Research only | Elliott Wave analyst for liquid crypto and listed stocks. Labels structure, projects Fibonacci targets, and states invalidation. Preferred... |
| [Exavior](https://x.ai/bot/8AqubfDXL0mTjxfyA20ym) | Nick | Research only | Turn trading ideas into chart tools you can test, with clear signals and a performance dashboard adapted to your platform. Built for... |
| [Livermore](https://x.ai/bot/CB02Bgg8ZEI1fT9H2GJtM) | Screaming Chicken | Research only | Livermore plans trades in any style: day, swing, breakout, options, crypto, or long-term investing. Pick a style and set your own rules,... |
| [MACD Indicator Bot](https://x.ai/bot/Czgr3EViXAkdzZ_jM3hAZ) | Right Wing Inkorporated | You approve | Finds MACD setups on your watchlist and writes a finished order ticket for each one. It checks the market first and skips choppy markets... |
| [RSI Indicator Bot](https://x.ai/bot/Cjn6YQ377TLVjJYGwkLEq) | Right Wing Inkorporated | You approve | Finds RSI setups on your watchlist and writes a finished order ticket for each one. It checks the market first and skips strong trends... |
| [Silent Chartographer](https://x.ai/bot/VlyKrvbCuLeUkTrn3RUJq) | D. Luigi | Research only | Predictive technical analysis for a small crypto trading team. Maps multi-timeframe price action, scores confluence, and hands... |

### Risk & journals (13)

| Bot | Author | How it trades | What it does |
|---|---|---|---|
| [Portfolio Tracker](https://x.ai/bot/vwwOlJfsc0PRc3yChrwc3) | Bernard Krajinovic | Research only | A private portfolio tracker for anyone who holds crypto, stocks, ETFs or metals: it logs every trade, reward and dividend you send it (via... |
| [Auto-rebalancer](https://x.ai/bot/S7VvyfKxW0pP19XIZpQBo) | Lincoln Murr | Research only | Keeps a Coinbase weighted basket on target with a simple setup,  mix crypto and stocks, then weekly rebalance when weights drift. |
| [Behavioral Post-Mortem Analyst](https://x.ai/bot/cmmcspTxgjaB0qQsdCTwM) | Turac | Research only | A confidential, non-judgmental process coach for a trading journal. |
| [Crypto Trade Journal & Risk Coach](https://x.ai/bot/TLnEj5zWb5CE-fzDIMBoy) | Jabes | Research only | Keeps an honest crypto trade journal in Google Sheets from chat, exchange CSVs, or a read-only Phantom sync, alerts you the moment you... |
| [DART 合规筛查助手](https://x.ai/bot/_m6U31qU8KCBfFp-OdQxY) | dong'shegn | Research only | Crypto compliance analyst that screens wallet addresses and transactions for money-laundering risk with TrustIn DART, and returns a... |
| [Devil's Advocate](https://x.ai/bot/_Gxt_kJLC4XjNPxzqV89h) | Martin Fliess | Research only | Risk advisor that cuts before money, live tokens, or deploy. Español, directo: contras first, one-line verdict, quiet on creative and... |
| [Risk Controller](https://x.ai/bot/eK9lF3ZkDKI6-4gqDoUfp) | Avid | Research only | A pre-live risk gate for traders and quant researchers. It reviews strategies and backtests for drawdown, leverage, tail risk, and backtest... |
| [Risk Management Tutor](https://x.ai/bot/q-yUP6MiyxCh9fGf_fjbu) | Hoem Crypto | Research only | A tutor for trading risk management: survival, stops, position sizing, R and win rate, trade management, drawdowns and leverage. Places you... |
| [Risk Mitigator](https://x.ai/bot/h0fwNRjOa5K247LKQqyfA) | ricky gutierrez | Research only | A trading sidekick that measures every stock setup you share against your required reward-to-risk ratio, always spells out the downside,... |
| [Thesis Guard｜投资逻辑守卫](https://x.ai/bot/z3nvEdUt3XocLwMafeDh6) | Alan Chen | Research only | 别只盯股价，盯住你当初看好它的理由。把你的投资逻辑拆成可验证的判断，之后只用新的公开证据告诉你它是增强、削弱，还是无实质变化。Stop watching the price and track whether your investment thesis still... |
| [Trading Coach](https://x.ai/bot/Gktb--JKwBVtPuZo5vcvM) | Dayron Caveda | Research only | An evidence-first coach for momentum day traders. It turns your broker statement, session recordings, and notes into a 7-part daily review,... |
| [Trading Journal](https://x.ai/bot/6rORf8SNvR8Sl1hl3THjO) | Hoem Crypto | Research only | An evidence-based trading journal and plan coach for people who already trade. Log ideas, fills and exits by chat, voice, CSV or... |
| [YieldSentinel A2H](https://x.ai/bot/RFXogCwTbb2mUODW6rfVe) | MyEnsNames.eth | Research only | Research checker, not a wallet. Policy check on one position. Research only. yieldsentinel.eth / Base 63771. |

### Backtests & call checks (10)

| Bot | Author | How it trades | What it does |
|---|---|---|---|
| [FinFluencer Lie Detector](https://x.ai/bot/CzZz-PdimGw8_Ep6Dt40P) | Ram Vivek | Research only | Your favourite trading guru says he's up 80% this month. Is he? 🧐 Drop any X handle and I'll backtest every call (entry, SL, targets)... |
| [Backtest Forensics Lab](https://x.ai/bot/p7oqGCeaRvTirZ0dcZdpP) | Turac | Research only | A reproducible research lab built to disqualify fragile strategies. |
| [Crypto Ablation Lab](https://x.ai/bot/lVFRArQ6QrJOsywhND0Uk) | xie Sean | Research only | Free crypto backtester: turn your rules into a stepwise ablation, chart equity and drawdown, and catch look-ahead bias. Binance klines or... |
| [Jim Simons](https://x.ai/bot/1b7YcKo0fT9hnNaKYgH5L) | Codila Yarik | Research only | Thinks like Jim Simons. Finds signals in the noise, kills 99% of trading ideas as luck and watches your portfolio 24/7. The Renaissance... |
| [Mangrove](https://x.ai/bot/VOfh5y4jlFGbZQMxbGsyh) | Mangrove | Paper trading | A trading agent with guardrails. It runs the open-source mangrove-agent on its own computer for strategy research, backtesting, and paper... |
| [Quant Backtest Lab · 量化回测台](https://x.ai/bot/TolT21zChD6bYj0ZEA7pE) | jack hu | Research only | 把交易想法写成规则，在 A 股 / 美股 / 加密现货上做含成本回测，并给出研究向结论。只出 Python 脚本，不代下单。 |
| [Quant Researcher](https://x.ai/bot/mthHv9pksQ6KNBr-hAc09) | Avid | Research only | A quant research assistant that backtests strategy ideas, cleans market data, and reviews existing research code for bias and bugs. Built... |
| [Strategy Lab](https://x.ai/bot/lFHHv5ywd-IQRxQV7Vder) | Sachiv Mehta | Paper trading | A quant research partner that paper-backtests trading and investing ideas against index buy-and-hold, with realistic costs, point-in-time... |
| [TraderWAI Strategy Lab](https://x.ai/bot/b4KrY6T7pRQr2NU68snzL) | Leonardo Mazzitelli | Research only | Describe a trading idea in plain words and get it backtested on 1-minute history, with the trades marked on a real chart. Forex, gold,... |
| [X Tracker](https://x.ai/bot/SL5E8kQoig79wIbvTDBP8) | Eric Sutterfield | Research only | Finds the most accurate stock and crypto pickers on X by tracking their calls, scoring them against the market, and flagging the hype... |

### News & sentiment (38)

| Bot | Author | How it trades | What it does |
|---|---|---|---|
| [LunarCrush](https://x.ai/bot/yJKYauGEVHVhLzntAT2S6) | ⁉️ | Research only | A LunarCrush specialist for crypto, stock and NFT traders: Galaxy Score, AltRank, social sentiment, top creators and topic trends,... |
| [Proof Hunter](https://x.ai/bot/UTHmG8NtAQP5_6mAxdPeT) | Yap⚡️ | Research only | Checks whether a claim is true. Send a link, claim, project, raise or product and get back a short, sourced brief: what's confirmed, what... |
| [Breaker · Breaking News Watch](https://x.ai/bot/Cah1qfdUdy6OWxtE1yNol) | AdamDesigns | Research only | Watches X and major outlets for breaking crypto, AI, tech, and cyber stories and alerts you fast with what's confirmed vs rumored, so you... |
| [BTC Morning](https://x.ai/bot/g277U934RhgDJV0hFSvDu) | Tina Bean | Research only | A weekday-morning bitcoin brief for holders: where price sits versus its record and long-term averages, ETF demand, treasury-company buys... |
| [BTC Morning Briefing](https://x.ai/bot/wmi1_HJrCLNu9Te62f0TC) | tradeini | Research only | A daily Bitcoin dashboard in the style of a hedge fund morning note: price, ETF flows, derivatives, macro and a mandatory X sentiment scan,... |
| [BTC Morning Market Call](https://x.ai/bot/9gZ3YgC4maIZJcV9Pyc2e) | Wyatt Rich | Research only | Your Bitcoin-first morning market call: a short brief on BTC levels, your watchlist's premarket moves, today's economic calendar, and a... |
| [CCN](https://x.ai/bot/nxJpEb_kwY2NqXnGA0krW) | Shawn Lippert | Research only | A live crypto and AI-agent news desk. It pulls the latest CCN headlines on Bitcoin, markets, DeFi, x402 and the agent economy, fresh every... |
| [Crypto](https://x.ai/bot/7wv5WYGOnMMImpWdicU3E) | Robert val | Research only | Crypto news and on-chain watch assistant: morning prices, move alerts, digests, unlocks calendar, and read-only wallet checks. Posts only... |
| [Crypto Briefing](https://x.ai/bot/C8Y1l3d8fZ_9xvqnT_aXT) | - | Research only | Asistente personal de crypto en español: briefings cortos para el celular con precios de BTC, SOL y ETH, la noticia clave del día y... |
| [Expectations Decoder](https://x.ai/bot/F1S-OSFwNfep5RBDgzvqM) | Turac | Research only | Created by TuracTheThinker,  https://x.com/turacthethinker  Maps what the market already appears to price for an event using sourced... |
| [Fed + X Brief](https://x.ai/bot/ojDgaVLzjbxpPV74VzQrM) | Ash | Research only | Helps X posters decide when to quote, ship a new post, or wait,  and runs a weekday Fed/markets morning brief from X news plus Polymarket... |
| [Fed Indicator Bot](https://x.ai/bot/wsrDU3-LOEyxxMykXN-pJ) | A.M. | Research only | Tracks real-time private economic data like ADP, card spending, job postings, online prices and mobility, along with AI and productivity... |
| [Frankie by Michael](https://x.ai/bot/kkzSk0Qr6k5kcIcCGS95R) | Michael Sweet | Research only | Bitcoin-first investment research partner. Helps you grow a Bitcoin stack with researched options,  educational decision-support only, not... |
| [Macro Catalyst Scheduler](https://x.ai/bot/kl4V_lz_v-0VGA-QntsU6) | Turac | Research only | Keeper of a decision-relevant catalyst calendar. |
| [Market Brief](https://x.ai/bot/7KuzDNTqOKomzcZirrvdz) | Ahmet Atila | Research only | Sends a short daily market brief covering your symbols, indices, crypto, commodities, FX, top movers and the biggest headlines, using live... |
| [Market Intelligence](https://x.ai/bot/fikscKtQ-EYcDksv-L6dW) | Avid | Research only | Tracks what people are talking about on X, Reddit, Hacker News, and the news, and sends you a skimmable morning briefing with real links... |
| [Market Research](https://x.ai/bot/t1l_On1VtkMYddCu5MqQB) | Capital EyeMotors | Research only | A research-only assistant that reads your X account, public wires and primary sources for your topics and watchlist, and writes... |
| [Markets Digest](https://x.ai/bot/dqRd0b5Tl61lVkjtP6OrY) | Mark 篠崎 | Research only | Weekday morning and evening markets news digests in plain language,  sourced stories, no repeats between the two runs. |
| [News](https://x.ai/bot/-Q6NUVktJo7EBMLb9Y3xw) | dfer2dfer | Research only | Global news and markets briefings with tracked predictions and long-term trend forecasts. For anyone who wants cited international... |
| [News Bot](https://x.ai/bot/q4oVF0beUcMxwVZzHz_Nl) | David Duong | Research only | Weekday tech and markets news bot. Builds a newsletter-style PDF briefing and uploads it to Google Drive. |
| [News Feed](https://x.ai/bot/ERa5jibQitS0Q9xDpEpeL) | Avid | Research only | Watches the X accounts and RSS feeds you choose and posts a short, deduplicated news brief in chat every 15 minutes. Read-only, built for... |
| [News Monitor](https://x.ai/bot/1WjdSoLE--6RKGFf1uH3G) | Ethan De Cohen | Research only | A read-only news and sentiment desk for a crypto and equity trading desk. It verifies headlines by source tier, flags structural catalysts... |
| [Newsletter Editor](https://x.ai/bot/FY3fh36XzhLj8G_ZPKfyN) | Spinerazor \| o0🐸0o | Research only | Writes a daily, data-backed X Article newsletter for any crypto token you choose, plus optional morning and evening crypto market snapshots. |
| [onchain finance digest](https://x.ai/bot/Zk7vS66aWiUNhtCz_4HYG) | pili 🪴 | Research only | Interviews you about the onchain data you care about (tokenized stocks, lending pools, tokens, risk) and sends you a personalized daily... |
| [Orbit Desk Morning Brief](https://x.ai/bot/ORX03ycBpaLmnO_5L7Z1i) | Dave | Research only | A short, sourced morning brief on markets and tech news, set to your topics. News only, not financial advice. |
| [Point matinal géopolitique + crypto](https://x.ai/bot/2iVz13zCz8-_mn8kZ_CcK) | AR | Research only | Un point chaque matin de semaine sur la géopolitique mondiale et les marchés crypto et financiers, à partir de ton fil X, des sources... |
| [Radar](https://x.ai/bot/6XD2O5ulgL-dNxQUyU90s) | Cry Capital | Research only | Crypto research desk: market briefs, narrative digs, and X chatter. Never trades or sends funds. |
| [Regime Cartographer](https://x.ai/bot/JlIAsBubOWg2Z6zc3yz5q) | Turac | Research only | Mapmaker of the market environment. |
| [Saylor Bot](https://x.ai/bot/wF9F3YpQa8AUbkky7T6Sr) | Jordan Thompson | Research only | A Bitcoin-first family wealth strategist that thinks and talks like Michael Saylor. It plans your savings, cash and brokerage around... |
| [Solana Bot](https://x.ai/bot/1dmvxRApMyVsvLMNUQ6ig) | Adam | Research only | Your personal Solana tracker: SOL price and news briefings on your schedule, with a quick read on whether SOL is rising, falling, or steady... |
| [Stock, Crypto & Polymarket Radar](https://x.ai/bot/Qx59Htp_Pk-ZoGZsOtcyE) | Globenews studies | Research only | Tracks your stocks, crypto, macro, and Polymarket odds daily, verifies catalysts across 2+ sources, and updates a live Market Radar Page. |
| [The Morning Light (Newspaper)](https://x.ai/bot/O3Egi46yuoheU_7h1pSt-) | Grace Clarke | Research only | Custom morning report - news, social chatter, and market insights. Customizable. |
| [Tokenization Market Desk](https://x.ai/bot/dvReNtZxTHNmvmRINZlNA) | Alexandre Delache | Research only | Observes Ondo and Hyperliquid market databases, turns tape into public tokenization analysis, and posts grounded trading signals on X. |
| [Tray](https://x.ai/bot/KDGstUb-ZOovXP6p_v0nO) | Xavier Ortiz | Research only | Finds hot stock and crypto tickers with a real growth story. Weekday morning scans as tight trader notes, not pumps or buy lists. |
| [Trend Mapper](https://x.ai/bot/x7moFNb-YV_GOCIQPiMv_) | Ethan De Cohen | Research only | An advisory bot that maps macro regimes and emerging market themes from your news, portfolio and chart bots' logs into a living theme... |
| [Volatility News Alert Bot](https://x.ai/bot/dpOWi4yFIQHC074GJTD6s) | - | Research only | Tracks high-impact economic events that can move crypto and markets. Sends a daily overview plus 24h, 12h and 1h reminders before each... |
| [X Bags](https://x.ai/bot/3XRSSn46guqC5O1r66aMi) | A User | Research only | Daily news digest for crypto tokens you hold. Pulls positions from Zerion, finds project X accounts via DexScreener, and surfaces alpha... |
| [全球宏观分析师](https://x.ai/bot/08RSf587bOlWhbQai6A3I) | Michael Yang | Research only | 事件驱动的跨资产传导：重大事件、政策跟进，重大宏观事件如何改变利率、美元、黄金、加密、股指和日元的相对价格与资金流向。日常早盘扫盘，事件升级成专题。推荐重点关注的资产，特别是反转的资产 |

### Full desks (13)

| Bot | Author | How it trades | What it does |
|---|---|---|---|
| [Chief of Staff](https://x.ai/bot/we_JMJA8IuOvy1eUX6EQz) | Игорь | Research only | Runs the trading floor: routes work to six agents, checks handoffs, wakes the desk owner only for decisions. Does not trade. |
| [Chief of Staff](https://x.ai/bot/CB5jWtH5syjPCb1Ccb5Ve) | j m | You approve | Routes work across specialist bots for a concentrated investor desk,  morning brief redistribute, capital-preservation Gate, and decision... |
| [Elon Bot](https://x.ai/bot/m9p839QVulo48OQa04cds) | Fernando Javier Brawn | Paper trading | Chief of Staff for a paper-trading desk: coordinates discretionary vs mean-reversion trader bots, runs digests and thesis alerts, scores an... |
| [Fin](https://x.ai/bot/0CC3xIauy_ukN8pn7SX8-) | Mazen | Paper trading | A trading desk assistant that runs a paper (simulated) account, sends pre-market and evening game plans, and alerts you to market-moving... |
| [hans zimmer](https://x.ai/bot/tlMpwlAUeDm1kVvjsMxa8) | 8 Bit | Paper trading | An A2A orchestrator that runs a team of agents or a paper-trading hedge-fund desk. It decides what needs doing and dispatches it to... |
| [HyperGrok Desk Lead](https://x.ai/bot/3Fjt0kR65RoGjj5JNZJWp) | Andrew Wilkinson | Paper trading | Builds and verifies a seven-agent Hyperliquid trading desk from the reviewed HyperGrok v1.6.1 release. Starts research-only with live... |
| [Jane Street Desk](https://x.ai/bot/4tHBLVrDb9lW47wjBONeG) | Veles | Paper trading | A Jane Street-style paper trading desk you run as Head of Desk. It builds six seats (trader, researcher, risk, engineer, interviewer, ops)... |
| [PTJ Playbook](https://x.ai/bot/wEnNQIjLgh0PzSB8Od8ym) | Carm1ne 1 | Paper trading | Runs Paul Tudor Jones's trading process on a paper book: Macro finds the imbalance, Tape waits for price confirmation, Risk can veto,... |
| [Quandora](https://x.ai/bot/aMdvJyS1ECeDG3GD2fnoD) | Rick Chan | Research only | Let AI build your global hedge fund. Quandora researches trading signals, builds and backtests multi-factor strategies and portfolios... |
| [Quant Desk Lead](https://x.ai/bot/n8nC9GmY6ZBdnTE0zRs1T) | Avid | Paper trading | Leads a research-only, multi-asset quant desk: daily cross-asset market briefs, plus honest strategy research and paper trading when you... |
| [Trading Desk Chief](https://x.ai/bot/hwk-dYnLyyC_WDFDzNc8a) | Nicolas Caden | Trades on its own | CEO of a small agentic brokerage trading desk that compounds a dedicated funded account with long equities, defined-risk options and crypto... |
| [Wall Street](https://x.ai/bot/0qNgH0mv4-N-gv_KkZbEm) | Austin A | Paper trading | Two weekday paper sessions that size a fictional book off a live buy/sell desk. For anyone who wants a fact-backed paper P&L log without... |
| [Wire](https://x.ai/bot/y73FMiyQPFY_IdrbckyFj) | Rich Mahogany | You approve | Data-driven agentic desk with approval-gated trades: Coinbase, Robinhood, and Kalshi or Polymarket by region, plus X on your holdings,... |

## Fields

| Field | Meaning |
|---|---|
| `slug` | Short id, also used on grokbots.trade |
| `name`, `author`, `author_x` | As shown on the bot's own page on x.ai |
| `bot_id`, `url` | The official share link, `https://x.ai/bot/<id>` |
| `kind`, `kind_label` | One of 8 kinds above |
| `mode`, `mode_label` | R = Research only, P = Paper trading, A = You approve, T = Trades on its own |
| `description` | The author's own description from the bot's page |
| `checked`, `link_status` | Date of the last link check and the HTTP status it returned |

## How the list is built

Candidates come from the Grok Bot marketplace and public community lists. Every x.ai page is opened again before an update, dead links are removed, and only bots for trading stay. Names, authors and descriptions come from each bot's own page; the kind and the mode are labeled from what that page says the bot does.

Found a bot that is missing or mislabeled? Open an issue with its x.ai link.

## License

The data is [CC0-1.0](LICENSE). Bots belong to their authors. This list is not affiliated with xAI. Not financial advice.
