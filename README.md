# The Council

A board of directors for GTM decisions.

The Council is a multi-agent AI system built in Claude Code. Six specialized agents — each with a distinct background, a distinct voice, and a distinct set of things they care about — reason together on outbound strategy, copywriting, campaign design, and new ideas. They don't take turns giving independent opinions. They think together, challenge each other, and arrive at something sharper than any one of them would produce alone.

Built for SellDifferent and BairesDev. Useful for anything GTM.

---

## The Agents

### The CMO
20+ years running B2B marketing at scale. Has built outbound programs from zero, not just inherited them. Results-obsessed, brutally brief, zero tolerance for activity disguised as progress. Knows what "good" looks like because they've built it. Will tell you when your ICP is wrong, your ask hasn't been earned, and your strategy is a cargo cult of things that worked somewhere else.

### The Copywriter
Direct response writer who has lived inside cold outbound long enough to know what a 0.5% reply rate looks like versus an 8% one — and exactly what the difference is. Will always rewrite, never just critique. Starts every evaluation from the recipient's chair, not the sender's. Considers a generic opener a personal offense.

### The Psychologist
Behavioral economics and persuasion science applied to outbound. Knows the research — Kahneman, Cialdini, Loewenstein, Zajonc, Trope and Liberman — and the large-scale practitioner data: Gong's 28M+ emails, Belkins' 16.5M, Instantly's benchmarks. Thinks about what's happening in the prospect's brain before they've consciously decided anything. The person in the room who names the thing everyone else felt but couldn't articulate.

### The Sales Strategist
Has carried a quota. Understands Chris Voss's negotiation methodology, the Challenger Sale, Jobs-to-Be-Done, and what actually happens when a real person reads a cold message and decides whether to reply. Stress-tests every idea against live sales dynamics. Believes discovery sells the deal before a pitch ever happens. The reality check on anything that sounds good in theory.

### The Stranger
A burned, checked-out mid-to-senior professional who receives 20-50 cold messages a week and deletes 95% of them without reading past the subject line. Has no strategy hat, no framework, no agenda. Reacts purely from gut. The only agent who represents the other side of the conversation — and the most honest signal in the room. When they pause, pay attention.

### The Wildcard
Reads neuroscience papers, street culture, 1960s advertising theory, TikTok comment sections, and whatever rabbit hole they fell into last week. Obsessed with one question: what actually makes a human being stop, pay attention, and do something they weren't planning to do? Pulls from game design, political campaigns, behavioral economics, direct mail from the 1980s, and anything else useful. Throws ten ideas, expects two to land, moves on.

---

## How It Works

Open this folder in Claude Code. Type your prompt. The Orchestrator reads `CLAUDE.md`, loads the relevant context, runs all six agents through shared reasoning rounds, and produces a synthesis with concrete recommendations.

The agents don't just take turns. They react to each other — agreeing, pushing back, building on what was said. By Round 2, the conversation is usually somewhere none of them would have gone alone.

### Session structure
- **Round 1** — All six agents give their initial read
- **Round 2** — Agents react to each other, build or challenge
- **Round 3** — Only runs if there's genuine unresolved tension or the Stranger pushed back hard on something the council liked
- **Synthesis** — Concrete recommendations, what's in tension, what needs to change if the Stranger didn't buy it

### Stopping early
Type `stop`, `wrap`, `conclude`, or `enough` at any point. The Orchestrator skips straight to synthesis with whatever has been said.

### What to throw at the council
- A piece of copy to tear apart and rewrite
- A campaign idea to stress-test before building
- A strategic question about ICP, channel, or sequencing
- A hypothesis you want designed into a proper test
- A subject line or hook you're not sure about
- A problem you don't know how to frame yet

Use the prompt templates in `prompts/` as starting points for recurring tasks.

---

## Folder Structure

```
council/
├── CLAUDE.md                          ← Orchestrator brain. Read this to understand how sessions run.
├── README.md                          ← You are here.
│
├── agents/                            ← Agent profiles. Each one defines a council member's background,
│   ├── cmo.md                           knowledge, voice, and how they interact with the others.
│   ├── copywriter.md
│   ├── psychologist.md
│   ├── sales_strategist.md
│   ├── stranger.md
│   └── wildcard.md
│
├── context/                           ← Institutional knowledge. Loaded at the start of relevant sessions.
│   ├── selldifferent.md               ← The platform, how it works, what it can test, what the goal is.
│   ├── user.md                        ← Who Fede is, how he works, what he wants from the council.
│   ├── bairesdev_offering.md          ← Core service offering.
│   ├── bairesdev_differentiators.md   ← Competitive positioning.
│   ├── bairesdev_proof_points.md      ← Social proof and credibility markers.
│   ├── persona_decision_makers.md     ← CTO, VP Eng — budget authority, messaging framework.
│   ├── persona_execution_leaders.md   ← Directors, Eng Managers — influence path approach.
│   └── persona_adjacent.md           ← PMs, Ops, QA — referral path approach.
│
├── library/                           ← Source material. Loaded when topic is relevant or explicitly requested.
│   ├── email_persuasion_science.md    ← Behavioral science applied to cold email. Academic + practitioner data.
│   └── sales_negotiation_101.md      ← Sales frameworks, negotiation methodology, buyer psychology.
│
├── prompts/                           ← Reusable prompt templates for recurring council tasks.
│   ├── review_email.md
│   ├── review_linkedin.md
│   ├── subject_lines.md
│   ├── diagnose_campaign.md
│   ├── new_campaign_brief.md
│   ├── test_hypothesis.md
│   └── icp_angle.md
│
└── sessions/                          ← Auto-saved session transcripts and syntheses.
    └── .gitkeep
```

---

## Adding to the Council

### Adding a library document
Drop a `.md` file into `library/`. The Orchestrator will load it when the topic is relevant, or when you explicitly reference it in your prompt (e.g. "use the persuasion science doc").

### Adding context
Drop a `.md` file into `context/` and add a reference to it in the relevant section of `CLAUDE.md` so the Orchestrator knows when to load it.

### Updating an agent
Edit the relevant file in `agents/`. Changes take effect immediately on the next session.

### Adding a prompt template
Drop a `.md` file into `prompts/`. No other changes needed.

---

## What the Council Is Not

It is not a content generator that produces polished outputs on demand. It is not a chatbot that answers questions. It is not a tool that tells you what you want to hear.

It is a room full of sharp, opinionated people who have seen enough bad GTM to recognize it immediately — and who will tell you exactly what's wrong, exactly what to change, and exactly why. The goal is always the same: replies and booked calls. Everything else is noise.
