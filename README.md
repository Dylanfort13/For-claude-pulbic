# ULTRA_AI DASHBOARD — Complete Project Brief for Claude Code

## YOUR MISSION

Deploy and complete a fully interactive single-page dashboard app called **Ultra_AI** — a 60-step learning tracker for an AI Ultralearning project. The owner (Dylan) is building an autonomous AI-powered web agency called FortX Web. This dashboard tracks his 60-day learning journey across 4 phases.

You have access to **GitHub only**. Deploy this as a **GitHub Pages** site (single `index.html` file). Dylan will handle the Notion embedding separately after you give him the live URL.

---

## STEP 1: CREATE GITHUB REPO + DEPLOY

1. Create a public repo called `ultra-ai` (or similar)
2. The entire app is a **single `index.html` file** — no build tools, no frameworks, no dependencies (except Google Fonts CDN)
3. Enable GitHub Pages on the `main` branch
4. Confirm the live URL works (e.g., `https://username.github.io/ultra-ai/`)

## STEP 1.5: CREATE A PRIVATE GITHUB GIST FOR CLOUD DATA STORAGE

This is critical — the dashboard data MUST sync to the cloud so the user can switch computers seamlessly.

**How it works:**
1. Create a **private** GitHub Gist with a single file called `ultra-ai-data.json`
2. Initialize it with: `{ "st": {}, "pi": ["r","r","r","r","r","y","r","r","r","r","r","r"], "notes": {}, "timestamps": {} }`
3. The dashboard reads/writes to this Gist using the GitHub Gist API
4. You'll need a **GitHub Personal Access Token** (PAT) with `gist` scope for API access

**Implementation approach:**

Since the HTML file is served publicly on GitHub Pages, we can't hardcode a PAT in the source code (security risk). Instead, use this flow:

### Option A: Token entered by user on first load (RECOMMENDED — simplest)
1. On first load, the dashboard shows a one-time setup modal: "Paste your GitHub token to enable cloud sync"
2. User pastes their PAT (with `gist` scope only)
3. Token is stored in localStorage (it never leaves the browser, never goes to any server)
4. The Gist ID is also stored in localStorage after first creation
5. On any new device: user enters the same token + Gist ID → full sync

### Option B: Token baked into a separate config file in the repo
Only viable if the repo is **private** — but then GitHub Pages won't work on free tier without a workaround.

**Go with Option A.**

### Gist Sync Logic:

```javascript
// SAVE (debounced, 2 seconds after last change)
async function cloudSave(state) {
  const token = localStorage.getItem("ultra-gh-token");
  const gistId = localStorage.getItem("ultra-gist-id");
  if (!token || !gistId) return;
  
  try {
    await fetch(`https://api.github.com/gists/${gistId}`, {
      method: "PATCH",
      headers: {
        "Authorization": `token ${token}`,
        "Content-Type": "application/json"
      },
      body: JSON.stringify({
        files: { "ultra-ai-data.json": { content: JSON.stringify(state) } }
      })
    });
  } catch(e) { console.warn("Cloud save failed:", e); }
}

// LOAD (on page load)
async function cloudLoad() {
  const token = localStorage.getItem("ultra-gh-token");
  const gistId = localStorage.getItem("ultra-gist-id");
  if (!token || !gistId) return null;
  
  try {
    const r = await fetch(`https://api.github.com/gists/${gistId}`, {
      headers: { "Authorization": `token ${token}` }
    });
    const j = await r.json();
    return JSON.parse(j.files["ultra-ai-data.json"].content);
  } catch(e) { return null; }
}

