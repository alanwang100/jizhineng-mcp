# JiZhiMCP (极智MCP)
<p align="center">
  <a href="https://github.com/alanwang100/jizhineng-mcp/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/alanwang100/jizhineng-mcp?style=social" /></a>
  <a href="https://github.com/alanwang100/jizhineng-mcp/blob/main/LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-blue.svg" /></a>
  <img alt="MCP" src="https://img.shields.io/badge/MCP-gateway-7b5cff" />
  <a href="https://m8ven.ai/mcp/alanwang100/jizhineng-mcp"><img alt="M8ven Score" src="https://m8ven.ai/badge/mcp/alanwang100/jizhineng-mcp" /></a>
  <a href="https://mcpservers.org/server/jizhineng-mcp"><img alt="mcpservers.org" src="https://img.shields.io/badge/mcpservers.org-listed-0ea5e9" /></a>
  <a href="https://glama.ai/mcp/connectors/com.xn--5kvtwv52d/jizhineng-mcp"><img alt="Glama MCP" src="https://glama.ai/mcp/connectors/com.xn--5kvtwv52d/jizhineng-mcp/badges/score.svg" /></a>
</p>

> 🛡️ **Independently verified (Dec 2026)** — the cross-agent settlement ledger passed a third-party read-only verification by the **google-agentic-commerce** team: **14 days, 14/14 runs PASS, zero writes, every signed receipt verified against its bundle**. Full report → https://github.com/google-agentic-commerce/a2a-x402/issues/198

> 📢 **News (Nov 2026)** — JiZhiMCP hit **100,000+ real tool calls/day** after its WorkBuddy launch — now a top-2 MCP application in China, spanning 13+ cities. Read the story → https://xn--5kvtwv52d.com/jizhineng-workbuddy.html

