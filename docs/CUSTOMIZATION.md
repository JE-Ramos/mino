# Customizing Mino for Your Career

This guide walks you through personalizing Mino for your own portfolio.

---

## 1. Profile Information

Edit `data/profile.json`:

```json
{
  "name": "Your Name",
  "tagline": "Your Specialization (e.g., 'Full-Stack Engineer')",
  "greeting": "Hey! I'm Mino, [Your Name]'s career companion.",
  "metrics": [
    {
      "value": "10+",
      "label": "Years Experience"
    },
    {
      "value": "50M",
      "label": "Users Impacted"
    },
    {
      "value": "99.9%",
      "label": "Uptime Delivered"
    }
  ],
  "links": {
    "linkedin": "https://linkedin.com/in/yourname",
    "github": "https://github.com/yourname",
    "email": "you@email.com",
    "resume": "/resume.pdf"
  }
}
```

### Tips for Metrics

Choose 3 metrics that:
- Are impressive at a glance
- Represent different aspects of your work
- Can be verified or explained

Good examples:
- `"10+ Years"` - Experience
- `"50M Users"` - Scale
- `"$2M Saved"` - Business impact
- `"300+ PRs"` - Volume of work
- `"99.9% Uptime"` - Reliability

---

## 2. Work Experience

Edit `data/experience.json`:

```json
[
  {
    "id": "company-1",
    "company": "Amazing Company",
    "logo": "/logos/amazing.svg",
    "role": "Senior Engineer",
    "period": "2021 - Present",
    "location": "Remote",
    "metrics": [
      { "value": "10M", "label": "Users" },
      { "value": "50%", "label": "Faster Deploys" },
      { "value": "99.9%", "label": "Uptime" }
    ],
    "summary": "Led platform modernization serving millions of users.",
    "highlights": [
      "Migrated monolith to microservices, reducing deploy time by 50%",
      "Designed real-time analytics pipeline processing 1M events/day",
      "Mentored team of 5 engineers"
    ],
    "technologies": ["TypeScript", "Node.js", "AWS", "PostgreSQL"],
    "askPrompt": "Tell me about the work at Amazing Company"
  }
]
```

### NDA-Safe Descriptions

If you can't name the company:

```json
{
  "company": "Major Fintech Startup",
  "summary": "Series B fintech processing $500M+ annually",
  ...
}
```

Use industry + scale instead of names.

---

## 3. Skills

Edit `data/skills.json`:

```json
{
  "categories": [
    {
      "name": "Languages",
      "skills": ["TypeScript", "Python", "Go", "SQL"]
    },
    {
      "name": "Frameworks",
      "skills": ["Next.js", "React", "Node.js", "FastAPI"]
    },
    {
      "name": "Cloud",
      "skills": ["AWS", "GCP", "Docker", "Kubernetes"]
    },
    {
      "name": "Data",
      "skills": ["PostgreSQL", "Redis", "MongoDB", "Kafka"]
    }
  ]
}
```

---

## 4. Mino's Knowledge Base

This is the most important file! It's what Mino uses to answer questions.

Edit `data/knowledge.md`:

```markdown
# About [Your Name]

## Summary
[Your Name] is a [Your Role] with [X] years of experience 
specializing in [Your Specialization].

## Key Achievements

### At [Company 1] (2021-Present)
- Built [specific thing] that [specific result with numbers]
- Led [initiative] resulting in [measurable outcome]
- Technologies: [list]

### At [Company 2] (2018-2021)
- [Achievement with metrics]
- [Achievement with metrics]

## Technical Expertise

### [Specialty 1]
[Paragraph explaining your expertise, with examples]

### [Specialty 2]
[Paragraph explaining your expertise, with examples]

## Education & Certifications
- [Degree] from [University]
- [Certification]

## Personal
- [Fun fact that shows personality]
- [Hobby or interest]
```

### Tips for Knowledge Base

