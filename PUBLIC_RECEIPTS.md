# Public research receipts

Last reviewed December 15, 2026. This page covers published disclosures and public platform statistics.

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
