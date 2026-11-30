# Monolith H1 PoC — Plain INV donation inflates ERC4626Feed → unbacked invUSD borrowing

Foundry fork PoC for a Low-severity finding on the Inverse Finance
**Monolith Stablecoin Factory** bounty (Mantis).

**Finding:** a plain ERC20 transfer (donation, no special function) of INV to
the sINV vault inflates the vault's share price 1:1, because `totalAssets()`
counts raw token balances. The in-scope `ERC4626Feed` converts that share
price directly into the sINV/USD price with no TWAP, no price-change bounds,
and no validation. The in-scope invUSD `Lender` trusts that price for its
solvency check, so an attacker holding sINV can donate INV, deposit the sINV
as collateral, and borrow invUSD far above the true value of the collateral.

**Proven on a local mainnet fork** (block 26527513, Foundry, 3/3 tests green,
re-run from clean with identical values): a 500,000 INV donation lifted the
feed from $7.65 to $16.60 (x2.17) and let the attacker borrow 1,999,468
invUSD against collateral whose true borrowing power was 931,160 invUSD —
1,068,307 invUSD minted without real backing.

**Severity: Low** — real oracle/feed design flaw with a demonstrated exploit
path, but thin live economics (attacker outlay ~$5.1M, vault `depositLimit()`
caps minting below the >60.6% share needed to break even, exit liquidity
capped by the 235,157 USDS in the invUSD PSM).

## Run

```bash
forge test -vv
```

Forks mainnet at block 26527513 (needs an Ethereum RPC URL via
`--fork-url` or `ETH_RPC_URL`).

## Files

- `POC.md` — full writeup with numbers, controls, and honest economics
- `VALIDATION.md` — duplicate review, second opinion, bounty-rules check
- `VALIDATION-10X.md` — 10 independent review rounds before submit
- `REVIEW-GEMINI.md`, `REVIEW-TOKENLAB.md` — independent parallel reviews
- `test/H1PoC.t.sol` — the fork tests (3/3 green)
- `forge-test-run1.log`, `forge-test-run2.log` — test logs (run2 after `forge clean`)
- `forge-trace-main.log` — main-test execution trace

## Status

Report drafted and validated; submitted to Mantis (Monolith bounty) — see
the report for the submission ID once filed.
