# GroupDocs.Parser MCP Server

**[Product page](https://products.groupdocs.com/parser/mcp/)** · [Documentation](https://docs.groupdocs.com/parser/mcp/) · [Source](https://github.com/groupdocs-parser/GroupDocs.Parser.Mcp)

Extract text, tables, images, metadata, and barcodes from PDF, Word, Excel, PowerPoint, email, and 50+
other document and image formats from Claude, Cursor, GitHub Copilot, and any other MCP agent —
**locally, your files never leave the container**.

## Quick start

```bash
docker run --rm -i \
  -v $(pwd)/documents:/data \
  groupdocs/parser-net-mcp:latest
```

## Use with Claude Desktop

```json
{
  "mcpServers": {
    "groupdocs-parser": {
      "command": "docker",
      "args": ["run", "--rm", "-i", "-v", "/path/to/documents:/data", "groupdocs/parser-net-mcp:latest"]
    }
  }
}
```

## Tools

- **extract_text** — plain text of a whole document or a single page
- **extract_tables** — tables as Markdown (renders in chat) or structured JSON
- **extract_images** — every embedded image, saved to storage
- **extract_metadata** — author, title, dates, custom properties, EXIF, XMP, IPTC as JSON
- **extract_barcodes** — decoded barcodes and QR codes with type and position
- **get_document_info** — file type, page count, and size, without changing the file
- **get_license_status** — active licensing mode, engine version, metered consumption

## Tags & environment

- Tags: `latest` + an immutable version tag per release matching NuGet (e.g. `26.12.1`).
  Platforms: `linux/amd64`, `linux/arm64`. Also on GHCR: `ghcr.io/groupdocs-parser/parser-net-mcp`.
- `GROUPDOCS_MCP_STORAGE_PATH` (default `/data`), `GROUPDOCS_MCP_OUTPUT_PATH` (optional, used by
  `extract_images`), `GROUPDOCS_LICENSE_PATH` — mount your license and point at it to leave evaluation
  mode (extraction is truncated: first 5 pages, first 1,600 characters of text per file).
- `GROUPDOCS_METERED_PUBLIC_KEY` / `GROUPDOCS_METERED_PRIVATE_KEY` — metered (pay-per-use) licensing;
  pass the private key from the environment.

Full docs, one-click installs for other clients, and licensing details:
**https://docs.groupdocs.com/parser/mcp/**
