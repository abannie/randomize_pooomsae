# Poomsae Randomizer

A mobile-friendly web app that randomizes Taegeuk poomsae forms for state taekwondo competition practice. One big button, one big result — optimized for dojang/gym visibility.

## How to Use

Open `index.html` in any browser. No installation or build tools required.

1. Click **🎲 RANDOMIZE** to get a random poomsae form
2. Click the **⚙ gear icon** to open settings and change your belt level
3. The app remembers your belt selection between sessions

---

## Plan

### Problem
Competitors at the state taekwondo competition need a quick way to randomize which poomsae form to practice. Each belt level has a specific set of forms that may be called during competition, and practitioners benefit from drilling them in random order.

### Goals
- Provide instant, one-tap randomization of poomsae forms
- Support all belt levels with correct competition form assignments
- Be usable on any device (phone, tablet, gym TV) without installation
- Display results in large, readable text visible across a dojang

---

## Decisions Made

### Technology: Single-file HTML/CSS/JS
- **Why:** Maximum portability — no build tools, no dependencies, no server needed
- **Trade-off:** Slightly less organized than a framework-based app, but for this scope it's ideal
- **Benefit:** Can be opened from a USB drive, emailed, or hosted on GitHub Pages with zero setup

### Belt Preset System (not free-form)
- **Why:** Competition form assignments are standardized; presets prevent user error
- **Includes Custom mode:** For edge cases or non-standard practice sessions
- **Form assignments per belt:**

| Belt | Forms |
|------|-------|
| Yellow | Taegeuk 1, 2 |
| Green | Taegeuk 1, 2, 3, 4 |
| **Blue (default)** | **Taegeuk 3, 4, 5, 6** |
| Red | Taegeuk 4, 5, 6, 7, 8 |
| Black | Taegeuk 1–8 + Koryo |

### No Back-to-Back Repeats
- **Why:** Getting the same form twice in a row feels broken and wastes practice time
- **How:** The randomizer filters out the last-shown form before picking

### Dark Theme with Belt-Color Accents
- **Why:** Dark backgrounds with high-contrast text are easier to read in gym lighting
- **Belt colors change dynamically:** Yellow (#FFD600), Green (#4CAF50), Blue (#2196F3), Red (#F44336), Black (#757575)

### localStorage Persistence
- **Why:** Competitors shouldn't have to re-select their belt every time they open the app
- **Stored:** Selected belt and custom form selections

### Korean + Romanized Display
- **Why:** Competitors should learn both the Korean names and be able to read them; judges may call forms by Korean name

---

## Implementation

### Structure
```
randomize_pooomsae/
├── index.html    # Complete self-contained app (HTML + CSS + JS)
└── README.md     # This file
```

### HTML
- Semantic HTML5 with `aria-live` region for screen reader announcements on randomize
- Collapsible settings panel with `aria-expanded` / `aria-hidden` attributes
- Belt preset `<select>` dropdown + checkbox grid for all 9 forms

### CSS
- CSS custom properties (`--accent`) for dynamic belt-color theming
- `clamp()` and `min()` for fluid responsive sizing (320px phone → 1080p TV)
- `color-mix()` for accent color variations (soft text, glows, shadows)
- `@keyframes resultPulse` animation (scale + fade) on form change
- Flexbox layout with `min-height: 100vh` for full-screen feel
- Grid layout for form checkboxes with `auto-fit` columns

### JavaScript
- **Form data:** Array of 9 objects (id, name, korean, romanized)
- **Belt presets:** Object mapping belt names to arrays of form IDs
- **`randomizeForm()`:** Filters out last result, picks random from remaining pool
- **`handleBeltChange()`:** Switches preset, updates checkboxes, changes accent color
- **Custom mode:** Checkboxes become editable; changes tracked independently
- **`saveState()` / `loadState()`:** JSON serialization to localStorage

---

## Future Improvements & Directions

### Near-term Enhancements
- **History log:** Show the last 5–10 randomized forms so practitioners can track what they've done
- **Timer mode:** Auto-randomize every N seconds (configurable) for timed practice drills
- **Sound effect:** Audio cue on randomize (a bell, buzzer, or Korean count) for attention in noisy gyms
- **Fullscreen mode:** One-tap fullscreen for gym TV display

### Content Expansion
- **Palgwe forms:** Add the older Palgwe poomsae set (1–8) used by some schools
- **Black belt dan forms:** Keumgang, Taebaek, Pyongwon, Sipjin, Jitae, Cheonkwon, Hansoo, Ilyeo
- **Form descriptions:** Brief description of each form's meaning and key techniques
- **Video links:** Optional links to reference videos for each poomsae

### Competition Features
- **Judge/caller mode:** Display forms one at a time with a "Next Competitor" flow
- **Round tracking:** Track which forms have been called across multiple competitors to ensure variety
- **Bracket mode:** Assign forms to competitors in a tournament bracket
- **Print mode:** Generate a printable sheet of randomized form assignments for a competition day

### Technical Improvements
- **PWA (Progressive Web App):** Add a service worker and manifest for offline use and "Add to Home Screen" on phones
- **QR code sharing:** Generate a QR code that links to the app for quick sharing at events
- **Accessibility:** Add keyboard shortcuts (e.g., spacebar to randomize) and improve screen reader support
- **Theming:** Light mode toggle for outdoor or well-lit venues
- **Multi-language:** Full Korean UI option for Korean-speaking practitioners

### Analytics & Training
- **Practice tracker:** Log how many times each form has been practiced (stored locally)
- **Weak form focus:** Weight randomization toward forms the practitioner has done less
- **Session summary:** At the end of a practice session, show a summary of forms practiced and time spent
