# Chat Sales Assistant — Product Spec (MVP)

## Overview
A single-page web app that helps local businesses (salons, food vendors, fashion sellers, home services) generate ready-to-copy sales content for WhatsApp and Instagram. No automatic sending. The user copies and pastes into their chat apps.

---

## Target User
Small business owners in emerging markets who sell via WhatsApp and Instagram. They need fast, professional-sounding messages without writing them from scratch.

---

## User Flow

### Step 1 — Fill Business Form
User lands on the app and fills in a single setup form:
- Business name, type, location
- What they sell, price range, delivery/booking info
- Any current offer or discount
- Contact details (optional)
- Preferred tone and target audience
- Their main goal (sell more, book appointments, clear stock, get repeat customers)

The form saves to localStorage so it pre-fills on return visits.

### Step 2 — Choose a Generator
Four tabs/sections below the form:
1. **Status Generator**
2. **Enquiry Reply Generator**
3. **Follow-up Generator**
4. **Broadcast Generator**

User clicks "Generate" on any section. The form data is sent to the API with a pre-built prompt template.

### Step 3 — Copy Output
Results display in clearly labeled cards. Each card has a "Copy" button. Users click copy, then paste directly into WhatsApp or Instagram.

A "Regenerate" button per section fetches a new variation without re-filling the form.

---

## Screens

### Screen 1: Business Setup Form
- Fields as listed above
- "Save" state persists to localStorage
- Form validation (name and description are required)

### Screen 2: Generator Tabs
Four tabs rendered below (or alongside) the form:
- Each tab has a "Generate" button
- Loading spinner while fetching
- Output area with labeled cards and copy buttons
- Regenerate button per section
- Personalization guide tip (static text)

---

## The 4 Generators

### 1. Status Generator
**Input:** Business info + goal
**Output:** 7 WhatsApp Status posts (one per day), each ~30–60 words. Each status is ready to post. Covers variety: product highlight, social proof, offer reminder, call to action, behind-the-scenes, FAQ-style, and urgency post.

**Guardrails:** No income claims, no guaranteed results, no lifestyle exaggeration.

---

### 2. Enquiry Reply Generator
**Input:** Business info
**Output:** For each of 6 common customer messages, 3 reply versions:
- **Short** — 1–2 sentences, fast reply
- **Detailed** — Full answer with context
- **Closing** — Answer + call to action to move buyer forward

**6 Scenarios:**
1. "How much?"
2. "Do you deliver?"
3. "Can you reduce the price?"
4. "Where are you located?"
5. "I will get back to you"
6. "Send your account details"

---

### 3. Follow-up Generator
**Input:** Business info + optional last interaction context
**Output:** 4 follow-up messages:
- After 24 hours (warm check-in)
- After 48 hours (gentle nudge)
- After 7 days (re-engagement)
- Inactive customer — 30 days (win-back message)

Each is 2–4 sentences, friendly and non-pushy.

---

### 4. Broadcast Generator
**Input:** Business info + promo type + tone
**Promo types:** Discount, New product, Limited stock, Restock, Seasonal promo
**Tones:** Soft (friendly, conversational) | Direct (clear, no fluff)
**Output:** 3 broadcast message versions for the chosen promo type and tone. Each is 40–80 words, ready to copy into a WhatsApp broadcast.

---

## API Design
- `POST /api/generate/status` — Status posts
- `POST /api/generate/enquiry` — Enquiry replies
- `POST /api/generate/followup` — Follow-up messages
- `POST /api/generate/broadcast` — Broadcast messages

All routes: validate input with Zod, call LLM with prompt template, return structured JSON. Rate limiting: max 20 requests per IP per hour (in-memory).

---

## Tech Stack
- **Framework:** Next.js 14 (App Router) + TypeScript
- **Styling:** Tailwind CSS
- **Validation:** Zod
- **LLM:** OpenAI API (gpt-4o-mini) via `OPENAI_API_KEY` env var
- **State:** React useState + localStorage for form persistence
- **Rate limiting:** In-memory Map (IP-based, resets on server restart)

---

## Guardrails (applied in all prompts)
- No income claims ("you will make X")
- No guaranteed results ("this will definitely...")
- No sensitive audience targeting (ethnicity, religion, politics)
- Plain, friendly language — avoid marketing buzzwords
- Output in the same language tone as input (default English)

---

## Out of Scope (MVP)
- WhatsApp API / auto-sending
- User accounts / login
- Analytics / tracking
- Instagram direct posting
- Multi-language UI
