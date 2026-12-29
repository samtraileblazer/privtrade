# Phase 8: Technical architecture and proof plan

Date: 29 December 2026
Status: presented, waiting for user approval. Proof tests not run yet.
MVP: 4 steps. Shield, pick token, buy privately, unshield. Top 10 helper only.
Design: minimal text, private card main, slim Top 10 side, near black, green buy, BNB yellow chip only.

## Easy architecture

User wallet signs everything. PrivTrade holds no keys and no funds.

Browser app talks to 3 things:
1. User wallet on BNB Chain mainnet, chainId 56.
2. Hinkal SDK for private balance, shield, private swap quote, private buy, unshield.
3. GeckoTerminal public API for Top 10 helper data.

No backend in MVP. No database. No user accounts. Static web app deploy later.

Flow:
Connect wallet, check BNB network, init Hinkal with signer, read public and private balance, shield one asset, pick token from Top 10 or paste address, get Hinkal swap quote, confirm cost and privacy limit, private buy, refresh private balance, unshield, show transaction links.

## Stack choice

- Vite, React, TypeScript. Fast, simple, good for OpenCode small tasks.
- Solidity for PrivTrade contract code. User correction on 29 December 2026: Solidity must be part of the code stack.
- ethers v6 for wallet signer and token reads.
- @hinkal/common for Hinkal SDK.
- Plain CSS with design tokens. No heavy UI library in MVP.
- Vitest for small unit tests: amount parsing, address validation, leaderboard ranking, fee display.
- Deploy later: Vercel or similar static host, only after user approval.

Why not Next.js: no backend need, more moving parts for beginner.
Why not wagmi first: ethers path matches Hinkal prepareEthersHinkal docs and keeps wallet code small. Add wagmi later only if wallet support is weak.

## Hinkal facts checked 29 December 2026

Source: https://hinkal.io/docs/hinkal-sdk-sdk-description

- SDK supports BNB Chain, chainId 56, live.
- Browser React supported. Node.js v18 plus supported. User laptop Node v24 passes.
- Install: npm install @hinkal/common.
- Init with ethers: prepareEthersHinkal(signer, config).
- Identity warning: login signature defines Hinkal identity. Non deterministic signers can create new account problem. Recommended enclave sign in variant exists. Proof test must check wallet type and identity persistence before real money.
- Private balance: getTotalBalance(chainId) and privateBalancesWithUSD subscription.
- Shield: deposit(chainId, erc20Addresses, amountChanges).
- Private swap quote EVM: getEvmSwapPrices(chainId, inAmount, inToken, outToken). Returns output amount and LI.FI data, or null if no quote.
- Private buy: swap(chainId, erc20Addresses, deltaAmounts, ExternalActionId.Lifi, swapData).
- Swap path: funds leave private balance, swap through LI.FI aggregator, result returns to private balance in one private transaction flow.
- Unshield: withdraw function exists in SDK docs. Exact parameters must be verified in installed SDK types during proof.
- Recovery paths exist for stuck bridge and shielded balances. Do not log temporary wallet entries. They can contain private key material.

Fee uncertainty:
- Hinkal App fees checked: top up free, swap 0.25%, withdraw 0.25%, plus network cost.
- Hinkal Wallet fees checked earlier: shield 0.25%, unshield 0.25%, swap 0.35%, plus gas.
- SDK flow fee must be proved from quote, SDK types, docs, or tiny real flow. App must not hardcode fee until proof. Show fee from quote or label estimate.

Token uncertainty:
- Shield asset must be token Hinkal pool accepts on BNB. Candidates: WBNB, USDT, USDC, BNB wrapped path.
- Buy token route depends on LI.FI route. Hot memecoin may return null quote. App must say No route, not fake success.
- Paste contract address stays, but any token wording must match proof. If routes fail for many memecoins, wording becomes supported BNB tokens with route check.

## Solidity role

Solidity is in the stack, but it must not touch user funds in MVP. Hinkal SDK already handles private balance and swap. A custom money contract would add risk, audit need, and failure points.

Safe Solidity use: PrivTradeProofRegistry.sol, a small non custodial registry contract.
- Records proof metadata only: user address, token address, shield tx hash, private buy tx hash, unshield tx hash, timestamp.
- Holds no funds. Has no withdraw function. Cannot move tokens.
- Optional in app flow. Private buy must work even if registry write fails.
- Purpose: on chain proof index for judges and users, Solidity codebase evidence, event logs for demo.
- Tests: record proof, reject empty hash, read proof, event emitted, no fund custody.
- Deploy only after proof flow works and user approves mainnet deploy. Test first with Hardhat local tests.

