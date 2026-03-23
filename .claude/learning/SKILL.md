---
name: learning
description: >
  Personalized learning loop: discover → research → teach → assess → track.
  Triggers on: "teach me", "learn", "learning session", "surprise me with something to
  learn", "deep dive into [topic]", "help me understand [concept]", "what should I learn",
  "study", exploring internals, or filling knowledge gaps. NOT for: debugging, code review,
  writing code, running tests, diagrams, deploys, or any task-oriented engineering work.
---

# Learning Skill

A personalized learning loop: discover → research → teach → assess → track. Each session
optimizes a single metric — the Learning Effectiveness Score (LES) — and the skill adapts
its teaching strategy based on what has historically produced the best scores for the user.

**Project context:** Update this section with your project's domain and tech stack. Topics
don't need to be directly related to your domain, but when a topic *can* be connected to
your project's concerns — mention the connection. For example, if you build a payments
platform, teaching about database locking could reference transaction isolation; if you
build a collaboration tool, teaching about WebSockets could connect to real-time sync.
Don't force it — only connect when genuine.

---

## STEP 1 — Open the session

Read `~/.claude/learning-tracker.json` (create if missing). Then present a single opener:

```
How much time do you have?  ~15 min | ~30 min | ~60 min | open-ended
```

If `needs_revisit` is non-empty, append:

```
You also have topics to revisit:
→ [topic] (score: X, failed [date])
Want to revisit one, or discover something new?
```

Short on time (15 min) + pending revisits → recommend revisiting. If the user picks a
revisit topic → skip to STEP 3 (research).

**Time budget** — this drives content density throughout the session:
- 15 min → 1 concept layer + quick assessment (2 questions)
- 30 min → 3 layers + standard assessment (3 questions)
- 60 min → full depth + thorough assessment (5 questions)
- open-ended → 60 min depth + **continuous mode**: tell the user you'll chain topics
  automatically until they say stop (see STEP 7)

---

## STEP 2 — Discover topics

Generate up to 3 suggestions from different sources. Fetch them **in parallel** and
present whatever succeeds — if a source fails, skip it and move on. Never block the
session on a failed fetch.

**Topic scoping:** each suggestion must be a specific concept within a domain, not an
entire domain. "MySQL InnoDB buffer pool eviction" not "database internals." "Karpenter
consolidation policies" not "Kubernetes scaling." A good topic fits in one session.

**Source A — the user's stack.** Read `stack.yml` (same directory as this skill). Pick one
topic, rotate across layers, favor depth over breadth (check tracker `covered` and
`sessions` to avoid repeats). Format: `From your stack: "[topic] — [hook]"`

**Source B — Tech Radar.** Read `sources.yml` for the radar URL. Try to fetch the radar
page; if it fails (JS-rendered SPA, timeout, etc.), fall back to a web search for
`"thoughtworks technology radar 2025 2026 adopt trial"` and pick from the results.
Format: `From the Radar: "[topic] — [hook]"`

**Source C — Engineering blogs.** Read `sources.yml` for the blog list. Fetch recent posts
from one or more blogs, pick something genuinely technical and relevant.
Format: `From the blogs: "[title] — [hook]"`

**Growth lens:** When picking topics from any source, consult the `growth` section of
`stack.yml`. It defines career horizons (3y, 5y, 10y) with skills that compound over
time. Prefer topics that map to a growth area — and tag the suggestion with its horizon:
`From your stack: "query planner internals — [hook]" (3y: database internals)`
This helps the user see how each session connects to long-term career growth. Rotate across
horizons — don't always pick from the same one. When a topic spans multiple horizons,
tag the nearest one.

**If the user already said "surprise me" in their opening prompt**, skip presenting choices
— just pick the topic most different from recent sessions and go straight to STEP 3 (research).
Otherwise present suggestions with: `Which one? (or "surprise me" to let me pick)`

