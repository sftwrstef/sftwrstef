# Public research receipts

Platform statistics last reviewed December 15, 2026. Write-ups added December 25, 2026. This page covers published disclosures and public platform statistics.

## CVE-2026-137267 · WP Fastest Cache

I reported a sensitive information exposure issue through Wordfence. Shared page caching could expose one shopper’s WooCommerce mini-cart information to another visitor.

### Regression analysis and responsible disclosure

After reviewing the changes in 1.5.4, I reproduced the issue again in 1.5.5. I followed up with Wordfence so the affected versions could be reassessed. The published advisory covers releases through 1.5.6.

| Field | Public record |
| --- | --- |
| Researcher | SFTWR Labs |
| Public disclosure | December 14, 2026 |
| Affected versions | Through 1.5.6 |
| Patched in | 1.5.7 |
| CVSS 3.1 | 3.7 (Low) |

[Wordfence advisory](https://www.wordfence.com/threat-intel/vulnerabilities/id/9d9b2e80-df8f-46cc-823e-e8fc647ff602) · [CVE record](https://www.cve.org/CVERecord?id=CVE-2026-137267) · [Patchstack advisory](https://patchstack.com/database/wordpress/plugin/wp-fastest-cache/vulnerability/wordpress-wp-fastest-cache-wordpress-cache-plugin-plugin-1-5-6-unauthenticated-sensitive-information-exposure-through-cached-values-vulnerability)

## Overlayer SC DualDefense Audit · Critical

I reported a cross-chain accounting error that could permanently lock bridged funds. [HackenProof](https://hackenproof.com/hackers/0xsftwr) lists the report under **Disclosed reports** with a creation date of April 10, 2026.

[Public report](https://hackenproof.com/reports/OVLRSCDD-227) · [Write-up](case-studies/overlayer-bridge-credit-underflow.md)

## Firelight audit competition · High

A withdrawal in the first block of a period could leave paid cover with a zero payout while the staker kept the collateral. Immunefi published the report under [@sftwr](https://reports.immunefi.com/firelight-sep.2026-or-audit-competition/89946-sc-high-period-start-withdrawal-corrupts-collateral-accounting-allowing-settled-cover-to-pay-z).

[Write-up](case-studies/firelight-period-start-withdrawal.md)

## Plether audit competition · High

A public retry could stop a trader from updating a failed stop-loss. Immunefi published the report under [@sftwr](https://reports.immunefi.com/plether/98752-sc-high-public-protection-retries-can-interrupt-eoa-owner-repair-and-increase-closing-losses).

[Write-up](case-studies/plether-protection-retry.md)

## OpenZeppelin Confidential Contracts · Medium

A malicious token could make a confidential vesting wallet share a value calculated from an unrelated private balance. The issue is fixed in 0.3.2, 0.4.2 and 0.5.2. The [public advisory](https://osv.dev/vulnerability/GHSA-29h2-jr22-frmh) does not name a reporter and scores the issue 7.1 (High). The bounty was paid as Medium.

[Write-up](case-studies/openzeppelin-confidential-vesting.md)

## HackenProof

[0xsftwr](https://hackenproof.com/hackers/0xsftwr) · Verified Security Researcher · Member since March 30, 2026

| Metric | July 16, 2026 | December 15, 2026 |
| --- | ---: | ---: |
| Global rank | #109 | #72 |
| Reputation points | 694 | 1,287 |
| Paid reports | 7 | 16 |
| Critical | 1 | 3 |
| High | 1 | 4 |
| Medium | 2 | 5 |
| Low | 3 | 4 |
| Programs | 31 | 43 |

HackenProof also lists the Fatality and First Blood achievements. These figures cover HackenProof only.

### Selected program rankings

The [public profile](https://hackenproof.com/hackers/0xsftwr) showed these placements on December 15, 2026.

| Program | Rank |
| --- | ---: |
| Push Chain L1 DualDefense Audit | #2 |
| Hyperbridge Protocol | #3 |
| NoirWallet | #4 |
| Starknet Staking | #4 |
| SuperEarn Web & Smart Contracts | #4 |
| Quantova | #5 |

## Public work

- [Web3 security research methodology](https://github.com/sftwrstef/web3-security-research-methodology)
- [CosmWasm ante-handler gas boundary research](https://github.com/sftwrstef/cosmwasm-ante-gas-boundary)
- [Case study template](CASE_STUDY_TEMPLATE.md)

I publish individual findings only after disclosure is authorized. Private correspondence, report IDs, and unpublished proofs of concept stay confidential.
