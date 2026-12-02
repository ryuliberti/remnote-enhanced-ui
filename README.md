# Enhanced UI

A sleek dark frosted-glass theme for RemNote Desktop & Web designed around floating glass cards, crisp sapphire accents, tactile micro-interactions, and native-grade 60 FPS performance.

> **Requirement:** Enable **Dark Mode** in RemNote (**Settings → Interface → Dark**) for the intended appearance.

## Key Features

- **Floating 3-Panel Glass Layout:** Separated left sidebar, top header bar, and document body cards framed by subtle specular glass borders over a deep midnight gradient canvas.
- **Frosted-Glass Overlays:** Translucent blur surfaces for the Floating Formatting Toolbar, Dropdown Menus, Popups, Tooltips, Omnibar Search, and Confirmation Modals.
- **Complete App Coverage:** Consistently styled across:
  - Document Editor (refined typography, code blocks, inline code, clozes, highlights, and left-gutter `+` / `▸` / `⋮⋮` controls)
  - Folders & **Documents & Folders** (`All Notes`, search, filters, and preview panel)
  - **Upload Popup** & **Search Popup**
  - **Flashcards Home**, **Card Table**, **Stats & Heatmap**, and **Exam Calendar**
  - **AI Tutor** & **Study Plan** right sidebar
  - **Beautiful Queue** review screen & **Edit Bullet** mode
- **Built for Performance:** Engineered specifically for Chromium/Blink without heavy `:has()` invalidations or expensive per-frame text/layout bottlenecks — delivering smooth 60 FPS scrolling on large expanded documents and pixel-synced sidebar resizing.

## Screenshots

<!--
Upload your screenshots into a `screenshots/` folder in this repository
(https://github.com/ryuliberti/remnote-enhanced-ui) and uncomment the lines below:

![Document Editor](https://raw.githubusercontent.com/ryuliberti/remnote-enhanced-ui/main/screenshots/editor.png)
![Flashcards & Queue](https://raw.githubusercontent.com/ryuliberti/remnote-enhanced-ui/main/screenshots/flashcards.png)
![AI Tutor](https://raw.githubusercontent.com/ryuliberti/remnote-enhanced-ui/main/screenshots/ai-tutor.png)
-->

## Customization & Fonts

All primary colors, radii, gaps, blur levels, and interaction speeds are exposed as CSS custom properties in `:root`, so you can override any token using RemNote's Custom CSS Powerup.

- **Fonts:** Uses `Geist` (UI/body) and `JetBrains Mono` (code) if installed locally on your system, and falls back gracefully to `Inter`, `system-ui`, and native monospace fonts with zero external network requests.

## Privacy & Safety

- **100% Pure CSS:** Contains zero JavaScript, requires zero permissions (`requiredScopes: []`), and makes zero external network requests or tracking calls.

## Troubleshooting

If you ever need to temporarily disable all custom themes/CSS in RemNote, open:
`https://www.remnote.com/notes?disableCustomCSS`
