# VERA V6 — Application-level verification for the post-quantum transition

Lattice Labs · Technical litepaper · 23 December 2026

**Status:** Controlled Base Mainnet reference deployment. Independent security audit pending. Not an audited production release for general third-party funds.

## 1. Purpose

VERA V6 combines post-quantum application signatures with verifiable payment authorization and settlement evidence. Its reference implementation checks ML-DSA-87 signatures off-chain, issues verifier-signed attestations, anchors their digests on Base, and enforces settlement checks in an EVM contract.

The longer-term goal is a developer integration layer for payment policy, independently inspectable settlement evidence and operational recovery. Stablecoin payments, automated commerce and migration-period applications are initial areas to investigate, not existing customer deployments. Base's announced native post-quantum roadmap may reduce the need for off-chain signature verification; VERA must demonstrate additional application-level value rather than duplicate native account security.

**Reference milestone:** one controlled settlement of 0.01 USDC on Base Mainnet (chain ID 8453), on 20 December 2026 UTC. The transfer was a technical demonstration, not revenue, customer volume or adoption evidence.

## 2. Architecture and trust boundary

1. The client locally signs canonical transaction data using ML-DSA-87 and obtains EIP-712 wallet authorization.
2. The Go API verifies the signed key registry, signatures, transaction binding, deadline and nonce. The checkpoint, nonce and outbox are persisted atomically on acceptance.
3. The API returns an ECDSA verifier-signed attestation. A separate worker reads the durable outbox and anchors the attestation digest and payload hash in AnchorRegistry.
4. VERAPaymentGate checks the authorized verifier, anchor binding, deadline and replay state before attempting settlement. Successful execution consumes replay state and transfers the authorized token amount.
5. Public on-chain records can be inspected for matching anchors, receipt events and consumed replay state.

ML-DSA is standardized in NIST FIPS 204. Use of the algorithm does not mean that VERA is NIST-certified. The contracts do not verify ML-DSA natively: EIP-712/ECDSA wallet and verifier authorization, operator keys, registry trust, API integrity and underlying chain security remain dependencies. The chain anchor commits to data; by itself it does not prove the API performed ML-DSA verification. VERA is not end-to-end quantum resistant.

### Adapting to native post-quantum accounts

Base announced a native post-quantum roadmap on 4 December 2026 and a working group on 17 December. Its published targets include initial native signature/account support in Q1 2027 and a broader stack transition in H1 2027. These are Base's targets, not completed VERA features. VERA proposes to evaluate native authorization interfaces when specifications and test environments are available, preserve application policy and replay binding, and minimize redundant cryptography. No compatibility, collaboration or working-group membership is claimed.

## 3. Mainnet reference evidence

| Item | Public reference |
|---|---|
| AnchorRegistry | [0x1d35c65452f66D5ed71969Ca87458F1901F708Ce](https://basescan.org/address/0x1d35c65452f66D5ed71969Ca87458F1901F708Ce#code) |
| VERAPaymentGate | [0x56Ade602180bA1e5AEbe87a7671196A830E56B69](https://basescan.org/address/0x56Ade602180bA1e5AEbe87a7671196A830E56B69#code) |
| Anchor | [Transaction](https://basescan.org/tx/0xdbb0785bbe9ae3fe932eefe47ed091b30be6b403e99d6303bbb7fb997c00986b) |
| USDC approval | [Transaction](https://basescan.org/tx/0xb90c8faf4cbb2c9fd94d44b33b7797da7b4e16dcc057757238ecae36c74f8afc) |
| Settlement | [Transaction](https://basescan.org/tx/0x8d881d859277eca74f82e5fcc3750111fa813f672a221c90b24ce9ccee97e0bd) |
| Settlement block | 72,927,425 |

Project-reported source verification matched both deployed contracts, and read-only post-settlement verification passed for runtime/domain, known roles, anchor and receipt binding, nonce/attestation consumption, transfer amount and observed block identity (commit fc5646e). The source bundle recompiled successfully (f49617c). The matching signed December 20 request was unavailable in this evidence set for independent ML-DSA replay. Explorer publication and CI status are operator-reported; evidence links are provided for review, not presented as an independent audit.

## 4. Security validation and milestones

Selected project-reported CI checks passed:

| Scope | Required checks passed | Commit |
|---|---:|---|
| Fault recovery, replay and rollback | 39 Go + 9 EVM | fe5894a |
| Key lifecycle and verifier replacement | 55 Go + 11 EVM | 519e5d1 |
| Disposable database backup and restore | 8 | 812ef9f |
| Stale restore and local EVM regressions | 10 + 5 | ba2bbae |
| Signed recovery witness and admission CLI | 21 | 58d9ac9 |
| Independent recovery pin ledger | 16 | dd6cf9e |
| Cooperative recovery startup admission | 12 | 7981c07 |

These are selected test groups and may overlap. Tests used isolated databases, synthetic keys and local EVM/RPC fixtures. Live API, outbox and worker heartbeat checks also passed when triggered manually. Reliable scheduled execution has not yet been established. Recovery admission prototypes are not wired into the deployed API/Worker, and actual production restoration, independent control-plane freshness, connection loss and broadcast fencing remain unresolved. No independent security audit or broad deployment authorization is asserted.

## 5. Roadmap and sustainability

- **Security:** integrate recovery admission in an isolated environment, test real process restarts and failure boundaries, and demonstrate independent state freshness and operational controls.
- **Review:** seek independent contract and off-chain security assessment, remediate findings and independently verify fixes before broader third-party use.
- **Integration:** document a versioned developer interface, supply reproducible examples and evaluate native post-quantum compatibility.
- **Adoption:** conduct responsible, bounded pilots; test whether transaction policy and evidence solve real developer needs. Measure success rate, reliability, integration effort and cost rather than transaction volume alone.

Potential business models include usage-based API fees in stablecoins and integration/support services. No active fee program, commercial adoption or recurring revenue is claimed. Grants, if received, are restricted to their approved scope, including security work where eligible.

### LAT

LAT is the existing Lattice ecosystem token on Base ([contract](https://basescan.org/token/0x0a320C8daC9fB56C7FC766CDF2c6068949fa4B74)). It was not required for the reference USDC payment. VERA is the technical product; token purchase is not an integration prerequisite.

Future governance, ecosystem incentives and possible use of realized business surplus for liquidity or buyback/burn are under review only, subject to security reserves, costs, legal review, governance and transparent disclosure. There is no active program, fixed allocation, announced migration or promise of appreciation, return or distribution. Grant funding is separate and is not a token funding source. Earlier V5 materials are historical and do not define V6 economics.

## References and contact

- [VERA V6 public portal](https://lattice-labs-base.github.io/lattice/)
- [NIST FIPS 204](https://csrc.nist.gov/pubs/fips/204/final)
- [EIP-712](https://eips.ethereum.org/EIPS/eip-712)
- [Base: Post-Quantum Roadmap](https://www.base.org/blog/post-quantum-roadmap)
- [Base: Post-Quantum Working Group](https://www.base.org/blog/post-quantum-working-group)
- [Lattice Labs public GitHub](https://github.com/Lattice-Labs-Base/lattice)
- [Contact](https://t.me/Lattice_LAT)

Technical overview, not investment advice, an independent audit report or a security guarantee. © 2026 Lattice Labs.
