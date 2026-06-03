# Mobile App from Brief

End-to-end flow: pick a mobile `DESIGN.md` → generate all screens in Claude Design → bundle to React Native / Expo → publish to TestFlight or Expo Go in under 90 minutes.

---

## Goal

Ship a polished, testable mobile app prototype from a one-paragraph brief. All screens connected, real gestures, live data stubs.

## Time

| Step | Wall-clock |
|---|---|
| 1. Pick mobile DESIGN.md | 2 min |
| 2. Define screen map | 5 min |
| 3. Generate screens in Claude Design | 20 min |
| 4. Bundle to Expo / React Native | 5 min |
| 5. Wire navigation + stubs | 25 min |
| 6. Gesture polish | 10 min |
| 7. Push to Expo Go / TestFlight | 15 min |
| **Total** | **~82 min** |

## Inputs

- A mobile `DESIGN.md` from `/design-md/mobile/` (or bring your own)
- One paragraph describing the app (audience, core action, tone)
- App icon (optional — Claude Design generates a placeholder)

## Steps

### 1. Pick a Mobile DESIGN.md

| App type | Recommended DESIGN.md |
|---|---|
| Music / media streaming | `mobile/spotify.md` |
| Fintech / neobank | `mobile/revolut.md` |
| Trading / brokerage | `mobile/robinhood.md` |
| Productivity / notes | `mobile/notion.md` |
| Dark editorial / news | `cinematic/cohere.md` adapted |
| Playful consumer | `playful/figma.md` |
| Dev tool mobile | `terminal/warp.md` adapted |

If nothing fits: use `prompts/brand-to-design-md.md` to generate a custom mobile DESIGN.md from your brand in 3 minutes.

### 2. Define the Screen Map

Map your user journey to screens before prompting. Six screens is a solid V1:

```
Onboarding (1 screen)
  └─ Auth / sign-in
Home (1 screen)
  └─ Main dashboard / feed
Detail (1 screen)
  └─ Drilldown from home
Action (1 screen)
  └─ Primary user action (post, pay, create)
Profile / Settings (1 screen)
  └─ Account info, preferences
Empty State (1 screen)
  └─ First-run or zero-state version of Home
```

Write a one-line content spec per screen before generating.

### 3. Generate Screens in Claude Design

Prompt per screen. Keep context across prompts by referencing the DESIGN.md and previous screens:

```
Using the attached DESIGN.md, build the [screen name] screen.

Platform: React Native / Expo (iOS-first, 390×844).
Linked from: [previous screen name].

Content spec:
  [paste the one-line spec from step 2]

Navigation:
  • Bottom tab bar (5 tabs), [this tab] active.
  • Header: [title or none].

Safe-area insets applied. Keyboard-aware layout if input present.
Thumb zone respected: primary action in bottom 40%.
Motion spec: [describe the one key animation for this screen].
```

Generate one screen at a time. Tweak inline before moving to the next — it's faster than global revisions.

**Screen generation order that avoids backtracking:**
1. Home (establishes design language)
2. Detail (extends Home patterns)
3. Action (introduces modals / sheets)
4. Profile / Settings (simplest layout, validate type scale)
5. Onboarding (often most visual, benefits from established system)
6. Empty State (fastest — reuses Home skeleton)

### 4. Bundle to Expo

After all screens are approved, in Claude Design:

```
Bundle all six screens to React Native + Expo.
Use the token file from DESIGN.md (colors, typography, spacing).
Output:
  • /src/screens/ — one .tsx per screen
  • /src/components/ — shared components (Button, Card, TabBar, etc.)
  • /src/tokens.ts — all DESIGN.md tokens as constants
  • app.json — name, slug, icon placeholder
  • package.json — dependencies
```

Then in Claude Code:
```
npm install && npx expo start
```

### 5. Wire Navigation + Data Stubs

In Claude Code:

```
Wire React Navigation (native-stack + bottom-tabs) across all screens.
Use the screen map:
  [paste your screen map from step 2]

For each screen, replace hardcoded content with stub data from /src/data/stubs.ts.
Add a useEffect that simulates a 600ms API load (show skeleton → content).
```

### 6. Gesture Polish

```
Add these gestures using react-native-gesture-handler:
  • Swipe-back on all stack screens (iOS-native, Android custom).
  • Pull-to-refresh on [Home / Feed screen].
  • Swipe-left on [list rows] to reveal [action].
  • Bottom sheet (react-native-bottom-sheet) on [Action screen].

Add haptic feedback (expo-haptics):
  • impact.light on tab press
  • impact.medium on primary CTA
  • notification.success on [action completion]
```

### 7. Push to Expo Go / TestFlight

```bash
# Expo Go (fastest preview on device)
npx expo start --tunnel

# Internal TestFlight build
eas build --platform ios --profile preview
eas submit --platform ios
```

## Quality Checks

- [ ] All screens connected (no dead nav links)
- [ ] Safe-area insets on every screen (top + bottom)
- [ ] Keyboard-aware scroll on every screen with inputs
- [ ] Minimum 44×44px tap targets throughout
- [ ] Loading state (skeleton) on every data-fetching screen
- [ ] Empty state on every list screen
- [ ] One accent color used consistently per DESIGN.md
- [ ] Dark / light mode if DESIGN.md specifies both
- [ ] Tested on physical device (not just simulator)
- [ ] App icon + splash screen (even if placeholder)

## Common Failures

- **Design feels generic despite DESIGN.md.** Fix: re-prompt with "apply DESIGN.md tokens literally — do not invent new colors. The current output uses generic blue; replace with `--accent: [value]`."
- **Navigation crashes on Android.** Cause: missing `react-native-screens` or `react-native-safe-area-context` in NavigationContainer. Fix: wrap root in `<SafeAreaProvider>`.
- **Keyboard covers inputs.** Fix: wrap screen in `<KeyboardAvoidingView behavior={Platform.OS === 'ios' ? 'padding' : 'height'}>`.
- **Bottom tab bar overlaps content.** Fix: use `useSafeAreaInsets().bottom` for tab bar height offset.
- **Slow on Android in dev.** Cause: JS bridge in Expo Go. Normal in dev — benchmark with `eas build` preview build.
