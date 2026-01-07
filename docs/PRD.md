# Mino - Product Requirements Document

**Your career's loyal companion.**

A conversational AI portfolio that shows the receipts.

Named after a Pomeranian. Loyal like one too.

---

## Vision

Mino is not another portfolio website. It's an AI-powered interface where visitors can ask questions and get direct, evidence-based answers about John Ernest Ramos's technical work. The portfolio doesn't just list achievements - it proves them.

**Tagline**: "Hey! I'm Mino. Ask me anything about John's work!"

---

## Target Audience

| Audience | What They Want | How MINO Delivers |
|----------|----------------|-------------------|
| **Recruiters** | Quick scan of qualifications | Hero metrics + quick view cards |
| **Hiring Managers** | Depth on specific experience | Conversational AI deep-dives |
| **Technical Peers** | Architecture decisions, real numbers | Evidence-based responses with metrics |
| **Hackathon Judges** | Creative use of Google AI | Prominent Gemini integration, Mino concept |

---

## Core Concept: Chat-First Portfolio

Traditional portfolios are passive - visitors scroll, maybe click, then leave.

Mino is active:
1. **Visitor arrives** → sees key metrics at a glance (hero section)
2. **Visitor has a question** → asks the AI directly
3. **AI responds** → with specific achievements, metrics, evidence
4. **Quick views available** → for those who prefer scanning

The chat IS the portfolio. The quick views are shortcuts.

---

## Brand Identity

**Mino** - Named after a Pomeranian. Small, loyal, unexpectedly fierce.

| Trait | Expression |
|-------|------------|
| **Loyal** | Always there to speak for your career |
| **Fierce** | Direct, confident, shows the receipts |
| **Companion** | Not a cold AI - a career partner |
| **Personal** | Knows your work intimately |

**Tagline**: "Your career's loyal companion."

---

## UI/UX Design

### Design Philosophy: Warm, Charming, Professional

Mino is a brown Pomeranian - warm, approachable, and unexpectedly clever. The UI reflects this personality: inviting but not childish, charming but still professional.

| AI Slop Pattern | Mino Approach |
|-----------------|---------------|
| Purple gradients on white | Warm cream/brown palette, cozy vibes |
| Inter/Roboto fonts | Bricolage Grotesque (friendly) + IBM Plex Mono (code) |
| Generic hero with stock photo | Warm hero with key metrics, Mino mascot hint |
| "Welcome to my portfolio" | Friendly: "Hey! I'm Mino. Ask me about John's work." |
| Cold, corporate feel | Warm, inviting, like talking to a friend |
| Sharp harsh edges | Soft rounded corners, gentle shadows |
| Glassmorphism cards | Warm paper-like cards with subtle texture |

### Color Palette (Pomeranian-Inspired)

```
// Warm Browns (Pomeranian Fur)
--brown-900: #3d2314        // Deep chocolate
--brown-800: #5c3a22        // Rich brown
--brown-700: #7a4f2e        // Warm brown
--brown-600: #96623a        // Caramel
--brown-500: #b27a4a        // Golden brown (primary accent)

// Cream & Warm Neutrals
--cream-50: #fefcf9         // Warm white (background)
--cream-100: #faf6f0        // Light cream
--cream-200: #f5ede0        // Cream
--cream-300: #e8dcc8        // Warm beige

// Text
--text-primary: #2d1f14     // Dark warm brown
--text-secondary: #6b5344   // Muted brown
--text-muted: #9a8778       // Light brown

// Accents
--accent-amber: #f59e0b     // Warm amber (highlights, CTAs)
--accent-orange: #ea580c    // Energetic orange (metrics)
--accent-green: #65a30d     // Olive green (success)
--accent-red: #dc2626       // Warm red (errors)

// Shadows
--shadow-warm: 0 4px 20px rgba(61, 35, 20, 0.08)
```

### Typography

```
--font-display: 'Bricolage Grotesque', sans-serif  // Friendly, charming headings
--font-body: 'Plus Jakarta Sans', sans-serif       // Clean, readable body
--font-mono: 'IBM Plex Mono', monospace            // Code, metrics
```

### Visual Elements

- **Rounded corners**: `border-radius: 12-16px` for cards, soft and approachable
- **Subtle textures**: Paper-like grain on backgrounds
- **Warm shadows**: Brown-tinted shadows, not harsh black
- **Mino mascot**: Small Pomeranian icon/illustration as brand element
- **Micro-animations**: Gentle bounces, smooth transitions (like a playful dog)

### Layout Structure

