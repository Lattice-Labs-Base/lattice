# VERA V6 PQ — Base Mainnet Demonstration Report

**Recorded evidence through 2027-01-01 · Base Mainnet, chain ID 8453**

## Executive summary

VERA V6 PQ demonstrated on-chain verification of ML-DSA-87 payment proofs alongside conventional EIP-712 wallet authorization, including a Root-authorized Transaction key rotation and two small native USDC settlements. The project recorded 20 distinct successful Mainnet transactions and published the sources of five deployed logic contracts. A subsequent project CI run reproduced the pinned compiler outputs and rechecked the historical chain evidence against two RPC providers.

This is a historical, reproducible proof of demonstrated functionality. It is not an independent audit, production authorization, or proof of full quantum resistance.

## Recorded lifecycle

| Operation | Transactions | Recorded status |
|---|---:|---|
| Deployment | 5 | PASS |
| Initial registration | 6 | PASS |
| Epoch 1 activation | 1 | PASS |
| First payment | 2 | PASS |
| Epoch 2 registration | 3 | PASS |
| Epoch 2 activation | 1 | PASS |
| Second payment | 2 | PASS |
| Total | 20 | PASS |

- First payment: Epoch 1, raw USDC amount 1 (0.000001 USDC), payment nonce 0 to 1.
- Second payment: Epoch 2, raw USDC amount 1 (0.000001 USDC), payment nonce 1 to 2.
- Total test settlement amount: 0.000002 USDC. These are demonstration amounts, not evidence of commercial volume.
- The Root key remained immutable across the recorded rotation. The previous operational key was marked used, and replay/reuse checks were recorded.

### Recorded gas and reported fees

| Payment | Funding gas | Settlement gas | Combined gas | Reported execution + available L1/operator fees (ETH) |
|---|---:|---:|---:|---:|
| First | 62,123 | 5,338,017 | 5,400,140 | 0.000167620483541313 |
| Second | 62,123 | 5,319,001 | 5,381,124 | 0.000032331462401017 |

Operator fee fields were absent in the reported receipts; absence is not treated as zero. These are historical observations, not fee estimates or promises. Total gas used across the 20 recorded transactions: 112,399,661.

## Cryptography and validation scope

The historical project CI verified already-mined ML-DSA-87 Root approvals, Transaction proofs of possession and payment signatures using native Go, with EIP-712 wallet authorization and JCS canonical payload checks. The tested settlement path binds payment data to its authorized context and checks the active operational key, deadline and payment nonce. The historical evidence records transfer and settlement events and pre/post state.

Security regression: 28/28 historical cases on each of Base official and PublicNode; three virtual time-boundary cases; local isolated candidate suite with 12/12 checks and 6/6 runtime matches, using synthetic keys and a mock token. Tested cases include altered amount/recipient/deadline/signatures, stale and advanced nonce, replay, missing signatures, wrong PQ key/context and key reuse. Virtual time checks distinguished success one second before the deadline, Expired at the deadline and KeyUnavailable at key expiry. The local HOLD/revoke/resume tests did not revoke a Mainnet key.

## Source publication and reproducibility

