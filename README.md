# i-know-kung-fu

Skills for AI agents. Drop these into your Claude Code skills directory and instantly know kung fu.

## Installation

```bash
# Clone to your skills directory
git clone https://github.com/ryanhunter/i-know-kung-fu ~/.claude/skills/i-know-kung-fu

# Or symlink individual skills
ln -s ~/path/to/i-know-kung-fu/skills/mac-native-dev ~/.claude/skills/mac-native-dev
```

## Skills

### mac-native-dev
Xcode-free Mac app development. Build, sign, notarize, and distribute macOS apps using Swift 6 and SwiftUI without opening Xcode.

**Triggers:** "build a mac app", "swift build", "create .app bundle", "code sign", "notarize app"

**Includes:**
- Executable script templates (package_app.sh, sign-and-notarize.sh, etc.)
- Sparkle auto-update setup
- Complete release playbook
- References to additional skills from [steipete/agent-scripts](https://github.com/steipete/agent-scripts) and [Dimillian/Skills](https://github.com/Dimillian/Skills)

### swift-apple-context
Prevent Claude from hallucinating Apple APIs. Uses [cupertino-docs](https://github.com/mihaelamj/cupertino-docs) for verified Apple Developer documentation.

**Triggers:** "SwiftUI API", "Apple documentation", "@Observable vs ObservableObject", "is this API real"

**Includes:**
- 234,331 documents across 287 Apple frameworks
- Swift Evolution proposals
- Swift concurrency mental model

### ui-testing
XCTest and XCUITest patterns for macOS SwiftUI apps.

**Triggers:** "write UI tests", "add XCUITest", "test accessibility", "automate macOS UI"

**Includes:**
- Accessibility identifier conventions
- Menu item and keyboard shortcut testing
- Canvas/coordinate-based drag testing
- Undo/redo verification patterns

## Related Projects

- [steipete/agent-scripts](https://github.com/steipete/agent-scripts) - More Swift/macOS skills
- [Dimillian/Skills](https://github.com/Dimillian/Skills) - SwiftUI patterns, iOS debugging
- [mihaelamj/cupertino-docs](https://github.com/mihaelamj/cupertino-docs) - Apple documentation database

## License

MIT