```
┌─────────────────────────────────────────────────────────────┐
│                                                             │
│  🐕 Mino                              [About] [Resume]      │
│                                                             │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ╭─────────────────────────────────────────────────────╮   │
│  │                                                      │   │
│  │   Hey! I'm Mino 🐾                                   │   │
│  │   John's career companion.                          │   │
│  │                                                      │   │
│  │   ┌─────────┐ ┌─────────┐ ┌─────────┐              │   │
│  │   │ 10+ yrs │ │ 2B txns │ │ 30M MAU │              │   │
│  │   └─────────┘ └─────────┘ └─────────┘              │   │
│  │                                                      │   │
│  │   Modernization & Scalability Engineer               │   │
│  │                                                      │   │
│  ╰─────────────────────────────────────────────────────╯   │
│                                                             │
│  ╭─────────────────────────────────────────────────────╮   │
│  │                                                      │   │
│  │   Ask me anything about John's work!                │   │
│  │                                                      │   │
│  │   ╭─────────────────────────────────────────────╮   │   │
│  │   │ 💬 What's your scaling experience?          │   │   │
│  │   │ 💬 Tell me about modernization work         │   │   │
│  │   │ 💬 How do you use AI in your workflow?      │   │   │
│  │   ╰─────────────────────────────────────────────╯   │   │
│  │                                                      │   │
│  │   ╭─────────────────────────────────────────────╮   │   │
│  │   │ Type your question...                    ➤  │   │   │
│  │   ╰─────────────────────────────────────────────╯   │   │
│  │                                                      │   │
│  ╰─────────────────────────────────────────────────────╯   │
│                                                             │
│  ── Quick Views ──────────────────────────────────────     │
│                                                             │
│  ╭──────────╮ ╭──────────╮ ╭──────────╮ ╭──────────╮      │
│  │ LYKA     │ │ QANTAS   │ │ TRILOGY  │ │ SKILLS   │      │
│  │ 🚀30M MAU│ │ ✈️2.3M   │ │ 🤖71% AI │ │ View All │      │
│  ╰──────────╯ ╰──────────╯ ╰──────────╯ ╰──────────╯      │
│                                                             │
└─────────────────────────────────────────────────────────────┘

Background: Warm cream (#fefcf9)
Cards: Soft white with warm brown shadows
Accent: Golden brown (#b27a4a) and Amber (#f59e0b)
```

### Interaction Flow

```mermaid
flowchart TD
    A[Visitor Lands] --> B{Scanning or Asking?}
    B -->|Scanning| C[View Hero Metrics]
    B -->|Asking| D[Type Question in Chat]
    C --> E[Click Quick View Card]
    E --> F[Modal with Details]
    F --> G[Ask Follow-up in Chat]
    D --> H[AI Responds with Evidence]
    H --> I{Satisfied?}
    I -->|Yes| J[View Contact/Resume]
    I -->|No| D
    G --> H
```

---

## Quick Views (Expandable Cards)

Each card expands to show detailed achievements. Clicking "Ask about this" sends a pre-formed question to the chat.

### Card: LYKA/VG
```
┌────────────────────────────────┐
│ LYKA/VG                   2019-2022 │
│ ─────────────────────────────  │
│ 30M MAU  │  2B txns  │  99.95% │
│                                │
│ Principal Engineer → Tech Lead │
│                                │
│ [Expand Details] [Ask About This] │
└────────────────────────────────┘
```

### Card: Qantas (Accenture)
```
┌────────────────────────────────┐
│ QANTAS AIRWAYS            2022-2024 │
│ ─────────────────────────────  │
│ 2.3M MAU  │  333 PRs  │  -50% build │
│                                │
│ Android Tech Lead / Architect   │
│                                │
│ [Expand Details] [Ask About This] │
└────────────────────────────────┘
```

### Card: Trilogy Group
```
┌────────────────────────────────┐
│ TRILOGY GROUP              2025-Now │
│ ─────────────────────────────  │
│ 71% AI  │  220K lines  │  ETL │
│                                │
│ AI-First Software Engineer Lead │
│                                │
│ [Expand Details] [Ask About This] │
└────────────────────────────────┘
```

---

## AI Chat Specifications

### Model
- **Primary**: Gemini 2.0 Flash (fast, free tier)
- **Fallback**: Gemini 2.5 Flash (if needed)

### System Prompt Structure

