<div align="center">

# BlueCode

**为 [OpenCode](https://github.com/anomalyco/opencode) 管理上下文。** 压缩冗长的工具输出，保留近期对话，需要时取回早先的证据。

[本地验证](#本地验证) · [架构](docs/architecture.md) · [评测细节](docs/guide.zh-CN.md) · [English](README.md) · [![CI](https://github.com/EthyleneC2H4/Bluecode/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/EthyleneC2H4/Bluecode/actions/workflows/ci.yml)

</div>

## 同一组任务能省下多少输入？

在 **11 份固定回放**中，RTK 与分层记忆组合将累计输入从 **582,501 降到 338,584 个 token**。本轮保留一个完整历史轮次，按需检索命中片段，全程没有调用外部模型。

[![相同回放的累计输入量。原始为 582501，RTK 为 464781，分层记忆为 391029，组合为 338584。](docs/assets/replay-input.svg)](packages/eval/retention-results/confirmed-query-only-1.json)

图中统计的是离线上下文输入量。真实模型调用的计费和任务质量需要单独评估。[原始记录](packages/eval/retention-results/confirmed-query-only-1.json) · [保留轮数对照](docs/headroom-retention.md) · [实机评测](docs/headroom-layered-acceptance.md)

## 本地验证

使用 Linux 或 macOS 及 Bun 1.4.0。在仓库根目录安装锁定依赖，然后检查工作区和回放基线。

```sh
bun install --frozen-lockfile
bun run verify
bun run eval --check --skip-latency
```

接入 OpenCode 时参考[插件配置](docs/guide.zh-CN.md#本地运行)。默认历史策略是 `legacy`，要复现上图配置需显式选择 `layered`。

## 找回一条较早的观察

一次测试的长日志离开活动上下文后，仍可搜索归档。先查找相关片段，再展开所需原文。

```text
headroom_retrieve(query="src/auth.ts validation", maxTokens=2048)
```

| 组件 | 分工 |
| --- | --- |
| [OpenCode 适配层](packages/plugin/) | 连接工具钩子、会话与检索。 |
| [RTK](packages/rtk/) | 压缩单次工具输出并保留可找回的副本。 |
| [headroomd](packages/headroomd/) | 管理对话预算，检索较早的观察。 |
| [VSecAgent](docs/vsecagent.md) | 可选的请求检查和归档前脱敏。 |

默认 CI 在 Linux 上检查构建和测试。[手动运行工作流](https://github.com/EthyleneC2H4/Bluecode/actions/workflows/ci.yml)可同时检验 macOS 并执行完整回放。[订单与售后评测](docs/order-after-sales-evaluation.md)区分已完成的离线验收与[待运行的在线计划](packages/eval/evidence/order-after-sales/online-pending.json)。

本项目为独立学习实现，与 vivo 无隶属关系。[操作手册](docs/operations.md) · [安全说明](SECURITY.md) · [贡献指南](CONTRIBUTING.md) · [MIT](LICENSE)
