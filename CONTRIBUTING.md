# Contributing to Mino

Thank you for your interest in contributing to Mino! 🐕

## How to Contribute

### Reporting Bugs

1. Check existing [issues](https://github.com/JE-Ramos/mino/issues) to avoid duplicates
2. Create a new issue with:
   - Clear title
   - Steps to reproduce
   - Expected vs actual behavior
   - Screenshots if applicable
   - Environment details (OS, browser, Node version)

### Suggesting Features

1. Open a [discussion](https://github.com/JE-Ramos/mino/discussions) first
2. Describe the use case
3. Explain how it fits Mino's philosophy (warm, friendly, evidence-based)

### Pull Requests

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature`
3. Make your changes
4. Run tests: `npm test`
5. Run linting: `npm run lint`
6. Commit with clear messages
7. Push and create a PR

## Development Setup

```bash
# Clone your fork
git clone https://github.com/YOUR-USERNAME/mino.git
cd mino

# Install dependencies
npm install

# Create environment file
cp .env.example .env.local
# Add your GOOGLE_AI_API_KEY

# Start development server
npm run dev
```

## Code Style

- **TypeScript**: Strict mode enabled
- **Formatting**: Prettier (runs on commit)
- **Linting**: ESLint with Next.js config
- **Components**: Functional components with hooks
- **Styling**: Tailwind CSS utility classes

## Commit Messages

Follow conventional commits:

```
feat: add voice input for chat
fix: resolve mobile bottom sheet z-index
docs: update customization guide
style: improve button hover states
refactor: simplify chat message component
```

## Design Guidelines

Mino has a specific aesthetic. Please maintain:

- **Warm colors**: Brown/cream palette, not cold blues/grays
- **Friendly tone**: Approachable, not corporate
- **Rounded corners**: Soft, not sharp
- **Evidence-based**: Everything backed by data

## Questions?

Open a [discussion](https://github.com/JE-Ramos/mino/discussions) or reach out!

---

*Thank you for helping make Mino better!* 🐾

