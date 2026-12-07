# Suite v5 · CypherOS

Updated 2026-12-07. [Commit 7b9eb29](https://github.com/Hny0305Lin/next-injective-git/commit/7b9eb29f5c8bb9139ad2f4cecf00eaf32c185405) adds the independent v5 experiment under `contracts/evm-v5-cypheros/` on the product repository's `dev` branch.

| Scope | Status | Evidence |
|---|---|---|
| v5 Directory, RepositoryCore and Mode 1 private Git | PASS (local) | Anvil chain 31337 exercised the independent contracts, version and module binding, and revision CAS. Authors publish with `igit v5 publish`; the experimental Git helper reads via clone/fetch. The standalone Web app verifies wallet access. |
| Encrypted BYOS and privacy modes | PASS (local, scoped) | Mode 1 uses encrypted manifests and packs, wallet-bound key envelopes, and short-lived download links. The tests use local disk and simulated S3/R2. Modes 2 and 3 are local prototypes with off-chain access directories. |
| CypherOS payments | PASS (Injective testnet 1439, scoped) | Two same-amount WINJ orders, one 0.002 WINJ fixed Release purchase, and one 0.000001 USDC private sponsorship. For the fixed Release, the local seller tool and authorization service redeemed payment, and Web and CLI downloaded the same source archive. |
| Public v5 deployment and release | NOT PROVEN | Public v5 Directory deployment, real private S3/R2, browser cross-origin access, and release evidence remain open. Standard CLI and Web distribution serves the [v3/v4 paths](suite-version-compatibility.md). |

Mode 1 keeps repository name, refs, commits and activity metadata visible. Mode 2
can publish a standalone source snapshot or Release introduction. Mode 3 keeps
repository code and metadata encrypted. The authorization service can see wallet
and access relationships. Revocation limits access to later versions under new
keys. Previously decrypted copies can still be retained.

## Acceptance records

- The migration logs report 13 Node/Chromium/native Git checks, two v5 Foundry
  checks and 240 Web API checks. The December 7 Windows review reran the current
  v5 tests with 15 Node checks and two Foundry checks passing. The extra Node
  cases cover pUSDC denomination and sponsorship settlement. Linux migration
  artifacts were carried over with checksums. A post-migration Linux end-to-end
  rerun remains open. See the [migration summary](https://github.com/Hny0305Lin/next-injective-git/blob/7b9eb29f5c8bb9139ad2f4cecf00eaf32c185405/contracts/evm-v5-cypheros/README.md#L71) and the [recorded Node log](https://github.com/Hny0305Lin/next-injective-git/blob/7b9eb29f5c8bb9139ad2f4cecf00eaf32c185405/contracts/evm-v5-cypheros/evidence/migrated-v5-demo.log).
- Read-only RPC checks confirmed four successful, finalized CypherOS pool
  transactions at blocks 152057487, 152057543, 152098975 and 152118771.
  See the [testnet experiment records](https://github.com/Hny0305Lin/next-injective-git/blob/7b9eb29f5c8bb9139ad2f4cecf00eaf32c185405/contracts/evm-v5-cypheros/web/experiments/suite-v5/README.md#L175).
- The public receipts identify pool calls. Order-to-output matching and delivery
  rely on the experiment's seller verification and authorization service.
  Independent on-chain order verification remains open.

## Next acceptance milestone

Activate a public Injective testnet v5 Directory and record the deployment and
activation transactions, exact source and ABI, and fixed-block module bindings.
Run publish, authorized Git/Web reading, unauthorized denial and revocation
against real private S3/R2, with the authorization service and Web on their
intended origins. Then record CI and release checks tied to the reviewed commit.
The product CI path filters at `7b9eb29` omit the v5 experiment directory.
See the [CI workflow](https://github.com/Hny0305Lin/next-injective-git/blob/7b9eb29f5c8bb9139ad2f4cecf00eaf32c185405/.github/workflows/ci.yml) and [local reproduction instructions](https://github.com/Hny0305Lin/next-injective-git/blob/7b9eb29f5c8bb9139ad2f4cecf00eaf32c185405/contracts/evm-v5-cypheros/README.md#L35).

Real homepage and subscription payments, automatic settlement, general buyer
key delivery, and the production sponsorship entry point need separate
acceptance. The [delivery roadmap](delivery-roadmap.md) tracks v4 BYOS and the
repository-membership ZKP milestone independently.
