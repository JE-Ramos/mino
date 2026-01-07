# Mino - UI Specification

**Your career's loyal companion.**

A universal, chat-first portfolio interface that works for any professional.

---

## Design Principles

### 1. Warm, Not Cold
Mino is a Pomeranian - approachable, friendly, loyal. The UI should feel like chatting with a helpful friend, not interrogating a database.

### 2. Progressive Disclosure
Respect people's time. Show the essentials first, let them dig deeper if interested.

### 3. Zero-Friction Conversation
Buttons first, typing second. Most visitors won't want to think of questions.

### 4. Mobile-Native
Design for thumb-reach on mobile. Desktop is the responsive version, not the other way around.

### 5. Personality > Polish
A little charm and character beats pixel-perfect corporate blandness.

---

## Color System

### Primary Palette (Pomeranian Brown)

```css
:root {
  /* Warm Browns */
  --brown-950: #1c0f08;
  --brown-900: #3d2314;
  --brown-800: #5c3a22;
  --brown-700: #7a4f2e;
  --brown-600: #96623a;
  --brown-500: #b27a4a;  /* Primary brand */
  --brown-400: #c99a6a;
  --brown-300: #ddb98a;
  --brown-200: #edd5b0;
  --brown-100: #f7ebd8;
  --brown-50:  #fdf8f3;

  /* Cream (Backgrounds) */
  --cream-50:  #fefcf9;  /* Page background */
  --cream-100: #faf6f0;  /* Card background */
  --cream-200: #f5ede0;  /* Hover states */
  --cream-300: #e8dcc8;  /* Borders */

  /* Semantic */
  --accent-amber:  #f59e0b;  /* CTAs, highlights */
  --accent-orange: #ea580c;  /* Metrics, energy */
  --accent-green:  #65a30d;  /* Success, positive */
  --accent-red:    #dc2626;  /* Errors */
  --accent-blue:   #3b82f6;  /* Links */

  /* Text */
  --text-primary:   #2d1f14;  /* Headings, primary */
  --text-secondary: #6b5344;  /* Body text */
  --text-muted:     #9a8778;  /* Captions, hints */
  --text-inverse:   #fefcf9;  /* On dark backgrounds */

  /* Shadows */
  --shadow-sm: 0 1px 2px rgba(61, 35, 20, 0.05);
  --shadow-md: 0 4px 12px rgba(61, 35, 20, 0.08);
  --shadow-lg: 0 8px 24px rgba(61, 35, 20, 0.12);
}
```

### Dark Mode (Optional)

```css
[data-theme="dark"] {
  --cream-50:  #1a1412;
  --cream-100: #241c18;
  --cream-200: #2e251f;
  --cream-300: #3d322a;
  
  --text-primary:   #f7ebd8;
  --text-secondary: #c99a6a;
  --text-muted:     #9a8778;
}
```

---

## Typography

```css
:root {
  /* Font Families */
  --font-display: 'Bricolage Grotesque', system-ui, sans-serif;
  --font-body: 'Plus Jakarta Sans', system-ui, sans-serif;
  --font-mono: 'IBM Plex Mono', 'Menlo', monospace;

  /* Scale */
  --text-xs:   0.75rem;   /* 12px */
  --text-sm:   0.875rem;  /* 14px */
  --text-base: 1rem;      /* 16px */
  --text-lg:   1.125rem;  /* 18px */
  --text-xl:   1.25rem;   /* 20px */
  --text-2xl:  1.5rem;    /* 24px */
  --text-3xl:  1.875rem;  /* 30px */
  --text-4xl:  2.25rem;   /* 36px */
  --text-5xl:  3rem;      /* 48px */

  /* Line Heights */
  --leading-tight:  1.25;
  --leading-normal: 1.5;
  --leading-relaxed: 1.625;

  /* Font Weights */
  --font-normal:   400;
  --font-medium:   500;
  --font-semibold: 600;
  --font-bold:     700;
}
```

---

## Spacing & Layout

