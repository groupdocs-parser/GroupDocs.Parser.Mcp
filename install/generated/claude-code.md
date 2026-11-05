# Claude Code

```bash
claude mcp add groupdocs-parser -- dnx GroupDocs.Parser.Mcp --yes
```

With a GroupDocs license:

```bash
claude mcp add groupdocs-parser -- the same command with -e GROUPDOCS_MCP_STORAGE_PATH=/path/to/documents -e GROUPDOCS_LICENSE_PATH=/path/to/GroupDocs.Total.lic
```

Pin a version by replacing `GroupDocs.Parser.Mcp` with `GroupDocs.Parser.Mcp@26.11.0`.
