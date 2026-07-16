# SFTWR Labs / 0xSFTWR

`web3 security | protocol logic | bridge accounting | perps | escrow flows | invariant breaks`

I find protocol bugs where value, authority, or finality has already moved and the accounting stops agreeing with reality.

Public proof lives on HackenProof. Public methodology and redacted research notes live here.

## Public Receipts

Checked 2026-07-16.

- HackenProof: [`@0xsftwr`](https://hackenproof.com/hackers/0xsftwr)
- Rank 109, reputation 694, 31 influenced programs
- 7 paid reports: 1 Critical, 1 High, 2 Medium, 3 Low
- Public disclosed Critical in Overlayer SC DualDefense Audit: `_credit()` underflow reverts hub receive path and can permanently lock bridged funds
- Current HackenProof leaderboard placements checked: #1 Hyperbridge, #2 STBL, #4 SuperEarn, #5 Zeko
- Achievements shown publicly: Fatality, First Blood
- Credentials listed publicly: Security+ / Network+ / B.A.S. Network Security & Forensics

## What I Work On

- Bridge accounting and finality assumptions
- Cross-chain state proofs, consensus updates, and message settlement
- Perps/order-flow logic where intent, margin, and execution diverge
- Escrow queues, refund paths, and stuck-value recovery failures
- Allowance, blocklist, and authority edge cases that move clean-user value
- Invariant breaks with real state transition proof, not preview-only mismatches

## Validated Findings

The complete finding list is not public. I only publish report details when the sponsor or platform has approved disclosure.

Public-safe current proof is the HackenProof aggregate above: 7 paid reports across Critical, High, Medium, and Low severity, plus one disclosed Critical report card. Private report titles, ticket IDs, PoCs, and root causes stay private until disclosure status changes.

## Public Work

- [`PUBLIC_RECEIPTS.md`](PUBLIC_RECEIPTS.md) - current public proof links and receipt boundaries
- [`CASE_STUDY_TEMPLATE.md`](CASE_STUDY_TEMPLATE.md) - redacted format for approved public disclosures
- [`web3-security-research-methodology`](https://github.com/sftwrstef/web3-security-research-methodology) - research process, report structure, triage gates, and audit workflow notes
- [`cosmwasm-ante-gas-boundary`](https://github.com/sftwrstef/cosmwasm-ante-gas-boundary) - CosmWasm ante-handler gas boundary research harness
- [`HackenProof profile`](https://hackenproof.com/hackers/0xsftwr) - current public security researcher receipts

## How I Triage

I do not treat mechanics as impact by default. A finding has to survive the boring questions:

- Who loses value, authority, or recovery power?
- What is the strongest truthful control from the same state?
- What is the incremental loss caused only by the bug?
- Can the attacker reach the state rationally and profitably?
- Is recovery manual, automatic, partial, or impossible?

The reports that matter are the ones where the final state is worse, measurable, and attributable.

## Contact

- X: [`@0xsftwr`](https://x.com/0xsftwr)
- HackenProof: [`@0xsftwr`](https://hackenproof.com/hackers/0xsftwr)

Available for protocol review, invariant-focused audit work, and security research on web3 systems where accounting matters.
