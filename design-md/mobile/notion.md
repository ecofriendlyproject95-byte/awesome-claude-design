# Notion — Minimal Productivity Mobile

Reference DESIGN.md for a soft-white mobile productivity aesthetic: icon-free navigation, block-based content, gesture-first editing, zero distraction chrome.

## 1. Visual Theme & Atmosphere

Minimal productivity. The page is the product — everything else recedes. Soft white canvas, no card borders, no drop shadows on the main content. Type carries all visual hierarchy. Gestures replace buttons: swipe to indent, tap-hold to reorder, pull to close. It feels like a physical notebook that happens to sync.

Mood: focused, quiet, trustworthy. Notion's mobile app is the absence of distraction.

## 2. Color Palette & Roles

```
--bg:              #ffffff
--bg-secondary:    #f7f7f5   /* sidebar, hover, secondary surfaces */
--bg-hover:        #efefec
--bg-selection:    #d3e4f7   /* text selection, block highlight */
--surface:         #ffffff
--sidebar-bg:      #f7f7f5

--text:            #191919   /* primary content */
--text-secondary:  #73726e   /* metadata, subtitles */
--text-muted:      #9b9a97   /* placeholders, hints */
--text-placeholder: #c1c0bb

--accent:          #2382e2   /* links, selection handles, toggle active */
--accent-hover:    #1a6dca
--accent-soft:     #e7f0fb

--inline-code-bg:  #f1f0ee
--inline-code-text:#e03e2d
--callout-bg:      #f7f7f5

--border:          #e9e9e7
--border-subtle:   #f1f1ef

/* Block-type accent dots (sidebar icons) */
--page-icon:       #191919
--db-icon:         #2382e2
--todo-checked:    #2382e2
--todo-unchecked:  #d3d3cf
```

Rule: No decorative color. Color only carries semantic meaning — link, selection, checked state. Never use accent for section headers or card borders.

## 3. Typography Rules

- **Page title:** `Inter` or system-ui, weight 700, 28–32px, `--text`, line-height 1.2.
- **H1:** weight 600, 22px. H2: weight 600, 18px. H3: weight 600, 16px.
- **Body / paragraph:** weight 400, 16px, line-height 1.6, `--text`. Max width 70ch on desktop; full width on mobile.
- **Caption / metadata (last edited, created by):** weight 400, 12px, `--text-secondary`.
- **Inline code:** `JetBrains Mono`, fallback `Courier New`, 14px, `--inline-code-bg` background, `--inline-code-text`.
- **Database cell text:** weight 400, 14px.

Mobile type scale: 11 / 12 / 13 / 14 / 16 / 18 / 22 / 28 / 32.

## 4. Component Stylings

**Page Editor (main content area)**
- No visible chrome. Content starts 16px from edges. Page title at top, body below.
- Block cursor: 2px `--accent` animated pulse.
- Block handle (⠿): appears on hover/long-press left of block, `--text-muted`. Drag-to-reorder with haptic `impact.light`.
- Block toolbar (bold, italic, link, code, color, comment): floats above selection, `--bg` fill, `--shadow-modal`, radius 8px.

**Sidebar (slide-in from left)**
- Width: 300px on tablet, full-screen on mobile.
- Page tree: 32px row height. Indent 16px per level. Icon 16px + title.
- Active page: `--bg-hover` background.
- Workspace switcher at top: avatar + workspace name, chevron.
- Add page button: dashed border `--border`, `--text-muted`, radius 6px.

**Database Views (Table / Board / Calendar)**
- Table: `--border` row separators, 36px row height, sticky first column, property chips in cells.
- Board (Kanban): columns 240px, `--bg-secondary` column bg, card `--bg` with `--border`, radius 6px.
- Property chips: 22px height, radius 3px. Status (select): tinted bg + text matching the option color.

**Todo / Checkbox Block**
- Unchecked: 16px circle border 2px `--todo-unchecked`.
- Checked: filled `--todo-checked`, white checkmark, label `--text-secondary` + strikethrough.
- Tap animation: checkbox scale 1 → 1.3 → 1, 200ms.

**Slash Command Menu**
- Appears inline at cursor. `--bg` card, `--shadow-modal`, radius 8px, 320px wide.
- Items: 32px rows, icon 20px left, label weight 500 14px, keyboard shortcut `--text-muted` right.
- Filter by typing — fuzzy match, highlight match in blue.

**Inline Mention (@page, @person, @date)**
- Chip: `--inline-code-bg` bg, `--text` or `--accent`, radius 4px, 2px horizontal padding.
- Hover: underline dashed `--text-secondary`.

## 5. Motion & Interaction

- Page open: `translateX(12px)` → 0, opacity 0→1, 200ms `easeOut`. No slide animation on mobile (direct appearance, 120ms).
- Block reorder: ghost clone follows finger, destination row shifts with spring animation.
- Sidebar: slide from left, 280ms `cubic-bezier(0.3, 0, 0, 1)`. Backdrop dim `rgba(0,0,0,0.2)`.
- Check todo: checkbox scale pulse, subtle confetti on last item in list.
- Toggle block: chevron rotates 90°, content height animates, 200ms `easeInOut`.
- Keyboard appear: content area scrolls to keep cursor visible, 180ms.

## 6. Mobile-Specific Layout Rules

- **Floating toolbar:** when keyboard is up, formatting toolbar docks above keyboard (not floating). 48px tall, full-width.
- **Swipe gestures:** swipe right on block → indent. Swipe left → dedent. Long-press → block menu.
- **Back navigation:** swipe from left edge → parent page. No back button in header.
- **Page header:** emoji icon 64px, title, cover image (optional, 160px tall). Collapses on scroll.
- Safe-area insets on all edges.
- Offline indicator: top banner `--warning-bg` with cloud-off icon. Never blocks content.

## 7. Claude Design Prompt

```
Build a [screen name, e.g. "Page editor screen"] for a mobile productivity app
using the attached DESIGN.md.

Platform: [iOS / Android / React Native / web mobile].
Screen: 390×844.

Content:
  Page title: "[Title]"
  Page icon: [emoji or placeholder]
  Blocks:
    - H2: "[Section 1]"
    - 3 paragraph blocks with placeholder text
    - Bulleted list (3 items)
    - Todo list (2 checked, 1 unchecked)
    - Inline code block

Show:
  • Floating block toolbar (bold, italic, link, code, mention active)
  • Block handle on paragraph 2 (hover state)
  • Keyboard up, formatting toolbar docked above keyboard

Use only DESIGN.md tokens. No decorative colors. Accent on links and selection only.
```
