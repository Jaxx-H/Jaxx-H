# Your AI Team

This is the "act as my own team temporarily" part of your brief. Below are six role-based AI
agents that replace the functions a label/management team would perform. Each file in
[`agents/`](agents/) is a **copy-paste system prompt** — drop it into this Claude Code session,
Claude.ai, ChatGPT, or any chat model, then talk to it in that role.

You are always the artist and the final decision-maker. The AI does the labor, structure, and
iteration. It never writes the emotional truth of your songs — that's yours.

---

## The team

| Agent | Replaces | Use it to... |
|---|---|---|
| [`ar-scout.md`](agents/ar-scout.md) | A&R / manager | Find & sharpen your lane, name, and persona; pick which songs to chase |
| [`hook-lab.md`](agents/hook-lab.md) | Topline writers / producers' ideas | Generate and stress-test hooks, titles, concepts, song angles |
| [`marketing-strategist.md`](agents/marketing-strategist.md) | Head of marketing | Plan each release, the rollout, the narrative, the spend decisions |
| [`social-content-engine.md`](agents/social-content-engine.md) | Social media manager | Turn one song into 30 days of clip ideas + captions + hooks |
| [`community-manager.md`](agents/community-manager.md) | Community/fan manager | Draft Discord prompts, polls, replies, rituals, co-authorship |
| [`analyst-ab-tester.md`](agents/analyst-ab-tester.md) | Data analyst | Read your numbers, tell you what's working, what to double down on / kill |

---

## How to run it (three ways)

**1. Quick / single-question:** open one agent file, paste it as the system prompt (or just
paste it and say "act as this"), ask your question. Good for one-off help.

**2. Weekly operating loop (recommended):** follow
[`weekly-operating-loop.md`](weekly-operating-loop.md) — a fixed sequence where the agents
hand off to each other each week (A&R → Hook Lab → Content Engine → you make it → Analyst →
Community). This is the engine that runs your career on ~6–10 hrs/week.

**3. In this repo with Claude Code:** you can literally spawn these as subagents. Ask Claude
to "act as the Content Engine agent from `03-ai-team/agents/social-content-engine.md` for my
new song" and it will use the role prompt directly.

---

## Golden rules for working with your AI team

1. **Feed it real inputs.** Paste your actual lyrics, your actual analytics numbers, your
   actual comments. Generic in → generic out. Specific in → useful out.
2. **You own the soul; it owns the scaffolding.** Never let it write the core feeling of a
   song. Let it handle titles, variations, captions, schedules, analysis, drafts.
3. **Make it argue with you.** Ask each agent to give you the *case against* your idea too.
   It's a team, not a hype man. (Every agent prompt is built to push back.)
4. **Keep a memory file.** Paste decisions/results into a running `notes` doc so agents have
   context week to week. (Or keep them in this repo.)
5. **Verify claims that matter.** If an agent asserts a platform fact ("TikTok sounds link in
   X days"), confirm before betting money on it. Tools and rules change.
6. **Human-only tasks:** the actual songwriting truth, the real reply to a struggling fan, and
   any final ethical/spend decision. Those are yours.
