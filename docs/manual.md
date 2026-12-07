# igit Manual — Complete User and Developer Guide

Status: manual home. Applies to the current `dev` line. Last updated: 2026-12-07.

This manual is the single, self-contained walkthrough of Next Injective Git
(igit): a Git hosting stack whose control plane is a non-upgradeable Injective
EVM contract suite and whose data plane is version-dispatched pack storage.

It is written for **two audiences at once**:

- **Users** who want to install the CLI, create a repository, push and clone
  code, browse repositories in the web application, and understand what each
  screen shows.
- **Developers and operators** who need the on-chain contract model, the
  storage commitment protocol, the credential rules, the local build and test
  loop, and the exact evidence boundaries of the project.

Each chapter can be read independently. The walkthroughs cover the standard
v3/v4 clients and the v1 archive. The [Suite v5 experiment](suite-v5-cypheros.md)
has its own acceptance and reproduction notes.

## How this manual is organized

| # | Chapter | Audience | What it gives you |
|---|---|---|---|
| 00 | [Manual home](manual.md) | both | Scope, version map, reading paths, prerequisites |
| 01 | [Getting started](manual-getting-started.md) | user | Install, configure, first repository, first push |
| 02 | [CLI command reference](manual-cli-reference.md) | user, operator | Every `igit` command with exact grammar |
| 03 | [Web application guide](manual-web-guide.md) | user | Every screen, wallet flow, search, monitors |
| 04 | [Suite v4 (BYOS) walkthrough](manual-suite-v4.md) | user, developer | The BYOS path end to end, with worked examples |
| 05 | [Suite v3 (IPFS) walkthrough](manual-suite-v2-v3.md) | user, developer | The legacy IPFS path end to end |
| 06 | [CosmWasm v1 archive walkthrough](manual-cosmwasm-v1-archive.md) | user, developer | Read-only historical repositories |
| 07 | [On-chain contracts and protocol](manual-protocol-contracts.md) | developer | Suite model, ref shapes, verification chain |
| 08 | [BYOS storage and credentials](manual-byos-storage.md) | developer, operator | Storage profiles, manifest, credential rules |
| 09 | [Developer guide](manual-developer-guide.md) | developer | Repositories, build, test, CI, contribution |
| 10 | [Troubleshooting and FAQ](manual-troubleshooting.md) | both | Symptom → cause → fix |

## The three generations you will meet

The standard clients serve the following paths. Each version has its own
on-chain ref format and storage path.

| Generation | On-chain protocol | Pack storage | Read/write | Chapter |
|---|---|---|---|---|
| **Suite v4** | `suiteVersion() == 4` — manifest commitment (`manifestDigest` + `manifestSize` + `bootstrapLocator` + `revision`) | **BYOS**: your own Amazon S3 or Cloudflare R2 bucket | Read **and write** | [04](manual-suite-v4.md) |
| **Suite v3** | `suiteVersion() == 3` — `commitSha` + `packUris(string[])` | **IPFS**: `ipfs://CID` through gateways | Read **and write** | [05](manual-suite-v2-v3.md) |
| **CosmWasm v1** | CosmWasm contract state (separate chain path) | Historic IPFS | **Read-only** archive | [06](manual-cosmwasm-v1-archive.md) |

Suite v3 (IPFS) and Suite v4 (BYOS) both run on Injective EVM. Clients read
the protocol version from the on-chain `SuiteDirectory.suiteVersion()`
and use it to select the storage path. See the
[suite version compatibility matrix](suite-version-compatibility.md).

### Version selection in one line each

- **Suite v4 is the public BYOS path on Injective testnet.** It is the storage-neutral successor
  delivered on 2026-10-05. Packs are uploaded to a bucket you own, the manifest
  commitment is written on chain, and the reader verifies a full read-back.
  → [Chapter 04](manual-suite-v4.md)
- **Suite v3 uses IPFS.** Its protocol is frozen and each ref points to one
  or more `ipfs://` CIDs. → [Chapter 05](manual-suite-v2-v3.md)
- **CosmWasm v1 is archived.** It is reachable only through an explicit,
  read-only archive viewer. It is never an automatic fallback. → [Chapter 06](manual-cosmwasm-v1-archive.md)

## The worked example used throughout

All worked examples in this manual use one real testnet account, so you can
compare your own output against something concrete:

| Field | Value |
|---|---|
| Injective (bech32) address | `inj1sh4v00qgzjy25a73mqheew8q200punaglrzec5` |
| EVM address | `0x85EAC7BC081488AA77D1D82F9CB8E053DE1E4FA8` |
| Local account label | `igit-dev` |
| Example repository | `demo-showcase` |
| Network | Injective Testnet (EVM chain ID `1439`) |

The repository exists in more than one generation at the same name. That is
exactly why the web application accepts a `?suite=` parameter — it is how a
reader says *which generation's copy of this name* they mean:

- Suite v4 (BYOS):
  `https://www.igit.xyz/inj1sh4v00qgzjy25a73mqheew8q200punaglrzec5/demo-showcase?suite=4`