```css
:root {
  /* Spacing Scale */
  --space-1:  0.25rem;  /* 4px */
  --space-2:  0.5rem;   /* 8px */
  --space-3:  0.75rem;  /* 12px */
  --space-4:  1rem;     /* 16px */
  --space-5:  1.25rem;  /* 20px */
  --space-6:  1.5rem;   /* 24px */
  --space-8:  2rem;     /* 32px */
  --space-10: 2.5rem;   /* 40px */
  --space-12: 3rem;     /* 48px */
  --space-16: 4rem;     /* 64px */

  /* Border Radius */
  --radius-sm:   6px;
  --radius-md:   12px;
  --radius-lg:   16px;
  --radius-xl:   24px;
  --radius-full: 9999px;

  /* Container */
  --container-sm: 640px;
  --container-md: 768px;
  --container-lg: 1024px;
  --container-xl: 1280px;
}
```

---

## Component Library

### 1. Header

Minimal, warm, friendly.

```
┌─────────────────────────────────────────────────────────────┐
│                                                             │
│  🐕 mino                                    [About] [CV]    │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

**Specs:**
- Height: 64px
- Background: `--cream-50` with subtle shadow on scroll
- Logo: Pomeranian icon + "mino" in `--font-display` lowercase
- Nav: Ghost buttons, `--text-secondary`
- Mobile: Hamburger menu or bottom tabs

---

### 2. Hero Section

First impression. Glanceable in 3 seconds.

```
┌─────────────────────────────────────────────────────────────┐
│                                                             │
│                         [Avatar]                            │
│                            or                               │
│                       🐕 Mino icon                          │
│                                                             │
│                    Hey! I'm Mino 🐾                         │
│                [Person Name]'s career companion             │
│                                                             │
│        ┌─────────┐  ┌─────────┐  ┌─────────┐              │
│        │  ##     │  │  ##     │  │  ##     │              │
│        │ metric  │  │ metric  │  │ metric  │              │
│        └─────────┘  └─────────┘  └─────────┘              │
│                                                             │
│                  [Role / Specialization]                    │
│                                                             │
│                ╭─────────────────────────╮                 │
│                │   💬 Start a chat       │                 │
│                ╰─────────────────────────╯                 │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

**Specs:**
- Background: `--cream-50` or subtle gradient
- Greeting: `--font-display`, `--text-3xl`, `--brown-900`
- Subtext: `--font-body`, `--text-lg`, `--text-secondary`
- Metrics: Cards with `--cream-100` background, `--shadow-sm`
- CTA: `--brown-500` background, `--text-inverse`, `--radius-full`

**Metric Card:**
```css
.metric-card {
  background: var(--cream-100);
  padding: var(--space-4) var(--space-6);
  border-radius: var(--radius-lg);
  text-align: center;
  box-shadow: var(--shadow-sm);
}
.metric-value {
  font-family: var(--font-mono);
  font-size: var(--text-2xl);
  font-weight: var(--font-bold);
  color: var(--brown-600);
}
.metric-label {
  font-size: var(--text-sm);
  color: var(--text-muted);
  margin-top: var(--space-1);
}
```

---

### 3. Chat Section

The core experience. Inline, not hidden.

