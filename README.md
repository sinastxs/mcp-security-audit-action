# MCP Security Config Auditor — GitHub Action

Automatically audit **Model Context Protocol (MCP)** configuration files (`.cursor/mcp.json`, `claude_desktop_config.json`, `.vscode/mcp.json`, JSONC with comments & trailing commas) on every pull request — catching hardcoded API keys, unpinned `npx -y` supply-chain risks, shell-wrapped command injections, overly broad filesystem roots, unauthenticated remote HTTP endpoints, and prompt-injection patterns before they merge.

Built by **[Deallist Software Ltd.](https://deallist.ca/tools/)** and powered by the sub-50ms **[AI & EU Compliance Edge API](https://ai-compliance-edge-api.blancoligezhang.workers.dev/.well-known/openapi.json)**.

---

## Quick Start (3 Lines, Zero Config Required)

```yaml
name: MCP Security Gate

on: [pull_request]

jobs:
  mcp-audit:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Audit MCP Configuration
        uses: sinastxs/mcp-security-audit-action@v1
        with:
          config_path: ".cursor/mcp.json"
          min_score: "80"
          fail_on_critical: "true"
          # Optional for repos with >1 MCP server (Free tier audits 1 server per call):
          # api_key: ${{ secrets.DEALLIST_EDGE_API_KEY }}
```

## What It Checks (12 Deterministic Security Rules)

| Category | Checks Performed |
| :--- | :--- |
| **Secret Exposure** | Detects hardcoded Anthropic (`sk-ant-`), OpenAI (`sk-`), GitHub, AWS, Stripe, Slack, HuggingFace, Apify, Groq, Perplexity & generic secrets — including inside `bash -c` / `cmd /c` / `powershell -Command` shell wrappers |
| **Supply-Chain Pinning** | Flags unpinned `npx -y <pkg>` / `uvx <pkg>` invocations vulnerable to time-shifted rug pulls |
| **Filesystem Isolation** | Catches broad host roots (`/`, `~`, `$HOME`, `C:\`) mounted into filesystem MCP servers |
| **Remote Transport & Auth** | Flags cleartext `http://` remote MCP servers, unauthenticated remote URLs, disabled TLS verification, and missing RFC 9728 OAuth indicators |
| **Prompt Injection & Privilege** | Scans metadata/descriptions for injection/exfiltration directives, wildcard `autoApprove`, and privileged Docker flags |

## Inputs & Outputs

| Input | Required | Default | Description |
| :--- | :---: | :--- | :--- |
| `config_path` | Yes | `.cursor/mcp.json` | Path to JSON or JSONC MCP configuration file |
| `min_score` | No | `80` | Minimum 0–100 security score required to pass CI |
| `fail_on_critical` | No | `true` | Fail workflow immediately on any Critical finding |
| `api_key` | No | `""` | Optional Polar.sh Pro API key for multi-server configs ([Get Commercial Pro API Key](https://buy.polar.sh/polar_cl_BZI3fvE9ifgzwG5wrmJjRj6I3uFIqQj0brtBZ2datvE)) |
| `api_url` | No | Hosted Deallist Edge API | Optional custom Cloudflare Worker URL override |

**Outputs:** `score` (`0-100`), `grade` (`A-F`), `critical_count`, `total_findings`, plus rich Markdown tables in `GITHUB_STEP_SUMMARY` and inline workflow annotations.

---

## Companion Developer Tools (Deallist Software Ltd.)

- **Real-time IDE Linter (VS Code / Cursor / Windsurf):** Install **AgentSpec Guard** on [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=DeallistSoftwareLtd.agentspec-guard) or [Open VSX](https://open-vsx.org/extension/agentspec-guard/agentspec-guard)
- **Free Browser-Local Scanner & Sanitizer:** [deallist.ca/tools/ai-readiness-kit](https://deallist.ca/tools/ai-readiness-kit/)
- **Scheduled Remote MCP Rug-Pull Monitoring:** [`zclxsss/api-mcp-breaking-change-monitor`](https://apify.com/zclxsss/api-mcp-breaking-change-monitor) on Apify Store (`$0.01/check`, `$0` start fee)
- **Official MCP Server Registry Image:** `ghcr.io/sinastxs/zclxsss-compliance-mcp:1.0.0` ([GitHub](https://github.com/sinastxs/zclxsss-compliance-mcp))
- **Full Developer & Compliance Suite:** [deallist.ca/tools](https://deallist.ca/tools/) · Support: `support@deallist.ca`

## License

MIT © [Deallist Software Ltd.](https://deallist.ca/tools/)
