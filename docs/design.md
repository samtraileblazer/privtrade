# Phase 7 revision: minimal design research

Date: 29 December 2026
Status: revised design presented, waiting for user approval
User correction: make design better, minimal text, research other platforms, check how they buy tokens, design look and colour.

MVP stays 4 steps: shield, pick token, buy privately, unshield. Top 10 leaderboard helper only.

## What other platforms do

### PancakeSwap
Swap page centres on From and To cards, token selector, amount, slippage, connect wallet, and expandable quote details like minimum received, price impact, fee and route. Lesson: two big amount boxes, one main button, details hidden until needed. Weakness: busy promos and menu.
Sources:
- https://trustscrypto.com/pancakeswap-review-2026-is-the-bnb-chain-default-dex-still-worth-using
- https://kriptometa.com/en/pancakeswap-review

### Uniswap
Clean swap card, Sell and Buy panels, huge amount numbers, token pill on right, one strong accent colour for main action, lots of space, minimal text. Lesson: one accent colour, big numbers, short labels.
Source: https://stylr.dev/styles/uniswap

### Jupiter
Swap form with token search, price, route, slippage and status. Redesign research stresses show money not math, clear confirmation, persistent status, verified token signal near action. Lesson: confirm screen must be clear, status must not disappear.
Sources:
- https://developers.jup.ag/docs/guides/how-to-embed-a-swap-widget
- https://jupiter-redesign.vercel.app/

### Hinkal App
Home shows Wallet balance and Private balance cards side by side, with Send privately, Swap privately, Receive privately actions. Swap uses Sell panel, Buy panel, Sent to choice, price impact, slippage, delivered amount and total costs. Lesson: public vs private balance must be visual and simple. Use eye hide balances.
Sources:
- https://docs.hinkal.io/hinkal-app/getting-started/
- https://docs.hinkal.io/hinkal-app/swap

### Photon, GMGN, BullX, Axiom
Memecoin terminals use dense dark layouts: token feed, chart, buy panel side by side, quick buy amounts, green buy, red sell, small numbers everywhere. Lesson: traders like speed, one screen, quick pick, big buy button. Weakness for us: too dense, too much text, hard for beginner, chart not in MVP.
Sources:
- https://blog.snapx.co/gmgn-vs-photon-top-memecoin-trading-terminals-compared
- https://skifi.co/case-studies/bullx-trading-terminal
- https://coinwy.com/axiom-review-2026/

### DexScreener
Dark ranked table, token, price, age, transactions, volume, makers, percent changes in green and red. Lesson: Top 10 rows should scan fast. Weakness: too many columns for helper feature.
Source: https://dexscreener.com/bsc/?%3F

## Revised PrivTrade design

Style name: minimal private swap terminal.

One screen. Very little text. Numbers and buttons do the talking.

Layout laptop:
- Top bar: PrivTrade logo, BNB chip, Connect button. Nothing else.
- Centre left: big Private Buy card.
- Right: slim Top 10 helper list.
- Bottom: one small privacy line with info icon. Full privacy text opens only when clicked.

Layout mobile:
- Top bar.
- Private Buy card.
- Top 10 helper below.
- Main button sticky at bottom of card flow.

## Private Buy card, minimal text

Header row: Private Buy, shield icon, eye hide balance icon.
Balance row: Public 0.00 BNB, Private 0.00 BNB. Private balance highlighted.
Step dots: 1 Shield, 2 Pick, 3 Buy, 4 Unshield. Only current step label shown big. Other steps are dots or numbers.

Step 1 Shield:
- Big amount input.
- Asset pill: WBNB or USDT after proof.
- Small line: Fee and gas shown before sign.
- Button: Shield.

Step 2 Pick:
- Search or paste contract box.
- Selected token pill with symbol and short address.
- Or tap token in Top 10 helper.
- Button: Continue.

Step 3 Buy:
- Sell box: Private balance amount.
- Arrow down.
- Buy box: token amount estimate.
- One line: Fee, slippage, min received. Tap to expand.
- One privacy line: Private buy. Not untraceable. Info icon.
- Button: Buy privately. Green.

Step 4 Unshield:
- Token and amount.
- To: My wallet.
- Button: Unshield.
- Success: Done, View transaction.

Confirm modal before sign:
- You pay.
- You get about.
- Fee.
- Privacy limit one line.
- Buttons: Cancel, Confirm.

Status stays on card: Waiting wallet, Pending, Done, Failed. Retry button if safe.

## Top 10 helper, minimal

Title: Top 10 buys.
Tabs: 5m, 1h, 6h, 24h.
Row: rank, symbol, buy volume, percent change, Pick button.
Only 4 data points per row. Buyers and liquidity move to expand or tooltip if needed.
Small label: Estimated. Updated time.
Green percent up, red percent down.
Selected row highlighted with accent border.

## Colour system

Base:
- Background: #07090C near black.
- Card: #10141B dark blue grey.
- Input: #161B24.
- Border: #1F2633.
- Text: #F5F7FA white.
- Muted text: #8A94A6 grey.

Accent:
- Private and Buy: #22C55E emerald green. Familiar buy colour, clear action.
- BNB chip: #F0B90B BNB yellow, small use only.
- Warning: #F59E0B amber.
- Danger: #EF4444 red, only errors and down percent.
- Private balance glow: soft green border, no heavy gradient.

Rules:
- One main green button per screen.
- Yellow only for BNB identity, not everywhere.
- No rainbow colours. No casino look.
- Big amount numbers, 32px to 40px.
- Labels 12px to 14px, short.
- Radius 16px cards, 12px buttons, pill token selectors.
- Space is design. Do not fill empty space with text.

## Text rules

- Button text max 2 words where possible.
- No paragraph on main screen.
- Privacy full text behind info icon, but one honest line stays visible before buy: Private buy. Not untraceable.
- Fee line short: Fee 0.35% plus gas. Exact fee after proof.
- Errors short: Wrong network. Low balance. No route. Try again.
- Helper label short: Top 10 buys. Estimated.

## What we copy, what we avoid

Copy:
- PancakeSwap and Uniswap swap card simplicity.
- Hinkal public vs private balance cards.
- Photon and Axiom one screen speed and big buy button.
- DexScreener fast scanning rows.

Avoid:
- Dense terminal clutter.
- Chart in MVP.
- Promo cards.
- Long explainer text on main screen.
- Many colours fighting.
- Quick buy without confirm. Privacy and cost need confirm.

## Revised gate

Gate: user approves minimal text design, colour system, private card plus slim Top 10 layout, or corrects colour and layout.

Status: waiting for user approval. No move to Phase 8 until approved.
