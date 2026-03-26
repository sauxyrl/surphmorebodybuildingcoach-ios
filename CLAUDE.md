# Surphmore Bodybuilding Coach — Claude Code Rules

## Project Overview
React + Vite + TypeScript PWA with Supabase backend and Claude AI coaching via Edge Functions.
Deployed on Vercel. iOS shell via PWABuilder → Xcode → TestFlight → App Store.

- Live URL: https://surphmorebodybuildingcoach2025.vercel.app
- GitHub: github.com/sauxyrl/surphmorebodybuildingcoach2025
- Bundle ID: com.surphmore.app

## Critical Architecture Rules — Never Violate

### Weight Storage
- ALL weight values stored internally in **lbs**
- Convert to kg only on display, based on user preference
- Never store kg values in the database

### Number Inputs
- ALWAYS use the custom `NumberPad` / `NumericInput` components for any numeric input
- NEVER use native `<input type="number">` or native keyboard for number entry
- This applies across all screens: Workout Tracker, Nutrition Tracker, Profile/Settings

### Supabase Edge Functions
- `verifyJWT` must always be **true** — do not change this under any circumstance
- This was a resolved bug — reverting it breaks AI coach authentication
- Always surface errors properly — no silent error-swallowing fallbacks

### PWA / Vite Config
- Do NOT touch `vite.config.ts` manifest section unless explicitly asked
- Do NOT create or re-add `manifest.json` — it conflicts with auto-generation
- Do NOT re-add `icon-1024.png` — it was intentionally deleted

## Known Bugs — Status & Fixes

### Touch Event Bleed-Through (NumberPad — iOS Standalone PWA)
- **Symptom:** Tapping "Done" on NumberPad causes touch to fall through to underlying UI in iOS standalone PWA mode
- **Root cause:** Portal overlay unmounts mid-touch-sequence before iOS finishes routing the event
- **Fix (pending implementation):**
  - `NumericInput.tsx`: Add `setTimeout(() => setIsOpen(false), 50)` in both `handleConfirm` and `handleConfirmWithValue`
  - `NumberPad.tsx`: Add `onTouchEnd` with `e.preventDefault()` and `e.stopPropagation()` to the Done button

### Nav Bar Keyboard Jump (iOS)
- **Symptom:** Nav bar jumps up when keyboard appears
- **Fix:** `interactive-widget=resizes-content` in viewport meta tag + `bottom: env(safe-area-inset-bottom)` on nav bar

### Rest Timer Resets on Swipe-Away (iOS)
- **Root cause:** iOS kills WKWebView JS context when app is backgrounded
- **Status:** Deferred to Phase 2 Capacitor migration — do not attempt to fix in current WKWebView shell

## iOS / Xcode Configuration
- Xcode version: 26.3
- Supported destinations: iPhone only (iPad, Mac, Apple Vision removed)
- Display name: Surphmore
- Bundle ID: com.surphmore.app
- Version: 1.0, Build: 1
- Minimum iOS: 15.0
- Category: Healthcare & Fitness
- Orientation: Portrait only
- Status bar style: Light Content
- Background Modes: Background processing, Remote notifications, Audio/AirPlay/Picture in Picture
- Associated Domains: applinks + webcredentials → Vercel URL

## Phase Roadmap
- **Phase 1 (current):** PWABuilder iOS shell → Xcode → TestFlight → App Store
- **Phase 2:** Capacitor migration for background timers + proper native shell
- **Phase 3:** React Native or native Swift if scale demands

## Tech Stack
- Frontend: React, Vite, TypeScript
- Backend/DB: Supabase
- AI Coach: Claude Haiku via Supabase Edge Functions
- Hosting: Vercel (auto-deploys from GitHub main branch)
- PWA: vite-plugin-pwa with Workbox
- iOS Shell: PWABuilder → WKWebView

## Developer Notes
- Marc is a solo developer and high school teacher
- Prefers direct, honest assessments — no sugar-coating
- Any Vercel/web updates deploy instantly — no app resubmission needed
- Only native shell changes require new Xcode archive + App Store submission
