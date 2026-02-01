# Reference: Peekaboo Mac Automation

Production-grade Mac automation library from [steipete/Peekaboo](https://github.com/steipete/Peekaboo).

## What It Does

- **Screen capture**: Pixel-accurate captures (windows, screens, menu bar) with Retina 2x
- **GUI automation**: Click, type, scroll, hotkey, drag, swipe
- **AI analysis**: Multi-provider vision (GPT-5.1, Claude 4, Grok 4, Gemini 2.5, Ollama)
- **Menu discovery**: Structured JSON of app menus without clicking
- **Natural language agent**: Chain tools via plain English
- **MCP server**: Works with Claude Desktop and Cursor

## Installation

**GitHub**: https://github.com/steipete/Peekaboo

```bash
# Install via Homebrew (recommended)
brew install steipete/tap/peekaboo

# Or clone from source
git clone https://github.com/steipete/Peekaboo.git
cd Peekaboo
git submodule update --init --recursive
```

## Using as SwiftPM Dependency

```swift
// Package.swift
dependencies: [
    .package(url: "https://github.com/steipete/Peekaboo.git", branch: "main"),
],
targets: [
    .executableTarget(
        name: "MyApp",
        dependencies: [
            .product(name: "PeekabooAutomationKit", package: "Peekaboo"),
            // Or for full agent runtime:
            .product(name: "PeekabooCore", package: "Peekaboo"),
        ]),
]
```

## Core Packages

| Package | Purpose |
|---------|---------|
| `PeekabooAutomationKit` | Core automation (AX, screen capture, clicks) |
| `PeekabooCore` | Full stack (automation + agent + bridge) |
| `PeekabooAgentRuntime` | Natural language agent tools |
| `PeekabooBridge` | IPC for iOS/Mac communication |
| `PeekabooFoundation` | Shared utilities |
| `PeekabooProtocols` | Protocol definitions |
| `PeekabooVisualizer` | UI feedback overlays |

## Dependencies (Submodules)

- `AXorcist/` - Accessibility automation
- `Commander/` - CLI parsing
- `Tachikoma/` - AI providers, MCP server
- `TauTUI/` - Terminal UI
- `Swiftdansi/` - ANSI terminal formatting

## CLI Usage (After Install)

```bash
# Install via Homebrew
brew install steipete/tap/peekaboo

# Screen capture
peekaboo image --mode screen --retina --path ~/Desktop/screen.png

# Click by label
peekaboo see --app Safari --json-output | jq -r '.data.snapshot_id' | read SNAPSHOT
peekaboo click --on "Reload this page" --snapshot "$SNAPSHOT"

# Natural language automation
peekaboo "Open Notes and create a TODO list with three items"

# List windows
peekaboo list windows

# Check permissions
peekaboo permissions status
```

## MCP Server

```bash
# Run as MCP server
npx -y @steipete/peekaboo

# Claude Desktop config (~/.config/claude/claude_desktop_config.json):
{
  "mcpServers": {
    "peekaboo": {
      "command": "npx",
      "args": ["-y", "@steipete/peekaboo"],
      "env": {
        "PEEKABOO_AI_PROVIDERS": "anthropic/claude-opus-4"
      }
    }
  }
}
```

## Permissions Required

- **Screen Recording**: System Settings → Privacy → Screen Recording
- **Accessibility**: System Settings → Privacy → Accessibility

Check with: `peekaboo permissions status`
Grant with: `peekaboo permissions grant`

## Using in Swift Code

### Basic Screenshot

```swift
import PeekabooAutomationKit

// Capture screen
let capture = try await ScreenCapture.captureScreen(
    screenIndex: 0,
    options: .init(retina: true)
)

// Save to file
try capture.pngData?.write(to: URL(fileURLWithPath: "screen.png"))
```

### Click Element

```swift
import PeekabooAutomationKit

// Find and click
let elements = try await AccessibilityService.shared.findElements(
    matching: "Submit",
    in: "MyApp"
)

if let button = elements.first {
    try await AccessibilityService.shared.click(element: button)
}
```

### Menu Discovery

```swift
import PeekabooAutomationKit

// Get all menus
let menus = try await MenuService.shared.listMenus(for: "Safari")

// Click menu item
try await MenuService.shared.clickMenuItem(
    path: ["File", "New Window"],
    in: "Safari"
)
```

## Build from Source

```bash
git clone https://github.com/steipete/Peekaboo.git
cd Peekaboo
git submodule update --init --recursive
pnpm install
pnpm run build:cli

# Binary at Apps/CLI/.build/debug/peekaboo
```

## Source

GitHub: https://github.com/steipete/Peekaboo
