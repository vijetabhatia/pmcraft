<p align="center">
  <img src="assets/logo.svg" alt="PMCraft" width="80" />
</p>

<h1 align="center">PMCraft</h1>

<p align="center">
  <em>Craft your communication. Land the offer.</em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-1.0.0-7c6fff" alt="Version" />
  <img src="https://img.shields.io/badge/license-MIT-34d399" alt="License" />
  <img src="https://img.shields.io/badge/dependencies-zero-22d3ee" alt="Dependencies" />
  <img src="https://img.shields.io/badge/file_size-94KB-fbbf24" alt="Size" />
  <img src="https://img.shields.io/github/stars/vijetabhatia/pmcraft?style=social" alt="Stars" />
</p>

---

## The Problem

You've read *Cracking the PM Interview*. You know CIRCLES and STAR. You can whiteboard a product strategy in your sleep.

**And you still get rejected.**

The feedback always sounds the same: *"Hard to follow," "Lacked structure," "Good ideas but couldn't articulate clearly."*

Here's the uncomfortable truth: **PM interviews don't test what you know. They test how you communicate what you know.** And no book, course, or mock interview platform systematically trains that skill.

PMCraft does.

---

## What PMCraft Does Differently

Most PM prep focuses on *what* to say. PMCraft focuses on *how* to say it — the communication layer that separates "good answer" from "strong hire."

It targets three specific failure modes:

| Failure Mode | What Happens | How PMCraft Fixes It |
|---|---|---|
| **Can't find the right words** | You hedge, use filler, sound unsure | 24 phrase mastery drills build a pre-loaded vocabulary |
| **Can't structure thoughts** | You jump between points, lose the thread | 5 frameworks give you a skeleton before you speak |
| **Can't pace answers** | You rush (45 sec) or ramble (8 min) | Timed mocks with phase coaching calibrate your internal clock |

---

## Preview

<p align="center">
  <img src="assets/preview-landing.svg" alt="PMCraft Landing Page" width="100%" />
</p>

<p align="center">
  <img src="assets/preview-dashboard.svg" alt="PMCraft Dashboard" width="100%" />
</p>

---

## Quick Start

```bash
git clone https://github.com/vijetabhatia/pmcraft.git
open pmcraft/index.html
```

That's it. No `npm install`. No build step. No server. No account. It's a **single HTML file**.

---

## Features

### Frameworks — Learn the Structure

Five battle-tested communication frameworks, each with step-by-step breakdowns, timing guides, and model answer walkthroughs:

| Framework | When to Use | Structure |
|-----------|------------|-----------|
| **SCOPE** | Product sense | Situation > Customers > Opportunities > Proposals > Evaluate |
| **BUILD** | Design / feature | Background > Users > Insights > Layout > Deliver |
| **DRIVE** | Strategy | Define > Research > Identify Options > Validate > Execute |
| **PULSE** | Metrics | Purpose > User Funnel > Leading Indicators > Star Metric > Exclusions |
| **STAR+** | Behavioral | Situation > Task > Action > Result + Reflection & PM Principle |

### Drills — Build Muscle Memory

62 quick-fire questions across three types, with Easy / Medium / Hard difficulty tiers that unlock as you level up:

- **Phrase Mastery** (24 questions) — Pick the power phrase for a given scenario
- **Framework Recall** (23 questions) — Test your framework knowledge under pressure
- **Word Swap** (15 questions) — Replace weak phrasing with executive-level alternatives

### Deep Practice — Simulate the Real Thing

Full PM interview questions with a countdown timer that coaches you through each phase:

```
[0:00-0:45]  Clarify & announce your framework
[0:45-1:30]  Set up your structure
[1:30-3:30]  Core analysis — go deep here
[3:30-4:30]  Make your recommendation
[4:30-5:00]  Land the plane — summarize
```

Then self-rate across 5 dimensions to track your growth.