- Suite v3 (IPFS):
  `https://www.igit.xyz/inj1sh4v00qgzjy25a73mqheew8q200punaglrzec5/demo-showcase?suite=3`
- Archived CosmWasm v1 (read-only):
  `https://www.igit.xyz/archive/cosmwasm-v1/inj1sh4v00qgzjy25a73mqheew8q200punaglrzec5/demo-showcase`

The `?suite=` parameter is documented in full in
[Chapter 03](manual-web-guide.md#the-suite-query-parameter) and applied per
version in [Chapter 04](manual-suite-v4.md#step-6--browse-the-repository-in-the-web-application)
and [Chapter 05](manual-suite-v2-v3.md#step-6--browse-the-repository-in-the-web-application).

## Where the trust root lives

Each standard CLI, `git-remote-igit` and Web repository operation uses one
verified `SuiteDirectory`. For the supported v3/v4 paths, the client checks:

1. the RPC chain ID matches the configured profile,
2. `suiteVersion()` is a known version (3 or 4),
3. the Directory state is `active`,
4. the `configuredChainId` stored in the contract matches the live RPC,
5. every module address resolves and every module code hash matches,
6. every module is internally bound to the same Directory.

If any check fails, the client fails closed. It does not silently downgrade.
See [Chapter 07](manual-protocol-contracts.md#the-verification-chain).

The Web testnet profile lists **two** SuiteDirectory addresses, in this
order:

```text
0xf987396475d0a4c96b722e993a95d8720a6292ad   # Suite v4 (BYOS successor)
0xf8844F90887731FFd607E1f59e39a3918F6eAb35   # Suite v3 (IPFS)
```

The first enabled address is the default for new repositories. Listings can
include all enabled suites, and each repository uses its own Directory. The
CLI uses one configured Directory per profile and ships with an empty address.

## Prerequisites

| Component | Requirement | Notes |
|---|---|---|
| Operating system | Native Windows or Linux | WSL2 is **not** required on the EVM path |
| Git | Any recent Git with a `PATH`-visible remote helper | `igit` forwards unknown subcommands to `git` |
| Node.js | ≥ 24 | Only for building the documentation site |
| Go | 1.22 or newer | Only for building the CLI from source |
| Injective account | Testnet key with a small INJ balance | Gas price floor is `160000000 wei` |
| Cloud bucket | Amazon S3 or Cloudflare R2 | **Suite v4 only**; required to push on v4 |
| Kubo | Local daemon | **Suite v3 only**; required to push on v3 |

`injectived` is **not** a prerequisite for ordinary EVM operation.

## Reading paths

**If you only want to use igit today**

1. [Chapter 01 — Getting started](manual-getting-started.md)
2. [Chapter 04 — Suite v4 walkthrough](manual-suite-v4.md)
3. [Chapter 03 — Web application guide](manual-web-guide.md)
4. [Chapter 10 — Troubleshooting](manual-troubleshooting.md)

**If you maintain a repository on the older IPFS generation**

1. [Chapter 01 — Getting started](manual-getting-started.md)
2. [Chapter 05 — Suite v3 (IPFS) walkthrough](manual-suite-v2-v3.md)
3. [Chapter 02 — CLI reference](manual-cli-reference.md)

**If you are integrating or auditing**

1. [Chapter 07 — Contracts and protocol](manual-protocol-contracts.md)
2. [Chapter 08 — BYOS storage and credentials](manual-byos-storage.md)
3. [Chapter 09 — Developer guide](manual-developer-guide.md)

## Status boundaries you must respect

This project publishes status with a bounded vocabulary — `PASS`, `FAIL`,
`BLOCKED`, `NOT PROVEN`, `HISTORICAL`. Those labels are used unchanged in both
languages and must not be softened. In particular:

- Suite v4 on Injective testnet, the CLI/Web version dispatch, real
  Cloudflare R2 end-to-end Git flows, and incremental packs (manifest schema
  2, [ADR 0005](adr/0005-incremental-packs-via-manifest-schema-2.md)) are
  **delivered**.
- The real AWS S3 canary, real force-push and concurrency races, Blockscout
  verification, Foundry gates (R04), successor publication evidence,
  security review, and mainnet governance approval remain **open**.
- Suite v5 passed local private Git and scoped CypherOS testnet payment checks.
  Its public Directory deployment, real private S3/R2 and release are still
  pending. See [Suite v5 acceptance](suite-v5-cypheros.md).

See [project status](project-status.md) and
[acceptance evidence](acceptance-evidence.md) for the authoritative record.

## Terminology

Check the [glossary](glossary.md) before translating or rephrasing anything.
Two rules from it are load-bearing across this whole manual:

- **Suite v3** means the legacy IPFS/Kubo path. **Suite v4** means the BYOS
  successor, whose production providers are **Amazon S3 and Cloudflare R2 only**.
- The six mainland-China S3-compatible providers tracked in the
  [BYOS provider roadmap](roadmap-byos-providers.md) are **roadmap candidates
  only**. They are not supported and not integrated, and their endpoints must
  not appear in any configuration example or production guidance.
