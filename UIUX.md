# UIUX.md — ATE UI/UX Design Guide for Claude Code

> This guide is the design authority for the Academic Track Engine.
> Read it before building any screen, component, or interaction.
> Every decision here is justified by ATE's specific context:
> Ugandan secondary school teachers, mobile-first PWA, mixed Android/iOS,
> low-to-medium bandwidth, and a product where **speed and trust** determine adoption.

---

## 0. ATE Design Philosophy

### The One Sentence That Drives Every Decision
> **A teacher should be able to complete any core action in ATE in under 10 seconds, with one hand, while standing at a chalkboard.**

This is not metaphor. It is the functional constraint. Teachers use ATE between lessons, during break time, and on the walk between classrooms. Every screen must be designed for that reality.

### Five Design Truths for ATE

1. **Clarity over cleverness.** When in doubt, make it obvious, not elegant.
2. **Trust is earned through reliability.** Loading states, offline indicators, and error messages must never leave the teacher uncertain about what happened.
3. **The curriculum is the product.** Every screen exists to serve the NCDC syllabus. Never let UI chrome compete with curriculum content.
4. **WhatsApp is the baseline.** Most teachers are highly familiar with WhatsApp. ATE's interaction patterns should feel similarly direct and low-friction.
5. **Data is a gift.** The Student Signal, pace bar, and check-in sentiment are powerful features. Surface data where teachers naturally look — never bury it.

### Tone
Warm, professional, and focused. ATE is not playful or gamified. It is a serious professional tool with a warm, supportive character — the digital equivalent of a trusted colleague, not a chatbot.

---

## 1. Color System

All colors are defined as CSS custom properties. Use these variable names throughout the codebase. Never hardcode hex values in components.

### Brand Palette (ATE Green Scale)

```css
:root {
  /* ATE Green — derived from brand anchor #1B4332 */
  --ate-50:  #F0F7F4;
  --ate-100: #D0EAD8;
  --ate-200: #A3D4B3;
  --ate-300: #6FB88A;
  --ate-400: #3E9C64;
  --ate-500: #2D7A4F;
  --ate-600: #226040;
  --ate-700: #1B4332;   /* ← Brand anchor. Primary brand colour. */
  --ate-800: #143327;
  --ate-900: #0D231B;
  --ate-950: #071510;
}
```

### Semantic Accent Colors

```css
:root {
  /* Gateway topics — orange amber. Visible, urgent, not alarming. */
  --gateway:        #D97706;
  --gateway-light:  #FEF3C7;
  --gateway-dark:   #92400E;

  /* Pace: Behind */
  --pace-behind:        #DC2626;
  --pace-behind-light:  #FEE2E2;

  /* Pace: On Track */
  --pace-on-track:       #16A34A;
  --pace-on-track-light: #DCFCE7;

  /* Pace: Ahead */
  --pace-ahead:       #2563EB;
  --pace-ahead-light: #DBEAFE;

  /* Check-in Sentiments */
  --sentiment-smooth:    #16A34A;  /* Green */
  --sentiment-mixed:     #CA8A04;  /* Amber */
  --sentiment-struggled: #EA580C;  /* Orange */
  --sentiment-skipped:   #6B7280;  /* Gray */

  /* Achievement Levels (UNEB) */
  --level-a: #15803D;  /* Exceptional — strong green */
  --level-b: #0369A1;  /* Proficient — blue */
  --level-c: #A16207;  /* Satisfactory — amber */
  --level-d: #C2410C;  /* Basic — orange */
  --level-e: #B91C1C;  /* Below Expectations — red */
}
```

### Neutral Scale (Green-Tinted)

```css
:root {
  --neutral-50:  #F8FAFA;
  --neutral-100: #F0F4F2;
  --neutral-200: #E2EBE6;
  --neutral-300: #C4D5CA;
  --neutral-400: #97B3A4;
  --neutral-500: #6B8F7D;
  --neutral-600: #4A6B59;
  --neutral-700: #334D3F;
  --neutral-800: #1F3028;
  --neutral-900: #111C16;
  --neutral-950: #080E0B;
}
```

### Light Mode Semantic Tokens

```css
:root {
  --bg-page:        var(--neutral-50);
  --bg-surface:     #FFFFFF;
  --bg-elevated:    var(--neutral-100);
  --bg-overlay:     rgba(27, 67, 50, 0.6);

  --text-primary:   var(--neutral-900);
  --text-secondary: var(--neutral-600);
  --text-tertiary:  var(--neutral-400);
  --text-on-brand:  #FFFFFF;

  --border-subtle:  var(--neutral-200);
  --border-default: var(--neutral-300);
  --border-strong:  var(--neutral-500);

  --brand-primary:    var(--ate-700);
  --brand-hover:      var(--ate-800);
  --brand-subtle:     var(--ate-50);
  --brand-subtle-mid: var(--ate-100);
}
```

### Dark Mode Semantic Tokens

```css
@media (prefers-color-scheme: dark) {
  :root {
    --bg-page:        #0D1F17;   /* Very dark green-tinted background */
    --bg-surface:     #142B1E;   /* Card surfaces */
    --bg-elevated:    #1A3526;   /* Elevated panels, modals */
    --bg-overlay:     rgba(0, 0, 0, 0.75);

    --text-primary:   #F0F7F4;
    --text-secondary: #A3D4B3;   /* Green-tinted secondary text */
    --text-tertiary:  #6B8F7D;
    --text-on-brand:  #FFFFFF;

    --border-subtle:  rgba(163, 212, 179, 0.12);
    --border-default: rgba(163, 212, 179, 0.20);
    --border-strong:  rgba(163, 212, 179, 0.35);

    --brand-primary:  var(--ate-500);   /* Lighter for dark background contrast */
    --brand-hover:    var(--ate-400);
    --brand-subtle:   rgba(27, 67, 50, 0.35);
    --brand-subtle-mid: rgba(27, 67, 50, 0.55);
  }
}
```

**Tailwind config**: Map all `ate-*` and semantic tokens into `tailwind.config.ts` under `theme.extend.colors` and `theme.extend.backgroundColor`. Do not use arbitrary `[]` values for these tokens.

---

## 2. Typography

### Font Stack

ATE uses **Inter** as its single UI font. One font family, one variable file, zero compromise on legibility.

```css
/* In globals.css */
/* Inter variable font — one file covers all weights 100–900 */
@import url('https://fonts.googleapis.com/css2?family=Inter:wght@100..900&family=JetBrains+Mono:wght@400;500&display=swap');

:root {
  --font-body: 'Inter', system-ui, -apple-system, sans-serif;
  --font-mono: 'JetBrains Mono', 'Courier New', monospace;
}
```

**In `tailwind.config.ts`:**
```ts
import { fontFamily } from 'tailwindcss/defaultTheme'

export default {
  theme: {
    extend: {
      fontFamily: {
        sans: ['Inter', ...fontFamily.sans],
        mono: ['JetBrains Mono', ...fontFamily.mono],
      },
    },
  },
}
```