// CREATE GIST (first time setup)
async function createGist(token, initialState) {
  const r = await fetch("https://api.github.com/gists", {
    method: "POST",
    headers: {
      "Authorization": `token ${token}`,
      "Content-Type": "application/json"
    },
    body: JSON.stringify({
      description: "Ultra_AI Dashboard Data — DO NOT DELETE",
      public: false,
      files: { "ultra-ai-data.json": { content: JSON.stringify(initialState) } }
    })
  });
  const j = await r.json();
  return j.id; // Save this as the Gist ID
}
```

### Sync Strategy:
1. **On page load**: Load from localStorage immediately (instant render), then fetch from Gist in background
2. **Conflict resolution**: Compare `done` count — whichever has more progress wins (simple, safe)
3. **On state change**: Save to localStorage immediately + debounced cloud save (2 second delay)
4. **Sync indicator**: Show in the top bar — "☁️ Synced" / "⚡ Saving..." / "⚠️ Local only"

### Settings Panel Updates:
The ⚙️ settings modal needs these sections:

1. **Cloud Sync Setup** (shown if no token set)
   - Input: "GitHub Personal Access Token" (password field)
   - Button: "Connect" → creates Gist, stores token + gistId
   - Link: "How to create a token" → `https://github.com/settings/tokens/new?scopes=gist&description=Ultra_AI_Dashboard`

2. **Cloud Sync Status** (shown if token is set)
   - Status: "Connected ☁️" with last sync time
   - Gist ID displayed (copyable, for use on other devices)
   - Button: "Sync Now" → force push/pull
   - Button: "Disconnect" → removes token from localStorage

3. **Connect From Another Device**
   - Input: GitHub token
   - Input: Gist ID
   - Button: "Connect & Load" → pulls data from existing Gist

4. **Fallback options** (keep these from current implementation)
   - Export/Import base64 code (for sharing without GitHub)
   - Download/Upload JSON file
   - Reset all

### IMPORTANT SECURITY NOTES:
- The token is stored ONLY in localStorage — never committed to the repo, never sent anywhere except api.github.com
- The Gist is PRIVATE — only accessible with the token
- The token only needs `gist` scope — no access to repos, code, or anything else
- If the user revokes the token, cloud sync stops but local data is unaffected

---

## STEP 2: UNDERSTAND WHAT'S ALREADY BUILT

Dylan will provide you with the current `index.html` file. Here's what already works in it:

### ✅ WORKING FEATURES

**Three views/tabs:**
- **Dashboard** — hero card (current step), progress ring, 4 stat cards, 4 phase progress cards, Quick Access grid (8 cards), Automation Pipeline bar
- **🔭 Zoom Out** — mission statement, learning flow, full roadmap with all 60 steps organized by phase, why-this-matters explanations, success metrics per phase
- **🧠 Tracker** — full table of all 60 steps with step number, phase, focus description, and status badge

**Interactive elements:**
- Click any step's status badge → dropdown with 4 options: ⬜ Not Started, 🔄 In Progress, ✅ Done, ⏭️ Skipped
- Click pipeline segments to cycle: 🔴 manual → 🟡 partial → 🟢 automated
- All stats auto-recalculate on every change (progress %, steps done, autonomy score, phase bars)
- Tab navigation between Dashboard / Zoom Out / Tracker

**Data persistence:**
- localStorage saves all state instantly (step statuses + pipeline statuses)
- Settings panel (⚙️ button) with:
  - **Copy code** — base64 encoded state for device migration (fallback)
  - **Import code** — paste code from another device (fallback)
  - **Download JSON** backup
  - **Upload JSON** backup
  - **Reset all** progress (double confirmation)

⚠️ **NOTE: This needs to be REPLACED with GitHub Gist cloud sync (see Step 1.5).** Keep the base64/JSON export as fallback options, but the PRIMARY persistence method should be Gist-based cloud sync. The current localStorage-only approach means data is lost when switching computers.

