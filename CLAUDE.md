# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This is a tool library containing CLI tools that extend Claude Code's capabilities. Each tool is self-contained and follows standardized conventions for easy installation and usage.

## Quick Start - Installing a Tool

**Always create a global command wrapper by default:**
```bash
./install-tool.sh tool-name           # Installs globally (default)
./install-tool.sh tool-name --project # Updates project CLAUDE.md only
```

This will:
1. Create a command wrapper in `bin/` directory
2. Add `bin/` to PATH if needed
3. Update appropriate CLAUDE.md file
4. Run any tool-specific setup

## Creating a New CLI Tool

When the user asks to create a new CLI tool, follow these steps:

### 1. Create Tool Directory
```bash
mkdir tool-library/new-tool-name
cd tool-library/new-tool-name
```

### 2. Create the Main Executable
**Prefer Bun/TypeScript** - compile to single binary for best performance

**Bun (TypeScript) template:**
```ts
#!/usr/bin/env bun
import { getSecret, setSecret } from "../lib/config";

type CLIArgs = {
  command?: string;
  args: string[];
  json?: boolean;
  // Add tool-specific options
};

function printHelp() {
  console.log(`Tool Name CLI (Bun)

Usage:
  tool-name list [--json]
  tool-name get <ID> [--json]
  tool-name config set api-key <key>
  tool-name config show
`);
}

function parseArgs(argv: string[]): CLIArgs {
  const out: CLIArgs = { args: [], json: false };
  // Parse implementation
  return out;
}

function getApiKey(): string | undefined {
  return getSecret({ tool: "tool_name", key: "api_key", env: ["TOOL_API_KEY"] });
}

async function main() {
  const argv = process.argv.slice(2);
  if (!argv.length || argv[0] === "--help") {
    printHelp();
    return;
  }
  
  const args = parseArgs(argv);
  // Tool logic here
}

main().catch(e => {
  console.error(`Error: ${e?.message || e}`);
  process.exit(1);
});
```

### 3. Create Build Script
```bash
# Create build.sh
cat > build.sh << 'EOF'
#!/bin/bash
set -euo pipefail
SCRIPT_DIR="$(cd "$(dirname "$0")" && pwd)"
cd "$SCRIPT_DIR"
bun build ./tool-name.ts --compile --outfile ./tool-name
EOF

chmod +x build.sh
./build.sh
```

### 4. Create Documentation

**README.md** (for humans):
```markdown
# Tool Name

Brief description of what this tool does.

## Installation
```bash
./install-tool.sh tool-name
```

## Usage
```bash
tool-name [options] arguments
```

## Examples
```bash
# Example usage
tool-name input.txt --output result.json
```

## Configuration
- Environment variables needed
- Config file locations
- API key requirements

## Output
Description and examples of output format

## Error Handling
Common errors and how to resolve them
```

**CLAUDE.md** (for AI):
```markdown
# Tool Name - AI Instructions

## When to Use This Tool
- Specific user triggers or keywords
- Types of tasks this handles
- Automatic usage scenarios

## Usage Patterns
```bash
# For automation/integration
tool-name --json
```

## Integration Notes
- Output parsing details
- Chaining with other tools
- Error handling in scripts
```

### 5. Install the Tool
```bash
# From tool-library directory
./install-tool.sh tool-name
```

This automatically:
- Creates `bin/tool-name` wrapper
- Makes it globally accessible
- Updates global CLAUDE.md
- Runs any setup.sh if present

## Standard Patterns

### Directory Structure
```
tool-library/
├── bin/                    # Command wrappers (auto-created)
├── install-tool.sh         # Universal installer
├── CLI_CREATION_GUIDE.md   # Detailed guide
├── lib/config.ts           # Central secrets helper (~/.config/tool-library/secrets.json)
├── tool-name/
│   ├── tool-name.ts       # Main Bun entry (compiled to binary)
│   ├── build.sh           # Build script (bun build)
│   ├── README.md          # Human docs
│   ├── CLAUDE.md          # AI instructions
```