**Why Inter — and only Inter:**
- Designed specifically for user interfaces (Rasmus Andersson, ex-Apple). Tall x-height, generous letter spacing, and exceptional legibility at 12–16px — the exact range ATE uses for lesson plan content, knowledge maps, and pace data on phone screens.
- Variable font: one ~80KB file covers every weight from 400 to 700. No separate font requests, no layout shift from font loading, no bundle overhead.
- Outstanding number and symbol rendering — critical for period counts (`4 periods`), gateway scores, UNEB Achievement Levels A–E, pace percentages (`58%`), and Chemistry/Physics formulas in the Formula Reference.
- Renders excellently in both light and dark modes. Dark mode for evening lesson prep is a stated requirement.
- Neutral and trustworthy without being cold. It matches the serious-but-approachable tone of an NCDC-aligned professional tool — not a consumer app, not a corporate dashboard.
- **JetBrains Mono** — Used only for lesson plan export previews, formula reference code blocks, and structured AI output that benefits from fixed-width rendering. Not used for UI chrome.

### Inter Feature Settings

Enable Inter's optical size and numeric features for sharper rendering:

```css
body {
  font-family: var(--font-body);
  font-feature-settings: 'cv02', 'cv03', 'cv04', 'cv11';
  /* cv02: open 'a', cv03: open 'g', cv04: open 'G', cv11: single-storey 'a' */
  /* These improve legibility at small sizes on mobile screens */
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-rendering: optimizeLegibility;
}

/* Numeric rendering — for pace %, period counts, Achievement Levels */
.numeric {
  font-variant-numeric: tabular-nums;
  font-feature-settings: 'tnum', 'cv02', 'cv03', 'cv04';
  /* tnum: tabular numbers — keeps columns aligned in grade book */
}
```

