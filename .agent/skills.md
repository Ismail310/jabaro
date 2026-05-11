# SKILLS: jabaro Landing Page — AI Coding Instructions

## Role
You are an expert frontend developer and UI/UX designer. Your task is to build a **professional, dark-themed landing page** for "jabaro" — an autonomous security and inspection robot. Follow these skills precisely.

---

## Skill 1: File Structure
- Output: ONE single HTML file (`index.html`)
- Embed ALL CSS inside `<style>` tags in `<head>`
- Embed ALL JavaScript inside `<script>` tags before `</body>`
- No external JS libraries except Google Fonts (via `<link>`)
- Use semantic HTML5 tags: `<header>`, `<section>`, `<nav>`, `<footer>`, `<article>`

---

## Skill 2: Color System (CSS Variables)
Define at `:root` level. Always use these variables, never hardcode colors:

```css
:root {
  --bg-primary: #0a0a0f;
  --bg-secondary: #0d1117;
  --bg-card: #111827;
  --accent-cyan: #00d4ff;
  --accent-green: #00ff88;
  --accent-red: #ff4444;
  --text-primary: #f0f0f0;
  --text-secondary: #8b949e;
  --border: rgba(0, 212, 255, 0.2);
  --glow-cyan: 0 0 20px rgba(0, 212, 255, 0.3);
  --glow-green: 0 0 20px rgba(0, 255, 136, 0.3);
}
```

---

## Skill 3: Typography Rules
- Import from Google Fonts: `Rajdhani` (headings, weights 600+700) + `JetBrains Mono` (code/tech labels) + `Inter` (body text)
- `h1`: Rajdhani, 700, uppercase, letter-spacing: 0.05em
- `h2`: Rajdhani, 600, color: var(--accent-cyan)
- Body: Inter, 400, color: var(--text-secondary)
- Code/badges: JetBrains Mono, color: var(--accent-green)
- NEVER use system fonts for main content

---

## Skill 4: Required Page Sections (in order)

### Section 1 — NAV BAR
- Fixed top, blur backdrop (`backdrop-filter: blur(12px)`)
- Left: "jabaro" logo in cyan with a small robot icon (Unicode: 🤖 or SVG)
- Right: links → Overview, Capabilities, Modes, Roadmap + "Get Demo" button (cyan border)
- Mobile: hamburger menu

### Section 2 — HERO
- Full viewport height (`100vh`)
- Background: dark with animated grid lines (CSS grid pattern) + subtle scanline overlay
- Center content:
  - Status badge: `[ SYSTEM ONLINE ]` in green monospace
  - H1: "jabaro" in huge Rajdhani font with cyan glow text-shadow
  - Subtitle: "Autonomous Inspection & Security Platform"
  - Description: 1-2 lines from context
  - Two CTA buttons: "View Capabilities" (filled cyan) + "Watch Demo" (outline)
  - Animated "scroll down" chevron

### Section 3 — OVERVIEW
- Two-column layout: left = text, right = "terminal" mockup (dark box with green text showing live logs)
- Terminal shows fake log lines like:
  ```
  [12:34:56] SYSTEM BOOT... OK
  [12:34:57] YOLO v8 MODEL LOADED
  [12:34:58] CAMERA FEED: ACTIVE
  [12:34:59] TARGET DETECTED: PERSON (conf: 0.97)
  [12:35:00] RECORDING STARTED
  ```
- Terminal text should animate (typewriter effect)

### Section 4 — CORE CAPABILITIES
- Title: "Core Capabilities"
- 6 cards in a 3×2 grid (responsive: 2×3 on tablet, 1×6 on mobile)
- Each card has: icon (SVG or emoji), title, description, colored accent border on hover
- Cards:
  1. 👁️ AI Vision Detection — YOLOv8 + OpenVINO
  2. 🧠 Face Recognition — LBPH Algorithm
  3. 🎯 Target Tracking — Follow mode with distance control
  4. ⚙️ Mecanum Drive — 360° omni-directional movement
  5. 📡 Live Telemetry — UDP + WebSocket streaming
  6. 🛡️ Obstacle Shield — HC-SR04 ultrasonic auto-stop
