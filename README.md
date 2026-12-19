# clone-lin-morpho-createmarket

Experimental **LIN** clone of Morpho Blue `createMarket` leftover
(uint64-scale irm leftover of `isIrmEnabled[irm]` `IRM_NOT_ENABLED`;
lltv leftover of `isLltvEnabled[lltv]` `LLTV_NOT_ENABLED`;
already leftover of `lastUpdate!=0` `MARKET_ALREADY_CREATED`;
now leftover of timestamp `>0`;
zero leftover of address(0) IRM allowed then skip `IIrm.borrowRate`;
anyone leftover of no `onlyOwner` unlike `enableIrm`/`enableLltv`;
then `lastUpdate` write 0→now).

**Proofs live in [kbelludoo/lin-open](https://github.com/kbelludoo/lin-open)** — this repo is the LIN copy only.

- **Upstream (hash-pinned, not vendored):** [morpho-org/morpho-blue](https://github.com/morpho-org/morpho-blue) `a4e7e59d1260200a3e40ada6de1a4414d151ac25`
  - `src/Morpho.sol` sha256 `bc0f0e49d54ccc94557b20b1a1d962f6b64bb3cd7c57c1e74f76e51a47ffa0f6` blob `ab064b646bf161b1510e2575a99412cdc2a43ebb` (GPL-2.0-or-later)
  - This repository does **not** vendor the Solidity source.
- **LIN kernel:** [`src/lin_morpho_createmarket.lin`](src/lin_morpho_createmarket.lin) (identical to lin-open)
- **C11 oracle copy:** [`test/oracles/morpho_createmarket_c11.c`](test/oracles/morpho_createmarket_c11.c)
- **Transpilable kernel:** [`test/oracles/morpho_createmarket_kernel.c`](test/oracles/morpho_createmarket_kernel.c)
- **Proofs (lin-open only):** `examples/morpho_createmarket/` and `make morpho-createmarket-proof`
- **Class:** EXPERIMENTAL uint64-scale. Not mainnet uint256/uint128/mapping/Yul/keccak/ecrecover/unchecked/address/onlyOwner/msg.sender/emit/IIrm.borrowRate. Not a production Morpho Blue market factory.

Named goldens (uint64-scale leftover of `createMarket`):

| id | inputs | result |
|---|---|---|
| irm_ok(0) | leftover of IRM_NOT_ENABLED | **0** |
| irm_ok(1) | leftover of enabled IRM | **1** |
| lltv_ok(0) | leftover of LLTV_NOT_ENABLED | **0** |
| lltv_ok(1) | leftover of enabled LLTV | **1** |
| already(0) | leftover of lastUpdate==0 | **0** |
| already(1) | leftover of MARKET_ALREADY_CREATED | **1** |
| zero_irm_ok(0) | leftover of address(0) IRM allowed | **1** |
| irm_init(0) | leftover of skip borrowRate | **0** |
| irm_init(1) | leftover of would-init (not executed) | **1** |
| anyone_ok() | leftover of no onlyOwner | **1** |
| now_ok(0) | leftover of timestamp 0 | **0** |
| ok(1,1,0,1000) | leftover of first create | **1** |
| ok(0,1,0,1000) | leftover of IRM_NOT_ENABLED | **0** |
| ok(1,0,0,1000) | leftover of LLTV_NOT_ENABLED | **0** |
| ok(1,1,1,1000) | leftover of MARKET_ALREADY_CREATED | **0** |
| next(1,1,0,1000) | leftover of lastUpdate write | **1000** |
| next(1,1,1,1000) | leftover of already fail-close | **0** |
| is_created(1000) | leftover of lastUpdate!=0 | **1** |
| host I64MIN | leftover of uint256 | **ok=0** |

IRM/LLTV flags, lastUpdate and now are function arguments
(Solidity uses `mapping`, keccak `MarketParams.id`, `uint128(block.timestamp)`,
`IIrm.borrowRate`, and `emit`).
Distinct from `enableIrm` leftover of `ALREADY_SET` on address IRM
(`clone-lin-morpho-enableirm`),
`enableLltv` leftover of exclusive `MAX_LLTV` leftover of WAD
(`clone-lin-morpho-enablelltv`),
`setFee` leftover of `MARKET_NOT_CREATED` invert plus `MAX_FEE`
(`clone-lin-morpho-setfee`),
`setOwner` leftover of constructor ZERO vs ALREADY_SET
(`clone-lin-morpho-setowner`),
`setFeeRecipient` leftover of `ALREADY_SET`,
repay leftover, borrow leftover, supply leftover, withdraw leftover,
`_accrueInterest` leftover, liquidate leftover LIF/isHealthy/seize,
liquidate leftover bad-debt, MathLib leftover, AdaptiveCurveIRM leftover,
and SharesMathLib leftover.

## Reproduce proofs (in lin-open)

```
make morpho-createmarket-proof
```

## Not claimed

uint256 / uint128 / mapping / Yul / keccak256 / ecrecover / unchecked /
`address` / `onlyOwner` / `msg.sender` / `emit` / `IIrm.borrowRate`.
LIN replacing Morpho or the EVM. TVL or dollar savings. zk soundness.
