# Cupertino-Docs Installation

This skill requires cupertino-docs to be installed locally at `~/.cupertino/`.

## Installation Options

### Option 1: Clone to Default Location (Recommended)
```bash
git clone https://github.com/mihaelamj/cupertino-docs.git ~/.cupertino
```

### Option 2: Download Release (~320MB compressed)
Download from: https://github.com/mihaelamj/cupertino-docs/releases

Extract to `~/.cupertino/`.

### Option 3: Fresh Crawl (Requires Cupertino CLI)
```bash
# Install cupertino CLI first
cupertino fetch --type all
```

## What's Included

The cupertino-docs repository contains 234,331 documents across 287 frameworks:

| Folder | Content | Format |
|--------|---------|--------|
| `docs/` | Apple Developer Documentation (287 frameworks) | JSON |
| `swift-evolution/` | Swift Evolution Proposals | Markdown |
| `swift-org/` | Swift.org language documentation | Markdown |
| `hig/` | Human Interface Guidelines | JSON |
| `archive/` | Legacy Apple guides | HTML/JSON |
| `packages/` | Swift Package Index metadata | JSON |

## Verification

After installation, verify with:
```bash
ls ~/.cupertino/docs/swiftui/ | head -5
cat ~/.cupertino/swift-evolution/SE-0395.md | head -20
```

## MCP Integration

Cupertino also provides an MCP server for AI integrations:
```bash
# Add to .mcp.json
{
  "mcpServers": {
    "cupertino": {
      "command": "cupertino",
      "args": ["serve"]
    }
  }
}
```

## Source

GitHub: https://github.com/mihaelamj/cupertino-docs
