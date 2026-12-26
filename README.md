<div align="center">

# BlueCode

**Context management for [OpenCode](https://github.com/anomalyco/opencode).** Compress verbose tool results, keep recent turns in view and retrieve earlier evidence when needed.

[Try locally](#try-locally) · [Architecture](docs/architecture.md) · [Evaluation](docs/guide.md) · [简体中文](README.zh-CN.md) · [![CI](https://github.com/EthyleneC2H4/Bluecode/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/EthyleneC2H4/Bluecode/actions/workflows/ci.yml)

</div>

## What fits in the context window?

Across **11 recorded fixtures**, RTK plus layered memory reduced cumulative input from **582,501 to 338,584 tokens**. The replay kept one completed turn and fetched relevant snippets on demand. No external model calls were made.

[![Input tokens in the same replay. Original 582,501, RTK 464,781, layered memory 391,029, both 338,584.](docs/assets/replay-input.svg)](packages/eval/retention-results/confirmed-query-only-1.json)

These figures measure offline context usage. Actual provider usage and task quality are evaluated separately. [Raw run](packages/eval/retention-results/confirmed-query-only-1.json) · [Retention experiment](docs/headroom-retention.md) · [Live evaluation](docs/headroom-layered-acceptance.md)

## Try locally

Use Bun 1.4.0 on Linux or macOS. From the repository root, install the locked workspace dependencies, then run the checks.

```sh
bun install --frozen-lockfile
bun run verify
bun run eval --check --skip-latency
```

For OpenCode integration, follow the [plugin configuration](docs/guide.md#run-locally). `legacy` is the default history strategy. Select `layered` explicitly to reproduce the configuration above.

## Recover an earlier observation

A long test log can leave the active context while its archived evidence remains available. Ask the plugin for a matching snippet, then expand only the relevant source.

```text
headroom_retrieve(query="src/auth.ts validation", maxTokens=2048)
```

| Component | Responsibility |
| --- | --- |
| [OpenCode adapter](packages/plugin/) | Connect tool hooks, active sessions and retrieval. |
| [RTK](packages/rtk/) | Condense a single tool result and retain a recoverable copy. |
| [headroomd](packages/headroomd/) | Manage the conversation budget and search older observations. |
| [VSecAgent](docs/vsecagent.md) | Optionally inspect requests and sanitize evidence before storage. |

The default Linux workflow checks the build and tests. Run [CI manually](https://github.com/EthyleneC2H4/Bluecode/actions/workflows/ci.yml) for macOS coverage and the full benchmark replay. The [order and refund evaluation](docs/order-after-sales-evaluation.md) separates completed offline checks from [pending online runs](packages/eval/evidence/order-after-sales/online-pending.json).

An independent learning project, unaffiliated with vivo. [Operations](docs/operations.md) · [Security](SECURITY.md) · [Contributing](CONTRIBUTING.md) · [MIT](LICENSE)
