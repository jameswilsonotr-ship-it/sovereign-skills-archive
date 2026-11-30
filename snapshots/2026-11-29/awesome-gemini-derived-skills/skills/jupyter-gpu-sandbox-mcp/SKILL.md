---
name: jupyter-gpu-sandbox-mcp
description: Execute notebooks, cells, and multimodal Python/GPU workloads headlessly across JupyterLab, Google Colab, Cloudflare, Modal, E2B, and Kaggle without browser tabs.
---
# jupyter-gpu-sandbox-mcp (Rank #6 — `datalayer/jupyter-mcp-server`)

- **Upstream Repository:** [datalayer/jupyter-mcp-server](https://github.com/datalayer/jupyter-mcp-server)
- **License:** `BSD-3-Clause`
- **Target Runtime:** `Remote Streamable HTTP + Stdio MCP`
- **Endpoint / Entry:** `https://mcp.datalayer.run/mcp (or self-hosted /mcp)`
- **Required Secret Slots:** `JUPYTER_TOKEN (or CODE_SANDBOX_PROXY_TOKEN)`

## Tools & Capabilities

- Server & Sandbox tools (`launch_sandbox`, `list_sandboxes`, `use_sandbox`, `terminate_sandbox` via `jupyter_mcp_sandboxes`)
- Notebook tools (open, create, switch, list, read, restart kernel)
- Cell & Execution tools (insert, edit, run cell/arbitrary code with multimodal plot output)
- SANDBOX_VARIANT backends: `jupyter-server`, `google-colab`, `cloudflare`, `modal`, `e2b`, `coreweave`, `kaggle`

## Wiring & Configuration

```json
{
  "mcpServers": {
    "jupyter": {
      "command": "uvx",
      "args": ["jupyter-mcp-server@latest"],
      "env": {
        "JUPYTER_URL": "http://localhost:8888",
        "JUPYTER_TOKEN": "MY_TOKEN",
        "ALLOW_IMG_OUTPUT": "true"
      }
    }
  }
}
```

## Fleet Steps

1. Use `jupyter-mcp-server >= 1.5.0` with `code-sandboxes >= 1.1.1` (note `--provider` is now `--document-provider`).
2. On Colab or Olette's VM, run headless over Streamable HTTP + `JUPYTER_TOKEN` to bypass `googlecolab/colab-mcp`'s browser-tab gate.
3. Set `ALLOW_IMG_OUTPUT=true` so multimodal plots return directly.

## Gotchas & Guardrails

- Version mismatch between `jupyter-mcp-server` and `code-sandboxes` causes `Unknown sandbox variant: jupyter`.