Repo structure:
- contracts/PrivTradeProofRegistry.sol
- test/PrivTradeProofRegistry.test.ts
- scripts/deploy-proof-registry.ts
- src/ React app
- docs/ architecture, design, MVP, roadmap

Hard challenge: if registry adds no user value, keep it small and honest. Do not pretend Solidity contract is the privacy engine. Hinkal is the privacy engine.

## Top 10 data architecture

Source candidate: GeckoTerminal public API, keyless, BSC trending pools.
Fields expected: pool name, base token, volume windows, transactions buys sells buyers sellers, price change windows, reserve liquidity.
Proof must confirm exact endpoint, CORS from browser, rate limit, timeframe fields for 5m, 1h, 6h, 24h, and token contract address mapping.

Ranking:
- Fetch BSC trending pools.
- Filter to BNB Chain pools with base token address, liquidity above small floor, volume above zero.
- Deduplicate by base token, keep highest liquidity pool.
- Estimate buy volume only if true buy volume field is absent. Label Estimated.
- Sort by selected timeframe buy volume estimate, take Top 10.
- Cache in browser for short time, show updated time, manual refresh.
- Error state with retry. No fake rows.

Risk: GeckoTerminal trending is pool based, not pure token buy ranking. Honest label: Top 10 buys, estimated, public market data.

## App modules

1. wallet: connect injected wallet, chain check 56, switch network request, account change listener.
2. hinkalClient: init SDK once per signer, balance refresh, shield, quote, buy, unshield wrappers with plain errors.
3. leaderboard: fetch, normalize, rank, cache, timeframe state.
4. token: address validation, token metadata read symbol decimals, selected token state.
5. amounts: parse and format with decimals, no floating money math.
6. ui: PrivateBuyCard, Top10Helper, ConfirmModal, StatusLine, PrivacyInfo.
7. proof: transaction links list in session, copy proof summary for README later.

State rule: one source of truth for step, selected token, balances, quote, status. No hidden success.

## Security and privacy rules

- Never ask seed phrase or private key.
- Never log signer, signature, nullifying key, temporary wallet, or SDK cache.
- No analytics that sends wallet address to third party in MVP.
- Confirm modal before every sign: pay, get about, fee, privacy limit.
- Quote expiry: refetch if user waits or amount changes.
- Slippage and min received shown if quote supports it. If not, label estimate clearly.
- Wrong network blocks money actions.
- Pasted token warning: check contract, scam risk, low liquidity.
- Privacy copy: Private buy. Not untraceable. Full limits behind info icon.

## Proof tests, in order

No code for full app until proof passes or scope changes.

Proof 1, SDK install and types, no money:
- In laptop project folder, init small package or Vite app only after user approves Phase 8.
- Install @hinkal/common and ethers.
- Check TypeScript types for prepareEthersHinkal, deposit, getTotalBalance, getEvmSwapPrices, swap, withdraw, ExternalActionId.
- Pass: imports compile, BNB chainId 56 path clear, exact withdraw params known.

Proof 2, Top 10 data, no money:
- Call GeckoTerminal BSC trending pools from browser or script.
- Confirm 5m, 1h, 6h, 24h fields, token address, volume, buyers, price change, liquidity.
- Pass: Top 10 list builds for all timeframes, or weak timeframe removed honestly.

Proof 3, quote only, no money:
- Get Hinkal quote for liquid BNB token first, example WBNB to USDT or USDT to WBNB.
- Then quote 3 hot Top 10 tokens.
- Record route success, output, fee clues, time, null quote handling.
- Pass: liquid route works and at least some memecoin or token routes return quote. Fail: change token promise or architecture.

Proof 4, wallet identity, no money:
- Connect user wallet in local app, sign Hinkal login only, read private balance.
- Disconnect, reconnect, confirm same private balance identity.
- Pass: balance read stable, no seed phrase, clear signature explanation.

Proof 5, tiny mainnet flow, real money, separate user approval:
- Shield tiny amount, private buy liquid token or approved hot token, unshield.
- Record fees, time, transaction links, balance changes, errors.
- Pass: complete flow on BNB mainnet with proof links. This also becomes hackathon evidence if clean.

Stop rules:
- If SDK install or types fail, fix version or provider path before UI build.
- If quote fails for hot tokens, do not promise any memecoin. Narrow to route supported tokens.
- If identity persistence fails, use enclave sign in variant or stop before money.
- If fees or time are too high, present facts and let user decide scope.

## Phase 8 gate

Gate: user approves stack, no backend, Hinkal SDK path, GeckoTerminal helper path, and proof order, or corrects them.

Status: waiting for user approval. After approval, Phase 9 development roadmap task list, then proof tasks one by one in terminal with OpenCode guidance. No full app build before proof.
