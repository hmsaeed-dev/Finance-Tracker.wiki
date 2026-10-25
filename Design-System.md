*Last updated: March 2026*

# Design System & UI Specifications

The visual identity of HMS Tracker reflects intentional capital stewardship. Designed with a **Dark Mode First** philosophy, the palette evokes premium fintech precision through high-contrast typography, deep navy background planes, and warm gold accents.

---

## 1. Visual Philosophy & Materiality

- **Capital as Energy:** Money is not passive static ledger text; it is active deployed energy. Key figures command immediate visual hierarchy through monospace weight and gold highlights.
- **Tactile Feedback:** Buttons, cards, and modal sheets utilize subtle press-scaling (`transform: scale(0.98)`) and border transitions to feel physical and responsive on touchscreens.
- **Restraint & Dignity:** Zero flashy animations, gratuitous skeleton loaders, or neon gradients. Visual cues are reserved for state changes and financial momentum.

---

## 2. Color System & Design Tokens

Defined in `css/base/variables.css` as native CSS custom properties:

| Design Token | Hex Code | Visual Swatch Role | Strategic Usage |
|---|---|---|---|
| `--color-bg-primary` | `#1A1A2E` | Deep Navy | App shell and full-bleed viewport background |
| `--color-bg-secondary` | `#16213E` | Midnight Navy | Card containers, list items, modal surfaces |
| `--color-bg-tertiary` | `#0F3460` | Elevated Navy | Form inputs, segmented tabs, progress tracks |
| `--color-accent` | `#C9A84C` | Polished Gold | Hero capital numbers, active navigation, primary CTAs |
| `--color-accent-soft` | `#F5DFA0` | Soft Gold | Positive velocity labels, secondary highlights |
| `--color-text-primary` | `#F0EAD6` | Warm Bone White | High-readability headings, primary data strings |
| `--color-text-secondary` | `#A8A8B3` | Muted Silver | Field labels, timestamps, metadata, helper copy |
| `--color-success` | `#10B981` | Emerald Green | Positive capital velocity, completed goals, on-pace badges |
| `--color-danger` | `#EF4444` | Crimson Red | Negative velocity, overdue goals, deletion actions |
| `--color-warning` | `#F59E0B` | Warm Amber | Stale exchange rates, urgent deadlines (<30 days) |

---

## 3. Typography & Numerical Hierarchy

| Role | Font Family | Weight | Size Range | Tracking / Transform |
|---|---|---|---|---|
| **Body & UI Copy** | `Sora`, sans-serif | 400 / 500 | `1.0rem` (16px) | Normal |
| **Section Headings** | `Sora`, sans-serif | 600 / 700 | `1.125rem` – `1.75rem` | `-0.02em` |
| **Hero Capital Figure** | `JetBrains Mono`, monospace | 700 | `clamp(1.875rem, 8vw, 2.75rem)` | `-0.03em` tabular |
| **Standard Amounts** | `JetBrains Mono`, monospace | 600 / 700 | `0.875rem` – `1.375rem` | Tabular numbers |
| **Small-Caps Labels** | `Sora`, sans-serif | 600 | `0.6875rem` (11px) | `+0.08em` uppercase |

---

## 4. Spatial Geometry & Sizing Scales

### Spacing Scale
```css
--space-xs:  4px;   /* Micro-spacing inside badges and pills */
--space-sm:  8px;   /* Gap between input labels and controls */
--space-md:  16px;  /* Standard container padding and grid gaps */
--space-lg:  24px;  /* Inter-section breathing room */
--space-xl:  32px;  /* Hero card separation */
--space-2xl: 48px;  /* Viewport edge clearance */
```

### Corner Radii
```css
--radius-sm:   8px;    /* Text inputs, pill buttons, toast cards */
--radius-md:   12px;   /* Standard asset cards, balance summaries */
--radius-lg:   20px;   /* Bottom sheet modals, full-bleed containers */
--radius-full: 9999px; /* Floating action button (FAB), circular indicators */
```

---

## 5. UI Components & Layout Patterns

### Capital Hero Card
- **Structure:** Anchors the top of the `#dashboard` view.
- **Accents:** 2px top gradient accent line (`linear-gradient(90deg, #C9A84C, transparent)`).
- **Metric Stack:** Small-caps `YOUR CAPITAL TODAY` label, followed by the large `JetBrains Mono` net worth figure, an inline velocity pill (`▲ +Rs 1,200/day`), and an integrated 30-day SVG sparkline.

### Goal Progress Ring (SVG)
- **Geometry:** 44×44px viewBox, stroke width 3.5px, radius 18px ($2\pi r \approx 113.1$ circumference).
- **State Coloring:**
  - $\ge 70\%$: Emerald Green (`--color-success`)
  - $30\% – 69\%$: Amber (`--color-warning`)
  - $< 30\%$: Crimson (`--color-danger`)
- **Centered Text:** Dynamic percentage integer positioned at the ring center. Fully accessible via SVG `role="img"` and `aria-label`.

### Floating Action Button (FAB)
- **Positioning:** Fixed center-bottom above the navigation bar with safe-area notch offset.
- **Aesthetic:** High-contrast gold circle with a dark navy `+` icon, encircled by a diffused gold drop shadow (`0 8px 24px rgba(201, 168, 76, 0.35)`).
- **Interaction:** Smoothly rotates 45° into an `×` dismiss glyph when the Quick Log modal activates.

### Bottom Sheet Modal
- **Behavior:** Slides upward from viewport bottom with `backdrop-filter: blur(8px)`.
- **Handle:** Stylized CSS `::before` drag handle indicating tactile swipe-to-dismiss behavior.
- **Constraints:** Maximum height capped at `90dvh` with `overscroll-behavior: contain` to prevent underlying page bounce.

### Toast Notification System
- **Positioning:** Slides downward from viewport top with auto-dismiss after 3000ms.
- **Status Indicators:** 3px solid left accent border corresponding to status: Green (Success), Red (Error), Amber (Warning), Gold (Info). Accessible via `role="status"` and `aria-live="polite"`.

---

**Related:** [[Financial-Calculations]] · [[Product-Vision]] · [[Architecture]]
