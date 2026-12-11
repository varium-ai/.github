<p align="center">
  <a href="https://github.com/varium-ai/bosapi">
    <img src="https://raw.githubusercontent.com/varium-ai/.github/main/assets/banner.png" alt="BOS API — Enterprise AI Gateway, Self-Hosted" width="100%">
  </a>
</p>

<p align="center">
  <strong>Open-source, self-hosted security &amp; quota infrastructure for enterprise AI and coding agents.</strong>
</p>

<p align="center">
  <a href="https://github.com/varium-ai/bosapi"><img src="https://img.shields.io/github/stars/varium-ai/bosapi?style=flat-square&logo=github&label=varium-ai%2Fbosapi&color=111827" alt="GitHub Stars"></a>
  <a href="https://github.com/varium-ai/bosapi/releases"><img src="https://img.shields.io/github/v/release/varium-ai/bosapi?style=flat-square&color=2563eb" alt="Latest Release"></a>
  <a href="https://pypi.org/project/bosapi/"><img src="https://img.shields.io/pypi/v/bosapi?style=flat-square&logo=pypi&logoColor=white&color=3775A9" alt="PyPI"></a>
  <a href="https://bosapi.net"><img src="https://img.shields.io/badge/website-bosapi.net-0f172a?style=flat-square" alt="Website"></a>
  <a href="https://discord.gg/jSc6Cc8r7"><img src="https://img.shields.io/badge/Discord-Join%20Community-5865F2?style=flat-square&logo=discord&logoColor=white" alt="Discord"></a>
</p>

---

### 🚀 Flagship Open-Source Projects

| Project | Stack | What It Solves |
| :--- | :--- | :--- |
| ⭐ **[`varium-ai/bosapi`](https://github.com/varium-ai/bosapi)** | `Go` · `React` · `Docker` | **Self-Hosted Enterprise AI Security Gateway** — Keep master OpenAI, Anthropic & Gemini keys and OAuth subscriptions off developer laptops. Issue scoped team keys (`bos_...`), enforce rolling budgets for **Claude Code**, **Codex** & **Cursor**, and redact leaked secrets in memory (`<50ms`, **0% token markup**). |
| 🔌 **[`varium-ai/bosapi-mcp-server`](https://github.com/varium-ai/bosapi-mcp-server)** | `MCP Server` · `Node.js` · `Docker` | **Official Model Context Protocol Server** — Offline prompt-injection & secret-redaction guardrails plus read-only gateway readiness, masked team-key rolling quotas, and security-event triage for **Claude Code**, **Claude Desktop**, **Cursor** & **Windsurf**. |
| 🛡️ **[`varium-ai/bosapi-guardrail-action`](https://github.com/varium-ai/bosapi-guardrail-action)** | `GitHub Action` · `Node.js` | **CI/CD Prompt & Secret Guardrail** — Zero-dependency offline scanner on [GitHub Marketplace](https://github.com/marketplace/actions/bos-api-prompt-secret-guardrail) to catch leaked AI keys and Base64-obfuscated prompt-injection payloads across `CLAUDE.md`, `AGENTS.md`, `.cursorrules`, and `skills/`. |

### ⚡ Deploy BOS API in 60 Seconds

```bash
git clone https://github.com/varium-ai/bosapi.git
cd bosapi/deploy
cp stack.env.example stack.env
./stack.sh up
```

### 🧰 Free Browser-Only AI Engineering Tools (No Sign-Up)

- **[Prompt Security & Secret Leak Scanner](https://bosapi.net/tools/prompt-security-scanner/)** — Offline client-side inspection for prompt injection & credentials
- **[LLM Gateway & Token TCO Calculator](https://bosapi.net/tools/llm-cost-calculator/)** — Compare zero-markup self-hosting vs. per-token SaaS proxy fees
- **[Multi-Protocol cURL & SDK Request Builder](https://bosapi.net/tools/request-builder/)** — Generate ready-to-run OpenAI Chat/Responses, Anthropic Messages & Gemini commands
