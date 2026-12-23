---
title: "Agent Factories Aren't for Everyday Developers"
description: "Everyone is showing off their agent factories. I built one, and it burned a full week of my Claude Code limit in a single day. Even a smaller parallel setup ran dry by Thursday. Here's where the tokens went, and what gets me through a five-day week now."
pubDate: 2026-12-05T12:00:00-07:00
tags: ["claude", "ai", "tooling", "workflow"]
---

Agent factories, or software factories as a lot of people call them, are all the trend right now, and everybody seems to be posting about theirs. [Lauren Tan](https://www.youtube.com/watch?v=O_zcc6Xl12g) talks about projects coordinating hundreds or even thousands of cloud agents. [Ben Holmes](https://x.com/BHolmesDev/status/2106510336413012463) has shared the multi-agent system behind his team's software factory. [Matt Pocock](https://www.youtube.com/watch?v=-QFHIoCo-Ko) walks through a workflow where a planner sends sandboxed agents off to build in parallel, and teaches a course on [software factories](https://www.aihero.dev/cohorts/software-factories-for-real-engineers-xdy1m). The idea is the same each time: many agents writing, reviewing, and QAing code on their own, many tasks in parallel, all day.

I wanted one too, and I wasn't starting from scratch. I've written before about [how I work without a code editor](/blog/goodbye-to-code-editors/), where Claude writes most of the code and runs automated reviews and QA through [kc-claude-kit](https://github.com/kcsujeet/kc-claude-kit) while I steer it and review the diffs myself. An agent factory is that same loop running on its own, so building one felt like the next step.

So I built an autopilot plugin right into the kit. You give it an approved plan, a staff-engineer skill splits it into units, and a workflow runs each unit in its own worktree through an engineer, review, persona QA, and verification until it comes out clean, with a PR at the end.

![Tree diagram of the autopilot plugin: an approved plan goes to a staff-engineer skill, which splits it into units 1 to N. Each unit has its own worktree and runs through engineer, review, persona QA and verification agents until clean, and ends in a PR.](./images/claude-limits-autopilot-tree.png)

I kicked it off on my work plan, expecting it to be fine, and it burned through my entire weekly limit in a single day. I didn't see that coming at all. Watching a whole week of quota disappear in one day caught me so off guard that I haven't touched the autopilot plugin since.

After that, I dialed things way back. Forget the full factory; I figured I'd just juggle a few things at once in parallel sessions, a couple of tickets and a couple of PR reviews, letting my kit run its review and QA agents whenever a change was ready. That felt like a reasonable middle ground, except week after week my usage kept climbing until I was hitting the wall by Thursday, losing access to Claude, and limping through Friday waiting for the limit to reset.

On a five-day workweek, anything over 20% a day won't get you to Friday. Over the last two weeks, half of my workdays went past that line, peaking at 31% on Tuesday, November 24 and 34% the day after. The daily bars below are estimates, since the usage page only shows where the week stands right now rather than a daily history, but they match what I saw: there were days when I watched the meter climb by 30% or more.

![Bar chart of my estimated daily share of the weekly limit from November 5 to December 5, with a dashed line at 20%, the pace that uses up the week in five working days. Days over the line: 25% on November 6, 20% on November 19, 31% on November 24, 34% on November 25, 28% on November 26, 29% on December 3 and 25% on December 4. Most other working days sit between 10% and 20%, and weekends are near zero.](./images/claude-limits-month.png)

## Where the tokens were going

At that point I had to stop guessing and look at where the tokens were going, because it made no sense to me how fast the meter was moving. That starts with what happens on every call Claude Code makes.

The model remembers nothing between calls. Every time Claude reads a file or runs a command, Claude Code sends a new request with the entire conversation so far: the system prompt, tool definitions, your rules and `CLAUDE.md`, the list of skills, and every message and tool result from earlier turns. Once a session grows to 200k tokens, every single step re-sends 200k tokens.

Prompt caching is the only thing that makes that workable. When the start of a request matches a recent one byte for byte, the model reads that prefix from cache instead of processing it again. From the [prompt caching docs](https://platform.claude.com/docs/en/build-with-claude/prompt-caching), prices relative to normal input tokens are:

- Cache read: 0.1x base input price.
- Cache write (default 5-minute lifetime): 1.25x base price.
- Cache write (1-hour lifetime): 2x base price.

A cache write costs 12.5 times as much as a cache read. On any single turn, reading from cache is cheap compared to writing fresh, which is why caching helps so much.

> **NOTE**: I couldn't find anything from Anthropic on how the weekly limit weighs cache reads against cache writes, so the spend breakdowns below use API pricing as a stand-in.

When I pulled one full day of my own usage (3,465 calls, counting each message once), the breakdown surprised me:

![Bar chart of one day of my usage, 3,465 calls: cache reads were 73% of spend, top-level sessions 75% of spend, calls above 200k context 87% of top-level calls, and re-reading past 200k tokens 33% of spend.](./images/claude-limits-one-day.png)

Going in, I assumed writing new code or running subagents was doing most of the damage. Instead, almost three quarters of my spend was billed under cache reads, and 87% of my top-level calls were already past 200k tokens. Caching wasn't hurting me (without that 90% discount, the bill would have been 10x worse). Cache reads are just how Claude bills re-reading your conversation history, and when you re-read 200k+ conversations thousands of times in a single day, even a 90% discount adds up to 73% of the spend.

## Why agent factories burn through a weekly limit

A weekly limit is a fixed bucket of tokens for seven days, and an agent factory is built to drain that bucket as fast as possible. Running four or five sessions side by side doesn't magically make a single ticket cost four times as much on its own. What it does is multiply your burn rate: you keep multiple heavy 200k+ conversations active nonstop instead of waiting on yourself, cramming thousands of calls into each workday. Juggling parallel sessions by hand also makes it easy to leave one sitting idle past the 5-minute cache timeout, so the next turn pays 1.25x to re-cache the whole history instead of 0.1x to read it.

And there's a worse side effect when you hit a weekly cap while working in parallel. If your weekly budget can get two or three tickets through implementation, review, QA, and into a PR for a human reviewer, working sequentially gets those tickets all the way there. Spread that same budget across five parallel sessions, and every one of them gets to 50 or 60% before you run out of quota on Thursday. You burn the whole week's limit and end up with five half-finished tasks instead of PRs ready for review.

With a full software factory, that happens even on a single big feature. If I work through a big feature sequentially, I can finish it by the end of the week. Hand that same feature to an agent factory, and the extra overhead stops it from ever reaching the finish line before the quota runs out.

In an agent factory, that overhead starts the moment a subagent launches. Every specialized subagent (engineer, per-topic reviewers for naming, testing, React, and security, persona QA, verification) starts cold. Because each subagent gets its own prompt and brief, its prefix doesn't match the parent session's cache and it has to write its own from scratch.

I checked 254 subagents my sessions started over a few weeks. The typical (median) one carried 43,300 tokens on its very first call, with most of it (37,700 tokens) written fresh to the cache and only 2,900 read from it. At API prices, that single opening call costs about the same as 47,000 normal input tokens before the agent has even done any work.

![Bar chart of a new agent's first call, 37,700 tokens at API prices: written to the cache at 1.25 times the base price it costs the same as 47,125 input tokens; read from the cache at 0.1 times it would cost 3,770.](./images/claude-limits-first-call.png)

And once a subagent is up and running, how broadly you scope it decides how fast the bill snowballs. When I audited a set of rule files with parallel agents ([PR #102](https://github.com/kcsujeet/kc-claude-kit/pull/102)), one broad agent walking every file made 146 calls and burned 23.1M cache-read tokens as its context grew with each turn. Four narrowly briefed agents doing small, specific jobs afterward each wrapped up in 6 to 23 calls.

![Bar chart of cache reads per agent in one rule-file audit: one agent walking every file made 146 calls with a 228k peak context and 23.1M cache reads; a second agent walking files made 61 calls, 159k peak, 6.9M; a third made 21 calls, 147k peak, 2.0M; four narrowly briefed agents afterwards made 6 to 23 calls each, 75 to 97k peak, 0.4 to 2.0M each.](./images/claude-limits-agents.png)

An agent factory piles all of that together all day long: multiple heavy sessions running at once, constant cold subagent starts, and agents looping until a task passes. No wonder my autopilot plugin ate a full week in a day, and even my scaled-down parallel setup ran dry by Thursday with work left half done.

So now, whenever I see another post about someone running an agent factory all day, I assume they're paying API rates or spending far more than any monthly plan. Maybe it works for them. For everyday developers like us, it doesn't. A bigger plan wouldn't change that for me either: even if I paid for a $100 or $200 a month plan myself, I'd expect the same result, and that's more than I could ever spend on it anyway.

## What gets me through the week now

Getting through a five-day week meant fixing two separate things: slowing my burn rate back down to what a weekly cap can handle, and cutting the extra waste inside each individual session (unlimited review loops, bloated tool outputs, giant contexts, and heavy always-on rules).

### One thing at a time

The hardest habit to break was working in parallel. Once you get used to having three or four sessions moving at once, slowing down to one task at a time feels strange at first. Still, that's how I work now: build a ticket, run the kit's review and QA, review the changes myself, open a PR and pass it to a human reviewer, and only then move on to the next thing (whether that's another ticket or reviewing a teammate's PR). Each piece of work starts in a fresh session, and my kit now refuses to [fork a session](https://github.com/kcsujeet/kc-claude-kit/pull/115) past 100k tokens so a new task never drags an old history along with it.

![Diagram of the same four pieces of work, two tickets and two PR reviews. Before, all four sessions ran at once, and each started review agents for naming, testing, React, security and more, plus verification. Now, one session runs at a time with the same per-topic review agents, and the other three wait as next.](./images/claude-limits-before-and-now.png)

Working sequentially doesn't make sessions share a cache, and it mostly helps by pacing my usage to fit the weekly cap (and keeping the one active session warm inside its 5-minute cache window instead of letting idle tabs expire). More importantly, whatever quota I spend now goes into getting work all the way to a PR instead of leaving five things halfway done. The changes below are what cut the token cost of each individual task.

### Parallel reviews, capped at two rounds

The one place I kept parallel agents is code review: one narrow agent per topic, plus a verification agent. To save tokens, I tried collapsing all of those topics into [one reviewer agent](https://github.com/kcsujeet/kc-claude-kit/pull/176) that goes through each topic in turn. I figured it would be close enough and save me a bunch of cold subagent starts. It didn't work out. Right away it missed real bugs the per-topic agents used to catch: a moved file treated as untouched old code, a missing guard on a sibling path, and a type cast quietly hiding a type error. Worse, I caught it marking checklist items as passing without running the searches behind them. Missed bugs come back later as rework, and rework burns tokens too, so I switched back.

What I could cut was the loop. Earlier, my review skill kept cycling: review, fix, review the whole thing again. Turn a dozen fresh agents loose on a diff and they will almost always find something else to complain about, usually in the lines the previous fix just wrote. In [one pass](https://github.com/kcsujeet/kc-claude-kit/pull/77), 16 of 19 second-round findings were on the fixes themselves. Another time, a two-file form validation fix spent two-thirds of its total time going through four review rounds. I kept sitting there on round three or four, telling Claude to ignore the tiny nitpicks and move on, every single time. Eventually it clicked that I was burning quota on rounds I didn't even care about.

So I [capped reviews at two rounds](https://github.com/kcsujeet/kc-claude-kit/pull/131). Round one reviews the whole diff and fixes what matters. Round two checks only what those fixes changed, not the entire diff again. Anything left after that gets fixed with a test, dismissed with a reason, or handed to me. Letting it loop like that was naive on my part. This automated review is there to catch real issues before QA, my own review, and a human reviewer, not to chase perfection until nobody can find a nitpick.

### Code Mode

[Code Mode](https://code.claude.com/docs/en/code-mode) came along at the right time, and it added to what working sequentially gave me back on my weekly limit. Normally, Claude asks for tools like Read, Bash, or Edit directly: it reads a file, the result goes back to the model, it runs a command, that result goes back too. Every one of those results lands in the conversation context, and every call after it re-reads it.

In Code Mode, the docs say Claude "writes a piece of JavaScript that makes the tool calls", and Claude Code runs it in your session. That script can run commands in parallel, pass one result into the next call, and hand back only the output Claude needs, so far less of it lands in the context.

It's experimental and off by default. You can turn it on for one session with an environment variable:

```bash
CLAUDE_CODE_EXPERIMENTAL_CODE_MODE=1 claude
```

Or turn it on globally in the `env` block of `~/.claude/settings.json`:

```json
{
  "env": {
    "CLAUDE_CODE_EXPERIMENTAL_CODE_MODE": "1"
  }
}
```

It needs Claude Code v2.1.323 or later, and project settings files ignore the variable.

An experimental flag would normally make me wait a bit, but I was running out of quota every week and desperate enough to try anything, so I turned it on the day it came out. The Code Mode docs list a bunch of things that don't work yet, though most of them didn't affect how I work. There was still a chance of it breaking things since it's experimental, but I haven't had a single problem with it.

I haven't run a clean before-and-after on my own work, so I looked at two public tests. [MindStudio](https://www.mindstudio.ai/blog/claude-code-mode-token-savings-test/) ran five tests across four tasks and saw about 35% fewer input tokens (about 17% once cached tokens are weighted by what they cost), mostly from lower per-message overhead. [AgentsRoom](https://agentsroom.dev/blog/claude-code-code-mode-tested) ran a link check over 138 Markdown files and saw 29% fewer input tokens, though it ran slower (31 seconds against 14).

![Dot chart of Code Mode tests by others, input tokens with Code Mode off and on: MindStudio's overhead per message went from about 60k to about 38k; AgentsRoom's link-check task went from 159,927 to 112,905.](./images/claude-limits-code-mode.png)

The catch stings a bit. The docs say Code Mode only works in an interactive `claude` terminal session, not in the desktop app, the VS Code panel, or cloud sessions. I moved my coding into the Claude desktop app a few weeks ago and liked having everything in one window, so going back to the terminal feels cramped. For now, though, making it to Friday matters more than the UI, so I work in the terminal.

### Compacting sooner

With a 1M-token context window, a session can run a long time before it compacts, except every step re-reads everything sitting in it. On the day I measured, re-reading context past 200k tokens made up a third of my spend.

I tried setting auto-compaction to 200k first, and that got annoying fast because my sessions were compacting constantly, so I bumped it up to 500k. You can set it for the current model with:

```text
/autocompact 500k
```

Or set it across every session with `CLAUDE_CODE_AUTO_COMPACT_WINDOW`, which takes a token count of `100000` or more. `/autocompact auto` puts it back to the default.

Since then, Claude Code changed that default to right around where I'd landed. From the [model configuration docs](https://code.claude.com/docs/en/model-config#compaction-near-400k-on-a-1m-model): "On current models with a native 1M context window, auto is 400K, so your session compacts near 400K tokens, or later in some cases." Leaving it on `auto` or picking a lower cap stops long sessions from quietly drifting toward 1M.

### Trimming the always-on rules

When I first built `kc-claude-kit`, I put everything into always-on rule files: a long working agreement plus one file per topic (naming, testing, React, and so on). It seemed like a great idea at the time. Claude kept missing my conventions until review caught them, so I figured, why not make the rules always on so it writes cleaner code on the first try?

That backfired in two ways. Always-on text sits in the context from call one and gets re-read on every turn in every session. On top of the token cost, stuffing the context with rules most steps don't need seemed to make Claude worse at following the rules that did matter. Claude Code's [memory docs](https://code.claude.com/docs/en/memory) recommend keeping `CLAUDE.md` under 200 lines because longer files reduce adherence. Anthropic's post on [context engineering](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) and [Chroma's context-rot benchmarks](https://www.trychroma.com/research/context-rot) point to the same thing.

Skills avoid that up-front tax: only a short description stays loaded, and the full instructions come in only when Claude needs them. Across two refactors ([PR #104](https://github.com/kcsujeet/kc-claude-kit/pull/104) and [PR #160](https://github.com/kcsujeet/kc-claude-kit/pull/160)), I moved the working agreement and topic procedures into skills, trimmed the skill descriptions and hook output, and replaced the working agreement with a single 897-byte pointer file.

![Dot chart of always-on text in kc-claude-kit, before and after, in bytes: the working agreement rule file went from 27,746 to 897; skill and agent descriptions from about 16,700 to 11,298; hook text from about 1,550 to 574. In total, about 46,000 bytes (11,500 tokens) went to about 12,800 bytes (3,200 tokens), a 72% cut.](./images/claude-limits-always-on.png)

Saving roughly 8,300 tokens per call is only about 4% on a 200k-token request, so the impact on my weekly limit is smaller than working sequentially or turning on Code Mode. Still, across a heavy day like the one I measured, that's around 29 million fewer tokens re-read. To keep it from growing back, CI runs a budget check on the always-on text and fails any PR that raises it without a written reason in the PR description.

### What didn't help much

When you're watching your limit disappear every week, you start trying every token-saving plugin people recommend, and I tried a couple of them. [Caveman](https://github.com/JuliusBrussee/caveman) makes Claude answer in short, clipped sentences ("say less and read less", per its README). [Graphify](https://github.com/Graphify-Labs/graphify) builds a graph of your codebase so Claude can look things up in the graph instead of reading raw files. In my experience, neither made much of a difference to how fast I hit my limit. Looking back at my own numbers, it makes sense why: when 73% of your spend is re-reading huge session histories, making Claude write shorter replies or trimming a few file reads barely scratches the surface. Working sequentially and turning on Code Mode are what made the difference.

## What I do differently now

- Work on one task at a time in a single session instead of running parallel sessions, so your weekly quota gets work through review, QA, and into a PR instead of leaving five things halfway done.
- Start a fresh session for new work instead of forking a long one that carries old history along.
- Save parallel subagents for narrow, well-scoped jobs like per-topic code review, instead of open-ended exploration.
- Cap review loops at one or two rounds, with the second round checking only what the first round's fixes changed.
- Turn on Code Mode (`CLAUDE_CODE_EXPERIMENTAL_CODE_MODE=1`) in terminal sessions so raw tool output stays out of your context.
- Leave auto-compaction on `auto` (near 400k on 1M models) or set a lower cap with `/autocompact`, instead of letting sessions grow toward 1M.
- Keep `CLAUDE.md` and always-on rules short, move detailed procedures into skills, and put a budget check in CI so they don't grow back.
- Measure your own usage before optimizing anything. Re-reading long contexts was most of my spend, and I wouldn't have guessed that without looking.
