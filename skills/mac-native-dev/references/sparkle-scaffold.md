# New macOS App Scaffold (Sparkle + DevID)

Practical checklist for a new macOS (SwiftPM) menubar app ready for distribution via Sparkle.

> Source: Adapted from https://github.com/steipete/agent-scripts/blob/main/docs/mac-app.md

## 1) Project Skeleton
- SwiftPM package with `Resources` for assets and `Package.swift` targeting macOS 15+.
- Add Sparkle dependency in `Package.swift`:
  - `.package(url: "https://github.com/sparkle-project/Sparkle", from: "2.8.1")`
  - Target dependency: `.product(name: "Sparkle", package: "Sparkle")`
- Menubar entry point (MenuBarExtra) plus a thin Sparkle wrapper that enables updates only for signed/bundled builds.

## 2) Bundle Identifiers & Feeds
- Pick bundle id: `com.yourcompany.appname` (no uppercase, no spaces).
- Appcast URL: `https://raw.githubusercontent.com/yourorg/repo/main/appcast.xml`
- Embed in Info.plist (or generated plist in packaging script):
  - `SUFeedURL` = appcast URL
  - `SUPublicEDKey` = Sparkle ed25519 public key (from your key pair)
  - `SUEnableInstallerLauncherService` = true

## 3) Sparkle Keys
- Generate a new key pair for the app. Keys live outside repos.
- Private key: base64, **single line, no comments**. Export path via `SPARKLE_PRIVATE_KEY_FILE`.
- Public key goes into Info.plist.

Generate keys:
```bash
# Generate new Sparkle ed25519 key pair
./generate_keys  # from Sparkle distribution
```

## 4) Packaging & Signing Scripts
Add to `Scripts/` (templates in this skill's `scripts/` directory):
- `package_app.sh` - build, write Info.plist with bundle id/version/Sparkle keys, codesign
- `sign-and-notarize.sh` - release build, DevID sign, notarize, zip app + dSYM
- `make_appcast.sh` - generate Sparkle appcast entries

Keep `version.env` as the single source for `MARKETING_VERSION` and `BUILD_NUMBER`.

## 5) Appcast
Create `appcast.xml` with an empty channel header:
```xml
<?xml version="1.0" standalone="yes"?>
<rss xmlns:sparkle="http://www.andymatuschak.org/xml-namespaces/sparkle" version="2.0">
    <channel>
        <title>AppName</title>
    </channel>
</rss>
```

Release scripts insert a new `<item>` per release (version, build, signature, length, enclosure URL).

## 6) Required Environment Variables
```bash
export SPARKLE_PRIVATE_KEY_FILE="/path/to/sparkle.key"  # single-line base64, no comments
export APP_STORE_CONNECT_API_KEY_P8="/path/to/key.p8"
export APP_STORE_CONNECT_KEY_ID="XXXXXXXXXX"
export APP_STORE_CONNECT_ISSUER_ID="xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
```

## 7) Release Flow
1. `git status` clean
2. Update `version.env` + changelog
3. Run packaging scripts:
   ```bash
   ./Scripts/package_app.sh release
   ./Scripts/sign-and-notarize.sh
   ./Scripts/make_appcast.sh
   ```
4. Create GitHub release, upload artifacts
5. Push appcast changes

## 8) Verification Checklist
- [ ] Appcast signatures & length match artifact
- [ ] Enclosure URL returns 200
- [ ] `spctl --assess --type execute --verbose App.app`
- [ ] `codesign --verify --deep --strict App.app`
- [ ] `stapler validate App.app`
- [ ] GitHub release has both zip and dSYM
- [ ] Previous build can update via Sparkle

## 9) Common Gotchas
- Sparkle private key file must not contain comments or blank lines
- Bundle id must match codesign identity & appcast entry
- Before zipping a notarized app:
  ```bash
  xattr -cr App.app
  find App.app -name '._*' -delete
  ditto --norsrc -c -k --keepParent App.app App.zip
  ```
- Extract with `ditto -x -k` (not `unzip`) to avoid AppleDouble files
- Build numbers must monotonically increase; Sparkle compares `CFBundleVersion`

## 10) Files for New Repo
- `version.env`
- `appcast.xml`
- `Scripts/`: `package_app.sh`, `sign-and-notarize.sh`, `make_appcast.sh`
- Update `Package.swift` to include Sparkle