```
┌─────────────────────────────────────────────────────────────┐
│                                                             │
│  ╭─────────────────────────────────────────────────────╮   │
│  │                                                      │   │
│  │  🐕 Ask me anything about [Name]'s work!            │   │
│  │                                                      │   │
│  │  ┌─────────────────────────────────────────────┐    │   │
│  │  │                                             │    │   │
│  │  │  [Conversation history appears here]        │    │   │
│  │  │                                             │    │   │
│  │  │  ╭─────────────────────────────────────╮   │    │   │
│  │  │  │ 🐕 Hey! What would you like to      │   │    │   │
│  │  │  │    know about [Name]'s work?        │   │    │   │
│  │  │  ╰─────────────────────────────────────╯   │    │   │
│  │  │                                             │    │   │
│  │  └─────────────────────────────────────────────┘    │   │
│  │                                                      │   │
│  │  Quick questions:                                   │   │
│  │  ╭────────────────╮ ╭────────────────╮             │   │
│  │  │ 👋 Who is [N]? │ │ 🚀 Scaling exp │             │   │
│  │  ╰────────────────╯ ╰────────────────╯             │   │
│  │  ╭────────────────╮ ╭────────────────╮             │   │
│  │  │ 🔧 Key projects│ │ 🤖 Tech stack  │             │   │
│  │  ╰────────────────╯ ╰────────────────╯             │   │
│  │                                                      │   │
│  │  ╭─────────────────────────────────────────────╮   │   │
│  │  │ Type your question...                    ➤  │   │   │
│  │  ╰─────────────────────────────────────────────╯   │   │
│  │                                                      │   │
│  ╰─────────────────────────────────────────────────────╯   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

**Specs:**

**Container:**
```css
.chat-container {
  background: var(--cream-100);
  border-radius: var(--radius-xl);
  padding: var(--space-6);
  box-shadow: var(--shadow-md);
  max-width: 700px;
  margin: 0 auto;
}
```

**Message Bubble (Mino):**
```css
.message-mino {
  background: white;
  border: 1px solid var(--cream-300);
  border-radius: var(--radius-lg);
  border-top-left-radius: var(--radius-sm);
  padding: var(--space-4);
  max-width: 85%;
}
```

**Message Bubble (User):**
```css
.message-user {
  background: var(--brown-500);
  color: var(--text-inverse);
  border-radius: var(--radius-lg);
  border-top-right-radius: var(--radius-sm);
  padding: var(--space-4);
  max-width: 85%;
  margin-left: auto;
}
```

**Quick Question Button:**
```css
.quick-question {
  background: white;
  border: 1px solid var(--cream-300);
  border-radius: var(--radius-full);
  padding: var(--space-2) var(--space-4);
  font-size: var(--text-sm);
  color: var(--text-secondary);
  cursor: pointer;
  transition: all 0.2s;
}
.quick-question:hover {
  background: var(--cream-200);
  border-color: var(--brown-300);
  color: var(--text-primary);
}
```

**Input Field:**
```css
.chat-input {
  background: white;
  border: 1px solid var(--cream-300);
  border-radius: var(--radius-full);
  padding: var(--space-3) var(--space-5);
  padding-right: var(--space-12);
  width: 100%;
  font-size: var(--text-base);
}
.chat-input:focus {
  outline: none;
  border-color: var(--brown-400);
  box-shadow: 0 0 0 3px rgba(178, 122, 74, 0.1);
}
.chat-send {
  position: absolute;
  right: var(--space-2);
  top: 50%;
  transform: translateY(-50%);
  background: var(--brown-500);
  color: white;
  border: none;
  border-radius: var(--radius-full);
  width: 36px;
  height: 36px;
  cursor: pointer;
}
```

---

### 4. Experience Cards

Scannable work history. Click to expand or ask Mino.

```
┌─────────────────────────────────────────────────────────────┐
│                                                             │
│  ── Experience ─────────────────────────────────────────   │
│                                                             │
│  ╭─────────────────────────────────────────────────────╮   │
│  │                                                      │   │
│  │  🏢 Company Name                           2020-2023 │   │
│  │                                                      │   │
│  │  Role Title                                          │   │
│  │                                                      │   │
│  │  ┌────────┐ ┌────────┐ ┌────────┐                  │   │
│  │  │ Metric │ │ Metric │ │ Metric │                  │   │
│  │  └────────┘ └────────┘ └────────┘                  │   │
│  │                                                      │   │
│  │  Brief description of work and impact...            │   │
│  │                                                      │   │
│  │  ╭──────────────╮  ╭─────────────────╮             │   │
│  │  │ View Details │  │ 💬 Ask Mino    │             │   │
│  │  ╰──────────────╯  ╰─────────────────╯             │   │
│  │                                                      │   │
│  ╰─────────────────────────────────────────────────────╯   │
│                                                             │
│  ╭─────────────────────────────────────────────────────╮   │
│  │  [Next experience card...]                          │   │
│  ╰─────────────────────────────────────────────────────╯   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

