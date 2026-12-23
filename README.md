# <img src="./IMG_3785.jpeg" width="64" valign="middle" alt="Lattice Labs logo"> Lattice Labs — VERA V6

**Post-quantum transaction signatures. Verifiable settlement.**

VERA V6 is an application-level verification protocol for EVM workflows. It combines off-chain ML-DSA-87 transaction signature verification, standard EIP-712 wallet authorization, verifier-signed attestations, on-chain anchoring, and contract-enforced settlement checks.

**Status (23 December 2026):** controlled Base Mainnet reference deployment with a demonstrated real-value payment. Independent security audit pending. Not an audited production release for general third-party funds.

- [VERA V6 Litepaper (PDF)](./VERA-V6-LITEPAPER.pdf) · [Markdown](./VERA-V6-LITEPAPER.md)
- [Official website](https://lattice-labs-base.github.io/lattice/)
- [Reference settlement on BaseScan](https://basescan.org/tx/0x8d881d859277eca74f82e5fcc3750111fa813f672a221c90b24ce9ccee97e0bd)
- [Community and collaboration (Telegram)](https://t.me/Lattice_LAT)

## Base Mainnet reference evidence

The project completed its controlled 0.01 native USDC settlement flow on 20 December 2026 UTC.

| Evidence | Reference |
|---|---|
| Network | Base Mainnet (8453) |
| Anchor transaction | [BaseScan](https://basescan.org/tx/0xdbb0785bbe9ae3fe932eefe47ed091b30be6b403e99d6303bbb7fb997c00986b) |
| USDC approval | [BaseScan](https://basescan.org/tx/0xb90c8faf4cbb2c9fd94d44b33b7797da7b4e16dcc057757238ecae36c74f8afc) |
| Settlement | [BaseScan](https://basescan.org/tx/0x8d881d859277eca74f82e5fcc3750111fa813f672a221c90b24ce9ccee97e0bd) |
| Settlement block | 72,927,425 |
| AnchorRegistry | [`0x1d35c65452f66D5ed71969Ca87458F1901F708Ce`](https://basescan.org/address/0x1d35c65452f66D5ed71969Ca87458F1901F708Ce#code) |
| VERAPaymentGate | [`0x56Ade602180bA1e5AEbe87a7671196A830E56B69`](https://basescan.org/address/0x56Ade602180bA1e5AEbe87a7671196A830E56B69#code) |

Matching source verification for both contracts and read-only post-settlement checks were reported successful by the project, including anchor/receipt binding, consumed nonce and used attestation. These results do not represent an independent audit, customer adoption or recurring revenue. The transaction references are public; the implementation repository is separate from this portal.

## How VERA V6 works

```text
Client: local ML-DSA-87 signature + EIP-712 wallet authorization
  ↓
Go API: registry, signatures, deadline and nonce verification
  ↓
Verifier-signed attestation + durable transactional outbox
  ↓
Independent worker → Base AnchorRegistry (digest + payload hash)
  ↓
VERAPaymentGate: anchor, verifier, deadline and replay checks
  ↓
USDC payment settlement
```

ML-DSA is specified in [NIST FIPS 204](https://csrc.nist.gov/pubs/fips/204/final). VERA does not claim NIST certification, native on-chain ML-DSA verification, or end-to-end quantum resistance. Base/Ethereum authorization, privileged keys and verifier attestations still depend on classical authorization; the API, trusted root and registry state remain trust assumptions.

## Native post-quantum transition

Base has announced its [post-quantum roadmap](https://www.base.org/blog/post-quantum-roadmap) and [working group](https://www.base.org/blog/post-quantum-working-group). VERA proposes to evaluate native account compatibility as specifications become available, prioritizing application-level transaction policy, settlement evidence and safe recovery. Native support may reduce the need for off-chain cryptography. No working-group membership, partnership or native compatibility is claimed.

## Development and security roadmap

- **Demonstrated:** Mainnet reference settlement, source publication and read-only post-settlement checks.
- **Tested in isolated environments:** worker/outbox fault recovery, replay rejection, key rotation and registry integrity, backup/restore, stale-restore detection, signed recovery admission, independent pin ledger and cooperative startup admission.
- **Next:** wire recovery controls into the production architecture, validate operational safeguards and scheduled monitoring, document external integration and commission independent security review.
- **Target:** responsible developer pilots after review and controlled testing. Commercial API models, decentralized verification and multi-chain expansion remain future work.

The latest recovery startup-gate prototype passed isolated tests but is not integrated into the deployed API/Worker. A successful test suite is not equivalent to production recovery readiness. The project intends to seek grant funding for independent audit and remediation; no award is asserted.

## Lattice ecosystem token — $LAT

$LAT is the existing ecosystem token on Base Mainnet.

- Contract: [`0x0a320C8daC9fB56C7FC766CDF2c6068949fa4B74`](https://basescan.org/token/0x0a320C8daC9fB56C7FC766CDF2c6068949fa4B74)
- VERA V6 is the core technical product. $LAT was not required for the demonstrated USDC settlement.
- Future participation, governance and incentive models are under review.
- Earlier liquidity, revenue allocation, buyback and burn proposals are historical, not active V6 programs.
- No new token or migration is announced. No price, return, liquidity or revenue distribution is promised. Protocol adoption does not automatically create token value.

## Legacy V5

Earlier materials are preserved for continuity and should not be treated as current V6 integration instructions.

- [Archived V5 README](./LEGACY-V5.md)
- [Legacy whitepaper (PDF)](./whitepaper.pdf)
- [Legacy whitepaper (Markdown)](./whitepaper.md)

The original V5 anchor and SDK are not the V6 reference settlement contracts or integration guidance.

## Collaborate

We welcome inquiries from security reviewers, developers, Base ecosystem teams and grant programs. [Contact Lattice Labs](https://t.me/Lattice_LAT).

© 2026 Lattice Labs. Selected implementation details remain proprietary.
