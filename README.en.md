# Vínculo Empregatício

### Vínculo Empregatício for Claude, ChatGPT and AI agents

Looks up employment relationships associated with a company from the CNPJ. Platform-hosted, no credentials, pay per query with prepaid credit.

- 📊 **1 tool**
- 🔒 **Read-only**
- 💬 **Works with any MCP client**: Claude Desktop, Cursor, VS Code, Cline, Continue
- 🔑 **Magic-link login (no password)**

[Portuguese version](README.md) · [Full docs (PT-BR)](docs/)

---

## One-click install

### Claude (Web and Desktop)

[➕ Open in Claude and connect](https://claude.ai/new?modal=add-custom-connector#settings/customize-connectors)

Manual: [claude.ai/customize/connectors](https://claude.ai/customize/connectors?surface=cowork) → **+** → **Add custom connector** → name `Vínculo Empregatício`, URL `https://api.mcp.ai/p_vinculo_empregaticio`.

### Cursor

[➕ Install in Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=vinculo_empregaticio&config=eyJ1cmwiOiJodHRwczovL2FwaS5tY3AuYWkvcF92aW5jdWxvX2VtcHJlZ2F0aWNpbyJ9)

### VS Code (Copilot Chat)

[➕ Install in VS Code](vscode:mcp/install?name=vinculo_empregaticio&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.mcp.ai%2Fp_vinculo_empregaticio%22%7D)

### Any other MCP-over-HTTP client

```
https://api.mcp.ai/p_vinculo_empregaticio
```

---

## 1 tool

| Tool | Description |
|---|---|
| `vinculo_empregaticio_consultar` | Consulta vínculos empregatícios associados a uma empresa a partir do CNPJ. |

---

## Pricing

See [docs/precos.md](docs/precos.md) (PT-BR).

---

## License

MIT — see [LICENSE](LICENSE). The MCP server at `api.mcp.ai/p_vinculo_empregaticio` is proprietary (hosted); this repo (manifests, docs, skills) is MIT.
