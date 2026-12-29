# Contracts

Solidity is part of the PrivTrade stack.

Planned contract: PrivTradeProofRegistry.sol

Purpose: record proof metadata only for shield, private buy, and unshield transaction hashes.

Safety rules:
- Holds no funds.
- Cannot move tokens.
- No withdraw function.
- Optional in app flow.
- Private buy must work even if registry write fails.
- Hinkal is the privacy engine. This contract is not the privacy engine.

Status: not implemented yet. Contract code and Hardhat tests come in Phase 10, after proof tests.
