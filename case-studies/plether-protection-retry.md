# A public retry could stop traders from repairing a failed stop-loss

| Field | Record |
| --- | --- |
| Program | Plether audit competition, Immunefi |
| Severity | High |
| Reported | November 10, 2026 |
| Status | Paid and published by Immunefi |
| Code | `PositionProtectionBook.sol` at commit `a82d4fef` |

## Summary

Plether traders can attach a take-profit or stop-loss to a perps position. If the automatic close failed because its price limits were out of date, the trader was meant to update the limits and try again. Anyone else could trigger the retry first, using the old limits. That locked the trader out of the update and left the position open while the price kept moving.

## The rule that broke

After a protected close fails, the owner must get a usable chance to fix it.

## Root cause

Repair and retry had different permissions but shared one state:

- `amendLatchedPositionProtectionCloseLimits()` was limited to the owner and only worked while the protection was `Latched`.
- `retryPositionProtectionClose()` was open to anyone. It created a new close order with the stored limits and moved the protection back to `Triggered`.

A trader using a normal wallet needs separate transactions to clear the failed close and to update the limits. A public retry between those two transactions made the update revert with `OrderRouter__ProtectionNotLatched`.

## Impact, measured against a control

I compared two runs of the same 300,000-unit long position, with 60,000 USDG margin and the same failed close at 1.0501.

| Result | Owner repairs first | Public retry gets in first |
| --- | ---: | ---: |
| Limits after the failed close | Updated | Still out of date |
| Final closing price | 1.0501 | 1.0506 |
| Extra loss to the trader | None | 150.060184 USDG |

Nearly all of the extra loss is price movement during the delay. The price move was an input to the test, so this shows how an interruption can turn into a loss. It does not mean every interruption costs that much.

## Limits

- The interference depended on transaction order, and the owner's update could still win.
- A smart-contract wallet could clear, update and retry in one transaction.
- The caller earned no bounty, so this was griefing, not theft.
- On the Arbitrum Sepolia testnet I found 14 protections, none using finite limits. Real-world exposure at the time was not established.

I proposed Medium for these reasons. The published severity is High.

## Fix direction

- Give the owner an exclusive repair window after a failed close, then allow public retries if they don't act.
- Or require the owner's approval for an immediate retry, tied to the limits it will use.
- Avoid a one-block restriction, which may only move the race.

Immunefi says [Plether fixed every bug from the competition](https://immunefi.com/case-studies/plether/), with the fixes reviewed before its December 10, 2026 mainnet launch. I haven't checked this patch myself.

## What to check in your own protocol

Permissionless retries help when a keeper goes offline. They also let a stranger choose when a state ends. For each public function, check which owner-only action it can make unavailable.

## Source

[Report published by Immunefi, with the test results](https://reports.immunefi.com/plether/98752-sc-high-public-protection-retries-can-interrupt-eoa-owner-repair-and-increase-closing-losses)