### Naming Conventions
- Tool directory: `tool-name` (lowercase, hyphens)
- Main executable: Same as directory name
- Command name: Same as directory name (no suffix)

### Tool Requirements
- **Self-contained**: Minimize dependencies
- **Clear purpose**: One tool, one job
- **Error handling**: Helpful error messages
- **Output formats**: Human + JSON (`--json`)

### Installation Behavior
- **Default**: Creates global command + updates global CLAUDE.md
- **--project**: Creates global command + updates project CLAUDE.md
- **Always**: Command wrapper goes in global `bin/`

## Building and Compiling Tools

### Bun Tools (TypeScript → Binary)
All Bun-based tools can be compiled to single-file binaries:

```bash
# Build a specific tool
cd tool-name/
./build.sh  # or: bun build ./tool-name.ts --compile --outfile ./tool-name

# The compiled binary is standalone and doesn't require Bun runtime
```

### Common Commands
- **Build**: `./build.sh` in each tool directory
- **Install globally**: `./install-tool.sh tool-name`
- **Test**: Most tools support `--help` and `--json` flags
- **Config**: Tools use centralized secrets at `~/.config/tool-library/secrets.json`

## Current Tools

### Communication & Social
- **gmail**: Gmail management (OAuth) - search, read, send, organize emails
- **grok**: xAI Grok chat interface (default model grok-4) - X/Twitter research and analysis
- **typefully**: Social media post management - create/schedule tweets and threads

### Cloud & Infrastructure  
- **uploadthing**: File upload service - upload any file type with metadata
- **square**: Square payment platform - payments, customers, catalog, inventory

### Calendar & Scheduling
- **cal-com**: Cal.com scheduling - manage bookings, availability, and event types
- **gcal** / **google-calendar**: Google Calendar - list, create, delete events (OAuth)

### Maps & Location
- **google-maps**: Google Maps API - geocoding, reverse geocoding, directions, places, timezone, elevation

### Image Generation
- **gpt-image-gen**: OpenAI GPT-Image-1 generator - create images from text prompts (base64 output)

## Best Practices

1. **Always use install-tool.sh** - Don't manually create wrappers
2. **Consistent naming** - Directory, executable, and command should match
3. **Error handling** - Exit with proper codes, use stderr
4. **Documentation** - Both README.md and CLAUDE.md are required
5. **JSON output** - Support `--json` flag for automation
6. **Security** - No hardcoded credentials, use env vars

## Central Configuration

All tools use a shared configuration library at `lib/config.ts` for managing secrets:

```typescript
import { getSecret, setSecret } from "../lib/config";

// Get a secret (checks env vars first, then secrets.json)
const apiKey = getSecret({ 
  tool: "tool_name", 
  key: "api_key",
  env: ["TOOL_API_KEY", "FALLBACK_ENV_VAR"]
});

// Set a secret
setSecret({ tool: "tool_name", key: "api_key" }, "secret-value");
```

Secrets are stored in `~/.config/tool-library/secrets.json` with this structure:
```json
{
  "tool_name": {
    "api_key": "...",
    "other_config": "..."
  }
}
```

## Tool Development Workflow

**When asked to "build a CLI for X", follow the standardized workflow:**

1. **Research** the API/service documentation
2. **Plan** the implementation with core operations
3. **Review** plan against library conventions
4. **Revise** plan based on review
5. **Implement** following standard patterns (use Bun/TypeScript by default)
6. **Test** all functionality and error cases
7. **Document** with README.md and CLAUDE.md
8. **Create build.sh** script for compilation
9. **Install** using `./install-tool.sh tool-name`
10. **Verify** the command works globally
11. **Commit** with descriptive message

See `TOOL_DEVELOPMENT_WORKFLOW.md` for the complete step-by-step process.

## Templates

- `CLI_CREATION_GUIDE.md` - Quick reference and examples
- `TOOL_DEVELOPMENT_WORKFLOW.md` - Detailed development process
- `templates/python-tool/` - Python tool template
- `templates/shell-tool/` - Shell tool template