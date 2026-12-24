# VERA V6 — Application-level post-quantum transaction authorization

**Lattice Labs · Base · 24 December 2026**

VERA V6 is a reference implementation for verifiable payment authorization.
It binds off-chain ML-DSA-87 transaction signatures to standard EVM wallet
authorization and enforceable settlement attestations on Base.

[Project website](https://lattice-labs-base.github.io/lattice/) ·
[Reference payment](https://basescan.org/tx/0x8d881d859277eca74f82e5fcc3750111fa813f672a221c90b24ce9ccee97e0bd) ·
[Litepaper](https://lattice-labs-base.github.io/lattice/VERA-V6-LITEPAPER.pdf)

## What has been built

1. A client signs canonical transaction data using ML-DSA-87 and authorizes
   the wallet action with EIP-712.
2. The Go API verifies the signed payload, key registry, deadline and nonce,
   then atomically persists the verifier-signed attestation and outbox.
3. An independent worker anchors the attestation digest and payload hash.
4. The payment gate enforces authorized verifier attestations, anchor binding,
   expiry and replay protection before settlement.

```text
Local ML-DSA-87 + EIP-712 wallet authorization
                       |
                 Go verification API
                       |
              Durable attestation outbox
                       |
                  Anchor worker
                       |
       Base AnchorRegistry + VERAPaymentGate
                       |
                   USDC settlement
```

## Evidence

| Milestone | Result |
|---|---|
| Mainnet controlled reference payment | 0.01 USDC, 20 December 2026 UTC |
| AnchorRegistry | [Source and address](https://basescan.org/address/0x1d35c65452f66D5ed71969Ca87458F1901F708Ce#code) |
| VERAPaymentGate | [Source and address](https://basescan.org/address/0x56Ade602180bA1e5AEbe87a7671196A830E56B69#code) |
| Reference anchor | [Transaction](https://basescan.org/tx/0xdbb0785bbe9ae3fe932eefe47ed091b30be6b403e99d6303bbb7fb997c00986b) |
| Isolated recovery runtime | 39/39 required checks reported PASS |
| Independent database/TLS staging | 6/6 required checks reported PASS on two PostgreSQL clusters on one disposable CI runner |

Source verification and CI results are project-reported. The two CI suites
overlap and should not be added as unique tests. The implementation repository
is private; appropriately scoped reviewer access can be discussed. The
reference payment is a technical demonstration, not evidence of customer
adoption, revenue or general production readiness.

## Why this matters for Base

Base has announced a [native post-quantum roadmap](https://www.base.org/blog/post-quantum-roadmap)
and a [post-quantum working group](https://www.base.org/blog/post-quantum-working-group).
Application developers still need to examine what they sign, where signatures
are verified, how authorization binds to business policy, and how interrupted
transactions are reconciled. VERA intends to investigate these integration
questions as native account specifications become available.

The current contracts do not verify ML-DSA natively. Wallet and verifier
authorization, privileged roles, and Base/Ethereum remain classical trust
dependencies. Off-chain ML-DSA-87 does not establish end-to-end quantum
resistance. New recovery admission controls remain isolated prototypes; they
are not active Mainnet protections. No native PQ-account compatibility,
working-group membership or partnership is claimed.

## Next milestones

- Independent review of the Solidity, API, cryptographic, SDK and recovery
  boundaries, followed by remediation and regression verification.
- A safe developer testnet integration example and explicit trust model.
- Evaluation of compatibility with Base native post-quantum accounts, once
  specifications and suitable testnet infrastructure are available.

**Status: Mainnet reference deployment; independent security audit pending.**
No funder, reviewer or ecosystem endorsement is asserted.

[Contact Lattice Labs](https://t.me/Lattice_LAT)