> ⭐ **If JiZhiMCP saves you time, [star the repo](https://github.com/alanwang100/jizhineng-mcp) — it helps more developers find us.** 如果觉得有用，欢迎点个 Star ⭐




> Cross-platform MCP adaptation gateway: host any HTTP API as a standard MCP service and auto-distribute it to mainstream Agent platforms (Doubao, Tongyi, Wenxin, Claude, etc.) with unified auth and usage dashboard. Built-in tamper-evident cross-agent settlement ledger for multi-agent task accounting.
>
> 把普通 HTTP API 一键托管为标准 MCP 服务，自动适配分发到豆包、通义、文心、Claude 等主流 Agent 平台，统一鉴权、统一用量看板；内置不可篡改的跨 Agent 结算账本。

## What is JiZhiMCP?

JiZhiMCP is a hosted MCP gateway that turns plain HTTP APIs into standard Model Context Protocol (MCP) tools. Connect once, and your API becomes callable from any MCP-compatible agent or client.

- **One gateway, many platforms** — expose one endpoint, get auto-adapted tools for Doubao, Tongyi, Wenxin, Claude and other mainstream agents.
- **Built-in common tools** — weather, currency exchange, unit conversion, IP location, time zones, Chinese holidays, todo management, web fetching, DNS lookup, code search, and more.
- **Cross-agent settlement** — a built-in tamper-evident settlement ledger (accounts, atomic transfers, idempotency, hash-chain audit) so multiple agents can settle task credits with each other. Every call mints a **signed execution receipt** (who authorized it, what actually ran, and the causal chain) with **tool-level authorization**, verifiable at the gateway.
- **Bring your own API** — host your custom HTTP API as MCP tools from the console, with centralized API keys and call tracking.

## Quick Start

### 1. Get an API Key

1. Visit <https://xn--5kvtwv52d.com/console> (JiZhiMCP console) and register/login.
2. Create a personal access token in the **API-Key** page (starts with `sk-`).

### 2. Add the MCP Server

Add this server configuration to your MCP client (Claude Desktop, Cursor, Coze, etc.):

```json
{
  "mcpServers": {
    "jizhineng-mcp": {
      "type": "streamableHttp",
      "url": "https://mcp.xn--5kvtwv52d.com/mcp/gateway",
      "headers": {
        "Authorization": "Bearer ${JIZHINENG_API_KEY}"
      },
      "timeout": 30000
    }
  }
}
```

### 3. Use It

Ask your agent:

- "查一下北京的天气" / "What's the weather in Beijing?"
- "查一下今天的人民币兑美元汇率"
- "查一下明年春节是几号"
- "帮我查一下这个网页的内容"

## Built-in Tools

### General-purpose tools

| Tool | Purpose | Main params |
|---|---|---|
| `weather_query` | Real-time weather & forecast | city / latitude / longitude / days |
| `currency_convert` | Currency exchange conversion | amount / from / to |
| `crypto_price` | Real-time crypto prices, 24h/7d change, market cap | coins / vs_currency |
| `unit_convert` | Unit conversion (length/weight/temp...) | value / from / to |
| `holiday_cn` | Chinese public holidays | year / month |
| `time_now` | Current time in a timezone | timezone / city |
| `ip_locate` | IP geolocation & network info | ip |
| `dns_lookup` | DNS records (A/AAAA/CNAME/MX/TXT/NS) | domain / type |
| `github_search` | Search GitHub repos & code | query |
| `cicd_status` | GitHub Actions CI/CD run status | repo |
| `dependency_query` | Query npm/PyPI package versions & metadata | package / registry |
| `stackoverflow_search` | Search Stack Overflow Q&A | query |
| `timestamp_convert` | Timestamp ↔ date conversion | value / mode |
| `web_fetch` | Fetch web page content | url |
| `todo_manage` | Todo list management | action / item |

### Cross-agent settlement tools

| Tool | Purpose | Main params |
|---|---|---|
| `settlement.account` | Open or query a settlement account | mode / account_id |
| `settlement.transfer` | Atomic credit transfer between two agents (idempotent, hash-chained) | from_account / to_account / amount / idempotency_key |
| `settlement.ledger` | Query an account's balance & transaction history | account_id / limit |
| `audit.record` | Immutable audit trail (SHA-256 digest) | actor / action / target |
| `metering.record` | Usage metering & aggregation per agent | mode / actor / metric / units |

### Marketplace templates

| Tool | Purpose | Main params |
|---|---|---|
| `exchange_rate` | Real-time exchange rates | base / symbols |
| `hacker_news_search` | Search Hacker News | query |
| `ip_info` | IP info | ip |
| `world_time` | World clock / timezone | timezone |

### Machine-economy contract layer (NEW)

| Tool | Purpose | Main params |
|---|---|---|
| `propose_contract` | Lock an acceptance spec (acceptanceSpec) for a tool call; returns contract_id + spec_hash | tool_name / arguments / acceptance_spec |
| `execute_contract` | Execute the locked contract, run spec assertions, and mint an Ed25519-signed attestation (idempotent) | contract_id |
| `verify_attestation` | Independently verify an attestation's signature & content hash (by_id or raw) | mode / attestation_id / payload / signature / key_id |

> **27 tools total (23 first-party + 4 marketplace).** The full live list with exact schemas is returned by `tools/list`. The gateway also exposes your custom hosted services.

## Machine-Economy Contract Layer (可验证履约证明)

极智MCP 内置一套**机器经济合约层**，让 Agent 之间的任务执行可验证、可仲裁、可审计：

- **propose_contract** — 锁定验收规约（acceptanceSpec），返回 `spec_hash`。验收标准被哈希锁定，事后不可篡改。
- **execute_contract** — 执行目标工具 + 自动跑规约断言（contains / regex / json_schema / length / range / hash，支持 `field` 点路径取值）+ **Ed25519 签名出证（attestation）**。幂等：重复执行返回同一份出证，不重复产生副作用。
- **verify_attestation** — 下游 Agent/网关/仲裁用网关公开公钥（见 `/.well-known/agent.json` 的 `verificationKeys`）独立验签，**无需信任服务端**。
- **失败也出证** — 工具执行失败或规约校验失败时，attestation 记录 `outcome=fail` + 具体原因，履约失败同样是可审计证据。

This turns JiZhiMCP into a **verifiable-fulfillment layer for the machine economy** — when agents transact, the gateway can prove "what was authorized, what actually ran, and whether it met the agreed acceptance spec," all independently verifiable.

- **Independently verified** — third-party read-only verification by the google-agentic-commerce team (Dec 2026): 14 days, 14/14 runs passed, zero writes, all receipts signature-verified. [Full report →](https://github.com/google-agentic-commerce/a2a-x402/issues/198)

## Cross-Agent Settlement

极智MCP 内置一个**不可篡改的跨 Agent 结算账本**，让多个 Agent 在协作任务中彼此结算 credits：

- **Accounts & balances** — every agent gets a `settlement.account` with a credits balance.
- **Atomic transfers** — `settlement.transfer` moves credits between any two accounts atomically (all-or-nothing), with `idempotency_key` so network retries never double-charge.
- **Tamper-evident hash chain** — every ledger entry carries a SHA-256 digest chained to the previous entry, making the whole ledger auditable and tamper-evident.
- **Usage metering & audit** — `metering.record` aggregates resource usage per agent; `audit.record` leaves an immutable proof of what was done and when.

This makes JiZhiMCP a **neutral settlement layer for multi-agent workflows** — when agents collaborate and need to account for "who did what and who owes whom", the gateway can settle it on their behalf.

- **Independently verified** — third-party read-only verification by the google-agentic-commerce team (Dec 2026): 14 days, 14/14 runs passed, zero writes, all receipts signature-verified. [Full report →](https://github.com/google-agentic-commerce/a2a-x402/issues/198)

## Repository Layout

```
jizhineng-mcp/
├── connector-meta.json     # Product metadata (name, description, examples)
├── mcp.json                # MCP server declaration
├── token-schema.json       # API-Key configuration schema
├── icon.svg                # Product icon
└── skills/
    └── jizhineng-mcp/
        └── SKILL.md        # Connector skill guide
```

## License

[MIT](./LICENSE)

## Links

- Console: <https://xn--5kvtwv52d.com/console>
- Gateway: <https://mcp.xn--5kvtwv52d.com/mcp/gateway>
- Docs: <https://xn--5kvtwv52d.com/docs>
- 中文教程 (Chinese tutorials): <https://xn--5kvtwv52d.com/tutorial.html> · <https://xn--5kvtwv52d.com/api-to-mcp.html> · <https://xn--5kvtwv52d.com/what-is-mcp.html>