**Visual design:**
- Dark theme (#09090b background)
- Fonts: JetBrains Mono (monospace elements) + Outfit (body text)
- Color system: Phase 0 = purple (#a78bfa), Phase 1 = red (#f87171), Phase 2 = yellow (#fbbf24), Phase 3 = green (#34d399), accent = cyan (#22d3ee)
- Responsive basics (2-column grid on mobile)
- Sticky tab bar with blur backdrop
- Animated progress ring (SVG)
- Smooth transitions on status changes

---

## STEP 3: FEATURES TO ADD / COMPLETE

Here's everything that needs to be built or improved. Prioritize in the order listed.

### 🔴 PRIORITY 1 — CRITICAL FEATURES

#### 1.1 Quick Access Cards → Open Notion Pages (External Links)

The 8 Quick Access cards on the Dashboard currently do nothing (except Zoom Out and Full Tracker which navigate internally). They need to open these Notion pages in a new tab:

| Card | Notion URL |
|------|-----------|
| 🔭 Zoom Out | Internal navigation → `go('zoom')` (already works) |
| 📋 Weekly Reviews | `https://www.notion.so/Weekly-Reviews-3134176553708012b38fc0a8843ba4f5` |
| 📄 SOPs | `https://www.notion.so/SOPs-3134176553708037b0f8e68860f1f459` |
| 💬 Prompt Templates | `https://www.notion.so/Prompt-Templates-313417655370801fb3cfe87ce0e7e6e3` |
| 🔑 Tool Logins | `https://www.notion.so/Tool-Logins-Credentials-31341765537080bab627c4280da9e920` |
| 🤖 Agency Blueprint | `https://www.notion.so/Autonomous-Agency-Blueprint-31341765537080319e5ecba95f5a9eee` |
| 🔮 Brief Claude | `https://www.notion.so/Brief-Claude-AI-Continuity-3134176553708066b059e4dcac75cc00` |
| 🧠 Full Tracker | Internal navigation → `go('tracker')` (already works) |

For external links, use `onclick="window.open('URL','_blank')"` on the nav-card divs.

#### 1.2 Step Notes / Journal

Each step should support optional notes. When the user clicks on a step row (not the status badge), open an inline expandable area or a modal where they can:
- Write freeform notes (textarea, saves to localStorage)
- See timestamp of when they started and completed the step
- This data should be included in export/import

**Data structure update:**
```javascript
// Current state shape:
{ st: { 1: "done", 2: "active", ... }, pi: ["r","r","y",...] }

// New state shape:
{ 
  st: { 1: "done", 2: "active", ... }, 
  pi: ["r","r","y",...],
  notes: { 1: "Watched 3 videos, liked X approach...", 2: "Testing CodeDesign now..." },
  timestamps: { 1: { started: "2026-02-27T10:00:00Z", completed: "2026-02-27T14:30:00Z" }, ... }
}
```

Make sure backward compatibility is maintained — if `notes` or `timestamps` don't exist in loaded data, treat them as empty objects.

#### 1.3 Auto-Timestamps

When a step status changes to:
- `active` → record `started` timestamp (only if not already set)
- `done` → record `completed` timestamp
- `todo` (reset) → clear timestamps
- `skip` → record `completed` timestamp

Display these subtly in the Tracker view and in the step notes area.

### 🟡 PRIORITY 2 — IMPORTANT IMPROVEMENTS

#### 2.1 Step Detail Modal / Expand

When clicking a step row (in Tracker or Zoom Out view), expand it or open a modal showing:
- Step number and focus text
- Phase it belongs to
- Status (changeable from here too)
- Notes textarea
- Started / Completed timestamps
- A "What this step involves" section (hardcoded tips, see data below)

#### 2.2 Dashboard "Today's Focus" Enhancement

The current hero card shows the current step. Enhance it with:
- A motivational sub-line that changes based on progress (e.g., "You're 15% in — momentum is building" or "Phase 1 almost done — you're about to unlock lead gen")
- Show how many steps completed this week (based on timestamps)
- Show streak: consecutive days with at least 1 step completed

#### 2.3 Pipeline Detail Tooltips

When hovering over a pipeline segment, show a tooltip with:
- Full name of the automation step
- Current tool / approach
- Target tool / approach
- Status explanation

Pipeline detail data:
```javascript
const PIPE_DETAIL = [
  { id: "leads", full: "Lead Finding", current: "PhantomBuster / manual", target: "Apollo.io + n8n automation" },
  { id: "enrich", full: "Lead Enrichment", current: "Manual research", target: "AI scoring in n8n" },
  { id: "email", full: "Cold Email Outreach", current: "Manual emails", target: "Instantly.ai sequences" },
  { id: "cold", full: "AI Cold Calling", current: "Dylan calls manually", target: "Synthflow / Bland.ai voice agent" },
  { id: "follow", full: "AI Follow-up Calls", current: "Dylan calls manually", target: "AI agent auto-triggers" },
  { id: "demo", full: "Demo Website Generation", current: "Kimi AI (slow)", target: "AI website builder pipeline" },
  { id: "proposal", full: "Proposal & Close", current: "Dylan manually", target: "Keep manual (high-touch)" },
  { id: "build", full: "Website Build", current: "Wix (8-15 hrs)", target: "CodeDesign.ai / ZipWP (<2 hrs)" },
  { id: "deliver", full: "Client Delivery", current: "Email manually", target: "n8n automated notifications" },
  { id: "recept", full: "AI Receptionist", current: "None", target: "Retell AI / VAPI inbound" },
  { id: "support", full: "Support Chatbot", current: "None", target: "Voiceflow / Botpress" },
  { id: "upsell", full: "Upsell Sequences", current: "None", target: "Automated email sequences" }
];
```

#### 2.4 Progress Celebrations

When a user completes milestones, show a brief celebration:
- Every 10 steps completed → confetti animation + message
- Phase completion → special phase-colored celebration
- All 60 steps → epic completion screen
- Keep it subtle and brief (auto-dismiss after 3 seconds)

A simple CSS particle/confetti animation is fine — no libraries needed.

### 🟢 PRIORITY 3 — NICE TO HAVES

#### 3.1 Keyboard Shortcuts

- `1` / `2` / `3` → Switch to Dashboard / Zoom Out / Tracker
- `↑` / `↓` → Navigate steps in Tracker view
- `Enter` → Open step detail
- `Esc` → Close any modal/dropdown
- `?` → Show keyboard shortcuts help

#### 3.2 Search / Filter in Tracker

Add a search bar at the top of the Tracker view:
- Filter steps by text (focus description)
- Filter by status (show only "To Do", "In Progress", etc.)
- Filter by phase

#### 3.3 Dark/Light Mode Toggle

The current design is dark-only. Add an optional light mode toggle in the settings.

#### 3.4 Weekly Review Helper

On the Dashboard, if the current step is a "📋 Weekly Review" step, show a special callout with:
- Steps completed since last review
- Pipeline changes since last review
- Prompt: "What went well? What blocked you? What to adjust?"

#### 3.5 Time Tracking

Optional: Let users log time spent on each step (manual input). Show total hours invested on Dashboard.

---

## COMPLETE DATA REFERENCE

### All 60 Steps

```javascript
const STEPS = [
  // PHASE 0: ORIENTATION (Steps 1-3)
  { s: 1, f: "Read Ultralearning Plan + watch 2-3 overview videos", p: 0 },
  { s: 2, f: "Pick your AI website builder (test CodeDesign.ai + ZipWP)", p: 0 },
  { s: 3, f: "Set up n8n Cloud free trial + explore interface", p: 0 },
  
  // PHASE 1: BUILD FASTER (Steps 4-18)
  { s: 4, f: "Build test website #1 — fake roofing company", p: 1 },
  { s: 5, f: "Build test website #2 — fake manufacturing company", p: 1 },
  { s: 6, f: "Practice prompting for website copy (save 3 best templates)", p: 1 },
  { s: 7, f: "📋 Weekly Review #1", p: 1 },
  { s: 8, f: "Build test website #3 — speed run (goal: <90 min)", p: 1 },
  { s: 9, f: "Document your website-building SOP in Notion", p: 1 },
  { s: 10, f: "Build first REAL client website with AI", p: 1 },
  { s: 11, f: "Fix friction points from Step 10 + update SOP", p: 1 },
  { s: 12, f: "n8n basics Part 1 — nodes, triggers, first workflow", p: 1 },
  { s: 13, f: "n8n basics Part 2 — HTTP requests, webhooks, IF conditions", p: 1 },
  { s: 14, f: "📋 Weekly Review #2", p: 1 },
  { s: 15, f: "Build a useful n8n workflow for YOUR business", p: 1 },
  { s: 16, f: "Build another real client website with AI", p: 1 },
  { s: 17, f: "AI-generate a demo for a real prospect (<45 min)", p: 1 },
  { s: 18, f: "⭐ Phase 1 Checkpoint — measure progress", p: 1 },
  
  // PHASE 2: LEAD GEN + VOICE AI (Steps 19-40)
  { s: 19, f: "Map current lead gen process + identify automatable steps", p: 2 },
  { s: 20, f: "Explore Apollo.io — search 50 leads, compare to PhantomBuster", p: 2 },
  { s: 21, f: "📋 Weekly Review #3", p: 2 },
  { s: 22, f: "Connect Apollo → n8n → Google Sheets pipeline", p: 2 },
  { s: 23, f: "Add AI enrichment to lead pipeline (score + personalize)", p: 2 },
  { s: 24, f: "Learn cold email deliverability (SPF, DKIM, warming)", p: 2 },
  { s: 25, f: "Set up Instantly.ai + start domain warming", p: 2 },
  { s: 26, f: "Write 3-5 AI cold email templates with Claude", p: 2 },
  { s: 27, f: "Build n8n → Instantly.ai connection", p: 2 },
  { s: 28, f: "📋 Weekly Review #4", p: 2 },
  { s: 29, f: "Build full lead pipeline workflow (Part 1)", p: 2 },
  { s: 30, f: "Build full lead pipeline workflow (Part 2) + test with 20 leads", p: 2 },
  { s: 31, f: "🚀 Launch first automated outreach campaign", p: 2 },
  { s: 32, f: "Build 3-email follow-up sequence", p: 2 },
  { s: 33, f: "Connect email replies → notification pipeline", p: 2 },
  { s: 34, f: "Optimize campaign based on early results", p: 2 },
  { s: 35, f: "📋 Weekly Review #5", p: 2 },
  { s: 36, f: "🎙️ Research AI voice platforms (Synthflow, Bland.ai, Retell) + pick one", p: 2 },
  { s: 37, f: "🎙️ Build first AI cold call agent + test on yourself", p: 2 },
  { s: 38, f: "🎙️ Build AI follow-up call agent + connect to n8n trigger", p: 2 },
  { s: 39, f: "Scale outreach: test AI voice on 5-10 real leads", p: 2 },
  { s: 40, f: "⭐ Phase 2 Checkpoint — measure outreach metrics", p: 2 },
  
  // PHASE 3: AUTONOMY (Steps 41-60)
  { s: 41, f: "Map Autonomous Agency Blueprint — mark every step 🟢🟡🔴", p: 3 },
  { s: 42, f: "📋 Weekly Review #6", p: 3 },
  { s: 43, f: "🎙️ Add objection handling to cold call agent", p: 3 },
  { s: 44, f: "🎙️ Personalize follow-up agent with lead data from Sheets", p: 3 },
  { s: 45, f: "🎙️ Build AI voice receptionist (inbound calls)", p: 3 },
  { s: 46, f: "🎙️ Connect receptionist to CRM for auto-qualification", p: 3 },
  { s: 47, f: "🎙️ Build full voice loop: call → log → email → follow-up → notify", p: 3 },
  { s: 48, f: "Explore Voiceflow/Botpress — build FAQ chatbot", p: 3 },
  { s: 49, f: "📋 Weekly Review #7", p: 3 },
  { s: 50, f: "Build client support chatbot (post-delivery questions)", p: 3 },
  { s: 51, f: "Price AI service packages (Basic / Pro / Premium)", p: 3 },
  { s: 52, f: "System integration — connect full pipeline end-to-end (Part 1)", p: 3 },
  { s: 53, f: "System integration — test + fix every breakpoint (Part 2)", p: 3 },
  { s: 54, f: "Train VA on all SOPs", p: 3 },
  { s: 55, f: "Experiment: multi-agent workflows", p: 3 },
  { s: 56, f: "📋 Weekly Review #8 (Final)", p: 3 },
  { s: 57, f: "Experiment: automated proposals from lead data", p: 3 },
  { s: 58, f: "Experiment: self-service client onboarding flow", p: 3 },
  { s: 59, f: "Final Autonomous Agency Blueprint update — what's 🟢🟡🔴", p: 3 },
  { s: 60, f: "🏆 PROJECT COMPLETE — Full review + next 90-day plan", p: 3 }
];
```

### Phase Metadata

```javascript
const PM = [
  { id: 0, color: "#a78bfa", label: "Phase 0", title: "Orientation", range: [1, 3] },
  { id: 1, color: "#f87171", label: "Phase 1", title: "Build Faster", range: [4, 18] },
  { id: 2, color: "#fbbf24", label: "Phase 2", title: "Lead Gen + Voice AI", range: [19, 40] },
  { id: 3, color: "#34d399", label: "Phase 3", title: "Autonomy", range: [41, 60] }
];
```

### Pipeline Data

```javascript
const PIPE_DEF = [
  { n: "01", l: "Leads" },     { n: "02", l: "Enrich" },
  { n: "03", l: "Email" },     { n: "04", l: "Cold Call" },
  { n: "05", l: "Follow-up" }, { n: "06", l: "Demo" },
  { n: "07", l: "Proposal" },  { n: "08", l: "Build" },
  { n: "09", l: "Deliver" },   { n: "10", l: "Recept." },
  { n: "11", l: "Support" },   { n: "12", l: "Upsell" }
];

// Default pipeline state (Demo starts at yellow, rest red)
const DEFAULT_PIPES = PIPE_DEF.map((_, i) => i === 5 ? "y" : "r");
```

### Status System

```javascript
const SC = {
  todo:   { bg: "#27272a30", t: "#71717a", l: "To Do" },
  active: { bg: "#818cf825", t: "#a5b4fc", l: "← Now" },
  done:   { bg: "#4ade8020", t: "#4ade80", l: "Done" },
  skip:   { bg: "#a1a1aa15", t: "#52525b", l: "Skip" }
};
```

### Computed Metrics (how they work)

- **Steps Completed** = count of steps with status `done`
- **Steps Remaining** = 60 - done - skip
- **Progress %** = round(done / 60 × 100)
- **Autonomy Score** = round((greenPipes + yellowPipes × 0.5) / 12 × 100)
- **SOPs Written** = count of steps with "sop" in focus text AND status `done`
- **Current Step** = first step with status `active`, OR first step with status `todo` if none active
- **Phase progress** = steps done or skipped in that phase / total steps in phase

---

## NOTION CONTEXT (for reference — Claude Code doesn't need to touch Notion)

The dashboard will be embedded in a Notion page via `/embed` block. The main Notion workspace has these pages that the Quick Access cards should link to:

- **Ultra_AI main page**: `https://www.notion.so/25e417655370802a8788f60bbd27a40a`
- **Zoom Out**: `https://www.notion.so/3134176553708114ac20d2a4f2298ef4`
- **AI Learning Tracker database** (60 steps): collection ID `9143b608-9590-4150-8a98-440be6e91597`

The Notion database stores the same 60 steps with a "Step" number column, "Focus" text, "Phase" select, and "Status" select. The HTML dashboard is the PRIMARY interface — Notion is secondary/backup. They don't need to sync automatically (that would be handled separately later if needed).

---

## DESIGN SYSTEM REFERENCE

### Colors
```css
--bg: #09090b;      /* Main background */
--s: #111113;       /* Surface/card background */
--s2: #18181b;      /* Secondary surface */
--b: #27272a;       /* Border */
--b2: #3f3f46;      /* Border hover */
--t: #fafafa;       /* Primary text */
--t2: #a1a1aa;      /* Secondary text */
--t3: #52525b;      /* Muted text */
--t4: #3f3f46;      /* Faintest text */
--p0: #a78bfa;      /* Phase 0 purple */
--p1: #f87171;      /* Phase 1 red */
--p2: #fbbf24;      /* Phase 2 yellow */
--p3: #34d399;      /* Phase 3 green */
--cyan: #22d3ee;    /* Accent cyan */
```

### Fonts
```css
font-family: 'Outfit', system-ui, sans-serif;  /* Body */
font-family: 'JetBrains Mono', monospace;       /* Numbers, code, logo */
```

### Component Patterns
- Cards: `background: var(--s); border: 1px solid var(--b); border-radius: 12px; padding: 18px;`
- Hero gradient: `linear-gradient(135deg, #0f172a, #1e1b4b 60%, #312e81)`
- Section titles: `11px, weight 700, uppercase, letter-spacing: 2px, color: var(--t3)` with line separator
- Badges: `padding: 3px 10px; border-radius: 5px; font-size: 10px; font-weight: 700; uppercase`
- Transitions: `transition: all 0.15s` for interactive elements, `0.2s` for hover states
- View animations: `@keyframes up { from { opacity:0; transform:translateY(6px) } to { ... } }`

---

## TECHNICAL CONSTRAINTS

- **Single file only** — everything (HTML + CSS + JS) in one `index.html`
- **No build tools** — no npm, no webpack, no React, no frameworks
- **No external JS** — only Google Fonts CSS from CDN
- **localStorage for instant persistence** — data must survive browser refresh, loads instantly
- **GitHub Gist for cloud persistence** — data syncs to a private Gist for cross-device access (see Step 1.5)
- **Backward compatible state** — new features must handle old state format gracefully
- **No server required** — pure static site on GitHub Pages
- **Mobile responsive** — must work on phone screens (2-column grids, smaller text)
- **Performance** — re-render all 3 views on every state change (current approach works fine for 60 items)

---

## FILE STRUCTURE

```
ultra-ai/
└── index.html    ← THE ENTIRE APP (that's it)
```

---

## TESTING CHECKLIST

After building, verify:
- [ ] All 3 tabs switch correctly
- [ ] Clicking status badge opens dropdown with 4 options
- [ ] Changing status recalculates ALL stats immediately
- [ ] Pipeline clicks cycle 🔴 → 🟡 → 🟢 → 🔴
- [ ] Progress ring animates on change
- [ ] Quick Access: Zoom Out and Tracker navigate internally
- [ ] Quick Access: other 6 cards open Notion URLs in new tab
- [ ] Settings (⚙️) opens modal
- [ ] Export code → copy → paste into Import → works
- [ ] Download JSON → Upload JSON → restores state
- [ ] Reset All clears everything (double confirm)
- [ ] Notes on steps save and persist
- [ ] Timestamps auto-record on status change
- [ ] Refresh page → all data persists
- [ ] Cloud sync: first-time setup flow works (enter token → Gist created)
- [ ] Cloud sync: status changes save to Gist (check Gist content after change)
- [ ] Cloud sync: loading on fresh browser pulls data from Gist
- [ ] Cloud sync: "Connect from another device" with token + Gist ID works
- [ ] Cloud sync: indicator shows correct state (Synced / Saving / Local only)
- [ ] Cloud sync: works without token (falls back to localStorage only)
- [ ] Mobile: usable on 375px width screen
- [ ] GitHub Pages serves correctly with no errors

---

## WHAT HAPPENS AFTER CLAUDE CODE IS DONE

1. Claude Code gives Dylan the GitHub Pages URL
2. Dylan opens the dashboard, does one-time setup: pastes GitHub token to enable cloud sync
3. Dylan goes to Claude.ai (where Notion is connected)
4. Claude.ai embeds the URL into the Notion Ultra_AI page using `/embed`
5. Dylan can now open the dashboard on ANY device — enter same token + Gist ID → all data loads
6. Optionally: Claude.ai can update the Notion database to keep both in sync

---

## SUMMARY — THE ONE-LINER

Build and deploy a dark-themed, single-file interactive dashboard on GitHub Pages that tracks 60 learning steps across 4 phases with clickable status badges, an automation pipeline visualizer, progress metrics, step notes, timestamps, device migration, and links to Notion pages — all persisted in localStorage with JSON export/import for backup.

**Start with the provided index.html, add the missing features, implement GitHub Gist cloud sync, deploy to GitHub Pages, and give me the URL.**