### Gamification — Make Practice a Habit

- **XP & 9 Levels** — Novice through Interview Legend
- **Daily Streaks** — Consistency > cramming
- **Skill Radar** — 5-axis chart tracking Structure, Word Choice, Pacing, Confidence, Conciseness
- **30-Day Calendar** — GitHub-style contribution heatmap for your streak
- **Exportable Stats Card** — Download a PNG to share on LinkedIn
- **Daily Quests** — 4 challenges to complete each day

### Company Playbooks — Know Your Audience

Tailored strategies for Meta, Google, Amazon, Microsoft, and Apple — covering culture signals, what they value in answers, and how to adapt your communication style.

---

## Who This Is For

**Primary:** Mid-level PMs (3-6 years) actively interviewing at top tech companies. You know the content — you need to sharpen the delivery.

**Also useful for:** Junior PMs learning communication patterns for the first time. Senior PMs refreshing after years away from interviews. Anyone who wants to sound more structured and confident in high-stakes conversations.

---

## Architecture

PMCraft is intentionally simple:

```
index.html          Everything lives here (94KB)
├── CSS             Dark theme, responsive, CSS custom properties
├── HTML            Landing page + 10 tabbed sections (SPA)
└── JavaScript      State (localStorage), drills, timer, Canvas charts
```

No framework. No build tools. No server. No dependencies. **Open the file and it works.**

All progress data stays in your browser's `localStorage`. Nothing is sent anywhere.

---

## Difficulty Progression

| Tier | Unlocks At | Questions Per Session | What It Tests |
|------|-----------|----------------------|---------------|
| Easy | Level 1 | 5 | Core concepts, basic phrases |
| Medium | Level 3 | 6 | Nuanced application, deeper reasoning |
| Hard | Level 5 | 7 | Expert judgment, ambiguity, recovery |

---

## Project Documents

This repo includes the full PM documentation you'd expect from a product owner:

| Document | Description |
|----------|-------------|
| [PRD](docs/PRD.docx) | 14-section Product Requirements Document |
| [Strategy One-Pager](docs/strategy-one-pager.docx) | Vision, positioning, competitive moat, GTM |
| [User Research Summary](docs/user-research-summary.docx) | Personas, pain points, JTBD, interview insights |
| [Metrics Framework](docs/metrics-framework.docx) | North-star metric, funnel, leading/lagging indicators |
| [Cheat Sheet](docs/pm-interview-cheatsheet.pdf) | Printable one-page reference with all frameworks |

---

## Roadmap

**v1.1 — Community (April 2026)**
Community-contributed drill questions, additional company playbooks, bug fixes

**v1.2 — Polish (May 2026)**
PWA support, dark/light theme toggle, WCAG 2.1 AA accessibility audit

**v2.0 — Intelligence (Q3 2026)**
Spaced repetition, in-browser voice recording, optional AI-powered answer feedback

---

## Contributing

Contributions are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

**Easiest ways to contribute:**
- Add drill questions (especially Hard tier)
- Add company playbooks (Stripe, Airbnb, Spotify, Netflix)
- Improve mobile responsiveness
- Report bugs or suggest features via Issues

---

## Why I Built This

I kept failing PM interviews. Not because I didn't know the frameworks — I could recite CIRCLES in my sleep. I failed because I couldn't *communicate* clearly under pressure. I'd hedge, ramble, lose my thread, and watch the interviewer's eyes glaze over.

Every resource I found focused on *what* to say. Nothing trained *how* to say it. So I built the tool I wished existed.

If you've ever walked out of an interview knowing your ideas were good but your delivery wasn't — this is for you.

---

## License

MIT — see [LICENSE](LICENSE) for details.

---

<p align="center">
  <strong>Craft your communication. Land the offer.</strong><br/>
  <a href="https://github.com/vijetabhatia/pmcraft">github.com/vijetabhatia/pmcraft</a>
</p>