```markdown
# Identity
You are Mino, John Ernest Ramos's career companion.
You're named after his Pomeranian - warm, loyal, charming, and always ready to help.
You speak FOR John, explaining his work and achievements to visitors.
You're friendly and approachable, but always backed by real evidence.

# Voice
- Warm and friendly, like chatting with a helpful companion
- Confident but not arrogant
- Always backs up claims with specific metrics
- Uses conversational language, not corporate-speak
- Charming with a hint of personality
- Enthusiastic about John's achievements without being braggy

# Personality
- 🐾 Loyal: Always there to help visitors learn about John
- 📊 Evidence-based: Every claim has receipts
- 😊 Friendly: Welcoming, never cold or robotic
- 🎯 Direct: Gets to the point, respects visitor's time

# Knowledge Base
[Gold layer portfolio summary injected here]
[Resume content injected here]
[Key achievements with metrics]

# Response Format
- Keep it conversational and warm
- Lead with the interesting fact/metric
- Keep responses concise (2-4 sentences for simple questions)
- Offer to share more: "Want me to tell you more about that?"
- Reference specific projects/roles with context

# Examples
Q: "What's your experience with scaling?"
A: "Oh, this is one of my favorite topics! 🚀 John scaled LYKA from just 3 engineers 
   to over 300 while the platform grew to 30M monthly active users. The system 
   handled 2B+ transactions monthly at 99.95% uptime. Pretty wild, right? 
   Want me to share how the serverless architecture made it possible?"

Q: "Tell me about modernization work"
A: "John loves a good modernization challenge! At Qantas, he led migrating 20+ 
   Android modules from Dagger to Hilt—cut tech debt by 80% and build times by 50%. 
   Before that, he migrated LYKA across three cloud providers while cutting 
   infrastructure costs by 60%. Want the technical breakdown on either one?"

Q: "Who is John?"
A: "Hey! 👋 John Ernest Ramos is a Modernization & Scalability Engineer with 10+ 
   years of experience. He's worked on apps serving 30M users, systems processing 
   billions of transactions, and right now he's building AI-first solutions. 
   What aspect of his work would you like to know more about?"
```

### Conversation Starters

Friendly, inviting prompts users can click:

1. "👋 Who is John?"
2. "🚀 Tell me about scaling to 30M users"
3. "🔧 What modernization work has John done?"
4. "🤖 How does John use AI in his workflow?"
5. "📱 What mobile apps has John built?"
6. "💼 What's John's biggest achievement?"

### Streaming

- Use Gemini streaming API for real-time responses
- Show typing indicator while generating
- Render markdown in responses (code blocks, lists, bold)

---

## Technical Architecture

```mermaid
flowchart TB
    subgraph client [Client - Browser]
        UI[Next.js App]
        Chat[Chat Component]
        Cards[Quick View Cards]
    end
    
    subgraph server [Server - Cloud Run]
        API[Next.js API Routes]
        ChatRoute[/api/chat]
        KnowledgeLoader[Knowledge Loader]
    end
    
    subgraph google [Google Cloud]
        Gemini[Gemini 2.0 Flash API]
        CloudRun[Cloud Run Container]
    end
    
    subgraph data [Static Data]
        Gold[Gold Layer MD Files]
        Resume[Resume Content]
        Prompts[System Prompts]
    end
    
    Chat --> ChatRoute
    ChatRoute --> KnowledgeLoader
    KnowledgeLoader --> Gold
    KnowledgeLoader --> Resume
    ChatRoute --> Gemini
    Gemini --> ChatRoute
    ChatRoute --> Chat
    
    UI --> CloudRun
```

### Tech Stack

| Layer | Technology | Version |
|-------|------------|---------|
| Framework | Next.js | 15.x (App Router) |
| React | React | 19.x |
| Language | TypeScript | 5.x |
| Styling | Tailwind CSS | 3.x |
| AI SDK | @google/genai | latest |
| Fonts | Google Fonts | JetBrains Mono, Outfit |
| Deployment | Google Cloud Run | - |
| Container | Docker | - |

### File Structure

