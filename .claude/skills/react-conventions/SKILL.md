# React Conventions Skill — Surphmore Bodybuilding Coach

## Stack
- React + TypeScript + Vite

## Critical Rules — Never Violate

### Number Inputs — Custom Number Pad
- ALWAYS use the custom `NumberPad` / `NumericInput` components for ANY numeric input
- NEVER use native `<input type="number">` for number entry
- NEVER trigger the native iOS/Android keyboard for number entry
- This applies to ALL screens: Workout Tracker, Nutrition Tracker, Profile, Settings
- If adding a new screen that needs numeric input, import and use `NumericInput`

### Weight Storage
- ALL weight values must be stored in lbs internally
- Convert to kg ONLY on display, based on the user's preference setting
- NEVER write kg values to the database
- NEVER pass kg values to Supabase

## Known Bugs — Pending Fixes

### Touch Event Bleed-Through (NumberPad — iOS Standalone PWA)
- **Symptom:** Tapping "Done" on NumberPad causes the touch to fall through to underlying UI
- **Only affects:** iOS standalone PWA mode (home screen install) — not desktop or local dev
- **Root cause:** Portal overlay unmounts mid-touch-sequence before iOS finishes routing the event

**Fix to implement in NumericInput.tsx:**
```tsx
// In handleConfirm:
const handleConfirm = () => {
  // ... existing logic ...
  setTimeout(() => setIsOpen(false), 50); // Add this
};

// In handleConfirmWithValue:
const handleConfirmWithValue = (value: number) => {
  // ... existing logic ...
  setTimeout(() => setIsOpen(false), 50); // Add this
};
```

**Fix to implement in NumberPad.tsx:**
```tsx
// On the Done button:
<button
  onTouchEnd={(e) => {
    e.preventDefault();
    e.stopPropagation();
  }}
  onClick={handleDone}
>
  Done
</button>
```

## Component Conventions
- NumericInput and NumberPad are shared components — any fix applies everywhere
- Do not copy-paste these components per-screen; always use the shared version
- Portal-based overlays must account for iOS touch event routing

## TypeScript
- Strict typing required — no `any` unless absolutely unavoidable
- Always type component props explicitly
- Use Supabase-generated types for database row types
