---
title: "Agent Factories Aren't for Everyday Developers"
description: "Agent factories are all the trend, and everybody is posting about theirs. I built one, and it used up a week of my Claude Code limit in a day. Even a smaller version had me out by Thursday. Where the tokens went, and what gets me through the week now."
pubDate: 2026-12-05T12:00:00-07:00
tags: ["claude", "ai", "tooling", "workflow"]
---

## The Problem

Agent factories, or software factories as a lot of people call them, are all the trend right now, and everybody seems to be posting about theirs. [Lauren Tan](https://www.youtube.com/watch?v=O_zcc6Xl12g) talks about projects coordinating hundreds or even thousands of cloud agents. [Ben Holmes](https://x.com/BHolmesDev/status/2106510336413012463) has shared the multi-agent system behind his team's software factory. [Matt Pocock](https://www.youtube.com/watch?v=-QFHIoCo-Ko) walks through a workflow where a planner sends sandboxed agents off to build in parallel, and teaches a course on [software factories](https://www.aihero.dev/cohorts/software-factories-for-real-engineers-xdy1m). The idea is the same each time: many agents writing, reviewing and QAing code on their own, many tasks in parallel, all day.

I wanted one too, and I wasn't starting from scratch. AI already writes most of my code, and it also reviews and QAs that code through the skills in my toolkit, [kc-claude-kit](https://github.com/kcsujeet/kc-claude-kit). I've written about [how that setup works](/blog/goodbye-to-code-editors). An agent factory is that same loop running on its own, so building one felt like the next step.

So I built one into the kit, an autopilot plugin. You give it an approved plan, a staff-engineer skill splits the plan into units, and a workflow runs each unit through an engineer, a review, persona QA and verification until it's clean, with a PR at the end.

![Tree diagram of the autopilot plugin: an approved plan goes to a staff-engineer skill, which splits it into units 1 to N. Each unit has its own worktree and runs through engineer, review, persona QA and verification agents until clean, and ends in a PR.](./images/claude-limits-autopilot-tree.png)

I expected my usage limit to cover it, but I hit the weekly limit in one day. I haven't worked on the plugin since.

So I tried a smaller version of the same idea. Instead of a whole factory, I worked on several things at once, each in its own session: a ticket, a PR review, another ticket, another review. Inside each session, when a change was ready, my review skill started its own set of agents to check it. I still hit the weekly limit, and it got worse every week. Some weeks I was done by Thursday, and couldn't get any more work done until it reset.

On my worst days, a single day took about a third of the weekly limit: 31% on Tuesday, November 24, and 34% the day after. A week has five working days, so anything over 20% a day runs out before the week does. In the last two weeks, half of my working days went over that line.

The daily numbers in the chart below are estimates, since the usage page only shows where the week stands right now, not a history. But they match what I saw: there were days when I watched the meter climb by 30% or more.

![Bar chart of my estimated daily share of the weekly limit from November 5 to December 5, with a dashed line at 20%, the pace that uses up the week in five working days. Days over the line: 25% on November 6, 20% on November 19, 31% on November 24, 34% on November 25, 28% on November 26, 29% on December 3 and 25% on December 4. Most other working days sit between 10% and 20%, and weekends are near zero.](./images/claude-limits-month.png)

That's when I had to start cutting my token usage. I looked at where the tokens were going and tried a bunch of things. Some of what I found comes back to running things in parallel, which is what a factory is built on, and some of it is what a single session spends on every call. That's what this post is about.

## The Investigation

To work out where the tokens were going, I first had to understand what a single step in a Claude Code session costs. That comes down to how each call to the model works.

The model doesn't remember anything between calls. Every time Claude takes a step, like reading a file or running a command, Claude Code sends a new request with the whole context so far: the system prompt, the tool definitions, your rules and `CLAUDE.md`, the list of skills, and every message and tool result in the conversation. A session with 200k tokens of context sends 200k tokens on every call.

What keeps that affordable is prompt caching. If the start of a request is the same as a recent one, the model reads that part from a cache instead of processing it again. The [prompt caching docs](https://platform.claude.com/docs/en/build-with-claude/prompt-caching) list three prices, all relative to normal input tokens:

- A cache read costs 0.1 times the base input price.
- A cache write with the default 5-minute lifetime costs 1.25 times the base price.
- A cache write with a 1-hour lifetime costs 2 times the base price.

A cache hit needs the prefix to be identical, up to the point that was cached. So a call is cheap when most of its context is already cached, and expensive when a lot of it has to be written fresh. A write costs 12.5 times as much as a read.

> **NOTE**: I couldn't find anything from Anthropic on how the weekly limit weighs cache reads against cache writes. The cost numbers in this post use API pricing as a stand-in.

With that in mind, I measured one day of my own usage: 3,465 calls, each message counted once.

- Top-level sessions were 75% of the spend.
- Cache reads were 73% of the spend.
- 87% of top-level calls ran with more than 200k tokens of context.
- Re-reading the context beyond the first 200k tokens was 33% of all spend on its own.

![Bar chart of one day of my usage, 3,465 calls: cache reads were 73% of spend, top-level sessions 75% of spend, calls above 200k context 87% of top-level calls, and re-reading past 200k tokens 33% of spend.](./images/claude-limits-one-day.png)

Most of my tokens weren't going into the work itself. They were going into re-reading context, over and over.

## The Root Cause

The cost of a session comes down to two things multiplied together: how many calls it makes, and how much context each call carries. A factory is built on parallel work, and parallel work pushes up both, in three ways.

The first is that every session carries its own context. Four sessions in parallel means four contexts, each one re-read on every call. In my setup, each of those sessions was a long one, often past 200k tokens.

The second is that every agent starts from scratch. My review skill starts one agent per review topic (naming, testing, React, security, and so on) plus a verification agent, and back then the whole review ran again after every round of fixes. I looked at the 254 subagents my sessions started over the last few weeks. The first call of a typical one (the median) carried 43,300 tokens of context, and 37,700 of those were written to the cache. Only 2,900 were read from it.

This follows from how caching works. A cache hit needs an identical prefix, and each agent's prompt is its own: its own brief, its own instructions. There's nothing in the parent session's cache it can reuse, so it writes its own. At API prices, that first call costs about the same as 47,000 normal input tokens, before the agent has done any work. Four sessions each running a full review means paying that for every topic, in every session, on every round.

![Bar chart of a new agent's first call, 37,700 tokens at API prices: written to the cache at 1.25 times the base price it costs the same as 47,125 input tokens; read from the cache at 0.1 times it would cost 3,770.](./images/claude-limits-first-call.png)

The third is what an agent does once it starts. When I audited a set of rule files with three parallel agents, the [numbers](https://github.com/kcsujeet/kc-claude-kit/pull/102) looked like this:

![Bar chart of cache reads per agent in one rule-file audit: one agent walking every file made 146 calls with a 228k peak context and 23.1M cache reads; a second agent walking files made 61 calls, 159k peak, 6.9M; a third made 21 calls, 147k peak, 2.0M; four narrowly briefed agents afterwards made 6 to 23 calls each, 75 to 97k peak, 0.4 to 2.0M each.](./images/claude-limits-agents.png)

The agent that walked every file made the most calls, and its context kept growing, so each call cost more than the last. The narrowly briefed agents each did one small job.

An agent factory is all three of these at once: many long-running contexts, many fresh agents, and agents that keep going. The autopilot was the full version, and it used up a week's limit in a day. The parallel sessions were my smaller version, and I thought they would be the middle ground. They weren't. Even that wasn't feasible for me.

So now, when I see another post about someone's agent factory, I assume they're spending far more than any monthly plan. Maybe it works for them. For everyday developers like us, it doesn't. A bigger plan wouldn't change that for me either. If I paid for a $100 or $200 a month plan myself, I'd expect the same result, and that's more than I could ever spend on it anyway.

Parallel work isn't the whole story, though. Even one session on its own spends tokens in three places I could cut. Every tool result lands in the context, and every call after it re-reads it. A session can grow toward 1M tokens before it compacts. And my always-on rules rode along in every call, whether the step needed them or not.

## The Solution

### Working sequentially

The first thing I changed was to stop working in parallel. I work on one thing at a time now: finish the ticket, then the review, then the next ticket. Each piece of work gets a fresh session, and the kit refuses to [fork a session](https://github.com/kcsujeet/kc-claude-kit/pull/115) with more than 100k tokens of context, because a fork copies the whole history into the new one.

![Diagram of the same four pieces of work, two tickets and two PR reviews. Before, all four sessions ran at once, and each started review agents for naming, testing, React, security and more, plus verification. Now, one session runs at a time with the same per-topic review agents, and the other three wait as next.](./images/claude-limits-before-and-now.png)

I can't fully separate how much of the saving comes from caching and how much comes from running fewer agents overall. What I can say is that it's the change that saved me the most.

### Fewer review rounds

The one place I still run agents in parallel is the review, as the figure above shows: each session still starts one agent per topic. To save tokens, I tried making it run [one reviewer agent](https://github.com/kcsujeet/kc-claude-kit/pull/176) that goes through every topic in turn. It didn't go well. It missed real defects that the per-topic agents used to catch: a file that had only been moved got treated as old code nobody touched, a guard was missing on a sibling code path, and a type cast was quietly hiding a type error. It also cut corners. It marked checklist items as passing without running the searches behind them, so a pass didn't mean the check had happened.

Those misses would have come back later as rework, and rework costs tokens too. So I switched back to one agent per topic. Each of those agents has one narrow job, like the narrowly briefed agents above, and better reviews are worth what they cost.

What I could still cut was how many times the review ran. For a while, it ran in a loop: review, find, fix, then review again. Every round came back with findings. After the first couple of rounds they were small things, and I'd end up telling Claude to ignore them and move on. I was doing that every single time, and that's when I realized the rounds after the first few were running for nothing.

A fresh round of a dozen review agents nearly always finds something, and a lot of what it found was in code the last round's fixes had just written. In [one pass](https://github.com/kcsujeet/kc-claude-kit/pull/77), the second round raised 19 items, and 16 of them were on lines the fixes had written. Another time, a two-file fix to a form's validation went through four review rounds, which took two-thirds of the time spent on the whole task.

So I [capped the rounds](https://github.com/kcsujeet/kc-claude-kit/pull/131). Now a review gets two rounds at most. The first round reviews the whole change, and its findings get fixed. The second round reviews only what those fixes changed, not the whole change again. Whatever is left after that gets settled directly: fixed with a test, dismissed with a reason, or handed to me.

Running round after round was naive of me. The review is there to catch what matters, not to make the code pristine, and one or two rounds is enough for that.

### Code Mode

[Code Mode](https://code.claude.com/docs/en/code-mode) came along at the right time, and it added to what working sequentially saved. Normally, Claude asks for tools like Bash, Read, or Edit directly: it reads a file, the result goes back to the model, it runs a command, that result goes back too. Each of those results lands in the context, and every call after it re-reads it.

In Code Mode, the docs say Claude "writes a piece of JavaScript that makes the tool calls", and Claude Code runs it in your session. The script can run commands in parallel, pass one result into the next call, and hand back only the output Claude needs, so less of it lands in the context.

It's experimental and off by default. You turn it on with an environment variable:

```bash
CLAUDE_CODE_EXPERIMENTAL_CODE_MODE=1 claude
```

or in the `env` block of `~/.claude/settings.json`:

```json
{
  "env": {
    "CLAUDE_CODE_EXPERIMENTAL_CODE_MODE": "1"
  }
}
```

It needs Claude Code v2.1.323 or later, and project settings files ignore the variable.

I turned it on the day it came out. It was marked experimental, but I was desperate enough to try anything. It worked out well: I haven't had a single problem with it since.

I haven't run a clean before-and-after on my own work, but other people have measured it. [MindStudio](https://www.mindstudio.ai/blog/claude-code-mode-token-savings-test/) ran five tests across four tasks and saw about 35% fewer input tokens, or about 17% once cached tokens are weighted by what they cost. Most of that came from the overhead each message carries, which dropped from about 60,000 tokens to about 38,000. [AgentsRoom](https://agentsroom.dev/blog/claude-code-code-mode-tested) ran one task, a link check over 138 Markdown files, and saw 29% fewer input tokens (112,905 against 159,927). It wasn't faster, though: Code Mode took 31 seconds against 14.

![Dot chart of Code Mode tests by others, input tokens with Code Mode off and on: MindStudio's overhead per message went from about 60k to about 38k; AgentsRoom's link-check task went from 159,927 to 112,905.](./images/claude-limits-code-mode.png)

The catch for me is where it runs. The docs say it only works in an interactive `claude` session in a terminal, not in the VS Code panel, the desktop app, or cloud sessions. I moved my coding into the desktop app a few weeks ago, and after that the terminal feels limited to me. For now, the tokens win, so I work in the terminal.

### Compacting sooner

The current models give Claude Code a context window of 1M tokens. A bigger window lets a session run longer before it compacts, but every call in that session re-reads everything in it. In the day I measured, 87% of top-level calls ran above 200k tokens, and re-reading past 200k was a third of the spend.

So I set auto-compaction to fire earlier. I tried 200k first, but my sessions were getting auto-compacted quite often, so I bumped it to 500k. You can set it for the current model with the `/autocompact` command:

```text
/autocompact 500k
```

or for every session with the `CLAUDE_CODE_AUTO_COMPACT_WINDOW` environment variable, which takes a token count of `100000` or more. `/autocompact auto` puts it back to the default.

Since then, Claude Code changed that default, to right around where I'd landed. From the [model configuration docs](https://code.claude.com/docs/en/model-config#compaction-near-400k-on-a-1m-model): "On current models with a native 1M context window, auto is 400K, so your session compacts near 400K tokens, or later in some cases." The same section says later requests are smaller when compaction runs sooner, so long sessions use fewer tokens. So this is one anyone can do: leave it on `auto`, or pick a number, but don't let a session grow to 1M.

### Trimming the always-on rules

This one is smaller, but it's paid on every call. kc-claude-kit started out as rule files: a working agreement for how Claude should take on a task, plus a rule file per topic, like naming, testing and React. They came out of the review. When Claude wrote code, it often didn't follow my conventions, and the problems only got caught later, when the review agents checked the change. So I thought, why not make the rules always on, so Claude knows how to write the code well in the first place?

That backfired. Always-on text is in the context from the first call, so it gets re-read on every call after that, in every session. And it wasn't only the tokens. I think that much text was also polluting the context with information most steps didn't need, and making the model worse at following the rules that did matter.

I can't measure that part myself, but I'm not the only one who has noticed it. Claude Code's [memory docs](https://code.claude.com/docs/en/memory) say "Longer files consume more context and reduce adherence," and recommend keeping each `CLAUDE.md` under 200 lines. Anthropic's post on [context engineering](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) calls the general problem context rot: "as the number of tokens in the context window increases, the model's ability to accurately recall information from that context decreases." [Chroma tested 18 models](https://www.trychroma.com/research/context-rot) and found the same thing: "performance grows increasingly unreliable as input length grows."

The way out is to load less up front. A skill is different from a rule: only its short description is always loaded, and the body comes in when Claude uses the skill or decides it's relevant.

So I moved most of the rules into skills. In the [first pass](https://github.com/kcsujeet/kc-claude-kit/pull/104), the working agreement kept a short line for each rule and named the skill holding the procedure. I also cut the skill and agent descriptions and the text my hooks print. In the [second pass](https://github.com/kcsujeet/kc-claude-kit/pull/160), the working agreement went away completely. Its sections became checklists in the skills that own them, and a single 897-byte rule file points to those skills.

![Dot chart of always-on text in kc-claude-kit, before and after, in bytes: the working agreement rule file went from 27,746 to 897; skill and agent descriptions from about 16,700 to 11,298; hook text from about 1,550 to 574. In total, about 46,000 bytes (11,500 tokens) went to about 12,800 bytes (3,200 tokens), a 72% cut.](./images/claude-limits-always-on.png)

The token counts use the rough rule of 4 bytes per token. The hook number is from the first pass; the second pass made the hooks quieter but I didn't measure them again.

That's a 72% cut in always-on text, about 8,300 tokens on every call. Against calls carrying 200k tokens of context, that's only around 4% of each call. But as a rough estimate, on a day like the one I measured, that's around 29 million fewer tokens re-read.

To keep it from growing back, the kit's CI runs a script that measures the always-on text and fails a PR that goes over budget. Raising a budget needs a written reason in the PR description.

### What didn't help much

There are plenty of skills and plugins out there that promise to save tokens, and I tried some of them. [Caveman](https://github.com/JuliusBrussee/caveman) makes the agent answer in short, clipped sentences, and its README says it makes the agent "say less and read less". Graphify builds a graph of your codebase, so Claude can look things up in the graph instead of reading the raw files. In my experience, neither made much of a difference to how fast I hit the limit. Working sequentially and Code Mode are what did.

## What I do differently now

Agent factories are the trend right now, and I get the appeal. I built one myself. But for an everyday developer like me, what gets me through the week is close to the opposite: one thing at a time, in a terminal, with Code Mode on. Here's what I do now:

- Work on one thing at a time, in one session, instead of running several sessions in parallel.
- Start a fresh session instead of forking a long one, so it doesn't inherit the whole history.
- Keep parallel agents for narrow jobs with a full brief, like one review agent per topic, instead of several agents exploring the same code.
- Cap the review at one or two rounds, with the second round reading only what the first round's fixes changed. Later rounds mostly find small things in the last round's fixes.
- Turn on Code Mode with `CLAUDE_CODE_EXPERIMENTAL_CODE_MODE=1` when working in a terminal session.
- Keep auto-compact on `auto` (near 400k on current 1M models), or set a window with `/autocompact`, instead of letting a session grow to 1M.
- Keep always-on rules short. Put procedures in skills, so only a one-line description is loaded until Claude needs the body.
- Measure the always-on text, and fail CI when it grows past a budget.
- Measure your own usage before changing things. Cache reads and long contexts were most of my spend, and I wouldn't have guessed that.