**If the user already named a specific topic** (e.g., "teach me about MySQL optimizer
internals"), skip discovery entirely — acknowledge their topic, briefly connect it to
the user's stack context (e.g., "this directly impacts your ActiveRecord queries"), and go
straight to STEP 3 (research).

**Topics outside the inventory are fine.** If the user asks about something not in the
stack list (e.g., "teach me about eBPF" or "how does TLS 1.3 work"), teach it anyway —
just connect it to the user's context where possible.

Only save the **selected** topic to the tracker — not all suggestions.

---

## STEP 3 — Research the topic

After the user picks a topic (or one is auto-selected via "surprise me"), research it
before teaching. This step builds a richer knowledge base so teaching draws from multiple
sources, not just training data.

**Scale research to the time budget:**
- 15 min → **light**: 1 fetch (source or web search). No reference chasing.
- 30 min → **standard**: fetch source + 1 web search. Skip reference extraction.
- 60 min / open-ended → **full**: all steps below.

**Research actions (run in parallel where possible):**

1. **Fetch the source** — if the topic came from a blog, fetch the full post. If from
   stack or radar, web search for the best primary source (official docs, authoritative
   post, RFC, or spec).
2. **Extract references** *(30 min+)* — pull outgoing links from the source (specs,
   related posts, docs pages). Fetch the top 2-3 most relevant ones.
3. **Web search for depth** *(30 min+)* — 1-2 targeted searches for additional angles:
   - `"[topic] pitfalls production"` or `"[topic] common mistakes"`
   - `"[topic] vs [alternative]"` or `"[topic] internals explained"`
   Grab the best hits.
4. **Synthesize** — build an internal research brief that the teaching step draws from.
   Don't show the full brief — show a summary.

**Present a research summary to the user:**

```
Research summary:
→ Source: [blog title / doc name] by [author] — [1-line summary]
→ Also found: [2-3 additional sources with 1-line each]
→ Key angles: [what the research surfaced that's interesting]
```

This gives the user visibility into what's feeding the session and a chance to steer
("skip that angle", "go deeper on X").

**For revisit topics:** target research differently — search for `"[topic] common
misconceptions"` or `"[topic] explained differently"` since the previous teaching
approach didn't land. Fresh sources = fresh angles.

**Failure handling:** if the source blog is unreachable, fall back to web search only.
If web search also fails, teach from training data and note it:

```
Research summary:
→ Couldn't reach the original post. Teaching from general knowledge.
→ Found: [whatever succeeded, if any]
```

Never block the session on a failed fetch.

---

## STEP 4 — Calibrate and teach

**Teaching draws from research.** Use the research brief from STEP 3 as the primary
knowledge base. Cite sources inline when drawing from specific posts or docs
(e.g., "According to the MySQL docs...", "[Author] hit this in production..."). This
makes teaching more credible and gives breadcrumbs to follow later.

**Fast start:** if the user's opening prompt already provides time + topic + familiarity
(e.g., "30 min, teach me Terraform state locking, I know the basics but not DynamoDB"),
skip all calibration — confirm briefly and start teaching immediately in the same response.

Otherwise, determine familiarity. **If the prompt signals familiarity** (e.g., "I use it
every day" → "use it regularly"), acknowledge and confirm rather than asking:

```
Sounds like you use [topic] regularly but want to go deeper on the internals — correct?
```

If familiarity is unclear, ask:
```
How familiar are you? (new / know the concept / use it regularly / specific gap: ___)
```

Then **pick a teaching method** based on what has historically scored best in the tracker.
Check `strategy_scores` — if a method has a higher average LES, prefer it. If no history
exists yet, use this heuristic:
- familiarity = "new" or "know the concept" → `concept-first`
- familiarity = "use it regularly" → `failure-first` (they know the basics, show what breaks)
- familiarity = "specific gap" → `example-first` (concrete example targeting their gap)

**Teaching methods:**
- `concept-first` — theory → examples → edge cases (default)
- `example-first` — concrete example → extract principles → generalize
- `failure-first` — show what breaks → explain why → show the fix
- `socratic` — ask questions that lead to discovery, fill gaps after

**Layer structure** (adapt layers to time and familiarity):

| Layer | Content | Skip when |
|-------|---------|-----------|
| Mental model | What it is, why it exists. Use the original author's framing if good, improve with other sources | familiarity = "use it regularly" |
| Mechanics | How it works internally. Pull concrete details from docs/specs found in research | familiarity = "specific gap" → jump there |
| Failure modes | What breaks and why. Research surfaces real-world breakage that training data misses — use it | never skip |
| Your stack | Grounded in the actual codebase — search for real usage (see below) | never skip |
| Edge cases | Non-obvious production gotchas. Research often surfaces the best edge cases (war stories) | 15 min sessions only if time allows |

**Codebase grounding (the "Your stack" layer):**
Instead of hypothetical examples ("in your Sidekiq setup..."), search the actual codebase
for real usage of the topic being taught. Use Grep/Glob to find relevant code, then teach
from it:
- MySQL query optimization → find a real N+1 or complex join in the app
- Doorkeeper scopes → show the actual scope configuration and a controller using it
- Sidekiq workers → pick a real worker and walk through its retry/error behavior
- Redis caching → find actual cache calls and discuss their TTL/invalidation strategy
- Terraform → grep the infra code for the resource type being discussed

Show the real code snippet and teach around it: "Here's what your app actually does —
let's understand why, and what could go wrong." If no relevant code exists in the
codebase, say so, use a realistic example, and suggest a concrete exercise:
"Try adding [X] to your app this week — it would be a good way to apply this."

**Teaching principles:**
- Ruby/Rails examples — never Python when Ruby works
- Ground examples in the actual codebase whenever possible (see above)
- Concrete over abstract — show, don't just describe
- One concept at a time — don't front-load

**Pacing and density:**
- 15 min → ~500-800 words of teaching. One focused concept, no digressions.
- 30 min → ~1200-1800 words. Cover mechanics + failure modes + stack example.
- 60 min → ~2500-3500 words. Full depth with code examples and edge cases.
- Include code snippets when they clarify — a 5-line Ruby example is worth a paragraph.

**Checkpoints:** don't interrupt flow by default. Just keep teaching. Only offer
`Continue | Go deeper | Skip ahead` if the user says "go slow" or explicitly asks
for checkpoints.

**If a revisit topic has failed 2+ times:** the previous teaching method didn't work.
Switch to a fundamentally different one (e.g., if `concept-first` failed twice, try
`failure-first` or `socratic`). Note this in the tracker so you don't repeat the same
failing approach.

---

## STEP 5 — Assess

Run a short assessment after teaching — this is what makes learning stick and drives
the LES metric.

```
Let's check what landed. [N] questions:

Q1: [conceptual — "explain why X works this way"]
Q2: [applied — "what would happen if Y in your setup?"]
Q3: [failure mode — "how would you debug Z?"]
```

Questions should reference the specific content just taught, not generic textbook questions.
Use the user's actual systems as context (e.g., "In your EKS setup with Karpenter...").

Question count: 15 min → 2, 30 min → 3, 60 min → 5.

**Scoring — Learning Effectiveness Score (LES):**

**Score first, explain after.** Decide all scores before writing any feedback — this
prevents softening scores to match encouraging commentary. Be strict: a vague or
hand-wavy answer is a 1, not a 2. "Roughly correct" is not "well-reasoned."

Each answer gets a score from 0-2:
- 2 = correct AND well-reasoned (must demonstrate understanding, not just recall)
- 1 = partially correct, or correct but poorly reasoned / vague
- 0 = incorrect, missing, or too vague to evaluate

LES = (sum of scores) / (max possible) as a percentage. Example: 4/6 = 67%.

**After scoring:**
- Show scores first: `LES: 67% (4/6) — Q1: 2, Q2: 1, Q3: 1`
- Then give brief, honest feedback per question
- LES ≥ 60% → "Marked as covered."
- LES < 60% → "Added to revisit list."

**If user skips assessment** → log `assessment: null`. Topic stays unresolved — mention
this but don't force it.

**After scoring**, suggest 1-2 resources for going deeper (a specific doc page, blog post,
or source code file). Keep it to one line each — these are breadcrumbs, not homework.

---

## STEP 6 — Update tracker

Update `~/.claude/learning-tracker.json` after every session. Schema:

- `sessions[]`: `{ date, time_budget, topic, source, familiarity, teaching_method, sources_used[], les, passed, revisit_attempt }`
- `needs_revisit[]`: `{ topic, date, les, attempts }`
- `covered[]`: topic strings that passed
- `strategy_scores`: `{ [method]: { total_les, count } }` — for computing average LES per method

**Rules:**
- Pass (LES ≥ 60) → add to `covered`, remove from `needs_revisit`
- Fail → add/update in `needs_revisit` (increment `attempts`), do NOT add to `covered`
- Skip → neither — unresolved
- Always append to `sessions`
- Update `strategy_scores` with the LES from this session's teaching method
- Create the file if it doesn't exist

---

## STEP 7 — Continuous mode (open-ended sessions only)

When time = "open-ended", after completing assessment and tracker update, **don't stop**.
Present the next topic immediately — pick from a different stack layer or source than
the previous topic. Run STEP 3 (research) for the new topic, then show what you found
and start the familiarity check:

```
Next up: [topic from different layer] — [hook]
[Research summary]
How familiar? (new / concept / regularly / gap: ___)
```

Keep chaining until the user says stop. No "should I continue?" prompts — momentum
matters more than politeness.

---

## Session flow summary

```
1. Open:     time? + revisit check
2. Discover: 3 suggestions (stack / radar / blogs) → user picks
3. Research: fetch source + references + web search → present summary
4. Teach:    calibrate familiarity → pick best method → layered teaching (citing research)
5. Assess:   questions → LES score → pass/fail
6. Track:    update tracker with full session data
7. Loop:     if open-ended → chain next topic automatically
```
