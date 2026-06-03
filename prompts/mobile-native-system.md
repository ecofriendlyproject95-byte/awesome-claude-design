# Mobile-Native Design System

Generate a complete mobile-first design system from a `DESIGN.md` — tokens, components, navigation patterns, gestures, and platform-specific adaptations for iOS and Android.

---

## When to use

- Starting a new mobile app (React Native, Expo, or web-mobile)
- Translating an existing web DESIGN.md to native mobile conventions
- Auditing a mobile app against its source DESIGN.md

---

## Prompt

```
You are a senior mobile UI designer and React Native engineer.
Using the attached DESIGN.md as the source of truth, generate a
complete mobile-native design system.

Platform: [iOS / Android / cross-platform React Native / web-mobile PWA]
Target form factors: [phone only / phone + tablet / phone + tablet + foldable]
Design token format: [CSS variables / TypeScript constants / Figma tokens JSON]

---

OUTPUT 1 — MOBILE TOKEN FILE

Adapt DESIGN.md tokens to mobile conventions:
  • Base unit: 4pt (logical pixels)
  • Spacing scale: 4 / 8 / 12 / 16 / 20 / 24 / 32 / 40 / 48 / 64
  • Touch-target minimum: 44pt (apply to all interactive sizing)
  • Border-radius scale: 4 / 8 / 12 / 16 / 24 / 32 / full (9999)
  • Elevation scale (Android shadow + iOS shadow):
      level-0: none
      level-1: 0 1pt 2pt rgba(0,0,0,0.10)
      level-2: 0 2pt 8pt rgba(0,0,0,0.12)
      level-3: 0 4pt 16pt rgba(0,0,0,0.16)
      level-4: 0 8pt 32pt rgba(0,0,0,0.20)  (modals, sheets)
  • Font scale (Dynamic Type compatible):
      xs: 11 / sm: 13 / base: 15 / md: 17 / lg: 20 / xl: 24 / 2xl: 28 / 3xl: 34
  • Line-height multipliers: tight 1.2 / normal 1.4 / relaxed 1.6

Map each DESIGN.md color role to these semantic mobile roles:
  background, backgroundSecondary, backgroundElevated, backgroundOverlay,
  textPrimary, textSecondary, textDisabled, textOnColor,
  borderDefault, borderStrong, borderSubtle,
  accentPrimary, accentSecondary, accentSoft,
  statusSuccess, statusWarning, statusDanger, statusInfo

---

OUTPUT 2 — NAVIGATION SYSTEM

Generate navigation structure using DESIGN.md aesthetic:

Bottom Tab Bar (if ≤ 5 primary destinations):
  • Height: 49pt (standard) + safe-area-inset-bottom
  • Tab icon: 24×24pt, inactive [--textDisabled], active [--accentPrimary or --textPrimary per DESIGN.md]
  • Active label: 10pt, weight 600
  • Badge: 18pt circle, [--statusDanger], top-right of icon, 5pt offset
  • Background: [map from DESIGN.md --bg-elevated], blur effect on iOS
  • Haptic: impact.light on every tab press

Top Navigation Bar:
  • Height: 44pt on iPhone, 50pt on Android
  • Back button: chevron-left 28pt tap target, [--accentPrimary] on iOS / arrow on Android
  • Title: weight 600, 17pt centered (iOS) / left-aligned (Android)
  • Right action area: max 2 icons, 44×44pt tap targets each

Stack transitions:
  • iOS: standard slide right (push) / slide left (pop). Custom: cross-fade for modal stacks.
  • Android: slide up (push) / slide down (pop). Bottom sheet for confirmations.

Drawer (if > 5 destinations or complex hierarchy):
  • Width: min(320pt, screenWidth × 0.85)
  • Swipe-from-left to open, swipe-left or backdrop tap to close
  • Spring: tension 280 / friction 60

---

OUTPUT 3 — CORE COMPONENT SPECS

For each component below, specify:
  a) Geometry (dimensions, padding, radius — all in pt, from token scale)
  b) Color mapping (token name from Output 1, no hex values)
  c) States (all visual states with token diffs)
  d) Animation (property, duration, easing)
  e) Accessibility (role, traits, label, minimum tap target)
  f) Platform delta (iOS vs Android differences if any)

Components to spec:
  Button (primary, secondary, ghost, destructive)
  Input (text, password, search, numeric)
  Select / Picker
  Checkbox + Radio
  Toggle / Switch
  Card (default, elevated, interactive)
  List Row (simple, with detail, with avatar, with swipe actions)
  Bottom Sheet / Modal
  Alert Dialog
  Toast / Snackbar
  Badge / Tag / Chip
  Avatar (with initials fallback, online indicator)
  Skeleton Loader (for each of: text line, image, card, list row)
  Empty State (illustration slot + title + subtitle + CTA)
  Loading Spinner (inline and full-screen overlay)

---

OUTPUT 4 — GESTURE LAYER

Define the gesture vocabulary for the app:

Standard gestures:
  • Swipe-right: back navigation (iOS full-screen, Android edge)
  • Pull-to-refresh: custom indicator using [DESIGN.md accent color]
  • Swipe-left on rows: reveal destructive / secondary actions
  • Long-press on [cards / rows]: context menu / action sheet
  • Pinch-zoom: if the app has media or maps
  • Double-tap: if applicable (like, zoom, select all)

Custom gestures:
  • [Describe any gestures specific to the app's core action]

Haptic map:
  • impact.light — tab press, checkbox toggle, list item selection
  • impact.medium — primary CTA press, form submit, drag-to-sort release
  • impact.heavy — destructive action confirmation
  • notification.success — payment sent, upload complete, success state
  • notification.warning — form validation error
  • notification.error — network failure, critical error

---

OUTPUT 5 — PLATFORM ADAPTATION GUIDE

iOS specifics:
  • SF Symbols for system icons (use named symbols, not custom SVGs for system actions)
  • Dynamic Type: all text styles must scale with user font size setting
  • Dark Mode: auto-switching CSS variables / Appearance API
  • Safe areas: top (notch/Dynamic Island), bottom (home indicator), sides (landscape)
  • Keyboard: IQKeyboardManager pattern, auto-scroll to focused input
  • Context menus: long-press triggers iOS 13+ native context menu if on UIKit bridge
  • SwiftUI interop notes (if applicable)

Android specifics:
  • Material You / Dynamic Color: map --accent to com.google.android.material.color.MaterialColors
  • Edge-to-edge: WindowCompat.setDecorFitsSystemWindows(window, false)
  • Predictive back gesture: support BackHandler properly
  • Ripple: use Pressable with ripple color [--accentSoft]
  • Status bar: light or dark icons based on background luminance
  • Navigation bar: match to [--backgroundElevated]

---

OUTPUT 6 — ACCESSIBILITY AUDIT CHECKLIST

Generate a mobile-specific accessibility checklist:

  [ ] All interactive elements ≥ 44×44pt tap target
  [ ] Color contrast ≥ 4.5:1 for all text (use DESIGN.md tokens to verify)
  [ ] Focus order follows visual reading order
  [ ] VoiceOver / TalkBack: every icon-only button has accessibilityLabel
  [ ] Disabled state: never color-only — add opacity 0.4 AND visual indicator
  [ ] Dynamic Type: test at "Accessibility Extra Large" (2× base size)
  [ ] No information conveyed by color alone (add icon or text supplement)
  [ ] Reduce Motion: all animations respect `prefers-reduced-motion`
  [ ] Screen reader: list items announce their position ("3 of 12")
  [ ] Form inputs: accessibilityHint for complex fields
  [ ] Loading states: announce completion to screen reader
  [ ] Error messages: announced immediately on input blur
```

---

## Tips

- **Run Output 1 first** and validate token file before generating components. Components generated without a stable token file will have inconsistent values.
- **One output per Claude Design session.** The system prompt context fills quickly with token definitions. Start a fresh session for each output, paste the token file as context.
- **Platform delta (Output 5) is often skipped.** Don't skip it — iOS and Android conventions diverge most on navigation patterns, keyboard handling, and back gestures. Getting these right is what separates a good app from a great one.
- **Skeleton loaders (Output 3)** should match the exact layout of the real content — same column widths, same line heights. Generic gray rectangles feel cheap.