| Logic contract | BaseScan source | Runtime bytes |
|---|---|---:|
| MLDSAKeyFactory | [0xe1311911d58122a5debe58e884a4ff12777e9c8a](https://basescan.org/address/0xe1311911d58122a5debe58e884a4ff12777e9c8a#code) | 21,805 |
| VERAPQKeyLifecycleVerifier | [0x697fe1be3ae2c12941ad4496d84c9852fb2787f4](https://basescan.org/address/0x697fe1be3ae2c12941ad4496d84c9852fb2787f4#code) | 16,008 |
| VERAPQRootKey | [0x9f2808b0e7fcfb25cfd422bd466445c5ff949673](https://basescan.org/address/0x9f2808b0e7fcfb25cfd422bd466445c5ff949673#code) | 634 |
| VERAPQVaultKeyRegistry | [0x4b284f5ea92ad8152627e9925b951ec04a222c68](https://basescan.org/address/0x4b284f5ea92ad8152627e9925b951ec04a222c68#code) | 5,194 |
| VERAPQJCSLifecycleVault | [0x07ea00a47dc36b471ac6c9805c0b386b23605691](https://basescan.org/address/0x07ea00a47dc36b471ac6c9805c0b386b23605691#code) | 7,054 |

The source-publication CI (#2, commit prefix `b4edf9f`) reported matching explorer source content and paths, ABI interface, compiler settings, constructor bytes, freshly compiled CREATE input and full live runtime for all five logic contracts. The compiler version is `0.8.37+commit.f401782d`. The nine key-data contracts are outside this explorer-source verification claim.

## Public evidence verification

The user-provided GitHub Actions summary for **VERA V6 PQ Base Mainnet Public Evidence Verification #1** (commit prefix `4cffa52`) reported:

```
PASS_READ_ONLY_PUBLIC_EVIDENCE_VERIFICATION
```

- Offline archive and eight earlier evidence records, exact public source/settings/ABI and projections: PASS.
- Native solc exact recompile, creation input and runtime template: 5/5 PASS.
- Two archival RPC providers: 20/20 historical receipts and 10/10 full runtime observations per provider.
- Fixed source-publication pin: [77942763](https://basescan.org/block/77942763) (2027-01-01 04:48:48 UTC).
- Package SHA-256: `df5d6c78bc46fd391f897ac60f7b8473aa5fb6617723564891add0024d831789`.
- Reported verification artifact SHA-256: `a0f835f7848ff925bf5e63f761dbd2827bb882df85a9f2b39d7141485b474678`.

The verification artifact digest and run result above are transcribed from the supplied job summary. The development repository and its Actions history are private; this public report does not imply that those runs are anonymously accessible. The final verification artifact ZIP itself was not supplied for this report. The public evidence archive was inspected locally; the reported CI result is not a new independent audit or signed attestation.

### Pinned provenance

| Record | SHA-256 |
|---|---|
| Public evidence package | `df5d6c78bc46fd391f897ac60f7b8473aa5fb6617723564891add0024d831789` |
| Source publication verification JSON | `8efb2fd295d1cc73b4c82171d6e6a8b9a254b813011571d505aa4956ff26d94f` |
| Original source publication ZIP | `7d6e736e4aa51e8b96057c218b9d88194131f6b6e90d18b95070dbe779117270` |
| Original source preparation ZIP | `a26aae4012db5dd85f719750d1f4a8a4c18e2238beaf63c3f28df669093b5cd0` |
| Security regression verification JSON | `4b9f38760fa67897c0fce25f29c58cd940dd2daf4b3da4b3482a29589d76653d` |

Candidate commit: `53ee5f6294964036c40e0bcc49a6cb022748d8f5`. Source-publication block hash: `0x007f3042fe8416a35067d924b7bd10c7fe9d7b392ea2b22fcaaf134235f0b58d`.

The original deployment verification artifact ZIP was unavailable when the evidence package was assembled; the original browser evidence was retained and later CI rechecked the five CREATE receipts.

## Independent reproduction

1. Obtain the unchanged [public evidence ZIP](vera-pq-mainnet-public-evidence-package.zip) and compare its SHA-256 to a separately obtained, trusted digest. The public archive contains the reproducible verifier and pinned source inputs; authorized reviewers may request the original private CI record.
2. Extract in a clean directory and inspect the bundled scripts.
3. With Python 3.10 or later, run:

```sh
python3 tools/verify.py
```

4. Optionally install the trusted native Solidity compiler 0.8.37+commit.f401782d and perform a new archival RPC readback and compilation:

```sh
python3 tools/verify.py --solc /path/to/solc --rpc
```

There is no wallet connection, signing, transaction broadcast, API key or gas payment in these verification methods. The browser [public evidence portal](vera-pq-mainnet-public-verifier.html) provides a local SHA-256 comparison and navigation to the recorded contract and transaction links; it does not execute the Python verifier, recompile Solidity, call RPCs, or verify signatures.

## Transaction index

| Operation | Block | Gas used | Transaction |
|---|---:|---:|---|
| MLDSAKeyFactory | 76811490 | 4,729,650 | [0xcc9f43c945…a6a01d94](https://basescan.org/tx/0xcc9f43c945e07748c63ba4ae1846addefa98718cad83831a8bdf18ffa6a01d94) |
| VERAPQKeyLifecycleVerifier | 76812553 | 3,486,651 | [0x7020529ddc…75b003e8](https://basescan.org/tx/0x7020529ddc05c0909a72a945dd6123e35bf105b555db63ed59e1030375b003e8) |
| VERAPQRootKey | 76812843 | 2,061,025 | [0x827362676c…d3effbde](https://basescan.org/tx/0x827362676c1a109fd03698b4014db1bfa49a871b70161db86600a25ad3effbde) |
| VERAPQVaultKeyRegistry | 76813033 | 1,366,474 | [0x73301320df…6f11633a](https://basescan.org/tx/0x73301320df5ff2cc73acb9cadf6c425b933e339a7b84b8adf5aecd6d6f11633a) |
| VERAPQJCSLifecycleVault | 76813228 | 1,579,313 | [0x4fa1c47df5…95e4e90e](https://basescan.org/tx/0x4fa1c47df50431ccc3797a30f42129e24c7ce7f39bcbbf07a1d189a895e4e90e) |
| Root A0 | 76984862 | 9,009,044 | [0xc84721bbca…6915ef60](https://basescan.org/tx/0xc84721bbcaabc4270e8b4570a3fcb5d0fa040f5cc2472ac8008679426915ef60) |
| Root A1 | 76986661 | 9,009,503 | [0x152b6b9581…30d3e493](https://basescan.org/tx/0x152b6b9581be8dd1d2b9e4a55ca4480b8f00c3596e186f2d9008fcb230d3e493) |
| Root T | 76987191 | 4,117,988 | [0xb829e7a1b2…b9619d79](https://basescan.org/tx/0xb829e7a1b2efaa9dc44fc3af27264b4c998899f170b797d4ebbbd10fb9619d79) |
| Transaction A0 | 76987914 | 9,004,341 | [0xdee4c2769b…85b6d556](https://basescan.org/tx/0xdee4c2769bc5650ce5bd76f020cc0325b24069bfca3527179b3de2c285b6d556) |
| Transaction A1 | 76988401 | 9,005,932 | [0x1c442e3a9e…9ea25dfc](https://basescan.org/tx/0x1c442e3a9e13a9c9af7d81fc582e0141bd49c76ec56159f302a32c5c9ea25dfc) |
| Transaction T | 76988879 | 4,117,964 | [0xbbaaee5386…6117f84a](https://basescan.org/tx/0xbbaaee5386f006d9655be4defb4b1502a9d59d352ede06048d02cbfd6117f84a) |
| Epoch 1 activation | 77061796 | 11,724,647 | [0x3753492f15…c8a82a14](https://basescan.org/tx/0x3753492f15e7631f3bca0a96620574fc679f077ec54884287509dcdec8a82a14) |
| First payment — Funding | 77224796 | 62,123 | [0x5060ab5035…2cfdc4a0](https://basescan.org/tx/0x5060ab50352a1bb3b60bd706ee119faeb29dabf511596ddf250eda3b2cfdc4a0) |
| First payment — Settlement | 77225285 | 5,338,017 | [0xb5f8415c2b…b34c042a](https://basescan.org/tx/0xb5f8415c2b41c695e18f7bc19a5ee5a81967c0649bc442d4033096d3b34c042a) |
| Epoch 2 Transaction A0 | 77300467 | 9,008,243 | [0x5e61600051…b22260c8](https://basescan.org/tx/0x5e616000516a997d0a78a62807b8ee4a0928479b768b343389ef4db2b22260c8) |
| Epoch 2 Transaction A1 | 77302959 | 9,007,083 | [0x69ffdcf62c…f817d3fd](https://basescan.org/tx/0x69ffdcf62c695a2186718bdf1254e6483787f178098ff7ebb9cba33af817d3fd) |
| Epoch 2 Transaction T | 77304022 | 4,117,952 | [0x1829fc9873…93e8906f](https://basescan.org/tx/0x1829fc9873e11930a29f9bdc54346c81a4790fd81a96e922dda8641d93e8906f) |
| Epoch 2 activation | 77502550 | 10,272,587 | [0xeb09a64063…2cd5137c](https://basescan.org/tx/0xeb09a6406384eb3f1cdcfa1088dcc459f8784c0748078d3e3e44f0642cd5137c) |
| Second payment — Funding | 77611246 | 62,123 | [0xa5b52cd2fd…03213c94](https://basescan.org/tx/0xa5b52cd2fd470f82654883dde4b03f0bf192632edfd573255396735603213c94) |
| Second payment — Settlement | 77612121 | 5,319,001 | [0xdb5f8c3f1b…d344710d](https://basescan.org/tx/0xdb5f8c3f1bdbfb8344d7ba2f6e0d324b7571deb5eb1eec8b5d01cc1ed344710d) |

## Limitations and next steps

The security regression pin was 77689062 (2026-12-31 14:43:08 UTC), where the recorded state was Epoch 2, payment nonce 2 and Vault USDC balance zero. The recorded Epoch 2 key expiry is 2027-01-07 03:47:39 UTC. This is historical evidence, not a current-key availability assertion. The subsequent archival verification did not query the latest chain state or rerun the Go signature/regression suite.

- RPC canonical inclusion and RPC-reported finalized heads are not independent L1 derivation.
- Explorer source matching and compilation reproduction are not a third-party security audit.
- Tests cover a bounded case set, not exhaustive adversarial verification or production reliability.
- Conventional EIP-712 wallet authorization, EVM, USDC, the bridge and the L1 stack are outside a full quantum-resistance claim. The recorded Buyer EIP-7702 delegate was pinned but not independently audited.
- The Vault has no ordinary withdrawal/refund function according to the project preflight records. Any further funding and settlement require fresh validation and explicit approval.
- No new transactions or signatures are authorized by this report.

Recommended next steps: independent security review of the deployed system and wallet delegation, operational key-expiry and state monitoring, then staged integration with production-oriented controls. Public demonstrations should retain the evidence boundary and avoid unqualified security or commercial claims.
