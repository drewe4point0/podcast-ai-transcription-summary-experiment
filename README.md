# Podcast AI Transcription Summary Experiment

An experimental web app for AI-powered podcast transcription and summarization.

## Features

- Submit YouTube podcast URLs for processing
- AI-powered transcript cleaning and summarization
- Real-time job progress tracking
- Export summaries via email or PDF

## Tech Stack

- **Framework:** Next.js 14 (App Router)
- **Database:** Supabase
- **Styling:** Tailwind CSS
- **AI:** Anthropic Claude
- **Validation:** Zod

## Getting Started

1. Install dependencies:
   ```bash
   pnpm install
   ```

2. Set up environment variables (copy `.env.example` to `.env.local`)

3. Start the development server:
   ```bash
   pnpm dev
   ```

## Available Commands

```bash
pnpm dev        # Start dev server
pnpm build      # Production build
pnpm typecheck  # TypeScript check
pnpm lint       # ESLint
pnpm test       # Run tests
```

## Project Structure

```
/src
  /app          # Pages and API routes
  /components   # UI components
  /lib          # Business logic, Supabase client
  /types        # TypeScript types
```