**Specs:**

```css
.experience-card {
  background: var(--cream-100);
  border-radius: var(--radius-xl);
  padding: var(--space-6);
  margin-bottom: var(--space-4);
  box-shadow: var(--shadow-sm);
  transition: box-shadow 0.2s, transform 0.2s;
}
.experience-card:hover {
  box-shadow: var(--shadow-md);
  transform: translateY(-2px);
}
.experience-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  margin-bottom: var(--space-2);
}
.company-name {
  font-family: var(--font-display);
  font-size: var(--text-xl);
  font-weight: var(--font-semibold);
  color: var(--text-primary);
}
.date-range {
  font-family: var(--font-mono);
  font-size: var(--text-sm);
  color: var(--text-muted);
}
.role-title {
  color: var(--brown-600);
  font-weight: var(--font-medium);
  margin-bottom: var(--space-4);
}
```

**"Ask Mino" Button Behavior:**
```javascript
// When clicked, scrolls to chat and pre-fills question
function askAbout(company) {
  const question = `Tell me more about the work at ${company}`;
  scrollToChat();
  setInputValue(question);
  focusInput();
}
```

---

### 5. Skills Section

Visual, scannable, categorized.

```
┌─────────────────────────────────────────────────────────────┐
│                                                             │
│  ── What I Work With ───────────────────────────────────   │
│                                                             │
│  Languages        Frameworks        Cloud                   │
│  ╭──────────╮    ╭──────────╮    ╭──────────╮             │
│  │ TypeScript│    │ Next.js  │    │ AWS      │             │
│  │ Python   │    │ React    │    │ GCP      │             │
│  │ Kotlin   │    │ Node.js  │    │ Docker   │             │
│  ╰──────────╯    ╰──────────╯    ╰──────────╯             │
│                                                             │
│  Data             AI/ML           Mobile                    │
│  ╭──────────╮    ╭──────────╮    ╭──────────╮             │
│  │ PostgreSQL│   │ LangChain│    │ Android  │             │
│  │ Redis    │    │ OpenAI   │    │ iOS      │             │
│  ╰──────────╯    ╰──────────╯    ╰──────────╯             │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

**Specs:**

```css
.skill-category {
  margin-bottom: var(--space-6);
}
.skill-category-label {
  font-size: var(--text-sm);
  font-weight: var(--font-semibold);
  color: var(--text-muted);
  text-transform: uppercase;
  letter-spacing: 0.05em;
  margin-bottom: var(--space-3);
}
.skill-tag {
  display: inline-block;
  background: var(--cream-100);
  border: 1px solid var(--cream-300);
  border-radius: var(--radius-md);
  padding: var(--space-2) var(--space-3);
  font-size: var(--text-sm);
  color: var(--text-secondary);
  margin-right: var(--space-2);
  margin-bottom: var(--space-2);
}
.skill-tag:hover {
  background: var(--cream-200);
  color: var(--text-primary);
}
```

---

### 6. Footer

Simple, warm, personal.

```
┌─────────────────────────────────────────────────────────────┐
│                                                             │
│  ────────────────────────────────────────────────────────  │
│                                                             │
│  🐕 Mino                                                   │
│  Your career's loyal companion.                            │
│                                                             │
│  [LinkedIn]  [GitHub]  [Email]                             │
│                                                             │
│  Built with Gemini AI • Deployed on Google Cloud Run       │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## Mobile Layout

### Bottom Sheet Chat (Mobile)

On mobile, chat lives in a bottom sheet that can be expanded.

```
COLLAPSED:
┌─────────────────────┐
│                     │
│  [Page content]     │
│                     │
├─────────────────────┤
│ 🐕 Ask Mino...  ▲  │  ← 56px, fixed bottom
└─────────────────────┘

EXPANDED (60% height):
┌─────────────────────┐
│  [Dimmed content]   │
├─────────────────────┤
│ 🐕 Mino         ━   │  ← Drag handle
├─────────────────────┤
│                     │
│  [Chat history]     │
│                     │
│  [Quick questions]  │
│                     │
│  [Input]         ➤  │
└─────────────────────┘

FULL SCREEN:
┌─────────────────────┐
│ 🐕 Mino         ✕   │
├─────────────────────┤
│                     │
│  [Full chat]        │
│                     │
│                     │
│                     │
│  [Input]         ➤  │
└─────────────────────┘
```