Apply the `.numeric` class (or Tailwind's `tabular-nums` utility) to: pace percentages, grade book scores, period counts, student signal counts, and any column of numbers.

### Type Scale

```css
:root {
  /* Display — Inter 700–800, large dashboard metrics */
  --text-display-lg: clamp(2rem, 5vw, 3rem);      /* 32–48px */
  --text-display:    clamp(1.5rem, 4vw, 2.25rem);  /* 24–36px */

  /* Headings — Inter */
  --text-h1: 1.5rem;     /* 24px */
  --text-h2: 1.25rem;    /* 20px */
  --text-h3: 1.125rem;   /* 18px */
  --text-h4: 1rem;       /* 16px — body size but weight 600 */

  /* Body */
  --text-body-lg: 1rem;      /* 16px */
  --text-body:    0.9375rem; /* 15px — primary body size */
  --text-body-sm: 0.875rem;  /* 14px */

  /* Label / UI */
  --text-label:    0.8125rem; /* 13px */
  --text-caption:  0.75rem;   /* 12px */
  --text-overline: 0.6875rem; /* 11px — uppercase, tracked */
}
```

### Weight Usage Rules
- `400` — Body text, secondary info, placeholder text
- `500` — UI labels, button text, nav items, chip text
- `600` — Section headings (h3, h4), card titles, topic names in compass
- `700` — Page headings (h1, h2), Today's lesson topic name in dashboard card
- `800` — Large pace percentage displays, large metric callouts only

### Line Height
- Large headings (h1, h2): `1.25`
- Small headings (h3, h4): `1.35`
- Body: `1.6`
- Labels/captions: `1.4`
- Never use `line-height: 1` on any multi-line text.

### Letter Spacing
- Body and headings: Inter's defaults (do not override)
- Overline / ALL-CAPS labels: `tracking-widest` (`0.1em`) — Inter needs extra tracking in uppercase
- Numeric displays (pace %, scores): `tracking-tight` (`-0.01em`) for confident number rendering

---

## 3. Spacing System

Use an 8px base grid. All spacing values must be multiples of 4px. Prefer Tailwind spacing utilities.

```
4px   → gap-1, p-1, m-1    (tight: icon gap, badge padding)
8px   → gap-2, p-2, m-2    (compact: chip spacing, inline items)
12px  → gap-3, p-3, m-3    (default inner padding for small cards)
16px  → gap-4, p-4, m-4    (standard card padding, section gap)
20px  → gap-5, p-5         (medium gap)
24px  → gap-6, p-6         (large card padding, section spacing)
32px  → gap-8, p-8         (major section breaks)
48px  → gap-12             (hero-level spacing)
64px  → gap-16             (page-level vertical rhythm)
```

**Page gutters:** 16px on mobile (standard), 24px on screens ≥ 640px.

---

## 4. Touch Targets & Interaction Zones

ATE is a one-handed, mid-action app. These are non-negotiable minimums.

| Element | Minimum Size | Preferred |
|---------|-------------|-----------|
| Primary CTA button | 44×44px | 48×56px |
| Check-in sentiment button | 52×52px | 60×60px |
| Navigation tab | 48×48px | Full width ÷ 5 |
| Icon-only action | 44×44px | 48×48px |
| List item / card tap | Full width, min 56px height | 64px height |
| Form input | Full width, min 48px height | 52px |
| Chip / tag | min 32px height, 8px h-padding | — |

**Thumb zone mapping (bottom 60% of screen):** Place all primary actions — check-in buttons, the Lesson Plan generate CTA, compass navigation — in the bottom 60% of the viewport. Top content is for reading, not tapping.

**Tap feedback:** Every tappable element must have a visible pressed state (`active:` in Tailwind). Use `active:scale-95` + `transition-transform duration-75` for buttons. Never a state with no response.

---

## 5. Navigation Architecture

### Teacher Navigation (Bottom Bar — 5 tabs)

```
[ Dashboard ]  [ Compass ]  [ + Generate ]  [ Resources ]  [ Chat ]
    Home          Term         (FAB-style)     Curator       Copilot
```

- **Dashboard** — Home. Today's lesson card, pace bar, pending check-in.
- **Compass** — Full-term curriculum view, all topics.
- **+ Generate** — Central FAB (Floating Action Button), expands to: Lesson Plan / Assessment / AoI.
- **Resources** — Resource Curator + saved library.
- **Chat** — Teacher Copilot chat.

**Implementation notes:**
- Bottom nav is fixed, above iOS safe area (`pb-safe`).
- Active tab: `--ate-700` icon + label in light mode; `--ate-400` in dark mode.
- Inactive tabs: `--neutral-400`.
- The central Generate tab must be visually distinct — rounded pill background in `--ate-700`, white icon. 4px taller than sibling tabs.
- Tab labels: 10px, `--font-body`, 500 weight. Always visible. No icon-only tabs (accessibility).

### Student Navigation (Bottom Bar — 3 tabs)

```
[ Ask Socrates ]  [ Resources ]  [ Formula Ref ]
```

### Head Teacher Navigation (Top-level, not bottom bar)

Head teacher arrives at a dedicated dashboard with card-based navigation to each data view. No persistent bottom bar. Use a top app bar with a back button for drill-down views.

### Modals & Bottom Sheets

- Use **bottom sheets** for quick confirmations, filter panels, and share actions. Never full-screen modals for these.
- Use **full-screen modals** (with back button) for the Lesson Plan Generator, Assessment Generator, and AoI Generator — these are creation flows, not overlays.
- Bottom sheets: `rounded-t-2xl`, max 85vh, with drag handle (`h-1 w-10 rounded-full bg-neutral-300 mx-auto mt-3 mb-2`).

---

## 6. Core ATE Components

### 6.1 Check-in Card (Most Critical Component)

The check-in is the highest-frequency teacher interaction. It must feel instant, satisfying, and dismissible.

**Trigger:** Appears as a persistent card on the dashboard until dismissed. Also delivered via WhatsApp.

**Visual spec:**
```
┌─────────────────────────────────────────────────────┐
│  ●  How did [Topic Name] go?               [Dismiss]│
│     Senior 2 Alpha · Biology                        │
│                                                     │
│  [↑ Smooth]  [– Mixed]  [! Struggled]  [» Skip]    │
└─────────────────────────────────────────────────────┘
```
*(Icons in implementation: ThumbsUp / Minus / AlertCircle / SkipForward — see Section 19)*

- Card border-left: 4px solid `--ate-700`
- Background: `--bg-surface`
- Topic name: `--text-h4`, 600 weight, `--text-primary`
- Class/subject: `--text-caption`, `--text-secondary`
- Sentiment buttons: 4 equal-width chips, full card width minus 32px padding
- Each chip: `rounded-full`, `border border-default`, centered icon + label, `60px` height
- Pressed state: background fills with sentiment colour at 15% opacity, border takes full sentiment colour
- After selection: card animates out (slide-down + fade, 200ms). Replaced by a brief toast "Check-in saved ✓"

**Sentiment colour map in buttons:**
- Smooth: hover/active bg `#DCFCE7`, border `--sentiment-smooth`
- Mixed: hover/active bg `#FEF9C3`, border `--sentiment-mixed`
- Struggled: hover/active bg `#FFEDD5`, border `--sentiment-struggled`
- Skipped: hover/active bg `--neutral-100`, border `--sentiment-skipped`

**Animation:** Use Framer Motion `AnimatePresence`. Exit animation: `y: 20, opacity: 0, transition: { duration: 0.2 }`.

---

### 6.2 Pace Bar

The pace bar is always visible on the teacher dashboard. It communicates the most important strategic information the teacher needs.

**Visual spec:**
```
┌──────────────────────────────────────────────────────┐
│  Syllabus Progress                     ● On Track    │
│  ████████████████░░░░░░░░░░░░  58% · 14 topics done  │
│  "3 weeks remain · 7 topics to go"                   │
└──────────────────────────────────────────────────────┘
```

- Progress bar: `h-2.5 rounded-full`, track `--bg-elevated`, fill `--brand-primary`
- `pace_status = 'behind'`: fill `--pace-behind`, status dot + label red, add orange alert icon
- `pace_status = 'ahead'`: fill `--pace-ahead`, status dot + label blue
- `pace_status = 'on_track'`: fill `--pace-on-track`, status dot + label green
- The status label (●  On Track) is `--text-label`, uppercase, tracked, 11px
- Percentage text: `--text-body-sm`, `--text-secondary`
- Subtitle line: `--text-caption`, `--text-tertiary`
- No animation on the bar itself — static representation. Only animate on data change (`transition-all duration-500`).

---

### 6.3 Today's Lesson Card

```
┌──────────────────────────────────────────────────────┐
│  TODAY'S LESSON               [GATEWAY ⚠]            │
│                                                      │
│  Cell Division and Mitosis                           │
│  Biology · Senior 2 Alpha                            │
│                                                      │
│  4 periods · Term 2, Week 6                          │
│                                                      │
│  [Generate Plan]         [View in Compass]           │
└──────────────────────────────────────────────────────┘
```

- "TODAY'S LESSON": `--text-overline`, uppercase, `--text-secondary`, 11px
- Gateway badge: `rounded-full px-2 py-0.5`, bg `--gateway-light`, text `--gateway-dark`, 11px, ⚠ icon 12px. Always top-right of card.
- Topic name: Inter 700, 22px, `--text-primary`
- Subject/Class: `--text-body-sm`, `--text-secondary`
- Period info: `--text-caption`, `--text-tertiary`
- Primary CTA "Generate Plan": filled `--brand-primary`, full-radius pill, white text
- Secondary CTA "View in Compass": ghost button, `--brand-primary` text + border

---

### 6.4 Gateway Topic Badge

Used throughout the app wherever a topic with `gateway_score >= 3` appears.

```tsx
// Gateway badge — always use this exact component
<span className="inline-flex items-center gap-1 px-2 py-0.5 rounded-full
  text-[11px] font-medium tracking-wide
  bg-amber-50 text-amber-800 border border-amber-200
  dark:bg-amber-950/40 dark:text-amber-300 dark:border-amber-800/40">
  <AlertTriangle className="h-3 w-3" />
  Gateway
</span>
```

Never use the word "Warning" — always "Gateway". This is a curriculum term teachers understand from NCDC training.

---

### 6.5 Curriculum Compass Topic Item

Three states. Each topic in the compass list is one of these.

**Completed:**
```
┌──────────────────────────────────────────────────────┐
│  ✓  Cell Division and Mitosis             [SMOOTH 😊] │
│     4 periods · Completed 12 Apr                     │
└──────────────────────────────────────────────────────┘
```
- Left icon: `CheckCircle`, 18px, `--sentiment-smooth` colour
- Sentiment chip: right-aligned, small, uses sentiment colour
- Background: `--bg-surface`; left border: 3px solid `--sentiment-smooth`

**Current (NOW):**
```
┌──────────────────────────────────────────────────────┐  ← shadow-md, border ate-700
│  ▶  Cell Division and Mitosis        [NOW] [GATEWAY]  │
│     4 periods · Started today                        │
│                                                      │
│  Learning outcomes ↓                                 │
└──────────────────────────────────────────────────────┘
```
- Left icon: `Play`, 18px, `--brand-primary`
- `[NOW]` chip: `--ate-700` background, white text, rounded-full, 11px, `font-bold`
- Card: `shadow-md border-2 border-ate-700 bg-surface` — visually elevated above siblings
- Expandable to show learning outcomes (accordion, Framer Motion)

**Upcoming:**
```
┌──────────────────────────────────────────────────────┐
│  ○  Chromosome Structure                [GATEWAY ⚠]  │
│     3 periods · Estimated: 20 Apr                    │
└──────────────────────────────────────────────────────┘
```
- Left icon: circle outline, `--neutral-300`
- Text: `--text-secondary` (slightly muted vs completed)
- Estimated date: italic, `--text-tertiary`
- No left border colour
- Gateway badge if applicable

---

### 6.6 Streaming Response Container

Used for Lesson Plan Generator, Assessment Generator, AoI Generator, Copilot Chat. Claude responses stream in — the UI must handle this gracefully.

**States:**

1. **Idle (form):** Normal form inputs. Generate CTA at bottom.

2. **Loading (pre-first-token):**
   ```
   [ Animated pulse line — 3 lines, staggered — 240ms delay between each ]
   "Generating your lesson plan..."
   ```
   - Skeleton lines: `h-3 rounded-md bg-neutral-200 dark:bg-neutral-800 animate-pulse`
   - Widths: `w-full`, `w-4/5`, `w-3/5` — staggered with `animation-delay`
   - Label: `--text-body-sm`, `--text-secondary`, centered below skeleton

3. **Streaming (tokens arriving):**
   - Text renders character by character (natural from Vercel AI SDK)
   - Add a blinking cursor at the end of streamed text: `inline-block w-0.5 h-4 bg-ate-700 animate-blink ml-0.5`
   - `animate-blink`: `@keyframes blink { 0%,100% { opacity: 1 } 50% { opacity: 0 } }`, 800ms
   - Scroll the container to follow new content automatically
   - Show a "Generating..." subtle label in the top-right of the container

4. **Complete:**
   - Cursor disappears
   - Action bar fades in below: `[Save as PDF]  [Save as DOCX]  [Share to Hub]`
   - Smooth fade-in: `animate-in fade-in duration-300`

5. **Error:**
   - Replace skeleton with: red-bordered card, error icon, "Generation failed — tap to retry"
   - Never show raw API error messages to users

---

### 6.7 Dashboard Quick Actions Grid

```
┌──────────┐  ┌──────────┐
│  📋       │  │  📝       │
│  Lesson   │  │ Assess-  │
│  Plan     │  │  ment    │
└──────────┘  └──────────┘
┌──────────┐  ┌──────────┐
│  🎯       │  │  📚       │
│   AoI    │  │ Resourc- │
│           │  │    es    │
└──────────┘  └──────────┘
```

- 2×2 grid, `gap-3`
- Each cell: `rounded-2xl p-4 bg-surface border border-subtle`, square aspect ratio via `aspect-square`
- Icon: 28px, `--brand-primary`
- Label: `--text-body-sm`, 600, `--text-primary`, below icon
- Tap: `active:scale-95 transition-transform duration-75`
- No hover state on mobile — but add `hover:bg-ate-50 dark:hover:bg-ate-950/30` for tablet/desktop

---

### 6.8 Achievement Level Badge

Used in grade book, assessment generator output, and AoI mark scheme.

```tsx
const levelConfig = {
  A: { label: 'Exceptional',   bg: 'bg-green-50  dark:bg-green-950/40',  text: 'text-green-800 dark:text-green-300',  border: 'border-green-200 dark:border-green-800' },
  B: { label: 'Proficient',    bg: 'bg-blue-50   dark:bg-blue-950/40',   text: 'text-blue-800  dark:text-blue-300',   border: 'border-blue-200  dark:border-blue-800' },
  C: { label: 'Satisfactory',  bg: 'bg-amber-50  dark:bg-amber-950/40',  text: 'text-amber-800 dark:text-amber-300',  border: 'border-amber-200 dark:border-amber-800' },
  D: { label: 'Basic',         bg: 'bg-orange-50 dark:bg-orange-950/40', text: 'text-orange-800 dark:text-orange-300', border: 'border-orange-200 dark:border-orange-800' },
  E: { label: 'Below Exp.',    bg: 'bg-red-50    dark:bg-red-950/40',    text: 'text-red-800   dark:text-red-300',    border: 'border-red-200   dark:border-red-800' },
};
```

Badge renders: `Level A` in large weight + `Exceptional` in smaller text below, colour-coded. Use for any Achievement Level display throughout ATE.

---

### 6.9 Proactive Alert Banner

Fires at the top of the dashboard when a Student Signal, pace risk, or upcoming gateway topic is detected.

```
┌──────────────────────────────────────────────────────────┐
│  [Bell icon]  Student Signal: 8 students searched        │
│               "Mitosis" in the last 48 hours             │
│               [View topic]              [Dismiss]        │
└──────────────────────────────────────────────────────────┘
```

- Background: `--ate-700` (light mode), `--ate-800` (dark mode)
- Text: white
- Icon: 18px, white
- Full-width, no border-radius
- Stacks — multiple alerts stack vertically, max 2 visible, rest collapsed behind a "2 more alerts" CTA
- Dismiss: `×` icon button, 36×36px touch target
- Animation: slides down from top (`y: -40 → 0`, 250ms spring)

---

## 7. Screen-by-Screen Specifications

### 7.1 Onboarding (3 Screens)

Onboarding must feel fast and frictionless. No optional steps. No skip. No "we'll get to that later." The teacher must complete all three screens to use ATE — communicate this upfront.

**Screen 1 — Select Subject & Class**
- Single-select chips for subject (Biology / Physics / Chemistry) — full-width rows, not grid
- Dropdown or scrollable picker for class (S1 Alpha, S1 Beta, S2 Alpha…)
- If teacher teaches multiple subjects: multi-step within this screen, one subject per step
- CTA: "Continue →" — disabled until selection made
- Progress indicator: 3 dots, first active

**Screen 2 — "We are here" — Context Pin**
- Show the full topic list for selected subject + year group, scrollable
- Heading: Inter 700, 20px — "Where are you right now in the syllabus?"
- Subheading: "Tap the topic you are currently teaching"
- Topics listed as tappable rows with term grouping (`Term 1`, `Term 2`, `Term 3` as sticky section headers in `--text-overline`)
- Selected topic: highlighted with `--brand-subtle` bg, `--brand-primary` left border, check icon
- Only one topic selectable at a time
- CTA: "This is my current topic" — disabled until selection
- Progress: dot 2 active

**Screen 3 — Term End Date**
- Heading: "When does this term end?"
- Date picker: native HTML `<input type="date">` with custom styling to match ATE design system. Do not build a custom calendar widget — this adds complexity and the native picker is familiar.
- Pre-fill with a sensible default (end of current Ugandan school term)
- Below: "ATE uses this to calculate your syllabus pace." — small, gray, italic
- CTA: "Start Teaching" — primary button, full-width
- Progress: dot 3 active

**Onboarding completion animation:** Brief celebration — the Today's Lesson card "builds in" with a staggered fade as the teacher lands on the dashboard for the first time.

---

### 7.2 Teacher Dashboard (Home Tab)

This is the screen teachers see most. Every element must earn its place.

**Layout (top to bottom):**
```
[Proactive Alert Banner — conditional]
[App Bar: ATE logo | School name | Notification bell]
[Today's Lesson Card]
[Pace Bar Card]
[Pending Check-in Card — conditional, persists until dismissed]
[Quick Actions 2×2 Grid]
[Bottom Navigation]
```

- App bar: `h-14`, bg `--brand-primary` in light mode (white text), bg `--bg-surface` with `--brand-primary` border-b in dark mode
- App bar does NOT scroll away — it is sticky
- Bottom navigation: fixed, `pb-safe` for iOS safe area

**Scrollable content** sits between app bar and bottom nav. No nested scroll containers.

**Empty state (first launch, after onboarding):** Show a warm welcome message in Inter 600 — "Welcome, [name]. Your first lesson is ready." — with a subtle animated illustration of a chalkboard (SVG, no external image dependency).

---

### 7.3 Curriculum Compass

- Full-screen, bottom-nav tab 2
- Sticky tab bar at the top with 3 tabs: `Term 1 | Term 2 | Term 3`
- Below tab bar: scrollable list of topics in the selected term
- Sticky position at top of list for "current" topic — even while scrolling, the current topic is never lost (use a `position: sticky` mini-indicator or a "Jump to Now" FAB that appears after scrolling past current topic)
- "Jump to Now" FAB: bottom-right, `--brand-primary` bg, white Play icon, `rounded-full p-3`, appears only when current topic is out of view
- Total topic count and covered count displayed below tab bar: "7 of 22 topics · 32%"

---

### 7.4 Lesson Plan Generator

This is the highest-value teacher feature. The UX here must feel like a capable assistant, not a form.

**Layout:** Full-screen modal (push navigation, not overlay)

**Form section:**
- Topic: auto-filled with current topic, but editable. Show `ChevronDown` icon — taps opens compass-style topic picker.
- Duration: segmented control `[1 period] [2 periods] [3 periods] [4 periods]`
- Focus Area: 4 tappable cards in a 2×2 grid (Introduction / Deep Dive / Revision / Assessment), each with a relevant icon and 2-line description
- Context Note: `<textarea>`, placeholder "e.g. Students struggled with chromosome structure last lesson", optional, 3 rows
- Generate button: full-width, `--brand-primary`, pill shape, `h-14`, 600 weight text, 16px

**Post-generation:**
- Generated content rendered in a scrollable section below the form (form collapses to a summary strip)
- Sections render with subtle fade-in stagger as streaming completes: Learning Outcomes → Activity → Resources → Assessment
- Each section: card with an icon and heading, collapsible
- Resources section: each link renders as a tappable row with thumbnail, title, and NCDC alignment score badge
- Action bar (fixed above bottom nav): `[PDF ↓]  [DOCX ↓]  [Share →]  [Save ✓]`

---

### 7.5 Copilot Chat (Teacher)

- Full-screen, bottom-nav tab 5
- Chat history scrollable, newest at bottom
- Teacher messages: right-aligned, `--brand-primary` bubble, white text, `rounded-2xl rounded-br-sm`
- Claude messages: left-aligned, `--bg-elevated` bubble, `--text-primary`, `rounded-2xl rounded-bl-sm`
- When Claude is responding: show 3-dot typing indicator in Claude bubble position
- Input bar: fixed above bottom nav. `rounded-full` input with send button. `p-3`.
- Context strip at the top (below app bar, not scrollable): "📚 Biology · S2 Alpha · Cell Division" — shows Claude what it knows. Tapping expands to show injected context. This builds teacher trust.
- Claude never introduces itself in this context — the first message from the teacher should open into a response, not a greeting.

---

### 7.6 Assessment Generator & AoI Generator

Both follow the same layout pattern as Lesson Plan Generator — full-screen modal, form → streaming output → export/share action bar.

**Assessment-specific inputs:**
- Question count: `[5] [10] [15] [20]` segmented control
- Question type: 3 chips (Multiple Choice / Short Answer / Structured)
- Difficulty focus: slider from "Mixed" to "Level A" (highest difficulty)

**AoI-specific UI:**
- No inputs beyond topic — AoI is always auto-generated from the completion event
- Triggered automatically: bottom sheet appears "Your AoI for Cell Division is ready" with a preview of the scenario title and a "View AoI" CTA
- View → opens full-screen with scenario text, mark scheme accordion, and "Send to Students" primary CTA

---

### 7.7 Resource Curator

- Search bar at top (sticky)
- Below search: filter chips for resource type (`Video | Web | Document | All`)
- Results: vertical list of resource cards
- Each resource card:
  ```
  ┌─────────────────────────────────────────────────┐
  │  [Thumbnail 80×56] │ Title (2 lines)             │
  │                    │ Source · Alignment: 87%     │
  │                    │ [Save]  [Share]             │
  └─────────────────────────────────────────────────┘
  ```
- "Alignment: 87%" — displayed as a small pill, colour from green (80%+) to amber (50–79%) to red (<50%)
- YouTube videos: thumbnail includes play icon overlay
- Saved resources tab: accessible via toggle at top of page

---

### 7.8 Student — Socratic Research Guide

- Single prominent input: `<textarea>` with placeholder "What do you want to understand?"
- Full-width, min 3 rows, `rounded-2xl border-2 border-subtle focus:border-brand-primary`
- Submit: `[Ask →]` pill button below textarea
- **Output — Knowledge Map:**
  ```
  ┌─ PREREQUISITES ──────────────────┐
  │  • Understand cell structure     │
  │  • Know what DNA is              │
  └──────────────────────────────────┘
  ┌─ KEY TERMS TO LOOK UP ───────────┐
  │  Chromosome · Centromere ·       │
  │  Spindle fibres · Cytokinesis    │
  └──────────────────────────────────┘
  ┌─ STAIRCASE QUESTIONS ────────────┐
  │  1. What happens to DNA before   │
  │     a cell divides?              │
  │  2. Why must cells make exact    │
  │     copies of chromosomes?       │
  │  3. What would happen if a cell  │
  │     divided without copying DNA? │
  └──────────────────────────────────┘
  ┌─ RECOMMENDED RESOURCES ─────────┐
  │  [Video]  Mitosis Explained      │
  │  [Doc]    Biology S2 p.47        │
  └──────────────────────────────────┘
  ```
  *(Section header icons: BookOpen / Tag / HelpCircle / BookMarked — see Section 19)*
- Each section: collapsible card, open by default
- No direct answers. If Claude's response drifts toward a direct answer, the prompt builder must reject it — this is a system prompt constraint, not a UI constraint.

---

### 7.9 Head Teacher Dashboard

The head teacher view is data-dense. Use a **card grid layout** on the home screen, each card being a data surface, not a nav item.

**Home cards:**
- Curriculum Coverage Summary — `progress bar per teacher`, sorted by lowest coverage first
- Teacher Activity This Term — `activity score` per teacher (plans generated + check-ins + AoIs sent)
- Cross-Stream Alerts — red-bordered card, count badge. Taps to detail view.
- AoI Score Summary — achievement level distribution bar chart (horizontal bar, stacked)

**Curriculum Coverage Detail:**
- Table view: Teacher | Subject | Class | Coverage % | Pace Status | Gateway Risk
- Gateway Risk column: `-` (no risk) | `⚠ 1 topic` | `🔴 2+ topics`
- Filterable by subject, sortable by coverage %
- Each row tappable → expands to show upcoming gateway topics for that class

**Colour in head teacher data:**
- Never use red for a teacher's data in a way that could feel punitive. Use amber as the primary "needs attention" colour. Red only for genuine student-learning-at-risk scenarios (gateway topics with high successor counts that are severely behind).

---

## 8. Offline UI States

Every screen must have a defined offline state. Teachers will use ATE in classrooms with poor signal.

### Offline Indicator
- Persistent subtle banner when offline: `h-8 bg-amber-500 text-white text-sm font-medium flex items-center justify-center`
- Include a `WifiOff` icon (14px, white) left of the text
- Text: "Offline — saved content is available"
- When online returns: banner changes to green, "Back online — syncing...", disappears after 2 seconds

### Feature-Level Offline States

| Feature | Offline State |
|---------|--------------|
| Lesson Plan Generator | Full-screen message: "Generating lesson plans needs internet. Your saved plans are available below." Show saved plans list. |
| Copilot Chat | Input disabled, message: "Chat needs internet." No empty input shown. |
| Curriculum Compass | Renders from cache. "Showing cached curriculum data" in `--text-caption` below term tabs. |
| Check-in | **Fully functional offline.** Submits to queue. Show "Saved — will sync when online" toast after submission. |
| Resource Curator | Search disabled. "Showing your saved resources" — displays offline-cached saved library only. |
| Formula Reference | **Fully functional offline.** No indicator needed. |
| Grade Book | **View fully available offline.** New score entry: "This will save when you're back online." |

### Sync Feedback
When the device reconnects and queued check-ins sync:
- Toast: "2 check-ins synced" with a `CheckCircle` icon — bottom of screen, above nav, 3-second duration, `--pace-on-track` background

---

## 9. Micro-interactions & Animation

Use Framer Motion for all meaningful animations. CSS transitions for trivial state changes.

### Animation Budget
ATE is used on budget Android phones. Every animation must be justified by UX value, not aesthetics.

| Animation | Tool | Duration | Notes |
|-----------|------|----------|-------|
| Check-in card exit | Framer Motion | 200ms | After sentiment selection. Slide down + fade. |
| Alert banner entry | Framer Motion | 250ms spring | Slides down from top |
| Page transitions (tab switches) | CSS `transition` | 150ms | Fade only. No slide — disorienting on mobile. |
| Bottom sheet open | Framer Motion | 300ms spring | Slides up from bottom |
| Streaming cursor blink | CSS animation | 800ms loop | See Section 6.6 |
| Today card build-in (first launch) | Framer Motion | 400ms stagger | Sections fade in with 80ms delay between |
| Pace bar fill | CSS transition | 500ms ease | On data load |
| Compass NOW indicator pulse | CSS animation | 2s loop | Subtle pulse ring around NOW chip |
| Generate button loading spin | CSS animation | 1s loop | Spinner replaces icon, not full button |

**Never animate:** List items that are already visible. Content that is not user-triggered. Anything that blocks interaction.

### Specific Micro-interaction — Check-in (Most Important)

```
Teacher taps [😊 Smooth]
  ↓ 0ms:     Button depresses (active:scale-95)
  ↓ 75ms:    Background fills with green-50, border becomes green
  ↓ 150ms:   Haptic feedback (navigator.vibrate(30) — Android only)
  ↓ 200ms:   Card begins exit animation (slide down + fade)
  ↓ 400ms:   Card gone. Toast appears: "Check-in saved" with CheckCircle icon
  ↓ 2400ms:  Toast fades out
```

---

## 10. Loading & Skeleton States

Every data-fetching screen must show a skeleton, not a spinner alone.

### Skeleton Patterns

```tsx
// Standard skeleton line
<div className="h-3.5 rounded-md bg-neutral-200 dark:bg-neutral-800 animate-pulse" />

// Card skeleton
<div className="rounded-2xl border border-subtle p-4 space-y-3">
  <div className="h-3 w-1/3 rounded-md bg-neutral-200 dark:bg-neutral-800 animate-pulse" />
  <div className="h-5 w-4/5 rounded-md bg-neutral-200 dark:bg-neutral-800 animate-pulse" />
  <div className="h-3 w-2/3 rounded-md bg-neutral-200 dark:bg-neutral-800 animate-pulse" />
</div>
```

Skeleton structure must match the actual content shape. Dashboard: show 1 today-card skeleton + pace bar skeleton + check-in card skeleton + 2×2 grid skeleton — exactly what will load.

**Stagger delays on skeletons:** Apply `animation-delay` to stagger pulse by 150ms per item. Prevents everything pulsing in sync, which feels mechanical.

---

## 11. Error & Empty States

### Error States

Every error message must answer: **What happened? Why? What can I do?**

Never show:
- Raw API error strings
- Technical error codes
- "Something went wrong" with no action

Always show:
- A human sentence describing what happened ("Couldn't generate your lesson plan")
- A reason if known ("ATE needs internet to generate plans")
- A single, clear action button ("Try Again" or "Go Offline")

Error card pattern:
```
┌──────────────────────────────────────────┐
│                                          │
│        [Icon — 40px, --neutral-400]      │
│                                          │
│    Couldn't generate your lesson plan    │  ← --text-h4
│    Check your internet connection and    │  ← --text-body-sm, --text-secondary
│    try again.                            │
│                                          │
│            [ Try Again ]                 │  ← primary button
│                                          │
└──────────────────────────────────────────┘
```

### Empty States

| Screen | Empty State Message |
|--------|-------------------|
| Resource library | "No resources saved yet. Search the Resource Curator to find curriculum-aligned materials." |
| Grade book | "No AoI scores recorded this term. Send an Activity of Integration to your class to get started." |
| Chat history | "Ask anything about your curriculum, lesson planning, or teaching approaches." (Not empty — show this as a prompt) |
| Head teacher cross-stream alerts | "No cross-stream patterns detected this week. Check back after more check-ins are recorded." |
| Saved lesson plans | "Your generated lesson plans will appear here." + [Generate First Plan] CTA |

Empty states should never use generic illustrations. Use simple, purposeful SVG icons from lucide-react at 48px in `--neutral-300`.

---

## 12. Form Design Standards

ATE has several critical form flows: onboarding, lesson plan generator inputs, assessment generator inputs, grade book score entry.

### Input Fields

```tsx
// Standard ATE input
<input
  className="
    w-full h-12 px-4 rounded-xl
    bg-bg-surface border border-border-default
    text-text-primary text-base font-body
    placeholder:text-text-tertiary
    focus:outline-none focus:border-brand-primary focus:ring-2 focus:ring-brand-primary/20
    disabled:opacity-50 disabled:cursor-not-allowed
    transition-colors duration-150
  "
/>
```

- Always `h-12` (48px) minimum for standard inputs — no shorter fields on mobile
- `rounded-xl` — consistent with card language
- Focus state: `--brand-primary` border + `ring-2` glow at 20% opacity
- Error state: `border-red-500 focus:border-red-500 focus:ring-red-500/20`
- Success state (after validation): `border-ate-500`
- Labels: always above input, never placeholder-only labels
- Error messages: below input in `--text-caption` red, with an `AlertCircle` icon 12px

### Segmented Controls

Used for: duration periods, question count, question type.

```tsx
// Segmented control pattern
<div className="flex rounded-xl border border-border-default overflow-hidden">
  {options.map((opt) => (
    <button
      key={opt}
      className={cn(
        "flex-1 h-10 text-sm font-medium transition-colors duration-150",
        selected === opt
          ? "bg-brand-primary text-white"
          : "bg-bg-surface text-text-secondary hover:bg-bg-elevated"
      )}
    >
      {opt}
    </button>
  ))}
</div>
```

---

## 13. Accessibility Requirements

ATE must be usable by teachers with varying visual abilities. Uganda has high rates of mobile usage in outdoor, high-glare conditions. Design for it.

### Colour Contrast
- All body text on backgrounds: minimum **4.5:1** (WCAG AA)
- Large text (18px+ or 14px+ bold): minimum **3:1**
- Sentiment colours, pace colours, achievement level colours: always paired with an icon or label — never colour alone as the only signal
- Test all states in both light and dark mode

### Typography Accessibility
- Minimum body text: 15px (`--text-body`). Never go below 12px for any interactive label.
- Never set `line-height` below 1.4 on any text block
- Do not use font weights below 400 for any interactive element

### Touch Accessibility
- All touch targets: minimum 44×44px (Section 4)
- Sufficient spacing between adjacent tap targets: minimum 8px gap
- No gestures as the only way to perform an action (swipe-to-complete has a tap alternative)

### Screen Reader
- All icon-only buttons: `aria-label` required
- The sentiment check-in buttons: `role="radio"`, `aria-checked`
- Streaming text: `aria-live="polite"` on the streaming container
- Progress bars: `role="progressbar"`, `aria-valuenow`, `aria-valuemin`, `aria-valuemax`
- Gateway badges: include aria-label "Gateway topic — many future topics depend on this"

### Reduced Motion
```css
@media (prefers-reduced-motion: reduce) {
  * {
    animation-duration: 0.01ms !important;
    transition-duration: 0.01ms !important;
  }
}
```
Framer Motion: use `useReducedMotion()` hook and conditionally disable animations.

---

## 14. Performance Budget

ATE serves teachers on budget Android phones with variable connectivity in Uganda. Every byte matters.

| Metric | Target |
|--------|--------|
| First Contentful Paint | < 1.8s on 4G |
| Time to Interactive | < 3.5s on 4G |
| Largest Contentful Paint | < 2.5s on 4G |
| Total page weight (initial) | < 200KB JS, < 50KB CSS |
| Image assets | WebP only, served via `next/image` |
| Font loading | `display=swap`, preload critical weights |
| Animations | GPU-composited only (`transform`, `opacity`) — never `top`, `left`, `width`, `height` |

### Image Rules
- No decorative images that are not SVG
- All content images: `next/image` with `width`, `height`, and `priority` on above-fold images
- YouTube thumbnails: load lazily, cached by Service Worker (see CLAUDE.md Section 7)
- Avoid `<img>` tags — always `next/image`

### Bundle Rules
- `shadcn/ui` components: import individually, never the full barrel
- Lucide icons: import individually (`import { Check } from 'lucide-react'` not `import * as Icons`)
- Framer Motion: use `LazyMotion` + `domAnimation` features only — do not import the full `motion` bundle

---

## 15. Dark Mode Implementation

ATE supports dark mode via `prefers-color-scheme`. All semantic tokens in Section 1 include dark mode values. The following additional rules apply.

### Dark Mode Specific Rules
- Background hierarchy in dark mode must still be visible: `--bg-page` → `--bg-surface` → `--bg-elevated` must have a minimum 4% luminance difference between each step
- The ATE brand colour shifts from `--ate-700` (#1B4332) to `--ate-500` (#2D7A4F) in dark mode — the dark anchor colour is too dark to read on dark backgrounds
- Gateway badges, sentiment chips, achievement level badges: all defined in Section 6 already include `dark:` variants
- Never invert images in dark mode. SVG illustrations should use the `dark:` class to swap fill colours.
- Cards in dark mode: `bg-bg-surface` with `border border-border-subtle` — no shadows (shadows disappear on dark). Use border instead of shadow for elevation cues.
- The proactive alert banner in dark mode: keep `--ate-800` background with `--ate-200` text — same pattern, slightly lighter green.

### Tailwind dark mode config
```js
// tailwind.config.ts
module.exports = {
  darkMode: 'media', // uses prefers-color-scheme
  // ...
}
```

Do not implement a manual toggle for the pilot. Follow the system setting only.

---

## 16. Responsive Breakpoints

ATE is mobile-first. The breakpoints below are used in Tailwind's standard scale.

| Breakpoint | Size | Usage |
|-----------|------|-------|
| default (mobile) | 0–639px | Primary design target. All layouts designed here first. |
| `sm:` | 640px+ | Slight layout relaxation. Wider cards, more padding. |
| `md:` | 768px+ | Two-column layout for some screens (e.g. Compass + Today card side by side) |
| `lg:` | 1024px+ | Head teacher dashboard uses a 3-column grid. |
| `xl:` | 1280px+ | Not a primary target for pilot. |

**Bottom navigation:** visible on `default` and `sm`. At `md:` and above, consider a left sidebar. For pilot, keep bottom nav at all sizes.

**Display headings:** use `clamp()` values (see Section 2) so they scale smoothly without breakpoint jumps.

---

## 17. Component & Naming Conventions for Implementation

### Tailwind Class Order (enforce via Prettier Tailwind plugin)
`layout → sizing → spacing → typography → colours → border → shadow → effects → states → responsive → dark`

### Component File Naming
```
components/ate/
  CheckInCard.tsx
  PaceBar.tsx
  TodayLessonCard.tsx
  GatewayBadge.tsx
  TopicCompassItem.tsx
  StreamingResponseContainer.tsx
  SentimentChip.tsx
  AchievementLevelBadge.tsx
  ProactiveAlertBanner.tsx
  QuickActionsGrid.tsx
  OfflineBanner.tsx
```

### Shared Rules for All ATE Components
1. Every component accepts `className?: string` for override.
2. Every interactive component has a `disabled?: boolean` prop with consistent visual treatment.
3. No hardcoded colours — always use CSS custom property tokens or Tailwind semantic classes.
4. Every component renders meaningfully without data (skeleton or empty state built-in).
5. Every form component has an `error?: string` prop that triggers error state styling + message display.

---

## 19. Icon System — Lucide

ATE uses **Lucide** as its sole icon library. No other icon library is permitted. No emojis as icons.

**Source:** https://github.com/lucide-icons/lucide

**Installation:**
```bash
npm install lucide-react
```

**Usage — always import individually:**
```tsx
// CORRECT — tree-shakeable, minimal bundle impact
import { CheckCircle, AlertTriangle, Play, BookOpen } from 'lucide-react'

// WRONG — imports entire library
import * as Icons from 'lucide-react'
```

### Icon Size Standards

| Context | Size | Tailwind class |
|---------|------|---------------|
| Navigation tab icons | 22px | `h-5.5 w-5.5` or `size={22}` |
| Card/section heading icon | 20px | `h-5 w-5` |
| Inline with body text | 16px | `h-4 w-4` |
| Inline with label/caption text | 14px | `h-3.5 w-3.5` |
| Empty state illustration | 48px | `h-12 w-12` |
| Alert banner icon | 18px | `h-4.5 w-4.5` |
| Badge/chip icon | 12px | `h-3 w-3` |
| Button icon (paired with text) | 16px | `h-4 w-4` |
| FAB / large action button | 24px | `h-6 w-6` |

All icons must be given a `strokeWidth` of `1.5` unless specified otherwise. The default Lucide `strokeWidth={2}` is too heavy at small sizes on mobile.

```tsx
// Standard ATE icon usage
<CheckCircle size={20} strokeWidth={1.5} className="text-sentiment-smooth" />
```

### ATE Icon Vocabulary

These are the canonical icon assignments across ATE. Use these consistently — never substitute a different icon for the same concept.

| Concept | Lucide Icon | Notes |
|---------|-------------|-------|
| Dashboard / Home | `LayoutDashboard` | Teacher nav tab 1 |
| Curriculum Compass | `Map` | Teacher nav tab 2 |
| Generate / Create | `Plus` | Central FAB tab |
| Resources | `BookMarked` | Teacher nav tab 4 |
| Copilot Chat | `MessageSquare` | Teacher nav tab 5 |
| Topic completed | `CheckCircle` | Compass — completed state |
| Topic current (NOW) | `Play` | Compass — current topic |
| Topic upcoming | `Circle` | Compass — upcoming state, stroke only |
| Gateway topic | `AlertTriangle` | Always in `--gateway` amber colour |
| Pace — on track | `TrendingUp` | Pace bar status |
| Pace — behind | `TrendingDown` | Pace bar status |
| Pace — ahead | `Zap` | Pace bar status |
| Lesson plan | `FileText` | Quick actions, exports |
| Assessment | `ClipboardList` | Quick actions |
| AoI task | `Target` | Quick actions and completion trigger |
| Notification / alert | `Bell` | App bar notification icon |
| Proactive alert | `Bell` with dot indicator | Unread state |
| Student signal | `Users` | Signal alert banner |
| Sentiment: smooth | `ThumbsUp` | Check-in button icon |
| Sentiment: mixed | `Minus` | Check-in button icon |
| Sentiment: struggled | `AlertCircle` | Check-in button icon |
| Sentiment: skipped | `SkipForward` | Check-in button icon |
| Offline | `WifiOff` | Offline banner |
| Syncing | `RefreshCw` | Sync state (animate with `animate-spin`) |
| Sync complete | `CheckCircle` | Sync toast |
| Export PDF | `FileDown` | Export action |
| Export DOCX | `FileDown` | Export action |
| Share | `Share2` | Share to hub |
| Save | `Bookmark` | Save resource |
| Saved | `BookmarkCheck` | Saved state |
| Formula reference | `FlaskConical` | Formula ref nav + icon |
| Grade book | `ClipboardCheck` | Grade book nav |
| Record of Work | `ScrollText` | RoW export |
| Search | `Search` | Resource curator search bar |
| Filter | `SlidersHorizontal` | Resource filter |
| Settings | `Settings` | App settings |
| Logout | `LogOut` | Account menu |
| School | `School` | School name context |
| Subject: Biology | `Microscope` | Subject icon |
| Subject: Physics | `Atom` | Subject icon |
| Subject: Chemistry | `FlaskConical` | Subject icon |
| Achievement Level A | `Trophy` | Grade book, AoI |
| Video resource | `Youtube` | Resource type chip |
| Web resource | `Globe` | Resource type chip |
| Document resource | `FileText` | Resource type chip |
| Error / failed | `XCircle` | Error states |
| Info | `Info` | Informational tooltip |
| Close / dismiss | `X` | Modal close, dismiss |
| Back | `ChevronLeft` | Navigation back |
| Expand | `ChevronDown` | Accordion expand |
| Collapse | `ChevronUp` | Accordion collapse |
| Drag handle | `GripVertical` | Bottom sheet drag handle |
| Jump to now | `Navigation` | "Jump to NOW" FAB in Compass |
| Copy | `Copy` | Copy text action |
| Edit | `Pencil` | Edit action |
| Delete | `Trash2` | Delete action — always red |
| Lock / RLS | `Lock` | Used only in admin/security contexts |

### Icon Colour Rules

- Icons that are standalone (not paired with text) must always have a readable colour — never `currentColor` on a white background unless the parent has a coloured background.
- Sentiment icons in the check-in card use their sentiment colour token when selected, `--text-tertiary` when unselected.
- Navigation icons: `--brand-primary` when active, `--neutral-400` when inactive.
- Destructive icons (`Trash2`, `XCircle`): always `text-red-600 dark:text-red-400`.
- Gateway icon (`AlertTriangle`): always `text-amber-600 dark:text-amber-400`.
- Never colour icons with hardcoded hex — always use a Tailwind colour utility or semantic token class.

### Animated Icons

Only two icons should ever animate in ATE:

1. `RefreshCw` during sync: `className="animate-spin"` — 1s linear infinite
2. `Bell` when a new alert arrives: brief `animate-bounce` for 600ms, then static

No other icon animations. Do not use Framer Motion on icons.



- **Use emojis anywhere in the UI.** No emojis in buttons, labels, headings, toast messages, empty states, onboarding copy, chat bubbles, or any other surface. All visual indicators must use Lucide icons (see Section 19). Emojis render inconsistently across Android and iOS devices and undermine the professional tone of ATE.
- Use purple, indigo, or violet anywhere. ATE is green.
- Use generic placeholder illustrations or stock icon packs not in lucide-react.
- Put primary CTAs at the top of the screen.
- Use `overflow: hidden` on scroll containers — this breaks iOS momentum scroll.
- Animate `height` — always animate `max-height` or use `transform: scaleY`.
- Show a spinner with no text label — always include "Loading..." or a descriptive message.
- Use raw `<img>` tags for content images.
- Let a streaming response container jump/reflow layout as content arrives.
- Show a blank white screen between route transitions — always fade or maintain content.
- Render raw Markdown from Claude without parsing it (use a Markdown renderer like `react-markdown`).
- Use placeholder text as the only label for form fields.
- Design for desktop first and then shrink to mobile.