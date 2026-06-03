# Spotify — Immersive Dark Mobile

Reference DESIGN.md for a music-streaming dark-canvas native-feel mobile aesthetic. Signature green, full-bleed album art, bottom-tab navigation, spring-physics interactions.

## 1. Visual Theme & Atmosphere

Immersive dark mobile. The screen is a stage for album art — black canvas recedes and the art takes over. Green is the single accent: play buttons, progress bars, liked states. No chrome, no clutter. Swipe cards, pull-to-reveal, sticky mini-player.

Mood: electric, intimate, kinetic. Feels like you're inside the music.

## 2. Color Palette & Roles

```
--bg:              #000000   /* canvas */
--bg-elevated:     #121212   /* cards, sheets */
--bg-surface:      #1a1a1a   /* inputs, menus */
--bg-overlay:      #282828   /* context menus */
--text:            #ffffff
--text-secondary:  #b3b3b3
--text-muted:      #6a6a6a
--border:          #282828
--border-subtle:   #1a1a1a

--accent:          #1db954   /* Spotify green — one use: playback, like, progress */
--accent-hover:    #1ed760
--accent-soft:     #1db95426  /* subtle tint for focus rings, selection */

--warning:         #ffa42b
--danger:          #e5193c
```

Rule: album-art dominant color can be extracted at runtime for adaptive tinting (`color-thief`). Apply only to the Now Playing screen header gradient. Never tint body UI with art color — it breaks accessibility.

## 3. Typography Rules

- **Headlines / track titles:** `Circular Std`, fallback `Inter`, weight 700. Tight tracking.
- **Body / artist names / labels:** Circular Std, weight 400–500, 14–16px, line-height 1.4.
- **UI micro (duration, bitrate):** Circular Std, weight 400, 11–12px, `--text-muted`.
- **Never use serifs.** This is a pure grotesque system.

Mobile type scale: 11 / 12 / 14 / 16 / 18 / 22 / 28 / 36.

Truncate long strings with `text-overflow: ellipsis` — never wrap track titles in list rows.

## 4. Component Stylings

**Bottom Tab Bar**
- Height 80px, background `--bg-elevated` + blur (iOS: `blur(20px)` / Android: material elevation 8).
- Icons 24×24, inactive `--text-muted`, active `--text` + green dot 4px below icon.
- Safe-area padding: `padding-bottom: env(safe-area-inset-bottom)`.

**Track List Row**
- Height 64px, horizontal padding 16px. Album art 48×48, radius 4px.
- Title line: weight 500, `--text`. Artist line: weight 400, `--text-secondary`, 12px.
- Three-dot menu icon, 24×24, `--text-muted`. Tap target 44×44.
- Playing indicator: animated equalizer bars in `--accent` replaces track number.

**Now Playing Screen (full-screen modal)**
- Full-bleed album art 1:1, min 280px.
- Controls row: shuffle, prev, play/pause (64px circle `--accent` fill), next, repeat.
- Progress bar: height 4px, filled `--accent`, thumb 12px circle appears on drag only.
- Slides up from mini-player via spring animation: `tension 280 / friction 60`.

**Mini Player**
- Sticky above tab bar. Height 64px, `--bg-elevated`.
- Album art 44×44, title + artist truncated, play/pause + next icons right-aligned.
- Swipe-right to skip, swipe-down to dismiss to queue.

**Cards (playlists, albums)**
- Radius 4px on art image, no radius on card container (full-bleed in scroll rows).
- Title below art, weight 700, 14px. Subtitle `--text-secondary` 12px.
- Horizontal scroll row: 16px leading padding, 8px gap between cards.

**Buttons**
- Primary (Follow, Save): outlined white, radius 32px (pill), 1px border, 14px weight 700. Active: filled white, text `--bg`.
- Play (large): 56px circle, `--accent` fill, black icon.
- Ghost / destructive: text only, `--danger` color.

## 5. Motion & Interaction

- Tab transitions: `translateX` slide, 300ms, `cubic-bezier(0.25, 0.46, 0.45, 0.94)`.
- Sheet appear: translate from bottom 100% → 0, 350ms spring.
- Like animation: heart scale 1 → 1.4 → 1, green flash, 250ms.
- Progress bar scrub: thumb expands 12px → 16px on touch hold.
- Long-press on track: context sheet rises from bottom with haptic feedback (`impact.medium`).
- Pull-to-refresh: custom vinyl spin indicator, 40px.

No page-level skeleton loaders — use blurred album art placeholders during asset loads.

## 6. Mobile-Specific Layout Rules

- **iOS:** Status bar transparent, content scrolls under it. Nav hidden on Now Playing.
- **Android:** Edge-to-edge mode. Nav bar tinted with `--bg`. Window insets applied.
- Minimum tap target: 44×44px (iOS HIG). Never smaller.
- Thumb zone: primary actions (play, like, skip) in bottom 40% of screen.
- Text legibility over art: white text + `text-shadow: 0 1px 4px rgba(0,0,0,0.6)` or gradient scrim.

## 7. Responsive / Web Equivalent

On desktop (≥ 1024px): sidebar navigation replaces bottom tab bar. Sidebar 240px, `--bg-elevated`. Main content area has a persistent player bar at bottom (90px). Album art expands in the right panel at 300×300px.

## 8. Claude Design Prompt

```
Build a [mobile screen name, e.g. "Now Playing screen"] using the attached DESIGN.md.

Platform: [iOS / Android / React Native / web-mobile].
Screen size: 390×844 (iPhone 15 standard). Scale to 428×926 for Pro Max.

Use album art [URL or placeholder gradient] as the hero.
Track: "[Track title]" · Artist: "[Artist name]" · Duration: 3:47.
Current position: 1:23.

Render:
  • Full-bleed art with scrim gradient
  • Progress bar at 37%
  • Controls row (shuffle, prev, play, next, repeat)
  • Heart (liked) + queue + share icons below controls
  • Mini lyrics teaser ("Show lyrics" chip)

Bottom safe-area inset. No status bar chrome.
Use only DESIGN.md tokens. Accent only on playback controls and progress.
```
