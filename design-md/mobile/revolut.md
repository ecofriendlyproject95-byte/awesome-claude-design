# Revolut — Ultra-Modern Fintech Mobile

Reference DESIGN.md for a neo-banking mobile aesthetic: pure white canvas, deep navy brand, sharp geometry, micro-animation data-ink. No legacy bank chrome.

## 1. Visual Theme & Atmosphere

Ultra-modern fintech. Feels like the money is moving — balances pulse, transactions swipe, charts breathe. Pure white canvas with a deep navy anchor. Typography is the UI: large numerals, tight labels, precision spacing. Cards feel physical (3D tilt on drag). Zero ornament.

Mood: confident, fast, precise. More Bloomberg Terminal than Chase Bank.

## 2. Color Palette & Roles

```
--bg:              #ffffff
--bg-secondary:    #f7f7f8
--bg-tertiary:     #f0f0f5
--surface:         #ffffff
--card-bg:         #0a0a23   /* deep navy — primary card */
--card-gradient:   linear-gradient(135deg, #0a0a23 0%, #1a1a4e 100%)

--text:            #0a0a23
--text-secondary:  #6b6b80
--text-muted:      #a0a0b0
--text-on-dark:    #ffffff
--text-on-dark-secondary: rgba(255,255,255,0.65)

--accent:          #0668f8   /* royal blue — CTAs */
--accent-hover:    #0554d4
--accent-soft:     #e8f0fe
--accent-green:    #00c48c   /* positive delta, income */
--accent-red:      #ff4d4f   /* negative delta, expense */
--accent-orange:   #ff9500   /* pending, caution */
--accent-purple:   #7c3aed   /* premium / metal features */

--border:          #e8e8f0
--border-strong:   #d0d0e0
--shadow-card:     0 4px 24px rgba(10,10,35,0.10)
--shadow-modal:    0 8px 48px rgba(10,10,35,0.20)
```

Rule: `--card-bg` gradient is the signature Revolut card material. Only the physical card UI uses it. Account/stat cards use `--bg` with `--shadow-card`. Never gradient the page background.

## 3. Typography Rules

- **Balance numerals:** `Inter` or `SF Pro Display`, weight 700–800, 48–64px, tabular figures (`font-variant-numeric: tabular-nums`). Tight tracking −2%.
- **Section headers:** Inter, weight 600, 16–18px, `--text`.
- **Body / transaction rows:** Inter, weight 400, 14–15px, line-height 1.5.
- **Micro labels (currency, date, status):** Inter, weight 500, 11–12px, uppercase tracked +4%.
- **Currency symbol:** always smaller than the amount: 60% of numeral size, baseline-aligned.

Mobile type scale: 11 / 12 / 14 / 15 / 17 / 20 / 24 / 32 / 48 / 64.

## 4. Component Stylings

**Header Balance Card**
- Full-width, `--bg`, no border. Balance: 64px weight 800, centered. Currency code: 14px `--text-secondary` above. Change indicator: `--accent-green` or `--accent-red` + arrow icon + percentage, 14px weight 600.
- Sparkline below balance: 40px tall, 7-day, filled area in `--accent-soft`, stroke `--accent` 1.5px.

**Physical Card (UI representation)**
- 343×200px (16:9.3 ratio), `--card-gradient`, radius 16px, `--shadow-card`.
- Card number: last 4 digits, white, weight 600, 20px, bottom-left.
- Cardholder name + expiry: white 60%, 12px, bottom.
- On drag: 3D tilt via CSS perspective(1000px) + `rotateX` / `rotateY` max ±8deg, spring return.
- Metal tier: replace gradient with brushed-metal CSS noise texture, `--accent-purple` chip.

**Transaction Row**
- Height 60px. Left: category icon in 40px circle (tinted background, 60% opacity of category color). Center: merchant name + date. Right: amount (red for debit, green for credit), weight 600.
- Swipe-left reveals: Request / Block / Details in colored tiles (orange / red / blue).
- Group by date: sticky date header 28px `--text-secondary` weight 600.

**Action Chips (Send, Receive, Top Up, Exchange)**
- 2×2 grid below card, or horizontal scroll row. Each: 64×64px rounded rect (radius 16px) `--bg-tertiary`, icon 28px `--accent`, label 11px centered below.

**Buttons**
- Primary: `--accent` fill, white text, radius 14px (not pill), height 56px, weight 600.
- Secondary: `--accent-soft` fill, `--accent` text.
- Destructive: `--accent-red` fill.
- Ghost: border 1.5px `--border-strong`, `--text`.

**Bottom Navigation**
- 5 tabs. Height 82px. Active tab: icon `--accent` + label `--accent` weight 600. Inactive: `--text-muted`. No separator line — the content defines the boundary.

**Modals / Bottom Sheets**
- Radius 24px top corners. Drag handle 4×40px `--bg-tertiary` centered at top. Background dim `rgba(0,0,0,0.4)`.
- Spring enter: 380ms, overshoot 1.03. Spring exit: 250ms.

## 5. Motion & Interaction

- Balance counter: number counts up on load (from 0 to actual value), 600ms ease-out. Commas animate in.
- Chart draw: line traces left-to-right, 800ms, `easeInOutCubic`.
- Card tilt: real-time `mousemove` / `deviceorientation` parallax, spring friction 20.
- Transaction list: staggered entrance, each row 30ms delay, `translateY(16px)` → 0.
- Send flow: full-screen step transition, slide left, progress indicator.
- Haptic: `impact.light` on every tab, `impact.medium` on confirm payment, `notification.success` on payment sent.

## 6. Mobile-Specific Layout Rules

- **Thumb zone:** Send / Receive chips and primary CTA always in bottom 50% of safe area.
- **Numeric input:** custom number pad (no OS keyboard) — full-width, 4 columns, large keys 80px tall. Backspace = long-press clear.
- **Face ID / biometric gate:** full-screen frosted glass lock, Revolut logo center, "Use Face ID" button. No passcode fallback shown by default.
- Safe-area insets applied: `padding-top: env(safe-area-inset-top)`, `padding-bottom: env(safe-area-inset-bottom)`.
- Content never behind OS navigation bar.

## 7. Claude Design Prompt

```
Build a [screen name, e.g. "Home balance screen"] for a neo-banking mobile app
using the attached DESIGN.md.

Platform: [iOS / Android / React Native / web mobile].
Screen: 390×844 safe-area applied.

Data:
  • Balance: €4,821.50 (EUR)
  • 7-day delta: +2.3%
  • Last 4 transactions: [list them or use placeholders]
  • Card: Revolut Metal, ending 4291

Render:
  • Header with avatar + notification bell
  • Balance card with sparkline
  • Physical card below (metal tier)
  • Action chips: Send · Receive · Exchange · Top Up
  • Transaction list, grouped by Today / Yesterday
  • Bottom nav (Home active)

Use only DESIGN.md tokens. Numerals in tabular figures.
Green/red on amounts only. Accent blue on CTAs only.
```
