# Codex CLI (OpenAI)

```bash
codex mcp add groupdocs-parser -- dnx GroupDocs.Parser.Mcp --yes
```

Or add to `~/.codex/config.toml`:

```toml
[mcp_servers.groupdocs-parser]
command = "dnx"
args = ["GroupDocs.Parser.Mcp", "--yes"]
```

Pin a version by replacing `GroupDocs.Parser.Mcp` with `GroupDocs.Parser.Mcp@26.12.1`.
