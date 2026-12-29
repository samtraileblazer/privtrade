# Phase 6: Define the MVP

Date: 29 December 2026
Status: presented, waiting for user approval
Main idea restated: buy memecoins or other tokens on BNB Chain privately with Hinkal. Leaderboard is a small helper feature.
Main user: active memecoin and token traders.

MVP means smallest real product that proves the main idea on BNB Chain mainnet. Not a mockup. Not every feature we can imagine.

## MVP promise

User correction on 29 December 2026: MVP is 4 main steps.
1. Shield money into Hinkal private balance.
2. Pick memecoin or token.
3. Buy it privately.
4. Unshield when you want.

Top 10 leaderboard is only the helper feature on the side. Connect wallet, cost clarity, privacy limits and transaction proof support these 4 steps. They are not extra product features.

## Must have

Private buying core:
1. Connect wallet and check BNB Chain network. Clear wrong network warning.
2. Shield one supported asset into Hinkal private balance. Start with one asset that Phase 8 proof confirms, likely WBNB or USDT. Add second asset only if proof and time allow.
3. Show private balance after shield.
4. Pick token to buy from Top 10 list.
5. Paste contract address to buy another BNB token, with basic address validation and scam warning. This keeps any token promise. If proof shows high risk or time is tight, this is first core item to review, but cutting it weakens any token claim.
6. Get private buy quote with expected output, fees, slippage or price impact if available, and route failure message if no route.
7. Confirm private buy with clear cost and privacy limit text. User signs in own wallet.
8. Show buy status, success or failure, and transaction link where available.
9. Show bought token in private balance.
10. Unshield to public wallet. User signs. Show status and transaction link.

Leaderboard helper:
11. Top 10 list only.
12. Timeframes 5m, 1h, 6h, 24h.
13. Token name, symbol, buying volume, buyers, price change and liquidity, only fields data proof supports.
14. Estimate label for buying volume if estimated.
15. Refresh and last updated time.
16. Click token to start private buy flow.
17. Empty, loading and error states. No fake data.

Trust and clarity:
18. Easy privacy explainer: hidden, visible, can still link you.
19. Fee clarity before shield, private buy and unshield, using real proof numbers.
20. Risk warnings: memecoin volatility, low liquidity, failed route, wrong token address, Hinkal trust limits.
21. No seed phrase or private key request anywhere.
22. Honest status labels in demo and submission. No fake mainnet claim.

Hackathon proof:
23. One tiny complete mainnet flow by user wallet: shield, private buy, unshield.
24. Transaction links saved for README, deck and submission.
25. Live demo link, code repo, README with architecture and privacy model, deck, video and X post in Phase 12.

## Should have, only after must have works

1. Second shield asset.
2. Better token search by symbol, if data source supports it safely.
3. Copy contract address and explorer links for list tokens.
4. Private balance history list for the session.
5. Mobile polish beyond basic responsive layout.
6. Simple share card or proof page for transaction links.

Should have items do not block MVP. Add one at a time only after core flow is tested.

## Could have, later only

1. Private sell headline flow.
2. Watchlist, alerts, risk scores.
3. Portfolio and profit tracking.
4. More chains.
5. Advanced privacy timing guidance.
6. Referral or fee sharing.

Could have items need fresh user approval. They were set aside earlier for scope clarity.

## Will not have in MVP

- Token launch.
- Copy trading or signals.
- Custody or holding user funds.
- Accounts, passwords, seed phrase handling.
- Guaranteed profit, safety or untraceable claims.
- Fake leaderboard data, fake users, fake transactions.
- Extra chains, mobile app, complex analytics.

## Acceptance criteria

MVP is done only when all are true:
1. User can complete shield, private buy and unshield on BNB Chain mainnet with tiny amount in own wallet.
2. Transaction links prove the flow and match what demo and README say.
3. Top 10 helper loads real data for 5m, 1h, 6h and 24h, or a timeframe is honestly removed if data proof fails.
4. Quote, fees and privacy limits show before confirm.
5. Failure states are clear: wrong network, low balance, no route, low liquidity, rejected signature, failed transaction.
6. No private key or seed phrase is requested, stored or logged.
7. App works on laptop browser and basic mobile width.
8. README explains architecture, Hinkal use, privacy model, limits and proof links.
9. Status is labelled honestly: fully implemented and verified only after real flow passes.

## Cut order if time gets tight

Cut in this order, protect private core:
1. Could have and should have items.
2. Leaderboard extra fields. Keep Top 10, timeframe, volume and click to buy.
3. Leaderboard polish. Keep simple list.
4. Second shield asset.
5. Paste contract address, only with user approval and weaker any token wording.
6. Leaderboard helper itself, only if data proof fails or core flow needs all time.

Never cut: shield, private buy, unshield, cost clarity, privacy limits, mainnet proof, honest status.

## Decisions proposed for freeze

1. Paste contract address stays in must have, with validation and warning.
2. Start with one shield asset after Phase 8 proof. Do not promise WBNB and USDT both until proof passes.
3. Private sell stays out of MVP headline. Unshield is exit.
4. Leaderboard stays Top 10 only, 5m, 1h, 6h, 24h.
5. No extra features without user approval and phase gate check.

## Phase 6 gate

Gate: user approves must have, should have, could have, will not have, acceptance criteria and cut order, or corrects them.

Status: waiting for user approval. No move to Phase 7 until approved.
