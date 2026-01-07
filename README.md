# 🐕 Mino

**Your career's loyal companion.**

Mino is an open-source, AI-powered portfolio framework that lets professionals showcase their work through a conversational interface. Instead of static pages, visitors can ask questions and get evidence-based answers about your career.

Named after a Pomeranian. Loyal like one too.

---

## ✨ Features

- **Chat-First Portfolio** - Visitors can ask questions, not just scroll
- **AI-Powered Responses** - Uses Google Gemini to answer career questions
- **Evidence-Based** - Every claim backed by metrics and receipts
- **Warm, Approachable Design** - Brown, cream, cozy aesthetic (not cold corporate)
- **Progressive Disclosure** - Quick scan → Deep dive → Conversation
- **Mobile-First** - Bottom sheet chat on mobile devices
- **Open Source** - Customize for your own career

---

## 🎨 Design Philosophy

Mino is intentionally **not** another "AI slop" portfolio:

| ❌ AI Slop | ✅ Mino Approach |
|-----------|-----------------|
| Purple gradients on white | Warm cream/brown palette |
| Inter/Roboto fonts | Bricolage Grotesque + Plus Jakarta Sans |
| "Welcome to my portfolio" | "Hey! I'm Mino. Ask me anything!" |
| Cold, corporate feel | Warm, like chatting with a friend |
| Sharp harsh edges | Soft rounded corners |

---

## 📚 Documentation

| Document | Description |
|----------|-------------|
| [PRD.md](./docs/PRD.md) | Complete Product Requirements Document |
| [UI_SPEC.md](./docs/UI_SPEC.md) | UI/UX Specification with component library |
| [CUSTOMIZATION.md](./docs/CUSTOMIZATION.md) | How to customize for your own career |

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|------------|
| Framework | Next.js 15 (App Router) |
| Language | TypeScript |
| Styling | Tailwind CSS |
| AI | Google Gemini 2.0 Flash |
| Fonts | Bricolage Grotesque, Plus Jakarta Sans, IBM Plex Mono |
| Deployment | Google Cloud Run |

---

## 🚀 Quick Start

### Prerequisites

- Node.js 20+
- Google AI API Key ([Get one free](https://aistudio.google.com/apikey))

### Installation

```bash
# Clone the repo
git clone https://github.com/JE-Ramos/mino.git
cd mino

# Install dependencies
npm install

# Set up environment
cp .env.example .env.local
# Add your GOOGLE_AI_API_KEY to .env.local

# Run development server
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) to see Mino.

---

## 🎨 Customization

### 1. Update Your Information

Edit `data/profile.json`:

```json
{
  "name": "Your Name",
  "tagline": "Your Specialization",
  "metrics": [
    { "value": "10+", "label": "Years Experience" },
    { "value": "50M", "label": "Users Served" }
  ]
}
```

### 2. Add Your Experience

Edit `data/experience.json`:

```json
[
  {
    "company": "Company Name",
    "role": "Your Role",
    "period": "2020-2023",
    "metrics": ["Metric 1", "Metric 2"],
    "description": "What you did..."
  }
]
```

### 3. Train Mino on Your Career

Edit `data/knowledge.md` with your achievements, projects, and metrics. This becomes Mino's knowledge base.

### 4. Customize Colors

Edit `tailwind.config.ts` to change the color palette:

```typescript
colors: {
  brown: {
    500: '#b27a4a', // Your brand color
    // ...
  }
}
```

---

## 🌐 Deployment

### Google Cloud Run (Recommended)

```bash
# Build and deploy
gcloud run deploy mino \
  --source . \
  --region us-central1 \
  --allow-unauthenticated \
  --set-env-vars GOOGLE_AI_API_KEY=your-key
```

### Vercel

```bash
npm i -g vercel
vercel
```

### Docker

```bash
docker build -t mino .
docker run -p 3000:3000 -e GOOGLE_AI_API_KEY=your-key mino
```

---

## 📁 Project Structure

```
mino/
├── app/
│   ├── layout.tsx          # Root layout, fonts
│   ├── page.tsx             # Main page
│   ├── globals.css          # Tailwind + custom styles
│   ├── api/
│   │   └── chat/route.ts    # Gemini streaming endpoint
│   └── components/
│       ├── Hero.tsx
│       ├── Chat/
│       ├── Experience/
│       └── Skills/
├── data/
│   ├── profile.json         # Your info
│   ├── experience.json      # Work history
│   ├── skills.json          # Skills list
│   └── knowledge.md         # AI knowledge base
├── lib/
│   ├── gemini.ts            # AI client
│   └── prompts.ts           # System prompts
├── docs/
│   ├── PRD.md
│   ├── UI_SPEC.md
│   └── CUSTOMIZATION.md
└── public/
    └── mino-icon.svg        # Mascot
```

---

## 🤝 Contributing

Contributions are welcome! See [CONTRIBUTING.md](./CONTRIBUTING.md) for guidelines.

### Ideas for Contributions

- [ ] Dark mode support
- [ ] Additional color themes
- [ ] Voice input for chat
- [ ] Multi-language support
- [ ] Analytics integration
- [ ] More conversation starters

---

## 📄 License

MIT License - see [LICENSE](./LICENSE)

You're free to use Mino for your own portfolio. Attribution appreciated but not required.

---

## 🙏 Credits

- **Concept & Design**: John Ernest Ramos
- **Named After**: Mino, a very good Pomeranian 🐕
- **AI**: Powered by Google Gemini
- **Framework**: Built with Next.js

---

## 💬 Support

- **Issues**: [GitHub Issues](https://github.com/JE-Ramos/mino/issues)
- **Discussions**: [GitHub Discussions](https://github.com/JE-Ramos/mino/discussions)

---

*Mino: Your career's loyal companion.*

