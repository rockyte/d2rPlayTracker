# Diablo II: Resurrected — Interactive Playthrough Guide

A complete, self-contained HTML walkthrough for Diablo II: Resurrected Normal difficulty with interactive tracking features.

![Guide Preview](https://img.shields.io/badge/Diablo_II-Resurrected-8B0000?style=for-the-badge&logo=diablo&logoColor=gold)
![HTML](https://img.shields.io/badge/Single_File-HTML%2FCSS%2FJS-C9A84C?style=for-the-badge)
![No Dependencies](https://img.shields.io/badge/Dependencies-None-4CAF50?style=for-the-badge)

## Features

### 🗺️ Complete Normal Walkthrough
- All 5 acts with zone-by-zone progression and directional tips
- Every quest documented with objectives, rewards, and pro tips
- Color-coded quest types: mandatory, important rewards, and optional
- Waypoint locations marked throughout
- Boss fight strategies for Andariel, Duriel, Mephisto, Diablo, and Baal
- **Inline zone checkmarks** to track your exact position in the walkthrough
- **Expand/Collapse All** button for quick navigation

### ✅ Quest Tracker (Right Sidebar)
- 22 quests across all 5 acts with clickable checkboxes
- Progress bar showing overall completion percentage
- Organized by act with color-coded headers
- State persists in localStorage between sessions
- **Confirmation dialog** before resetting progress

### 🔶 Rune Inventory (Left Sidebar)
- Grid of 20 low-level runes (El through Lem)
- Click to collect, hover for +/- controls
- Tracks count per rune type
- **Rune upgrade indicator** — when you have 3+ of a rune, an upgrade button appears (3-to-1 Cube recipe)
- Persistent storage

### ⚔️ Runeword Builder (Left Sidebar)
- 12 essential low-level runewords with interactive socket displays
- Each socket visually shows whether you own the required rune (green) or need it (red dashed)
- Real-time "Can Craft" / "Need Runes" status based on your rune inventory
- Includes: Steel, Stealth, Leaf, Ancient's Pledge, Spirit, Lore, Insight, Rhyme, and more

### 🧊 Cube Recipe Quick-Reference (Left Sidebar)
- Rune upgrade recipes (3-to-1 for El through Shael)
- Socket recipes for weapons, armor, helms, and shields
- Gem upgrades and useful recipes (rerolls, rejuvs, Token of Absolution)

### 🗡️ Mercenary Guide (Left Sidebar)
- All 4 mercenary types with auras and abilities
- Act 2 Desert Mercenary highlighted as recommended pick
- Detailed descriptions of strengths and use cases

### ⚡ Breakpoint Tables (Left Sidebar)
- FCR (Faster Cast Rate) breakpoints for all 7 classes
- FHR (Faster Hit Recovery) breakpoints for common classes
- IAS (Increased Attack Speed) notes for common weapon types

### 💾 Save / Load Progress (Left Sidebar)
- **Export** all progress (runes, quests, zone checkmarks) as a JSON file
- **Import** a previously exported file to restore progress
- Transfer data between devices or back up before clearing browser data

### 🎬 Embedded Video Guides
- MrLlamaSC beginner tutorials and map knowledge guides
- Expandable YouTube embeds integrated into each act

### 🔝 UX Polish
- **Scroll-to-top button** — floating button appears after scrolling down
- **Active act highlighting** — the act nav bar highlights the act you're currently viewing
- **Reset confirmations** — confirmation dialogs prevent accidental data loss
- **Toast notifications** — subtle feedback for actions (exports, upgrades, resets)
- **Accessibility** — ARIA labels, keyboard navigation (Tab, Enter, Space) for rune grid, quest checkboxes, and zone checkmarks

## Runewords Included

| Runeword | Level | Runes | Type | Why It's Good |
|----------|-------|-------|------|---------------|
| Steel | 13 | Tir + El | 2os Sword/Axe/Mace | Best early melee weapon |
| Nadir | 13 | Nef + Tir | 2os Helm | Cloak of Shadows charges |
| Stealth | 17 | Tal + Eth | 2os Body Armor | Best starter armor in the game |
| Leaf | 19 | Tir + Ral | 2os Staff | Amazing for Fire Sorc/Druid |
| Ancient's Pledge | 21 | Ral + Ort + Tal | 3os Shield | Free runes from Act 5 quest |
| Zephyr | 21 | Ort + Eth | 2os Bow/Xbow | Great for Amazons |
| Holy Thunder | 23 | Eth + Ral + Ort + Tal | 4os Scepter | Paladin elemental powerhouse |
| Strength | 25 | Amn + Tir | 2os Melee Weapon | Crushing Blow + Life Steal |
| Spirit | 25 | Tal + Thul + Ort + Amn | 4os Sword/Shield | God-tier caster item |
| Lore | 27 | Ort + Sol | 2os Helm | +1 All Skills — best Normal helm |
| Insight | 27 | Ral + Tir + Tal + Sol | 4os Polearm/Staff | Meditation Aura = unlimited mana |
| Rhyme | 29 | Shael + Eth | 2os Shield | Cannot Be Frozen + MF |

## Usage

### Local
Just open `D2R_Interactive_Guide.html` in any modern browser. No server, no build step, no dependencies.

### GitHub Pages
1. Push this repo to GitHub
2. Go to **Settings → Pages**
3. Set source to **main branch**
4. Access at `https://yourusername.github.io/repo-name/D2R_Interactive_Guide.html`

## Technical Details

- **Single file** — all HTML, CSS, and JavaScript in one file
- **Zero dependencies** — no frameworks, no npm, no build tools
- **Persistent state** — uses `localStorage` for rune inventory, quest progress, and zone checkmarks
- **Export/Import** — JSON-based backup and restore for all progress data
- **Responsive** — 3-column layout on desktop, mobile sidebar toggles on smaller screens
- **Accessible** — ARIA attributes, keyboard navigation, focus management
- **IntersectionObserver** — active act highlighting as you scroll
- **Google Fonts** — Cinzel (headings), Crimson Text (body), JetBrains Mono (UI elements)

## Credits

- Video guides by [MrLlamaSC](https://mrllamasc.com)
- Written references from [Maxroll.gg](https://maxroll.gg/d2), [Fextralife Wiki](https://diablo2.wiki.fextralife.com/Walkthrough), and [PureDiablo](https://www.purediablo.com/strategy/diablo-2-quests-guide)

## License

This is a fan-made guide for personal use. Diablo II: Resurrected is a trademark of Blizzard Entertainment.

---

*Stay a while and listen.* 🔥
