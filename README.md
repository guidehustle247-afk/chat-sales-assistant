# Chat Sales Assistant

A simple web app that generates ready-to-copy WhatsApp and Instagram sales content for local businesses. No automatic sending — users copy and paste.

---

## Features

- **Status Generator** — 7 days of WhatsApp Status posts
- **Enquiry Reply Generator** — Replies for 6 common customer messages (3 versions each)
- **Follow-up Generator** — Messages for 24h, 48h, 7d, and 30d follow-ups
- **Broadcast Generator** — 3 broadcast messages for promos

---

## Setup

### Prerequisites
- Node.js 18+
- An OpenAI API key (uses `gpt-4o-mini` by default)

### 1. Clone and install

```bash
git clone <your-repo>
cd chat-sales-assistant
npm install
```

### 2. Set environment variables

Create a `.env.local` file in the project root:

```env
OPENAI_API_KEY=sk-...your-key-here...

# Optional: change the model (default is gpt-4o-mini)
OPENAI_MODEL=gpt-4o-mini

# Optional: rate limit per IP per hour (default 20)
RATE_LIMIT_MAX=20
```

### 3. Run locally

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000)

---

## Project Structure

```
/app
  /api
    /generate
      /status/route.ts       — Status posts API
      /enquiry/route.ts      — Enquiry replies API
      /followup/route.ts     — Follow-up messages API
      /broadcast/route.ts    — Broadcast messages API
  layout.tsx
  page.tsx                   — Main page

/components
  BusinessForm.tsx           — Input form
  StatusGenerator.tsx        — Status posts section
  EnquiryGenerator.tsx       — Enquiry replies section
  FollowUpGenerator.tsx      — Follow-up messages section
  BroadcastGenerator.tsx     — Broadcast messages section
  CopyButton.tsx             — Reusable copy-to-clipboard button
  OutputCard.tsx             — Reusable output display card

/lib
  prompts.ts                 — All prompt template functions
  rateLimit.ts               — In-memory rate limiter
  validation.ts              — Zod schemas
  types.ts                   — Shared TypeScript types
```

---

## Deployment

### Deploy to Vercel (recommended)

```bash
npm install -g vercel
vercel
```

Add `OPENAI_API_KEY` in your Vercel project environment variables.

### Deploy to Netlify

```bash
npm run build
```

Set `OPENAI_API_KEY` in Netlify environment variables. Note: Netlify uses a different API route adapter — install `@netlify/plugin-nextjs`.

### Other platforms (Railway, Render, Fly.io)

Build command: `npm run build`  
Start command: `npm start`  
Set `OPENAI_API_KEY` environment variable in your platform dashboard.

---

## Rate Limiting

The app uses a simple in-memory rate limiter: **20 requests per IP per hour** by default. This resets on server restart. For production with multiple instances, replace with Redis-based rate limiting (e.g., `@upstash/ratelimit`).

---

## Customisation

- **Change the LLM:** Edit `/lib/prompts.ts` and the API routes to use a different provider (Anthropic, Google, etc.)
- **Add languages:** Modify prompt templates to include a language instruction
- **Add business types:** Update the `businessTypes` array in `/lib/types.ts`
- **Adjust tone options:** Edit the `tones` array in `/lib/types.ts`

---

## Notes

- User form data is saved in `localStorage` and pre-fills on return visits
- No user accounts or database required
- Generated content should always be reviewed before sending
