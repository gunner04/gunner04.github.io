# Amplifier — Setup Guide

## What Is This?

Amplifier is a set of AI-powered career agents that run inside [Claude Code](https://docs.anthropic.com/en/docs/claude-code). When you open Claude Code in this directory, it automatically loads the `CLAUDE.md` file and all your personal context, giving you access to 6 specialized agents and 4 structured workflows.

## Quick Start

### 1. Install Claude Code
If you haven't already, install the Claude Code CLI:
```bash
npm install -g @anthropic-ai/claude-code
```

### 2. Make This Repo Private
This repo will contain personal career information. Make sure it's a **private** repository on GitHub.

### 3. Fill In Your Context Files
This is the most important step. The agents are only as good as the context you give them.

Start with these files in `context/`:

| File | What It Is | Time to Fill | Priority |
|------|-----------|-------------|----------|
| `profile.md` | Who you are, strengths, working style | 20 min | Do first |
| `goals.md` | Career goals at every time horizon | 30 min | Do first |
| `role.md` | Job details, team, company context | 15 min (update as you learn) | Do on day 1 |
| `network.md` | Key relationships and stakeholders | 10 min (grows over time) | Build as you go |
| `journal.md` | Running log of events and learnings | 5 min per entry | Ongoing |

**Tip:** You don't need to fill everything in at once. Start with `profile.md` and `goals.md`, then add to the others as you go. The more context you provide, the better the agents perform.

### 4. Launch Amplifier
```bash
cd amplifier
claude
```

That's it. Claude Code reads `CLAUDE.md` and your context files automatically.

### 5. Start Talking
Try these to get started:

- **"I'm starting a new job in 2 weeks. Help me prepare."** → Triggers the New Role Navigator + First 90 Days workflow
- **"Help me prep for my 1:1 with my manager tomorrow."** → Triggers Meeting Prep agent
- **"Should I take on this project? Here's what it is..."** → Triggers Project Advisor agent
- **"Let's do a weekly review."** → Triggers Weekly Reflector agent
- **"Help me draft an email to my skip-level."** → Triggers Comms Coach agent
- **"What should I be focused on this quarter?"** → Triggers Career Strategist agent

## Architecture

```
amplifier/
├── CLAUDE.md               # Main orchestrator — routes to the right agent
├── context/                 # YOUR personal data (fill these in)
│   ├── profile.md           # Who you are
│   ├── role.md              # Your current job
│   ├── goals.md             # Where you're going
│   ├── network.md           # Your relationships
│   └── journal.md           # Your running log
├── agents/                  # Agent personas and instructions
│   ├── career-strategist.md # Long-term career strategy
│   ├── new-role-navigator.md# First 90 days guidance
│   ├── meeting-prep.md      # Meeting preparation
│   ├── project-advisor.md   # Project evaluation
│   ├── comms-coach.md       # Writing and communications
│   └── weekly-reflector.md  # Weekly reflection sessions
└── workflows/               # Step-by-step structured processes
    ├── first-90-days.md     # New role onboarding plan
    ├── one-on-one-prep.md   # 1:1 meeting prep template
    ├── year-end-review.md   # Year-end review preparation
    └── project-evaluation.md# Project go/no-go framework
```

## How It Works

1. **CLAUDE.md** is the brain. When Claude Code starts, it reads this file and understands it's Amplifier.
2. **Context files** are your memory. Claude reads these to personalize every interaction.
3. **Agent files** define specialized personas. Based on what you ask, Amplifier adopts the right mode.
4. **Workflow files** provide step-by-step processes for common high-stakes situations.

You talk to one system. It decides which agent mode to activate based on your question. You don't need to manually select agents — just ask your question naturally.

## Tips for Getting the Most Out of Amplifier

1. **Keep your journal updated.** Even brief entries give the agents much better context for advice.
2. **Run weekly reviews.** Say "let's do a weekly review" every Friday. It compounds.
3. **Prep for every important meeting.** 5 minutes of prep with the Meeting Prep agent pays off enormously.
4. **Be honest in your context files.** This is private. The more honest you are about your strengths, weaknesses, and goals, the better the advice.
5. **Update context files monthly.** Things change. Keep your files current.
6. **Use it before you need it.** Don't wait for a crisis. Build the habit of checking in regularly.