---

## Animations & Micro-interactions

### 1. Mino Typing Indicator

When AI is generating response:

```css
.typing-indicator {
  display: flex;
  gap: 4px;
  padding: var(--space-3);
}
.typing-dot {
  width: 8px;
  height: 8px;
  background: var(--brown-400);
  border-radius: 50%;
  animation: bounce 1.4s infinite ease-in-out;
}
.typing-dot:nth-child(1) { animation-delay: 0s; }
.typing-dot:nth-child(2) { animation-delay: 0.2s; }
.typing-dot:nth-child(3) { animation-delay: 0.4s; }

@keyframes bounce {
  0%, 80%, 100% { transform: translateY(0); }
  40% { transform: translateY(-6px); }
}
```

### 2. Message Appear

```css
.message-enter {
  animation: messageSlide 0.3s ease-out;
}
@keyframes messageSlide {
  from {
    opacity: 0;
    transform: translateY(10px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
```

### 3. Card Hover

```css
.card {
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}
.card:hover {
  transform: translateY(-4px);
  box-shadow: var(--shadow-lg);
}
```

### 4. Button Press

```css
.button:active {
  transform: scale(0.97);
}
```

### 5. Mino Mascot Wiggle (on greeting)

```css
.mino-icon.greeting {
  animation: wiggle 0.5s ease-in-out;
}
@keyframes wiggle {
  0%, 100% { transform: rotate(0deg); }
  25% { transform: rotate(-5deg); }
  75% { transform: rotate(5deg); }
}
```

---

## Accessibility

### Color Contrast
- All text meets WCAG AA (4.5:1 for normal, 3:1 for large)
- `--text-primary` on `--cream-50`: 12.5:1 ✓
- `--text-secondary` on `--cream-50`: 6.8:1 ✓

### Keyboard Navigation
- All interactive elements focusable
- Visible focus rings using `--brown-400`
- Chat input receives focus on starter click
- Escape closes modals/expanded views

### Screen Readers
- Proper ARIA labels for chat interface
- Live region for new messages
- Semantic HTML throughout

### Motion
- `prefers-reduced-motion` media query respected
- Animations gracefully degrade to instant transitions

---

## Responsive Breakpoints

```css
/* Mobile first */
.container {
  padding: var(--space-4);
  max-width: 100%;
}

/* Tablet (640px) */
@media (min-width: 640px) {
  .container {
    padding: var(--space-6);
    max-width: var(--container-sm);
  }
}

/* Desktop (1024px) */
@media (min-width: 1024px) {
  .container {
    padding: var(--space-8);
    max-width: var(--container-lg);
  }
  
  /* Chat beside content instead of inline */
  .layout {
    display: grid;
    grid-template-columns: 1fr 400px;
    gap: var(--space-8);
  }
}
```

---

## Component Checklist

- [ ] Header (logo, nav, mobile menu)
- [ ] Hero (greeting, metrics, CTA)
- [ ] Chat Container (messages, starters, input)
- [ ] Chat Message (Mino, User variants)
- [ ] Typing Indicator
- [ ] Quick Question Buttons
- [ ] Experience Card (collapsed, expanded)
- [ ] Skills Grid
- [ ] Footer
- [ ] Mobile Bottom Sheet
- [ ] Modal (for expanded cards)
- [ ] Loading States
- [ ] Error States

---

## Assets Needed

1. **Mino Icon/Logo** - Simple Pomeranian illustration (brown, friendly)
2. **Favicon** - 32x32, 16x16 versions
3. **OG Image** - 1200x630 for social sharing
4. **App Icons** - If PWA support needed

---

*UI Spec v1.0 - January 2026*
*Mino: Your career's loyal companion.*

