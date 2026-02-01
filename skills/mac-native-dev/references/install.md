# Environment Setup & Installation

One-time setup for Xcode-free Mac development.

## Required Tools

### 1. Xcode Command Line Tools (Required)
```bash
xcode-select --install
```
The toolchain is required, not the Xcode GUI.

### 2. Homebrew Packages
```bash
brew install xcode-build-server xcbeautify swiftformat
```

### 3. Swift Bundler
```bash
# via Homebrew (recommended)
brew tap stackotter/tap
brew install swift-bundler

# or from source: https://github.com/stackotter/swift-bundler
git clone https://github.com/stackotter/swift-bundler
cd swift-bundler && swift build -c release
cp .build/release/swift-bundler /usr/local/bin/
```

### 4. Hot Reload (Optional)
- **InjectionNext**: https://github.com/johnno1962/InjectionNext/releases
- **InjectionIII**: https://github.com/johnno1962/InjectionIII

### 5. Editor
- **Cursor** (recommended): https://cursor.sh
- VSCode + Swift extension
- Any editor with SourceKit-LSP support

**SweetPad Extension** (for Cursor/VSCode):
Install from marketplace, then: Cmd+Shift+P → "SweetPad: Generate Build Server Config"

## Validation Script

```bash
#!/bin/bash
echo "=== Mac Native Dev Environment ==="

check() {
    if command -v "$1" &>/dev/null; then
        echo "✓ $1: $(command -v "$1")"
    else
        echo "✗ $1: not found"
    fi
}

check swift
check swift-bundler
check xcode-build-server
check xcbeautify
check swiftformat
check codesign
check notarytool

echo ""
swift --version | head -1
```

## MCP Servers (AI Integration)

### Peekaboo (Screen Capture & Automation)
```bash
npx -y @steipete/peekaboo
```
GitHub: https://github.com/steipete/Peekaboo

### XcodeBuildMCP
```bash
# Install from: https://github.com/nicobrenner/XcodeBuildMCP
```

## Additional Swift/macOS Skills

For comprehensive macOS/Swift development, consider installing these additional skills:

### From steipete/agent-scripts
```bash
git clone https://github.com/steipete/agent-scripts ~/git_forks/steipete-agent-scripts
```

| Skill | Purpose |
|-------|---------|
| `instruments-profiling` | Xcode Instruments profiling guidance |
| `native-app-performance` | macOS/iOS performance optimization |
| `swift-concurrency-expert` | Swift concurrency patterns |

### From Dimillian/Skills (Recommended)
```bash
git clone https://github.com/Dimillian/Skills ~/git_forks/Dimillian-Skills
```

| Skill | Purpose |
|-------|---------|
| `swiftui-ui-patterns` | SwiftUI view patterns (28 reference files) |
| `swiftui-performance-audit` | Performance analysis |
| `swiftui-view-refactor` | Refactoring patterns |
| `swiftui-liquid-glass` | iOS 26+ Liquid Glass API |
| `ios-debugger-agent` | iOS simulator debugging via XcodeBuildMCP |
| `app-store-changelog` | Release notes from git history |
| `gh-issue-fix-flow` | GitHub issue resolution workflow |

## Quick Start

### New SwiftUI App
```bash
swift bundler create MyApp --template SwiftUI
cd MyApp
swift bundler run
```

### Using Included Scripts
Copy scripts from `scripts/` to your project:
```bash
cp -r scripts/ ~/MyApp/Scripts/
cd ~/MyApp
./Scripts/package_app.sh       # Build .app bundle
./Scripts/compile_and_run.sh   # Dev loop
./Scripts/sign-and-notarize.sh # Production signing
```

## Project Templates

Use `scripts/bootstrap/` for a minimal SwiftPM macOS app skeleton, or:

```swift
// Package.swift
// swift-tools-version: 6.0
import PackageDescription

let package = Package(
    name: "MyApp",
    platforms: [.macOS(.v15)],
    targets: [
        .executableTarget(name: "MyApp", path: "Sources")
    ]
)
```