- Cards animate in on scroll (CSS `@keyframes` + `IntersectionObserver`)

### Section 5 — OPERATIONAL MODES
- Title: "Operational Modes"
- 4 mode cards in a 2×2 grid
- Each card: mode number (01, 02, 03, 04), name, description, use case tag
- Active card highlights in cyan on hover
- Modes: Manual Override / Autonomous Patrol / Follower Mode / Verification Mode

### Section 6 — TECH STACK
- Title: "Under the Hood"
- Horizontal scrolling row of tech badges (pill-shaped)
- Badges: YOLOv8 / OpenVINO / LBPH / Mecanum Wheels / HC-SR04 / UDP / WebSocket / MJPEG
- Each badge: dark background, cyan border, JetBrains Mono font

### Section 7 — STATS BAR
- Full-width dark bar with 4 animated counters:
  - Detection Accuracy: 97%+
  - Response Latency: <50ms
  - Patrol Coverage: 360°
  - Uptime Target: 24/7
- Numbers count up on scroll (JS counter animation)

### Section 8 — ROADMAP
- Title: "Future Evolution"
- Vertical timeline design
- 3 items: Thermal Imaging / SLAM Integration / Audio Intercom
- Each: icon, title, description, "Coming Soon" badge
- Timeline line in cyan/green gradient

### Section 9 — FOOTER
- Dark background
- Left: jabaro logo + tagline `"Securing the perimeter, one frame at a time."`
- Center: nav links
- Right: "System Status: ONLINE" with blinking green dot
- Bottom bar: copyright line

---

## Skill 5: Animation Requirements
- **Hero grid**: CSS animated background grid (moving lines effect)
- **Cards**: fade-in + slide-up on scroll (IntersectionObserver)
- **Terminal**: typewriter effect (JS setInterval)
- **Counters**: count-up animation on scroll
- **Hover effects**: cyan glow on cards, scale(1.02) transform
- **Nav**: smooth scroll to sections
- **Blinking dot**: CSS `@keyframes blink` for status indicators

---

## Skill 6: Responsive Breakpoints
```css
/* Mobile first */
/* Tablet */
@media (min-width: 768px) { ... }
/* Desktop */
@media (min-width: 1200px) { ... }
```
- Mobile: single column, smaller fonts
- Tablet: 2-column grids
- Desktop: 3-column grids, full animations

---

## Skill 7: Performance Rules
- No heavy libraries (no jQuery, no Bootstrap, no React)
- Use CSS transforms instead of position changes for animations
- `will-change: transform` only on animated elements
- Lazy load nothing (single page, all inline)
- Total file size target: under 150KB

---

## Skill 8: Code Quality Rules
- Comment every major section: `/* ===== HERO SECTION ===== */`
- Group CSS: Variables → Reset → Typography → Layout → Components → Animations → Responsive
- Use BEM-like class naming: `.card`, `.card__title`, `.card--active`
- All JS in a single `DOMContentLoaded` listener
- No inline styles in HTML (except dynamic JS-driven ones)

---

## Skill 9: Forbidden Patterns
- ❌ No purple gradients
- ❌ No white backgrounds
- ❌ No Inter as the ONLY font
- ❌ No generic card designs with flat shadows
- ❌ No stock photos or placeholder images
- ❌ No lorem ipsum text
- ❌ No Bootstrap classes

---

## Skill 10: Quality Checklist (verify before finishing)
- [ ] All 9 sections present and populated with real jabaro content
- [ ] CSS variables used everywhere (no hardcoded colors)
- [ ] Terminal typewriter works
- [ ] Counter animation works on scroll
- [ ] Cards animate in on scroll
- [ ] Responsive on mobile (375px) and desktop (1440px)
- [ ] Nav smooth-scroll works
- [ ] No console errors
- [ ] Tagline present in footer
- [ ] "jabaro" name always in Latin script
