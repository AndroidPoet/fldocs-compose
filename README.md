# composedocs

**composedocs** is a CLI tool that lets you search and read Jetpack Compose documentation offline — no browser needed. It bundles the full Compose docs so everything works instantly after install.

## Key Features

- Search the entire Jetpack Compose docs instantly from your terminal
- Read full documentation pages without opening a browser
- Works completely offline — docs are bundled inside the binary
- Integrates with Claude Code and other AI assistants as an MCP server
- Single binary — no runtime dependencies required

## Requirements

- macOS, Linux, or Windows

## Installation

### Homebrew
```bash
brew install AndroidPoet/tap/composedocs
```

### Download binary
Download the latest release from [GitHub Releases](https://github.com/AndroidPoet/fldocs-compose/releases).

## Usage

**Search**
```bash
composedocs search "modifier"
composedocs search "lazy column"
composedocs search "animation"
```

**Read a page**
```bash
composedocs get compose/layouts/basics
composedocs get compose/animation/customize
```

**Browse all pages**
```bash
composedocs ls
```

**Stats**
```bash
composedocs stats
```

## Claude Code Integration

Add to your Claude Code MCP settings:

```json
{
  "mcpServers": {
    "composedocs": {
      "command": "/usr/local/bin/composedocs",
      "args": ["mcp"]
    }
  }
}
```

Claude can now search and read Jetpack Compose docs directly inside your conversations.
