# Suite v5 · CypherOS

更新于 2026-12-07。[提交 7b9eb29](https://github.com/Hny0305Lin/next-injective-git/commit/7b9eb29f5c8bb9139ad2f4cecf00eaf32c185405) 将独立 v5 实验加入产品仓库 `dev` 分支的 `contracts/evm-v5-cypheros/`。

| 范围 | 状态 | 证据 |
|---|---|---|
| v5 Directory、RepositoryCore 和模式 1 私有 Git | PASS（本地） | 在 Anvil 链 31337 验证了独立合约、版本、模块绑定及 revision CAS。作者用 `igit v5 publish` 发布，实验 Git helper 支持 clone/fetch，独立 Web 验证钱包读取权限。 |
| 加密 BYOS 与隐私模式 | PASS（限定于本地范围） | 模式 1 使用加密 manifest 和 pack、钱包绑定的密钥信封和短期下载链接。测试使用本地磁盘和模拟 S3/R2。模式 2 和 3 是使用链下访问目录的本地原型。 |
| CypherOS 付款 | PASS（Injective 测试网 1439，限定范围） | 两笔同额 WINJ 订单、一笔 0.002 WINJ 固定 Release 购买及一笔 0.000001 USDC 私密赞赏。固定 Release 由本地卖家工具和授权服务核销，Web 与 CLI 下载的源码归档一致。 |
| 公开 v5 部署与发布 | NOT PROVEN | 公开 v5 Directory 部署、真实私有 S3/R2、浏览器跨域访问及发布证据待完成。常规 CLI 和 Web 发布入口覆盖 [v3/v4 路径](suite-version-compatibility.md)。 |

模式 1 的仓库名、ref、提交和活动元数据公开可见。模式 2 可单独公开源码快照或
Release 介绍。模式 3 对仓库代码和元数据加密。授权服务能够看到钱包和访问关系。
撤权限制使用新密钥发布的后续版本，读取者仍可保留此前已解密的副本。

## 验收记录

- 迁入日志记录了 13 项 Node/Chromium/原生 Git 检查、2 项 v5 Foundry 检查和
  240 项 Web API 检查。12 月 7 日在 Windows 复跑当前 v5 用例时，15 项 Node
  检查及 2 项 Foundry 检查通过。新增的两项 Node 用例覆盖 pUSDC 面额和赞赏核销。
  Linux 产物迁入时已核对校验和，迁入后的 Linux 端到端复跑仍待完成。见
  [迁入摘要](https://github.com/Hny0305Lin/next-injective-git/blob/7b9eb29f5c8bb9139ad2f4cecf00eaf32c185405/contracts/evm-v5-cypheros/README.md#L71)及[原 Node 日志](https://github.com/Hny0305Lin/next-injective-git/blob/7b9eb29f5c8bb9139ad2f4cecf00eaf32c185405/contracts/evm-v5-cypheros/evidence/migrated-v5-demo.log)。
- 通过只读 RPC 核对了四笔已最终确认的成功 CypherOS 池交易，区块分别为
  152057487、152057543、152098975、152118771。见[测试网实验记录](https://github.com/Hny0305Lin/next-injective-git/blob/7b9eb29f5c8bb9139ad2f4cecf00eaf32c185405/contracts/evm-v5-cypheros/web/experiments/suite-v5/README.md#L175)。
- 公开回执可以核对池调用。订单与收款输出的绑定及交付依赖实验卖家验款和授权服务，
  合约独立验单仍待验证。

## 下一步验收

在 Injective 公开测试网激活 v5 Directory，记录部署与激活交易、对应源码与 ABI
及固定区块的模块绑定。用真实私有 S3/R2，在授权服务和 Web 各自的部署来源完成
发布、授权 Git/Web 读取、拒绝未授权访问及撤权。随后记录与评审提交绑定的 CI
和发布检查。`7b9eb29` 的产品 CI 路径过滤未覆盖 v5 实验目录。见
[CI 工作流](https://github.com/Hny0305Lin/next-injective-git/blob/7b9eb29f5c8bb9139ad2f4cecf00eaf32c185405/.github/workflows/ci.yml)与[本地复跑说明](https://github.com/Hny0305Lin/next-injective-git/blob/7b9eb29f5c8bb9139ad2f4cecf00eaf32c185405/contracts/evm-v5-cypheros/README.md#L35)。

个人主页和订阅的真实付款、自动核销、任意买家的密钥交付以及正式仓库赞赏入口
仍需独立验收。[交付路线图](delivery-roadmap.md)分别跟踪 v4 BYOS 和仓库成员资格
ZKP 里程碑。
