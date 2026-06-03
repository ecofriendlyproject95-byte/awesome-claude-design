# Robinhood — Clean Financial Mobile

Reference DESIGN.md for a brokerage mobile aesthetic: high-contrast white, single-green brand, dense data-ink, approachable yet precise. Makes investing feel accessible without dumbing it down.

## 1. Visual Theme & Atmosphere

Clean financial. Portfolio charts are the hero — they breathe and scale with the data. The UI disappears into the content. Green means growth, always. One accent, used sparingly: CTA buttons and positive portfolio deltas. Dense data tables feel airy because of consistent spacing rules.

Mood: approachable precision. Not Bloomberg (too cold), not a game (too playful). A confident 28-year-old's trading app.

## 2. Color Palette & Roles

```
--bg:              #ffffff
--bg-secondary:    #f5f5f5
--bg-elevated:     #fafafa
--surface:         #ffffff

--text:            #0e0e0e
--text-secondary:  #6b6b6b
--text-muted:      #a0a0a0

--accent:          #00c805   /* Robinhood green — portfolio up, CTA, brand */
--accent-hover:    #00b004
--accent-soft:     #e6fce6   /* light tint for positive deltas, chart fill */

--loss:            #ff3b30   /* red — portfolio down */
--loss-soft:       #fff0ee
--neutral:         #6b6b6b   /* flat day */

--border:          #ebebeb
--border-strong:   #d4d4d4
--shadow-sm:       0 1px 4px rgba(0,0,0,0.06)
--shadow-md:       0 4px 20px rgba(0,0,0,0.10)
```

Rule: `--accent` green is positive price movement only and primary CTA. Never use green for non-financial decorative purposes. Use `--loss` red only for negative price movement, never for errors in non-financial UI (use a neutral error state there).

## 3. Typography Rules

- **Portfolio value (hero numeral):** `Inter`, weight 800, 48–56px, tabular figures. Letter-spacing −1.5%.
- **Delta (+ / - %):** weight 600, 18px. Color: `--accent` if positive, `--loss` if negative.
- **Stock symbol / ticker:** weight 700, 16px, all caps, `--text`.
- **Company name:** weight 400, 14px, `--text-secondary`.
- **Price in lists:** weight 600, 15px, right-aligned.
- **Section headers:** weight 600, 16px, `--text`. No ALL CAPS.
- **Body / legal / disclosures:** weight 400, 13px, `--text-muted`, line-height 1.6.

Mobile type scale: 11 / 12 / 13 / 14 / 15 / 16 / 18 / 22 / 28 / 36 / 48.

## 4. Component Stylings

**Portfolio Header**
- Full-width, white. Total value: 48px weight 800 centered. Delta row: green/red amount + percentage, 18px weight 600 centered.
- Chart selector tabs: "1D · 1W · 1M · 3M · 1Y · ALL" — 28px height pill tabs, active `--text` weight 600, inactive `--text-muted`.

**Portfolio Chart (Hero)**
- Full-width, height 180–220px. Line chart, 2px stroke, `--accent` (up) or `--loss` (down) based on day performance.
- Fill: gradient from line to baseline, 20% opacity of stroke color.
- Scrub: vertical hairline 1px `--border-strong`, dot on line 8px filled with stroke color, tooltip above showing value + time.
- Flat zero-line: 1px dashed `--border`, subtle only.

**Stock List Row**
- Height 64px. Logo 40×40 radius 8px. Symbol weight 700 + company name weight 400 below. Right: current price weight 600 + delta chip.
- Delta chip: `--accent-soft` bg + `--accent` text (up) or `--loss-soft` bg + `--loss` text (down). Height 20px, radius 4px, 6px horizontal padding.

**Order Ticket (Buy / Sell)**
- Bottom sheet, radius 24px top, handle.
- Quantity input: large center-aligned numeral, custom number pad below.
- Order summary: estimated cost, fees — `--text-secondary` small.
- Primary button full-width: buy = `--accent` fill "Buy [Symbol]", sell = `--loss` fill "Sell [Symbol]".

**News Card**
- `--bg-elevated` fill, `--shadow-sm`, radius 12px. Thumbnail 80×80 radius 8px right-aligned.
- Headline: weight 600, 14px, 2 lines max. Source + time: `--text-muted` 12px.
- Sentiment tag: optional chip "Bullish / Bearish" in `--accent-soft` / `--loss-soft`.

**Watchlist Row**
- Same structure as stock list row. Swipe-left reveals "Remove" in `--loss` background.

**Buttons**
- Primary Buy: `--accent` fill, white text, radius 12px, height 56px, weight 700.
- Primary Sell: `--loss` fill, white text.
- Secondary: `--border-strong` border, `--text`, transparent fill.

## 5. Motion & Interaction

- Chart draw on screen load: line traces left to right, 700ms `easeOut`.
- Portfolio value: counts up from session open value, 500ms.
- Delta color flip (market open): color transitions over 300ms.
- Scrub: value tooltip slides smoothly, no lag, `requestAnimationFrame` throttled.
- Buy button: scale 0.97 on press, spring release. Success state: fill flashes white then reverts, haptic `notification.success`.
- Tab switching: chart re-draws, axes update, 400ms fade between.

## 6. Mobile-Specific Layout Rules

- Portrait-only lock recommended for order screens (prevents accidental taps in landscape).
- **Stock detail page:** full-screen with sticky chart at top, scrollable content below (stats, news, similar stocks).
- **Thumb zone:** Buy/Sell CTA always within 120px of bottom safe area.
- Ticker search: full-screen overlay, keyboard up, results list immediately below search bar.
- Real-time price updates: number fades briefly (200ms opacity 0.5) then returns — signals live data without jarring.
- Safe-area insets on all edges. Market-hours indicator in status area.

## 7. Claude Design Prompt

```
Build a [screen name, e.g. "Stock detail screen"] for a mobile trading app
using the attached DESIGN.md.

Platform: [iOS / Android / React Native].
Screen: 390×844.

Data:
  Stock: AAPL · Apple Inc.
  Price: $213.74 · Delta: +$4.21 (+2.01%) · Time frame: 1D
  Chart: upward trend, intraday, peak at 2:15 PM
  Key stats: Market cap $3.26T, P/E 33.2, 52W High $220.20, Low $164.08
  News: 2 recent headlines

Render:
  • Sticky chart header (price + delta + timeframe tabs)
  • Hero line chart, 1D, scrub state showing 11:30 AM hover
  • Stats grid (2×3)
  • News cards (2 items)
  • Sticky bottom bar: "Buy AAPL" green + "Sell" secondary

Use only DESIGN.md tokens. Green only for positive delta and CTA.
```
