# AI-Assisted Swift Development

## Effective Prompting for Swift

### Context to Always Provide
```markdown
## Project Context
- Swift 6.0, macOS 15+
- SwiftUI (not UIKit/AppKit unless bridging)
- Use @Observable (not ObservableObject)
- Use async/await (not DispatchQueue/completion handlers)
- Use structured concurrency (actors, task groups)
```

### Common AI Mistakes to Watch For
1. **Outdated patterns**: `@ObservableObject` → should be `@Observable`
2. **Old concurrency**: `DispatchQueue.main.async` → should be `@MainActor` or `Task { @MainActor in }`
3. **Hardcoded fonts**: Should use dynamic type
4. **Missing error handling**: Swift 6 is stricter about throws/try
5. **Sendable violations**: Swift 6 concurrency checking is strict

### Prompt Template for New Features
```
Implement [feature] for a macOS app.

Requirements:
- Swift 6, macOS 15+, SwiftUI
- Use @Observable for state
- Use async/await for async work
- Follow Apple HIG for Mac

Context:
[paste relevant existing code]
```

## Feedback Loop Setup

The key to good AI-assisted Swift development is a tight feedback loop:

```
Write code → Build → See errors → Fix → Iterate
```

### With Claude Code
1. Claude writes code
2. Run `swift build` to check compilation
3. Claude sees errors, fixes them
4. Repeat until clean build
5. Run `swift test` for validation

### With Cursor
1. Write code with AI completion
2. SweetPad shows errors inline
3. Ask Cursor to fix specific errors
4. Hot reload with InjectionNext to see changes

## CLAUDE.md for Swift Projects

Create this at project root:

```markdown
# Project: MyApp

## Tech Stack
- Swift 6.0
- SwiftUI (macOS 15+)
- SwiftData for persistence
- No third-party dependencies unless necessary

## Conventions
- Use @Observable for all view models
- Use async/await for all async work
- Use actors for shared mutable state
- Prefer value types (structs) over classes
- Use Swift Testing framework (not XCTest) for new tests

## Architecture
- MVVM with @Observable ViewModels
- Repository pattern for data access
- Dependency injection via environment

## File Organization
- Sources/App/ - App entry, scenes
- Sources/Features/ - Feature modules
- Sources/Shared/ - Reusable components
- Sources/Models/ - Data models

## Build Commands
- `swift build` - debug build
- `swift build -c release` - release build
- `swift test` - run tests
- `swift bundler build` - create .app bundle
- `swift bundler run` - build and launch
```

## Debugging AI Output

### Compilation Check
```bash
swift build 2>&1 | head -50
```

### Type Check Only (Faster)
```bash
swift build --target MyApp 2>&1 | grep -E "error:|warning:"
```

### Find Concurrency Issues
```bash
swift build 2>&1 | grep -i "sendable\|actor\|concurrency"
```

## Example Workflows

### "Add a settings window"
```
Add a Settings window to this macOS app that:
1. Opens with Cmd+, keyboard shortcut
2. Has tabs for General, Appearance, Advanced
3. Persists settings with @AppStorage
4. Uses standard macOS Settings scene

Current App.swift:
[paste code]
```

### "Create a data model"
```
Create a SwiftData model for [entity] with:
- Properties: [list them]
- Relationships: [if any]
- Use @Model macro
- Include Codable conformance for export
```

### "Fix this error"
```
Getting this Swift 6 error:
[paste error]

In this code:
[paste code]

Fix it while maintaining the intended behavior.
```

## Quality Checklist

Before accepting AI-generated Swift code:

- [ ] Uses @Observable (not ObservableObject)
- [ ] Uses async/await (not completion handlers)
- [ ] No force unwraps (!) unless truly safe
- [ ] Error handling with do/catch or throws
- [ ] Sendable conformance where needed
- [ ] No hardcoded strings (use localization)
- [ ] Accessibility labels on interactive elements
- [ ] Works on macOS (not iOS-specific APIs)
