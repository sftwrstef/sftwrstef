# A bridge counter could block incoming transfers and lock funds

| Field | Record |
| --- | --- |
| Program | Overlayer SC DualDefense Audit, HackenProof |
| Severity | Critical |
| Reported | April 10, 2026 |
| Status | Resolved and publicly disclosed |
| Code | `OverlayerWrapCore.sol`, `_debit()` and `_credit()` |

## Summary

Overlayer's OVA token moves between chains over LayerZero. The contract kept a running total of tokens bridged out, and it subtracted from that total on every incoming transfer. If an incoming amount was larger than the local total, the subtraction reverted. By then the tokens had already been burned on the sending chain, so the user could be left with nothing on either side.

## The rule that broke

A valid incoming transfer should always be deliverable. Accounting that exists to track supply should never be able to reject a message whose tokens are already gone at the source.

## Root cause

`_debit()` added to `totalBridgedOut` when tokens left the hub. `_credit()` did the reverse on arrival, with no check that the counter was large enough:

```solidity
totalBridgedOut -= amountReceivedLD;
```

That line assumes every arrival matches an earlier departure recorded in the same contract. Once OVA circulates as an ordinary ERC-20 on other chains, the person bridging in may never have bridged out, and the local counter does not know about them.

Solidity 0.8 reverts on underflow. `_credit()` runs inside the LayerZero receive path, so the revert fails the whole delivery.

## What happens to the user

1. The user bridges OVA, and the source chain burns it.
2. The destination tries to subtract the amount from a counter that is too small.
3. The delivery reverts, and no tokens are credited.
4. Retrying the message runs the same subtraction against the same counter, so it fails again until the counter changes.

I found no in-scope admin function that could repair the counter.

## How far the evidence goes

The public report traces the hub receive path in the source and sets out a written reproduction. It has no measured loss, so I don't give a figure here.

The same line also ran on the other chains. Two more public reports from this program, [OVLRSCDD-220](https://hackenproof.com/reports/OVLRSCDD-220) and [OVLRSCDD-223](https://hackenproof.com/reports/OVLRSCDD-223), describe that simpler case: a newly deployed destination starts its counter at zero, so even a first incoming transfer can fail.

## Fix direction

- Update the counter only on the chain and in the direction where it has meaning.
- Keep supply tracking from blocking delivery of a message whose tokens are already burned.
- Test arrivals at a fresh deployment, arrivals larger than the local counter, and retries after a failed delivery.

HackenProof marks the report as resolved. The public page doesn't describe the patch, and I haven't verified one.

## What to check in your own bridge

For every line in a receive handler that can revert, ask what the user holds if it does. If the answer is "nothing on either chain", that line needs a recovery path or should not be there.

## Source

[Public report on HackenProof](https://hackenproof.com/reports/OVLRSCDD-227)
