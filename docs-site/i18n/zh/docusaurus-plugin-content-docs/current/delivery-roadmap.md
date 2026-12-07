# 交付路线图

更新于 2026-12-07。此处提供当前里程碑摘要，完整的依赖图、各阶段退出条件与历史记录见
[英文路线图](/docs/delivery-roadmap)。

| 里程碑 | 状态 | 退出条件或后续工作 |
|---|---|---|
| P0 原生环境与 CI 基线 | HISTORICAL | 保留与提交绑定的历史证据，按当前源码独立复核。 |
| P1 v3 测试网产品验收 | NOT PROVEN | 如继续推进旧版发布，补齐其独立证据。 |
| P2 原生 Windows/Linux 产品验收 | NOT PROVEN | 从发布产物完成 AWS S3 和 R2 的 Git 流程，全程无需 Kubo、WSL2 或 `injectived`。 |
| P3 S01–S02 manifest 和已验证的 packstore | PASS（2026-09-13） | 已记录跨语言向量、流式读写与验证检查。见 [BYOS 规格](storage-byos.md)。 |
| P4 S03–S06 AWS/R2 与后继套件 | 测试网范围已交付 | v4 已激活，真实 R2 Git/Web 验收通过。真实 AWS S3 canary、真实并发、Blockscout、Foundry 发布门禁、公开发布证据与安全审查仍未完成。 |
| P5 S07 有条件的历史导入 | NOT PROVEN | 仅在选定导入范围后执行，记录原始字节映射、Git 对象可达性和回滚证据。 |
| Suite v5 私有 Git 与 CypherOS | PASS（本地私有 Git、限定范围的真实测试网付款） | 激活公开测试网 Directory，用真实私有 S3/R2 验证发布、授权读、拒绝未授权访问与撤权，并补齐 CI 和发布证据。 |
| Z0 仓库成员资格证明实验 | NOT PROVEN | 需要独立验证仓库成员资格证明与验证器。 |
| M0 首个主网后继 | NOT PROVEN | 主网首期为使用自有 AWS S3 或 R2 的存储中立后继，需要 P2/P4、适用的导入证据、最终性、治理、安全审查和审批。 |

S08 增量 pack 已在 v4 和真实 R2 上复验，使用 manifest schema 2。CLI 内置发布
profile 的 Directory 地址为空，Web 测试网 profile 列出 v4 BYOS 和 v3 IPFS。见
[交付待办](backlog.md)、[ADR 0005](adr/0005-incremental-packs-via-manifest-schema-2.md)
和[套件版本兼容矩阵](suite-version-compatibility.md)。

Suite v5 的真实测试网付款覆盖固定 Release 和私密赞赏。公开 v5 部署与真实私有云
链路仍待验收。见 [Suite v5 验收范围](suite-v5-cypheros.md)与[验收证据](acceptance-evidence.md)。