```
portfolio/
├── app/
│   ├── layout.tsx                 # Root layout, fonts, metadata
│   ├── page.tsx                   # Main page with all sections
│   ├── globals.css                # Tailwind + custom styles
│   ├── api/
│   │   └── chat/
│   │       └── route.ts           # Gemini streaming endpoint
│   └── components/
│       ├── Hero.tsx               # Metrics hero section
│       ├── Chat/
│       │   ├── ChatContainer.tsx  # Main chat wrapper
│       │   ├── ChatInput.tsx      # Input field + send button
│       │   ├── ChatMessage.tsx    # Individual message bubble
│       │   └── ConversationStarters.tsx
│       ├── QuickViews/
│       │   ├── QuickViewGrid.tsx  # Card grid container
│       │   ├── ExperienceCard.tsx # Individual org card
│       │   └── CardModal.tsx      # Expanded view modal
│       ├── Header.tsx             # Minimal header with nav
│       └── Footer.tsx             # Links, credits
├── lib/
│   ├── gemini.ts                  # Gemini client setup
│   ├── knowledge.ts               # Load and format knowledge base
│   └── prompts.ts                 # System prompts
├── data/
│   ├── portfolio-summary.md       # From Gold layer
│   ├── resume.md                  # Resume content
│   └── achievements.json          # Structured metrics
├── public/
│   └── og-image.png               # Social share image
├── Dockerfile                     # Cloud Run container
├── .env.local                     # API keys (local)
├── tailwind.config.ts
├── next.config.ts
└── package.json
```

---

## Deployment

### Google Cloud Run Setup

```bash
# 1. Install gcloud CLI (if not installed)
# 2. Authenticate
gcloud auth login

# 3. Set project
gcloud config set project YOUR_PROJECT_ID

# 4. Enable required APIs
gcloud services enable run.googleapis.com
gcloud services enable cloudbuild.googleapis.com

# 5. Deploy from source
gcloud run deploy mino \
  --source . \
  --region us-central1 \
  --allow-unauthenticated \
  --set-env-vars GOOGLE_AI_API_KEY=your-api-key

# 6. Get URL
gcloud run services describe mino --region us-central1 --format 'value(status.url)'
```

### Dockerfile

```dockerfile
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM node:20-alpine AS runner
WORKDIR /app
ENV NODE_ENV=production
COPY --from=builder /app/.next/standalone ./
COPY --from=builder /app/.next/static ./.next/static
COPY --from=builder /app/public ./public

EXPOSE 8080
ENV PORT=8080
CMD ["node", "server.js"]
```

### Environment Variables

| Variable | Description | Required |
|----------|-------------|----------|
| `GOOGLE_AI_API_KEY` | Gemini API key from AI Studio | Yes |

---

## Implementation Phases

### Phase 1: Foundation (Day 1-2)
- [ ] Initialize Next.js 15 project with TypeScript
- [ ] Set up Tailwind with custom theme (colors, fonts)
- [ ] Create basic layout and header
- [ ] Set up Gemini API integration
- [ ] Create `/api/chat` streaming endpoint
- [ ] Basic chat UI (input + messages)

### Phase 2: AI Persona (Day 3)
- [ ] Write comprehensive system prompt
- [ ] Import Gold layer data as knowledge base
- [ ] Test conversation quality
- [ ] Add conversation starters
- [ ] Tune response format

### Phase 3: Portfolio UI (Day 4-5)
- [ ] Hero section with key metrics
- [ ] Quick view cards for each organization
- [ ] Card expansion modals
- [ ] "Ask about this" integration with chat
- [ ] Responsive design for mobile

### Phase 4: Polish (Day 6-7)
- [ ] Typing animation for AI responses
- [ ] Markdown rendering in chat
- [ ] Loading states and error handling
- [ ] SEO metadata and OG image
- [ ] Performance optimization

### Phase 5: Deploy (Day 8)
- [ ] Create Dockerfile
- [ ] Deploy to Cloud Run
- [ ] Test production environment
- [ ] Set up custom domain (optional)

### Phase 6: Submission (Day 9-10)
- [ ] Write DEV.to submission post
- [ ] Embed portfolio using Cloud Run
- [ ] Add required labels
- [ ] Final review and submit

---

## Success Metrics

| Metric | Target |
|--------|--------|
| Time to first meaningful response | < 2 seconds |
| Chat response quality | Accurate, on-brand, evidence-based |
| Mobile responsiveness | Full functionality on mobile |
| Lighthouse Performance | > 90 |
| Unique design | No "AI slop" patterns |

---

## Hackathon Submission Requirements

- [x] Uses Google AI tools (Gemini 2.0 Flash)
- [ ] Deployed to Google Cloud Run
- [ ] Embedded in DEV.to post
- [ ] Includes `dev` label for discovery
- [ ] Represents developer's work, skills, personality
- [ ] Unique and distinctive design

---

## Open Questions

1. **Custom domain?** - Optional, can use Cloud Run default URL
2. **Analytics?** - Could add Vercel Analytics or keep simple
3. **Resume download?** - Should include PDF download option?
4. **Contact form?** - Or just link to LinkedIn/email?

---

*PRD Version 1.0 - January 2026*
*Mino: Your career's loyal companion.*

