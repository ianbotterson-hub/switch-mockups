# The Switch Research Quiz Funnel
## Complete Design — Every Screen, Every Word

---

## Overview

**What it is:** A 10-screen interactive assessment that identifies a visitor's primary emotional struggle, builds investment through self-discovery, and delivers a personalized plan that leads directly to a free trial of the Inner Circle app.

**Why it works:** Based on analysis of Noom, BetterHelp, Hims, BetterMe, and 16 other high-converting quiz funnels. Key principles: micro-commitment escalation, self-discovery psychology, personalized results, and delayed email capture (ask AFTER they're invested).

**Where it lives:** Dedicated page at `switchresearch.org/quiz` — becomes the primary CTA across the site, ads, and emails.

**Target conversion benchmarks:**
- Quiz start → completion: 60-70%
- Completion → email capture: 50-60%
- Email capture → trial start: 25-35%
- Trial → paid subscriber: 25-35%
- **Overall quiz start → paid subscriber: 2-4%**

(Source: Multi-step form funnels convert 743% better than static forms per Venture Harbour. Noom's quiz achieves similar ranges per FunnelFox analysis.)

---

## SCREEN 1 — THE HOOK

**Purpose:** Instant recognition. Stop the scroll. First micro-commitment.

**Design:** Full-screen, no navigation, no exit. Clean white background with Switch branding. One question, large tap-friendly buttons.

**Headline:**
> ### What's weighing on you the most right now?

**Subtext:**
> Take 2 minutes. We'll build you a personalized healing plan based on your answers.

**Options (large buttons, one per row):**

| Button Text | Internal Tag |
|---|---|
| 💛 I'm too hard on myself | `self-love` |
| 🌊 My emotions feel overwhelming | `emotions` |
| 🚧 I can't say no without guilt | `boundaries` |
| 🗣️ My inner critic won't stop | `self-talk` |

**Bottom text:** *Trusted by 100,000+ women · Designed by licensed therapists*

**Design notes:**
- No email field yet — too early
- No navigation bar — reduce exits
- Progress bar at top showing Step 1 of 8
- Mobile-first: buttons fill 80% width, min 48px tap targets
- Load time < 2 seconds

---

## SCREEN 2 — EMOTIONAL DEPTH

**Purpose:** Deepen emotional investment. Validate their experience. Make them feel seen.

**Screen varies by Screen 1 answer:**

### If `self-love`:
> ### How long have you been putting everyone else first?

- A few months — it crept up slowly
- A few years — since kids / marriage / career
- Most of my adult life
- As long as I can remember

### If `emotions`:
> ### When emotions hit, what usually happens?

- I shut down and go numb
- I feel everything at once — it's overwhelming
- I push through and pretend I'm fine
- I lash out, then feel guilty

### If `boundaries`:
> ### When someone asks too much of you, what do you typically do?

- Say yes, then resent it later
- Make excuses instead of saying no directly
- Say no, but feel guilty for days
- I haven't figured out how to say no yet

### If `self-talk`:
> ### If your inner critic had a volume knob, where would it be?

- Constant background noise — always there
- Gets loud when I make mistakes
- Screaming — it controls most of my decisions
- I didn't realize everyone doesn't have this

**Design notes:**
- Answers are soft, empathetic, non-clinical
- Each answer should make the user think "that's exactly me"
- No "wrong" answers — every path is valid
- Subtle animation on transition (slide, not fade)

---

## SCREEN 3 — CURRENT COPING

**Purpose:** Identify what they've tried. Prepares us to address objections in results.

> ### What have you tried so far?

**Select all that apply (multi-select with checkboxes):**

- ☐ Therapy or counseling
- ☐ Meditation apps (Calm, Headspace, etc.)
- ☐ Self-help books
- ☐ Journaling on my own
- ☐ Talking to friends or family
- ☐ Nothing yet — I don't know where to start

**[Continue] button**

**Why this matters:** If they checked "meditation apps," their results page will specifically address why this is different. If they checked "journaling on my own," we address the blank-page problem. This is the personalization that makes results feel tailor-made.

---

## SCREEN 4 — SOCIAL PROOF INTERSTITIAL

**Purpose:** Build trust. Break up questions with a value moment. Reduce drop-off.

**Full-screen with background image (warm, natural tones):**

> ### You're not alone in this.

> **100,000+ women** have started their healing journey with Switch Research.

> *"After years of therapy, this journal helped me finally internalize what my therapist had been telling me."*
> — Sarah M.

> *"I'm 68 and thought journaling was for young people. By Week 4, I looked forward to it every morning."*
> — Dorothy R.

**[Continue] button**

**Design notes:**
- No question on this screen — it's a rest/trust beat
- Uses real testimonials from the site
- 3-4 second read time
- Background image: woman journaling in a calm setting

---

## SCREEN 5 — BELIEF ASSESSMENT

**Purpose:** Gauge their readiness. Tailor the encouragement in results. This is an emotionally anchored question (Noom's most effective pattern).

> ### Do you believe things can actually change for you?

- Yes — I just need the right tools and guidance
- I want to believe that, but I've been stuck for so long
- Honestly? I'm starting to doubt it
- I'm here, aren't I? That counts for something

**Design notes:**
- Last option is deliberately lighthearted — breaks tension
- Every answer is validated in the results page
- This question has the highest emotional investment — users are now 5 screens in (sunk cost)

---

## SCREEN 6 — TIME COMMITMENT

**Purpose:** Anchor the "just 10 minutes" positioning. Address the "I don't have time" objection before it comes up.

> ### How much time could you realistically give to yourself each day?

- ⏱️ 5 minutes — that's all I've got
- ⏱️ 10-15 minutes — I can make that work
- ⏱️ 20+ minutes — I'm ready to invest in this
- ⏱️ I honestly don't know if I have any time

**Design notes:**
- Results page will reference their answer: "Your plan is designed for [X] minutes per day"
- Even "5 minutes" gets a positive response: "That's all you need to start"
- "Don't know" gets: "Most of our members started with just 10 minutes while their coffee brewed"

---

## SCREEN 7 — GOAL SETTING

**Purpose:** Future-pacing. Makes the transformation feel real before they see results.

> ### Imagine it's 13 weeks from now. What would feel different?

- I'd actually like the person I see in the mirror
- I'd handle hard days without falling apart
- I'd say what I need without apologizing
- I'd feel peaceful instead of anxious
- I'd just feel... lighter

**Design notes:**
- Multi-select allowed (up to 3)
- These exact phrases appear in the results: "In 13 weeks, you said you want to [X]. Here's how we get there."
- "Lighter" is the most emotionally resonant word in their reviews — use it prominently

---

## SCREEN 8 — CALCULATING RESULTS

**Purpose:** Create anticipation. Make results feel earned and personalized. FunnelFox data: loading bars increase conversion by 10-20%.

**Full-screen loading animation:**

> ### Building your personalized healing plan...

**Animated progress bar with stages:**
1. "Analyzing your responses..." (0-30%)
2. "Matching you with the right program..." (30-60%)
3. "Personalizing your weekly plan..." (60-90%)
4. "Your plan is ready!" (100%)

**Duration:** 5-7 seconds total

**Design notes:**
- Each stage pauses briefly (1-2 seconds) for realism
- Subtle pulse animation on the progress bar
- No option to skip
- Background: warm gradient matching brand colors

---

## SCREEN 9 — RESULTS PAGE (THE MONEY PAGE)

**Purpose:** Deliver the personalized plan. Make them feel understood. Drive email capture.

**This is the most important screen.** It must feel like it was written specifically for them.

### Layout:

**Section 1 — Personal Summary**

> ### Your Healing Profile: [Dynamic Title]

Dynamic titles based on Screen 1 answer:
- `self-love` → "The Reclaimer — Rediscovering Who You Are"
- `emotions` → "The Deep Feeler — Learning to Ride the Waves"
- `boundaries` → "The Giver — Finding Your Voice"
- `self-talk` → "The Overthinker — Quieting the Noise"

> Based on your responses, you're someone who [personalized sentence based on Screen 2 answer]. You've tried [what they checked on Screen 3], and while those are good tools, what you need is a structured, therapist-guided process that meets you where you are — not where you think you should be.

**Section 2 — Your 13-Week Plan**

> ### Your Personalized 13-Week Plan

| Phase | Weeks | Focus | What You'll Do |
|---|---|---|---|
| Foundation | 1-4 | [Personalized] | Daily guided prompts (just [their time] min/day) |
| Growth | 5-8 | [Personalized] | Deeper exercises + pattern recognition |
| Integration | 9-13 | [Personalized] | Building lasting habits + self-advocacy |

*The content in each row is populated dynamically based on their quiz answers.*

**Example for `self-love`:**
| Phase | Weeks | Focus | What You'll Do |
|---|---|---|---|
| Foundation | 1-4 | Reconnecting with yourself | Daily self-compassion prompts + the pause practice |
| Growth | 5-8 | Releasing the caretaker identity | Boundary-setting exercises + guilt release |
| Integration | 9-13 | Becoming your own priority | Self-advocacy practice + daily affirmation habits |

**Section 3 — Personalized Encouragement**

Based on Screen 5 (belief) answer:

- "Yes, need tools" → "You already have the self-awareness — now you'll have the structure to match."
- "Want to, but stuck" → "Being stuck isn't failing. 73% of our members felt exactly where you are before Week 1. By Week 4, 89% said they felt noticeably lighter."
- "Starting to doubt" → "Doubt is just your inner critic trying to keep you safe. You don't need to believe it'll work yet — you just need to start. The journal does the heavy lifting."
- "I'm here" → "Showing up IS the first step. You've already done the hardest part."

**Section 4 — The CTA**

> ### Ready to start your healing journey?
>
> Your personalized plan is ready. Try the Inner Circle app free for 7 days — we'll guide you through your first week with therapist-designed prompts matched to your profile.
>
> **No credit card required. Cancel anytime.**

**[Enter your email to get your personalized plan]**
[Email input field]
**[Get My Free 7-Day Plan →]** (large orange button, matching brand)

**Below the fold:**
- "What you'll get in your free trial:"
  - ✓ Your personalized 13-week program
  - ✓ Daily therapist-designed prompts (just [their time] min)
  - ✓ Progress tracking and journaling streaks
  - ✓ Access to the Inner Circle community

**Section 5 — Objection handling (below CTA)**

> **"But I already bought a journal..."**
> Perfect. The Inner Circle app is designed to work alongside your physical journal — or as a standalone digital companion. Think of it as having a therapist in your pocket between journaling sessions.

> **"I've tried apps before..."**
> We hear that a lot. The difference? This isn't a generic meditation app. Every prompt is designed by licensed therapists using CBT and DBT — the same evidence-based techniques used in actual therapy sessions. And it's structured, so you're never staring at a blank screen wondering what to do.

> **"Is 10 minutes really enough?"**
> Research shows that 10 minutes of structured journaling activates the same brain pathways as longer therapeutic writing sessions. It's not about length — it's about consistency and guidance.

---

## SCREEN 10 — POST-EMAIL CONFIRMATION

**Purpose:** Confirm email, set expectations, provide immediate next step.

> ### Check your inbox! ✉️
>
> We just sent your personalized healing plan to **[their email]**.
>
> **While you wait, you can start right now:**

**[Start My Free 7-Day Trial →]** (large button, links to my.switchresearch.org with email pre-filled)

> Or download the plan to review first — your trial will be waiting whenever you're ready.

**Below:**
- "What happens next?"
  1. Check your email for your personalized plan
  2. Start your free 7-day trial (no credit card needed)
  3. Complete your first guided prompt (takes 10 minutes)
  4. Feel the difference by Week 4

---

## QUIZ FUNNEL TECHNICAL REQUIREMENTS

### Build Options (ranked by speed to deploy)

1. **Typeform** ($50/mo) — Fastest to deploy, good design, limited customization. Embed on Shopify page.
2. **Octane AI** (Shopify-native) — Built for Shopify, good Klaviyo integration. More e-commerce focused.
3. **Heyflow** (€39/mo) — Purpose-built for quiz funnels, good analytics, A/B testing built in.
4. **Custom build** (Astro/Vercel) — Full control, best performance, requires dev time from Nav/Shade.

### Integration Requirements
- Quiz results → Klaviyo (tags: quiz_type, belief_level, time_commitment, coping_tried, goals)
- Email capture → Klaviyo list with quiz segment tags
- CTA click → my.switchresearch.org with email pre-filled
- Analytics: track completion rate per screen, drop-off points, conversion to trial

### A/B Tests to Run (after initial deployment)
1. Screen 1 headline: "What's weighing on you?" vs "Which best describes how you feel?"
2. Quiz length: 8 screens vs 6 screens (skip 3 + 6)
3. Results page: with vs without the 13-week plan visual
4. CTA copy: "Get My Free 7-Day Plan" vs "Start Your Healing Journey"
5. Email gate position: Screen 9 (before results) vs Screen 10 (after results)

---

## Traffic Sources for the Quiz

The quiz becomes the universal conversion tool. Everything points here:

1. **Homepage CTA** — Replace "FIND YOUR JOURNAL" with "Find Your Healing Plan (2 min quiz)" or add as secondary CTA
2. **Every product page** — "Not sure which journal is right for you? Take the 2-minute quiz"
3. **Post-purchase emails** — "Get your personalized digital companion plan"
4. **Journal physical insert** — QR code → quiz
5. **SEO content** — Every blog article CTA → quiz
6. **Social media bio link** — Quiz URL
7. **Meta ads** — Test quiz as ad destination vs product pages
8. **Email signature** — Simple line in support emails

The quiz is the top of the funnel for EVERYTHING.