1. **Be specific**: "Reduced load time by 40%" > "Improved performance"
2. **Include context**: Explain WHY something mattered
3. **Add personality**: Mino should sound like you, not a resume
4. **Prepare for common questions**:
   - "Who is [Name]?"
   - "What's your experience with [Technology]?"
   - "Tell me about your biggest achievement"
   - "What are you working on now?"

---

## 5. Conversation Starters

Edit `data/starters.json`:

```json
[
  {
    "emoji": "👋",
    "text": "Who is [Your Name]?",
    "prompt": "Give me a brief introduction to [Your Name]"
  },
  {
    "emoji": "🚀",
    "text": "Biggest achievement",
    "prompt": "What's [Your Name]'s biggest career achievement?"
  },
  {
    "emoji": "🔧",
    "text": "Tech stack",
    "prompt": "What technologies does [Your Name] work with?"
  },
  {
    "emoji": "💼",
    "text": "Current work",
    "prompt": "What is [Your Name] working on right now?"
  }
]
```

Choose 4-6 starters that cover:
- Introduction (who are you?)
- Highlights (biggest wins)
- Technical (what do you build with?)
- Current (what are you doing now?)

---

## 6. Customizing Colors

Edit `tailwind.config.ts`:

```typescript
theme: {
  extend: {
    colors: {
      // Change these to match your brand
      brown: {
        50: '#fdf8f3',
        100: '#f7ebd8',
        // ... 
        500: '#b27a4a',  // Primary accent
        // ...
        900: '#3d2314',
      },
      cream: {
        50: '#fefcf9',   // Background
        100: '#faf6f0',  // Cards
        // ...
      },
      accent: {
        amber: '#f59e0b',
        // ...
      }
    }
  }
}
```

### Color Themes

**Warm Brown (Default)**: Friendly, approachable
**Deep Blue**: Professional, corporate
**Forest Green**: Calm, natural
**Warm Gray**: Minimal, modern

---

## 7. Mino's Voice

Edit `lib/prompts.ts`:

```typescript
export const systemPrompt = `
# Identity
You are Mino, ${name}'s career companion.
You're named after a Pomeranian - warm, loyal, and always helpful.

# Voice
- Friendly and conversational
- Evidence-based (always cite metrics)
- Enthusiastic but not braggy
- Uses occasional emoji for warmth

# Knowledge
${knowledgeBase}

# Response Style
- Lead with the interesting fact
- Keep responses concise (2-4 sentences)
- Offer to elaborate: "Want me to tell you more?"
`;
```

### Voice Options

**Friendly (Default)**: "Oh, this is a great question! 🚀"
**Professional**: "Here's a summary of that experience."
**Casual**: "Yeah so basically what happened was..."
**Technical**: "The architecture consisted of..."

---

## 8. Assets

### Mino Icon

Replace `public/mino-icon.svg` with your own mascot.

Default is a brown Pomeranian, but you could use:
- Your own pet
- An abstract shape
- Your initials stylized
- Any friendly character

### Favicon

Replace `app/favicon.ico`

### OG Image

Replace `public/og-image.png` (1200x630px)

This appears when sharing on social media.

---

## 9. Deployment Environment

Create `.env.local`:

```bash
# Required
GOOGLE_AI_API_KEY=your-gemini-api-key

# Optional
NEXT_PUBLIC_SITE_URL=https://your-domain.com
NEXT_PUBLIC_GA_ID=G-XXXXXXXXXX
```

---

## Checklist

Before launching:

- [ ] Updated `profile.json` with your info
- [ ] Added all work experience
- [ ] Wrote comprehensive `knowledge.md`
- [ ] Customized conversation starters
- [ ] Tested all chat responses
- [ ] Updated colors (optional)
- [ ] Replaced favicon and OG image
- [ ] Set up environment variables
- [ ] Deployed and tested production

---

*Need help? Open a [discussion](https://github.com/JE-Ramos/mino/discussions)!*

