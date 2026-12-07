# Suite Version Compatibility Matrix

Status: active policy. Last updated: 2026-12-07.

## Overview

The igit protocol has gone through several generations. This document is the
single source of truth for which suite protocol versions exist, how their
repository content is retrieved, and what the CLI and web clients support.

## Protocol Version Table

| Version | Suite or platform | Ref shape on-chain | Pack retrieval | CLI reader | Web reader |
|---------|-----|-------------------|----------------|------------|------------|
| v1 | CosmWasm (archived) | CosmWasm contract state | IPFS (historic) | archive tooling (read-only) | `cosmwasm-v1.ts` (archive tab) |
| v2 | Undeployed | — | — | Unsupported | Unsupported |
| v3 | Suite v3 (IPFS) | `commitSha + packUris(string[])` | IPFS gateway | legacy path (Kubo/gateways) | `registry.ts` legacy + `gitstore.ts` loadRef |
| v4 | Suite v4 (BYOS) | `manifestDigest + manifestSize + bootstrapLocator + revision` | BYOS (aws-s3/cloudflare-r2) | BYOS path (verified manifest) | `registry.ts` successor + `gitstore.ts` loadVerifiedRef |
| v5 | [Suite v5 · CypherOS](suite-v5-cypheros.md) (experimental) | Mode 1 ref/commit, encrypted manifest digest and size, and revision CAS. Modes 2/3 use off-chain access directories. | Encrypted packs via a separate authorization service | Experimental `igit v5 publish` and native clone/fetch | Standalone wallet-authorized v5 Web experiment |
| v6+ | Future | Unknown | Unknown | No dedicated path | Standard Web may attempt the v4 ABI |

## Rules

### R1: On-chain version is authoritative
The `suiteVersion()` call on the SuiteDirectory contract determines which
protocol shape is used for reads and writes. Clients never guess; they read
the version from the chain and dispatch accordingly.

### R2: Suite v3 → IPFS path {#r2-v3-and-older--ipfs-path}
Suite v3 stores refs as `commitSha + packUris[]` where
each packUri is an `ipfs://CID`. Content is fetched through IPFS gateways.
This path is frozen; no new features will be added.

### R3: v4 → BYOS path
Suites with `suiteVersion == 4` store refs as a manifest commitment
(digest/size/locator) plus a monotonic revision for CAS. Content is fetched
from user-owned cloud storage (AWS S3 / Cloudflare R2) through a verified
manifest reader. This is the public BYOS path on Injective testnet.

### R4: v5+ → best-effort fallback
The standard Web app may attempt v4 ABI reads for versions outside its v3/v4
support table and mark them untested. The v5 private contract and encrypted
reader require the independent experimental clients and authorization service.
The public v5 testnet Directory remains NOT PROVEN.

### R5: v1 (CosmWasm archive) is separate
V1 repositories are accessed through the dedicated archive tab in the web
and the `archive/cosmwasm-v1` tooling. They are read-only and never mixed
with EVM suite reads.

### R6: One SuiteDirectory at a time
Each EVM repository operation uses one verified SuiteDirectory. The standard
CLI uses one configured Directory per profile, and its built-in release
profile leaves the address empty. The Web testnet profile lists v4 BYOS first
and v3 IPFS second. Web discovery and browsing can query multiple enabled
directories, and new repositories use the primary enabled Directory.

## Implementation Points

| Module | Responsibility |
|--------|---------------|
| `web/src/lib/suite-compat.ts` | Version dispatch table, ref shape mapping, future-version policy |
| `web/src/lib/transport.ts` | Standard v3/v4 module verification and version in binding |
| `web/src/lib/profile.ts` | Enabled Web testnet directories and the primary selection |
| `web/src/lib/registry.ts` | Ref reads dispatched by `refShapeForVersion()` |
| `web/src/lib/gitstore.ts` | Pack loading dispatched by ref commitment presence |
| `cli/internal/remote/byos.go` | CLI BYOS path (v4) |
| `cli/internal/remote/helper.go` | CLI legacy IPFS path (v3) |
| `cli/cmd/git-remote-igit/main.go` | CLI version probe + dispatch |
| `contracts/evm-v5-cypheros/` | Independent v5 contracts, CLI and Web experiment |

## Migration History

| Transition | What changed | Data migrated? |
|-----------|--------------|----------------|
| v1 → v3 (2026-08) | CosmWasm → EVM (fresh suite, no import) | No (fresh-empty cutover) |
| v3 → v4 (2026-10) | IPFS packUris → manifest commitment | No (fresh suite, no import) |

Suite v5 acceptance is tracked in the [experiment record](suite-v5-cypheros.md).
Any migration from an existing suite requires its own scope and evidence.
