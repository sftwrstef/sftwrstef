# SFTWR Labs / 0xSFTWR

I’m an independent security researcher focused on smart contracts, cross-chain infrastructure, and application security. I run [SFTWR Labs](https://sftwrlabs.com).

Most of my protocol work starts with a simple question. When funds move, do both sides agree on who owns them and who can recover them?

## Selected disclosures

### [CVE-2026-137267 · WP Fastest Cache](https://www.wordfence.com/threat-intel/vulnerabilities/id/9d9b2e80-df8f-46cc-823e-e8fc647ff602)

I reported a caching issue that could expose one shopper’s WooCommerce mini-cart information to another visitor. During regression testing, I reproduced the issue in a later release and followed up with Wordfence about the affected versions.

Wordfence credited SFTWR Labs in the December 14, 2026 disclosure. The issue affected versions through 1.5.6 and was fixed in 1.5.7.

[Wordfence advisory](https://www.wordfence.com/threat-intel/vulnerabilities/id/9d9b2e80-df8f-46cc-823e-e8fc647ff602) · [CVE record](https://www.cve.org/CVERecord?id=CVE-2026-137267)

### Paid findings, explained

| Finding | Severity | Platform |
| --- | --- | --- |
| [Overlayer: a bridge counter could block incoming transfers and lock funds](case-studies/overlayer-bridge-credit-underflow.md) | Critical | HackenProof |
| [Firelight: a period-boundary withdrawal could leave paid cover worth zero](case-studies/firelight-period-start-withdrawal.md) | High | Immunefi |
| [Plether: a public retry could stop traders from repairing a failed stop-loss](case-studies/plether-protection-retry.md) | High | Immunefi |
| [OpenZeppelin: a fake token could reveal a confidential vesting balance](case-studies/openzeppelin-confidential-vesting.md) | Medium | Immunefi |

Each write-up covers the broken rule, the root cause, the impact, the limits and the fix.

## Research record

I have **30+ paid findings** across all platforms. The HackenProof figures below are a subset of that total.

As of December 15, 2026, [HackenProof](https://hackenproof.com/hackers/0xsftwr) lists **16 paid reports** across four severity levels, including **3 Critical and 4 High**. I ranked **#72** globally and participated in 43 programs.

[Public disclosures, severity breakdown, and program rankings](PUBLIC_RECEIPTS.md)

## How I work

I review bridge accounting and finality, DeFi settlement, escrow recovery, and authorization. To measure impact, I compare two executions from the same starting state and trace what changed for the user. I look at who lost funds or control, how much they lost, and whether they can recover it.

I document affected versions, report findings privately, and retest fixes for regressions. I share individual reports only after disclosure is authorized.

## Public work

- [Web3 security research methodology](https://github.com/sftwrstef/web3-security-research-methodology)
- [CosmWasm ante-handler gas boundary research](https://github.com/sftwrstef/cosmwasm-ante-gas-boundary)
- [Case study template](CASE_STUDY_TEMPLATE.md)

## Background and contact

Security+ · Network+ · B.A.S. Network Security & Forensics

Open to protocol audits and collaborative security research. Email [sftwrlabs@gmail.com](mailto:sftwrlabs@gmail.com?subject=Security%20research%20inquiry).

[sftwrlabs.com](https://sftwrlabs.com) · [X · @0xsftwr](https://x.com/0xsftwr) · [HackenProof · @0xsftwr](https://hackenproof.com/hackers/0xsftwr)
