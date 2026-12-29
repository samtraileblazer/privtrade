# PrivTrade

Discover in public. Enter in private.

PrivTrade helps active BNB Chain traders buy memecoins and other BNB tokens privately through Hinkal, without broadcasting the entry from their public wallet.

Top 10 leaderboard is a helper feature only. It shows tokens people are buying heavily by volume for 5m, 1h, 6h, and 24h.

## MVP: 4 steps

1. Shield money into Hinkal private balance.
2. Pick memecoin or token.
3. Buy privately.
4. Unshield when you want.

## Status

Honest status: architecture and design phase. Proof tests not run yet. No mainnet flow claimed yet.

Current phase: Phase 8, technical architecture and proof plan.

## Stack

- Vite, React, TypeScript
- Solidity, PrivTradeProofRegistry contract, non custodial, proof metadata only
- ethers v6
- Hinkal SDK, @hinkal/common
- GeckoTerminal public data for Top 10 helper
- BNB Chain mainnet, chainId 56

## Privacy model

PrivTrade breaks the simple public link between a known wallet and a token buy.

Still visible: shield transaction, unshield transaction, market trade itself, leaderboard public data.

Can still link you: similar amount, close timing, unusual amount in a small pool, later wallet behaviour.

Private buy. Not untraceable.

## Docs

- [Roadmap](ROADMAP.md)
- [MVP](docs/mvp.md)
- [Design](docs/design.md)
- [Architecture](docs/architecture.md)
- [Contracts](contracts/README.md)

## Hackathon

Built for the Hinkal track of the BNB Privacy Hackathon.

Required proof before submission: live demo, codebase, pitch deck, video demo, X post, architecture explanation, and BNB Chain mainnet transaction links for one complete shield, private buy, unshield flow.

## Safety

PrivTrade never asks for seed phrase or private key. User signs in own wallet. PrivTrade holds no keys and no funds.
