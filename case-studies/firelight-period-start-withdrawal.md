# A withdrawal at the period boundary could leave paid cover worth zero

| Field | Record |
| --- | --- |
| Program | Firelight audit competition, Immunefi |
| Severity | High |
| Reported | August 22, 2026 |
| Status | Paid and published by Immunefi |
| Code | `FirelightVault.sol` and `CoverOrderAllocator.sol` at commit `42f9ea5e` |

## Summary

Firelight stakers back cover that buyers pay for. The protocol measured the vault's assets at the start of each period, promised cover against that number, and later used the same number to cap payouts. A withdrawal in the exact block where the period started could rewrite the number after the promise was made. Buyers could pay for cover that would pay out nothing, while the staker kept the collateral.

## The rule that broke

The collateral used to sell cover must be the same collateral used to pay it.

## Root cause

Three reasonable pieces of code disagreed about one value:

1. **Commitment.** `commitAllocation()` read the vault's assets at the period start and stored the resulting capacity.
2. **Withdrawal.** `withdraw()` recorded the new, lower total under the current block timestamp. When that timestamp equalled the period start, it changed the period-start value itself.
3. **Payout.** Settlement trusted the stored commitment, but `payout()` read the period-start value again and used it as a cap.

The commitment kept the old number and the payout used the new one.

## Impact, measured against a control

I ran the same scenario twice from the same starting state, with 100 units staked and 100 units of cover sold. The only difference was when the staker's withdrawal landed.

| Result | Withdrawal in the boundary block | Withdrawal one second later |
| --- | ---: | ---: |
| Cover sold, premium paid | 100 | 100 |
| Period-start assets after withdrawal | 0 | 100 |
| Payout on a valid 100-unit claim | 0 | 100 |
| Recovered by the staker | 100 | 0 |

The test used the real vault, allocator, cover NFT and incident contracts. Only the premium token and price feed were mocked.

## Limits

- The withdrawal had to land after the commitment, in a block whose timestamp exactly matched the period start. I confirmed that such a block had occurred on Flare.
- A later deposit or reward at the same timestamp could overwrite the value again.
- An operator who noticed in time could cancel or replace the commitment during the grace period, before any order settled.
- After settlement, the incident flow accepted a zero vault payment and closed, with no automatic retry.

## Fix direction

- Store the period-start value once, and have both commitment and payout read that stored value.
- Or treat boundary-block actions as part of the new period, and read the last value strictly before the period start.
- Test both transaction orders inside a single boundary block.

The reviewed code was a pre-deployment snapshot. I haven't verified a patch.

## What to check in your own protocol

A snapshot is only a snapshot if nothing can still write to it. When two functions read "the value at time T", check whether a transaction at time T can land between them.

## Source

[Report published by Immunefi, with the full test](https://reports.immunefi.com/firelight-sep.2026-or-audit-competition/89946-sc-high-period-start-withdrawal-corrupts-collateral-accounting-allowing-settled-cover-to-pay-z)
