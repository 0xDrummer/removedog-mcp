# RemoveDog Image Metadata — Remote MCP Server

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-0xdrummer-removedog-mcp-57cb590b/badge.svg)](https://www.tensorblock.co/mcp/servers/github-0xdrummer-removedog-mcp-57cb590b)

Public client-configuration and documentation repository for RemoveDog's zero-authentication **Streamable HTTP** remote Model Context Protocol (MCP) server, which strips embedded image metadata and lists detected field names from AI assistants.

- **Remote MCP Endpoint**: `https://remove.dog/mcp` (No account, OAuth setup, or API key required)
- **Human Setup Guide**: [RemoveDog MCP Install](https://remove.dog/mcp/install)
- **Zero-Upload Browser-Local Inspector**: [RemoveDog Metadata Inspector](https://remove.dog/tools/metadata-inspector)
- **Standalone Open-Source Inspector Library (TypeScript / CLI)**: [0xDrummer/metadata-inspector](https://github.com/0xDrummer/metadata-inspector)

## Quick Connect

### Codex CLI
```bash
codex mcp add removedog --url https://remove.dog/mcp
```

### Claude Code CLI
```bash
claude mcp add --transport http --scope user removedog https://remove.dog/mcp
```

### Cursor (`.cursor/mcp.json`)
```json
{
  "mcpServers": {
    "removedog": {
      "url": "https://remove.dog/mcp"
    }
  }
}
```

### VS Code (`.vscode/mcp.json`)
```json
{
  "servers": {
    "removedog": {
      "type": "http",
      "url": "https://remove.dog/mcp"
    }
  }
}
```

### Other Streamable HTTP MCP Clients
Point your MCP client at:
```text
https://remove.dog/mcp
```

## Exposed Tools

1. **`prepare_image_cleanup`** — Reserves a signed HTTP `PUT` upload for one local JPEG, PNG, WebP, AVIF, HEIC, or HEIF file (up to 30 MiB) with the user's permission and returns a private job token. RemoveDog never fetches external image URLs.
2. **`start_image_cleanup`** — Queues metadata removal after the client uploads the raw file bytes via `PUT`. Does not modify the original file on the user's device.
3. **`get_image_cleanup`** — Polls job status (wait at least 5 seconds while queued or processing) and returns a short-lived download link for the cleaned preview (up to 250,000 pixels) and, when `includeMetadata: true` is passed, detected metadata field names before and after cleanup (capped at 80 entries).

## Privacy & Scope Boundaries

- **Metadata stripping only:** Strips embedded metadata (`metadataMode: "strip"`) without adding simulated EXIF, applying pixel enhancement, or modifying local original files.
- **Field names only:** When `includeMetadata: true` is requested, reports detected group and tag names only—never exposes raw metadata values.
- **Per-job credentials:** Each job uses a separate unguessable token (`jobToken`); browser cookies and signed-in accounts are never consulted.
- **Retention & cleanup:** The server attempts immediate deletion of uploaded originals on completion (with automated cleanup sweeps retrying failures); temporary preview results expire after 30 minutes.
- **Browser-local alternative:** To inspect EXIF, GPS, XMP, PNG text chunks, WebP metadata, or C2PA container markers directly in your browser without uploading files, use [RemoveDog Metadata Inspector](https://remove.dog/tools/metadata-inspector) for **JPEG, PNG, and WebP** files (HEIC and AVIF are unsupported locally in the web inspector and return a `partial` result; container visibility only—no C2PA cryptographic signature validation, AI probability scoring, or invisible-watermark detection).

## Operator & Support

Maintained by **Vitamin Creative Lab Limited** ([remove.dog](https://remove.dog/) · `support@remove.dog`).

## License

MIT © 2026 [Vitamin Creative Lab Limited](https://remove.dog)
