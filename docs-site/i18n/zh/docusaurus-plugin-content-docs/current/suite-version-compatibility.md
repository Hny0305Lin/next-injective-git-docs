# 套件版本兼容矩阵

状态：生效策略。最近更新：2026-12-07。

## 概述

igit 协议经历了多个世代。本文档是"存在哪些套件协议版本、各版本仓库内容
如何读取、CLI 与 Web 客户端支持什么"的**唯一事实源**。

## 协议版本表

| 版本 | 套件或平台 | 链上 ref 形态 | Pack 获取 | CLI 读取 | Web 读取 |
|---------|-----|-------------------|----------------|------------|------------|
| v1 | CosmWasm（已归档） | CosmWasm 合约状态 | IPFS（历史） | 归档工具（只读） | `cosmwasm-v1.ts`（归档标签页） |
| v2 | 未部署 | — | — | 不支持 | 不支持 |
| v3 | Suite v3（IPFS） | `commitSha + packUris(string[])` | IPFS 网关 | 旧路径（Kubo/网关） | `registry.ts` 旧路径 + `gitstore.ts` loadRef |
| v4 | Suite v4（BYOS） | `manifestDigest + manifestSize + bootstrapLocator + revision` | BYOS（aws-s3/cloudflare-r2） | BYOS 路径（已验证 manifest） | `registry.ts` 后继 + `gitstore.ts` loadVerifiedRef |
| v5 | [Suite v5 · CypherOS](suite-v5-cypheros.md)（实验） | 模式 1 的 ref/提交、加密 manifest 摘要和大小及 revision CAS。模式 2/3 使用链下访问目录。 | 通过独立授权服务获取加密 pack | 实验版 `igit v5 publish` 与原生 clone/fetch | 独立的钱包授权 v5 Web 实验 |
| v6+ | 未来 | 未知 | 未知 | 无专用路径 | 常规 Web 可尝试 v4 ABI |

## 规则

### R1：链上版本是权威
SuiteDirectory 合约上的 `suiteVersion()` 决定读写使用哪种协议形态。客户端
从不猜测；它们从链上读取版本并据此分派。

### R2：Suite v3 → IPFS 路径 {#r2v3-及更早--ipfs-路径}
Suite v3 把 ref 存为 `commitSha + packUris[]`，每个
packUri 是一个 `ipfs://CID`。内容经 IPFS 网关获取。该路径已冻结，不再
新增功能。

### R3：v4 → BYOS 路径
`suiteVersion == 4` 的套件把 ref 存为 manifest 承诺（摘要/大小/定位符）
加一个单调递增的 revision 用于 CAS。内容经已验证的 manifest 读取器从用户
自有云存储（AWS S3 / Cloudflare R2）获取。这是 Injective 测试网的公开 BYOS 路径。

### R4：v5+ → 尽力回退
常规 Web 可尝试对 v3/v4 支持表以外的版本使用 v4 ABI 读取，并标记为未经测试。
v5 私有合约和加密读取需要独立实验客户端与授权服务。公开 v5 测试网 Directory
仍为 NOT PROVEN。

### R5：v1（CosmWasm 归档）是独立通道
V1 仓库通过 Web 的专属归档标签页与 `archive/cosmwasm-v1` 工具访问。它们
是只读的，绝不与 EVM 套件读取混用。

### R6：同一时刻只指向一个 SuiteDirectory
每次 EVM 仓库操作使用一个已验证的 SuiteDirectory。常规 CLI 每个 profile
配置一个 Directory，内置发布 profile 的地址为空。Web 测试网 profile 先列 v4
BYOS，再列 v3 IPFS。Web 可跨多个启用的 Directory 发现和浏览仓库，新建仓库
使用首个启用的 Directory。

## 实现要点

| 模块 | 职责 |
|--------|---------------|
| `web/src/lib/suite-compat.ts` | 版本分派表、ref 形态映射、未来版本策略 |
| `web/src/lib/transport.ts` | 常规 v3/v4 模块验证及绑定中的版本 |
| `web/src/lib/profile.ts` | Web 测试网已启用的 Directory 和首选项 |
| `web/src/lib/registry.ts` | 由 `refShapeForVersion()` 分派的 ref 读取 |
| `web/src/lib/gitstore.ts` | 由 ref 承诺存在性分派的 pack 加载 |
| `cli/internal/remote/byos.go` | CLI BYOS 路径（v4） |
| `cli/internal/remote/helper.go` | CLI 旧 IPFS 路径（v3） |
| `cli/cmd/git-remote-igit/main.go` | CLI 版本探测与分派 |
| `contracts/evm-v5-cypheros/` | 独立 v5 合约、CLI 和 Web 实验 |

## 迁移历史

| 转变 | 变化了什么 | 迁移数据了吗？ |
|-----------|--------------|----------------|
| v1 → v3（2026-08） | CosmWasm → EVM（全新套件，无导入） | 否（空状态切换） |
| v3 → v4（2026-10） | IPFS packUris → manifest 承诺 | 否（全新套件，无导入） |

Suite v5 验收见[实验记录](suite-v5-cypheros.md)。从现有套件迁移需要独立
范围和证据。
