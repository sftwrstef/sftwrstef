# A fake token could reveal a confidential vesting balance

| Field | Record |
| --- | --- |
| Program | OpenZeppelin bug bounty, Immunefi |
| Severity | Medium, as paid by the program |
| Reported | July 26, 2026 |
| Status | Paid and fixed |
| Code | `VestingWalletConfidential.sol` in `@openzeppelin/confidential-contracts` |
| Fixed in | 0.3.2, 0.4.2 and 0.5.2 |

## Summary

OpenZeppelin's confidential vesting wallet holds tokens whose balances are encrypted on-chain. Anyone could ask the wallet to release a token they had written themselves. That fake token could point the wallet at the encrypted balance of a different, genuine token, and the wallet would share access to a value calculated from it. No funds could be taken, but the private balance could be exposed.

## The rule that broke

A contract should not use its own access to encrypted data on behalf of someone who doesn't have that access.

## Root cause

Encrypted values are passed around as handles, and an access list controls who may use each one. The wallet can use the handles for its own balances.

`release(token)` accepted any token address from any caller. The wallet then:

1. asked that token for the wallet's balance and accepted whatever handle came back;
2. calculated the releasable amount from it, using the wallet's own access; and
3. gave the token access to the result.

```solidity
euint64 amount = releasable(token);
FHE.allowTransient(amount, token);
```

The wallet never checked that the token was allowed to use the handle it returned. A malicious token could return the handle for the wallet's balance in an unrelated token. Once vesting had ended, the calculated amount equals that balance.

## Impact and limits

- The exposed data was a confidential balance or a value calculated from it.
- The caller needed no special role, only a token contract of their own.
- There was no loss of funds.

## The fix

Version 0.5.2 checks that the token itself has access to any handle it returns, and reverts otherwise:

```solidity
require(
    !FHE.isInitialized(handle) || FHE.isAllowed(handle, token),
    VestingWalletConfidentialUnauthorizedHandle(handle, token)
);
```

The check covers both the balance and the amount the token reports as sent. Empty handles are skipped so honest zero-value releases still work. If you use this package, upgrade to 0.3.2, 0.4.2 or 0.5.2, depending on your release line.

OpenZeppelin's [public advisory](https://osv.dev/vulnerability/GHSA-29h2-jr22-frmh) describes this path. It scores the advisory 7.1 (High) and also covers a second issue in the `ERC7984` transfer callback, which is not part of this write-up. The advisory does not name a reporter.

## What to check in your own contracts

Treat an encrypted handle from another contract as untrusted input. Before using it, check that the contract that supplied it is allowed to read it.

## Sources

- [Security advisory GHSA-29h2-jr22-frmh](https://osv.dev/vulnerability/GHSA-29h2-jr22-frmh)
- [The fix, pull request 423](https://github.com/OpenZeppelin/openzeppelin-confidential-contracts/pull/423)
- [Release notes](https://github.com/OpenZeppelin/openzeppelin-confidential-contracts/blob/v0.5.2/CHANGELOG.md)
