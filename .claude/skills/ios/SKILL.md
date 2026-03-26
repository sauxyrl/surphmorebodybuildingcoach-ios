# iOS / Xcode Skill — Surphmore Bodybuilding Coach

## Project iOS Config
- Xcode version: 26.3
- Bundle ID: com.surphmore.app
- Display name: Surphmore
- Version: 1.0, Build: 1
- Minimum iOS: 15.0
- Orientation: Portrait only
- Category: Healthcare & Fitness
- Status bar: Light Content
- Supported destinations: iPhone only (iPad, Mac, Apple Vision removed)
- Project path: /Users/msurphlis/Desktop/Surphmore/src

## CocoaPods
- Pods are required for this project (PWABuilder shell uses CocoaPods)
- If archive fails with `unbound variable` or PhaseScriptExecution error, regenerate pods:
  ```bash
  cd /Users/msurphlis/Desktop/Surphmore/src
  pod install
  ```
- If CocoaPods not installed: `sudo gem install cocoapods` first
- Always run `pod install` after any dependency changes, not `pod update`

## Archive & Upload to TestFlight

### Pre-Archive Checklist
1. Device selector set to "Any iOS Device (arm64)" — not a Simulator
2. Signing & Capabilities → Team is Developer account (not Personal Team)
3. Automatic signing is enabled
4. Bundle ID matches: com.surphmore.app

### Archive Steps
1. Product → Archive
2. Dismiss any Xcode Cloud prompts (Don't Ask Again)
3. Organizer opens automatically when complete
4. Select archive → Distribute App
5. Choose: App Store Connect → Upload
6. Leave defaults checked (symbols, bitcode)
7. Let Xcode auto-select signing certificate and provisioning profile
8. Click Upload

### After Upload
- Processing takes 5–15 minutes in App Store Connect
- Apple sends email when build is ready
- Go to App Store Connect → TestFlight tab to find the build
- Add internal testers under TestFlight → Internal Testing

## TestFlight
- Internal testing: up to 100 testers, no Apple review needed, immediate after processing
- External testing: up to 10,000 testers, requires Beta App Review (~1-2 days)
- Start with internal — confirm build works on device before opening to external

## Common Errors & Fixes

### PhaseScriptExecution / unbound variable
- Run `pod install` in project root

### Signing errors (no team / personal team)
- Xcode → Target → Signing & Capabilities → change Team to Developer account

### "No accounts with iTunes Connect access"
- Sign out and back into Apple ID in Xcode → Preferences → Accounts

### Archive greyed out
- Make sure device target is set to a real device or "Any iOS Device (arm64)", not a Simulator

## What NOT to change in Xcode
- Do not add iPad, Mac, or Apple Vision as destinations
- Do not change orientation from Portrait only
- Do not modify Associated Domains
- Do not change minimum iOS below 15.0
