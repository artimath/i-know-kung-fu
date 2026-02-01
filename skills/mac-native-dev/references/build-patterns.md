# Reference: Clawdis Build System

Production example of Xcode-free macOS development from [steipete/clawdis](https://github.com/steipete/clawdis).

## Architecture

```
apps/
├── ios/                    # XcodeGen → .xcodeproj
│   ├── project.yml         # XcodeGen config (checked in)
│   ├── Sources/
│   └── fastlane/
├── macos/                  # Pure SwiftPM
│   ├── Package.swift
│   └── Sources/
└── shared/
    └── ClawdisKit/         # Cross-platform SwiftPM package
        └── Package.swift   # platforms: [.iOS(.v17), .macOS(.v15)]
```

## macOS Build Flow (No Xcode GUI)

```bash
# 1. Build
swift build -c release --product MyApp --build-path .build

# 2. Package (creates .app bundle)
scripts/package-mac-app.sh    # → dist/MyApp.app

# 3. Sign
scripts/codesign-mac-app.sh dist/MyApp.app

# 4. Notarize
scripts/notarize-mac-artifact.sh dist/MyApp.zip
```

## Key Scripts

### package-mac-app.sh Pattern

```bash
#!/usr/bin/env bash
set -euo pipefail

APP_ROOT="dist/MyApp.app"
BUILD_PATH=".build"
PRODUCT="MyApp"

# Build
swift build -c release --product "$PRODUCT" --build-path "$BUILD_PATH"

# Create bundle structure
rm -rf "$APP_ROOT"
mkdir -p "$APP_ROOT/Contents/MacOS"
mkdir -p "$APP_ROOT/Contents/Resources"
mkdir -p "$APP_ROOT/Contents/Frameworks"

# Copy binary (strip ad-hoc signature first)
cp "$BUILD_PATH/release/$PRODUCT" "$APP_ROOT/Contents/MacOS/$PRODUCT"
chmod +x "$APP_ROOT/Contents/MacOS/$PRODUCT"
/usr/bin/codesign --remove-signature "$APP_ROOT/Contents/MacOS/$PRODUCT" 2>/dev/null || true

# Generate Info.plist
cat > "$APP_ROOT/Contents/Info.plist" <<PLIST
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>CFBundleIdentifier</key>
    <string>com.example.myapp</string>
    <key>CFBundleShortVersionString</key>
    <string>1.0.0</string>
    <key>CFBundleVersion</key>
    <string>1</string>
    <key>CFBundleName</key>
    <string>MyApp</string>
    <key>CFBundleExecutable</key>
    <string>MyApp</string>
    <key>CFBundleIconFile</key>
    <string>AppIcon</string>
    <key>CFBundlePackageType</key>
    <string>APPL</string>
    <key>LSMinimumSystemVersion</key>
    <string>14.0</string>
    <key>NSHighResolutionCapable</key>
    <true/>
</dict>
</plist>
PLIST

# Embed frameworks (e.g., Sparkle)
SPARKLE="$BUILD_PATH/release/Sparkle.framework"
if [ -d "$SPARKLE" ]; then
  cp -R "$SPARKLE" "$APP_ROOT/Contents/Frameworks/"
  install_name_tool -add_rpath "@executable_path/../Frameworks" "$APP_ROOT/Contents/MacOS/$PRODUCT"
fi

# Copy resources
cp Resources/AppIcon.icns "$APP_ROOT/Contents/Resources/" 2>/dev/null || true

echo "✅ Bundle ready at $APP_ROOT"
```

### codesign-mac-app.sh Pattern

```bash
#!/usr/bin/env bash
set -euo pipefail

APP_BUNDLE="${1:-dist/MyApp.app}"

# Auto-select signing identity
select_identity() {
  # Prefer Developer ID Application
  security find-identity -p codesigning -v 2>/dev/null \
    | awk -F'"' '/Developer ID Application/ { print $2; exit }'
}

IDENTITY="${SIGN_IDENTITY:-$(select_identity)}"
if [ -z "$IDENTITY" ]; then
  echo "ERROR: No signing identity found" >&2
  exit 1
fi

echo "Using: $IDENTITY"

# Entitlements
cat > /tmp/entitlements.plist <<'PLIST'
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>com.apple.security.app-sandbox</key>
    <false/>
</dict>
</plist>
PLIST

# Clear extended attributes
xattr -cr "$APP_BUNDLE" 2>/dev/null || true

# Sign embedded frameworks first (inside-out)
if [ -d "$APP_BUNDLE/Contents/Frameworks" ]; then
  find "$APP_BUNDLE/Contents/Frameworks" -name "*.framework" -o -name "*.dylib" | while read f; do
    codesign --force --options runtime --timestamp --sign "$IDENTITY" "$f"
  done
fi

# Sign main binary
codesign --force --options runtime --timestamp \
  --entitlements /tmp/entitlements.plist \
  --sign "$IDENTITY" "$APP_BUNDLE/Contents/MacOS/"*

# Sign bundle
codesign --force --options runtime --timestamp \
  --entitlements /tmp/entitlements.plist \
  --sign "$IDENTITY" "$APP_BUNDLE"

echo "✅ Signed: $APP_BUNDLE"
```

### notarize-mac-artifact.sh Pattern

```bash
#!/usr/bin/env bash
set -euo pipefail

ARTIFACT="$1"
APP_PATH="${STAPLE_APP_PATH:-}"

# Auth via keychain profile (created with: xcrun notarytool store-credentials)
PROFILE="${NOTARYTOOL_PROFILE:-}"

if [ -z "$PROFILE" ]; then
  echo "Set NOTARYTOOL_PROFILE to your keychain profile name" >&2
  exit 1
fi

# Submit and wait
xcrun notarytool submit "$ARTIFACT" --keychain-profile "$PROFILE" --wait

# Staple
xcrun stapler staple "$ARTIFACT"

# Staple app bundle if provided
if [ -n "$APP_PATH" ] && [ -d "$APP_PATH" ]; then
  xcrun stapler staple "$APP_PATH"
fi

echo "✅ Notarized: $ARTIFACT"
```

## iOS with XcodeGen

### project.yml

```yaml
name: MyApp
options:
  bundleIdPrefix: com.example
  deploymentTarget:
    iOS: "17.0"

packages:
  SharedKit:
    path: ../shared/SharedKit

targets:
  MyApp:
    type: application
    platform: iOS
    sources:
      - path: Sources
    dependencies:
      - package: SharedKit
    settings:
      base:
        CODE_SIGN_STYLE: Manual
        DEVELOPMENT_TEAM: YOUR_TEAM_ID
        SWIFT_VERSION: "6.0"
    info:
      path: Sources/Info.plist
```

### Workflow

```bash
brew install xcodegen
cd apps/ios
xcodegen generate        # creates MyApp.xcodeproj
xcodebuild -scheme MyApp -destination 'platform=iOS Simulator,name=iPhone 15'
```

## Cross-Platform Package

### Package.swift (shared)

```swift
// swift-tools-version: 6.0
import PackageDescription

let package = Package(
    name: "SharedKit",
    platforms: [
        .iOS(.v17),
        .macOS(.v15),
    ],
    products: [
        .library(name: "SharedKit", targets: ["SharedKit"]),
    ],
    targets: [
        .target(
            name: "SharedKit",
            swiftSettings: [
                .enableUpcomingFeature("StrictConcurrency"),
            ]),
        .testTarget(
            name: "SharedKitTests",
            dependencies: ["SharedKit"]),
    ])
```

## AGENTS.md Conventions

From Clawdis:

```markdown
## SwiftUI State Management
- Prefer `@Observable` over `ObservableObject`/`@StateObject`
- Don't introduce new ObservableObject unless required for compatibility
- Migrate existing usages when touching related code

## Multi-Agent Safety
- Do NOT create/apply/drop git stash entries
- Do NOT switch branches unless explicitly asked
- When told "push": may git pull --rebase
- When told "commit": scope to your changes only
```

## Source

GitHub: https://github.com/steipete/clawdis
