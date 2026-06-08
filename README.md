# AI Property Search Assistant
### 360 Ghar — India's AI & VR-Powered Real Estate Platform

A smart property search UI that lets users describe what they're looking for in plain language and returns filtered, ranked property cards in response.

---

## Setup Instructions

This is a single-file frontend app — no build step, no backend, no npm install required.

1. Clone or download the repository
2. Open `index.html` in any modern browser (Chrome recommended for voice search)
3. Add your OpenRouter API key:
   - Sign up free at [openrouter.ai](https://openrouter.ai) (no credit card needed)
   - In `index.html`, find the line: `const OR_KEY = "";`
   - Replace the empty string with your key: `const OR_KEY = "sk-or-...";`
4. That's it — open the file and start searching

> **Note:** If `OR_KEY` is left empty, the app uses a smart local fallback parser (regex + keyword matching) and generates templated summaries. All UI features work fully without the key.

---

## OpenRouter Model Choice

**Model used:** `meta-llama/llama-3-8b-instruct:free`

This is one of the free-tier models listed in the assignment brief. It was chosen because:
- It's reliably available on the OpenRouter free tier
- Llama 3 follows structured JSON instructions well, which is critical for the query-parsing prompt
- It's fast enough for a prototype — response times are acceptable for both parsing and summary generation

---

## Architecture

```
User types / speaks query
        ↓
OpenRouter API (LLM) — parseQuery()
        ↓
Structured JSON filters { bhk, maxPrice, location, amenities, preferences }
        ↓
filterAndRank() — filters mock data, scores by amenity/preference match
        ↓
Property cards rendered with match reason badges
        ↓
User clicks card → openModal() → second LLM call → live AI summary
```

**Stack:** Vanilla HTML + CSS + JavaScript (no framework, no bundler)  
**LLM API:** OpenRouter via `/v1/chat/completions`  
**Data:** 12 hardcoded mock properties across Gurgaon sectors  
**Voice:** Browser Web Speech API (`SpeechRecognition`), `lang: en-IN`

---

## Features Built

### 1. Natural Language Search
User types a plain-language query. The app sends it to the LLM with a carefully structured prompt to extract: BHK type, max price, location, amenities list, preferences (sunlight, quiet, garden etc), and budget tier. Parsed filters are displayed as colour-coded tags.

### 2. Property Cards
12 mock properties across Gurgaon sectors (Sector 50, 57, 48, 67, 82, 42, DLF Phase 3, DLF City Phase 5, Golf Course Road, Sohna Road, Sushant Lok, New Palam Vihar). Each card shows: BHK + area, sector, price, 360° VR placeholder thumbnail, and a **match reason badge** that phrases the reason conversationally (e.g. "School nearby as you wanted · East-facing — great natural light") rather than just repeating filter labels.

### 3. AI Property Summary (Live LLM Call)
Clicking a card opens a modal with a live LLM call to OpenRouter. The prompt includes the user's original query and the property's full details, asking the model to explain specifically why this property matches *their* search. The result is personalised to the query, not generic filler.

### 4. Bonus Feature A — Voice Search
Uses the browser's `SpeechRecognition` API with `lang: en-IN` for Indian English accents. The microphone button animates while listening. On speech end, the transcript populates the search input and triggers search automatically.

### 5. Bonus Feature B — Side-by-Side Comparison
Users can select up to 2 properties using the "Compare" button on each card. A comparison panel slides into view below the grid, showing Price, Type, Area, Location, and Amenities side by side in a colour-coded layout (green vs purple).

---

## Prompt Design Notes

**Query parsing prompt:**
The prompt explicitly tells the model to return ONLY valid JSON with no explanation or markdown fences, and specifies the exact schema. Temperature is set to 0.1 to make the output deterministic. The schema includes a `budget_tier` field (affordable / mid / premium / luxury) in addition to raw price, because users often express budget intent qualitatively ("luxury flat", "budget option") without naming a number.

**What didn't work:**
- Early versions of the prompt returned JSON wrapped in ```json fences, breaking JSON.parse. Fixed by adding "no markdown, no explanation" instruction and a `.replace(/```json|```/g, "")` cleanup step.
- Asking the model to return a `reasons` array in the parse response seemed useful, but in practice the model hallucinated reasons not grounded in the data. Dropped it — reasons are now derived in the frontend from the filters + property data, so they're always accurate.
- Asking for both parsing and a summary in a single call saved one API call but the output format was inconsistent across models. Split into two separate, focused prompts.

**Summary prompt:**
The prompt explicitly references the user's original query string and asks for 2-3 sentences that are "warm and personalised", with a hard instruction against bullet points. This consistently produces summaries that feel like a real recommendation rather than a spec sheet.

**Why this model:**
`meta-llama/llama-3-8b-instruct:free` follows structured output instructions reliably and is available on the free tier with no credit card. For a prototype where prompt quality matters more than model scale, this is the right choice.
