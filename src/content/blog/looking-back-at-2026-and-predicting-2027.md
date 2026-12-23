---
title: "Looking Back at 2026, and What I Expect in 2027"
description: "Notes from a product engineer's desk: how AI coding flipped in 2026, software factories reaching smaller teams, speed bottlenecks, native AOT compilers, pressure on small libraries and DX-first frameworks, and security and AI sandboxes."
pubDate: 2026-12-21T09:23:21-07:00
tags: ["ai", "engineering", "tooling", "compilers"]
---

Every December, everyone puts out an end-of-year recap and predictions for the next year, like Marques Brownlee does for tech. This year I figured, why not do one for software engineering? So much happened with AI and developer tools in 2026, and so much more looks set to change in 2027, that I wanted to write it down, even if it's just for my own sake.

I should be clear about where I'm writing from: I'm a full-stack product engineer working with Rails and TypeScript every day, not an AI researcher or someone running a lab. These are notes from what I saw at my own desk, and half of my guesses for 2027 will probably turn out wrong. Still, 2026 was the first year I watched a shift happen fast enough to change how I do my job inside a few months. Looking back at January from December feels like looking at a different era of software work.

## 2026 was the year it flipped, at least for me

For the first part of 2026, AI coding tools still felt like working with someone who needed constant supervision. They would miss obvious constraints, invent helpers that already existed, and leave behind messy code I had to clean up or complain about until it worked. I still wrote plenty of code by hand because fixing bad output often took longer than typing the change myself.

Then on September 22, 2026, Anthropic released Claude Opus 5.5, and my day-to-day work flipped almost overnight. It matched Claude Fable 5.1 on most coding and knowledge tasks. Suddenly, the output stopped reading like slop I had to fight. I could describe a change, check the plan, and let it build things I would have insisted on typing myself a few months earlier.

Other labs kept pushing from there. On November 18, Google shipped Gemini 4 Neon, matching frontier coding quality at roughly three times the speed of Gemini 4 Carbon. Then on December 11, OpenAI released GPT-6.3 Astra.

At this point, nearly 100% of the code I ship is written by AI. I wrote earlier about [moving out of code editors](/blog/goodbye-to-code-editors/) and spending my time steering sessions and reading diffs in VS Code's Source Control view instead. Seeing that happen between the start of the year and the fall still feels strange. 2026 looks like the inflection point we'll point back to later as the year software engineering stopped being mostly typing code by hand.

## What I expect in 2027

If 2026 was when AI started writing most of my code, 2027 looks like the year the rest of the workflow and ecosystem catches up.

### Software factories will move past big companies

People have talked about agent swarms and software factories since 2024, and big companies with dedicated infrastructure and API budgets already run them. A couple of weeks ago, I wrote about why [agent factories aren't for everyday developers](/blog/agent-factories-are-not-for-everyday-developers/) yet. When I turned on my own autopilot plugin, it burned through an entire week of my Claude Code quota in a single day, and even juggling a few parallel sessions left me hitting the wall by Thursday.

On a fixed personal subscription today, the math still breaks. What makes me think mid-size and smaller companies will pick up software factories in 2027 is that the cost side is moving fast from two directions at once.

The first is frontier models stretching further per dollar and per quota. Opus 5.5 cut typical workload cost by about 40% compared to Opus 5 ($4 input and $20 output per million tokens), and Gemini 4 Neon brought frontier coding down to $3 input and $15 output per million tokens at much higher speed. With GPT-6.3 Astra, OpenAI kept the same $8 input and $40 output per million token API list price as GPT-6.2 Astra, but tripled usage allowances on paid ChatGPT plans (so each message counts for about a third as much against the limit), and benchmarks show 21% to 47% lower cost per task. When every round of planning, coding, and review burns less quota, a parallel loop stops draining a budget before the week is out.

The second is open-weight models getting good enough to run locally for worker and reviewer loops. In December, Meta released Muse Glimmer 1.5 under the Apache 2.0 license: a 30B dense model with a 1M+ token context window. With 4-bit weights and a compressed KV cache, it fits that context in 32 GB of RAM, and it hits [Claude Fable 5-level scores](https://x.com/Layton_Gott/status/2134063633269403738) on several coding and agentic benchmarks (though it still trails Fable 5 on a few tests, like Terminal-Bench 4.1).

That fits the split I already use, where a frontier model orchestrates the work and smaller models handle scoped tasks like per-topic code review. Running those helper loops on local hardware or cheap API tiers removes a lot of the token tax that killed my autopilot run. Smaller teams won't need thousands of cloud agents, just a handful of steady loops that stay inside a budget they can afford.

### Anything slow becomes the bottleneck

Writing code is already fast with AI. Code reviews and QA have to move at the same pace, and from what I'm seeing, they are already catching up. That exposes the other bottlenecks left in the workflow: builds, test suites, CI, deploys, and local tooling all become things you sit around waiting on. I think teams will spend a lot more time making the whole workflow fast in 2027, because speed across every step starts to matter once typing code stops taking most of your day.

Our frontend CI at work is a good example. When writing code by hand took a while, a three-minute CI run felt fine. Now I find myself making small tweaks and pushing constantly, and waiting three minutes on every push adds up fast. Unit tests were eating most of the runtime, so I've been speeding that suite up and brought it down from about three minutes to roughly 37 seconds so far. Once you feel a loop move under a minute, going back to multi-minute waits feels painful.

The same push for speed applies after code ships. Higher shipping volume means subtle bugs will still make it to production. Fast rollbacks, feature flags, and quicker production triage matter much more when a team is merging changes all day, because waiting half an hour to revert a bad deploy slows everything down just like a slow CI run.

While digging into slow test suites, I've also seen people online argue that unit tests are obsolete now and teams should replace them with end-to-end tests. That debate might pick up more steam in 2027, though I'm keeping fast unit tests in my own day-to-day work.

### Native AOT compilers will slow down product rewrites

2026 felt like a year of rewrites, mostly into Go and especially Rust. AI made huge ports and new language targets take weeks instead of years. Bun rewrote over half a million lines from Zig to Rust in days using Claude to eliminate manual memory bugs. Shopify kept its core commerce monolith on Rails, yet used an AI software factory to rewrite its high-traffic Storefront Renderer from Ruby into Rust in 90 days, cutting response times, CPU, and memory roughly in half. And in December, Laravel released official full-stack Rust and Go frameworks built with AI coding agents in about two months, while keeping Laravel PHP active.

Libraries, runtimes, frameworks, and high-traffic infrastructure will keep moving to languages like Rust and Go, where every bit of speed and safety matters. Product codebases and side projects are a different calculation. If I were running a company or maintaining an existing side project, rewriting the whole product in Rust gets hard to justify when your existing language can compile ahead of time to native code, even if Rust stays a bit faster. That is where I expect rewrites to slow down in 2027, because high-level languages are starting to get serious Ahead-of-Time (AOT) compilers that emit native binaries directly.

On the JavaScript and TypeScript side, Bun 1.5 shipped `bun compile` to compile code and dependencies straight into standalone native executables with no JIT warm-up. It still keeps the JavaScriptCore runtime and garbage collector underneath, and compiled servers start 3.5x to 4.7x faster. When Anthropic moved Claude Code onto Bun's AOT build, memory and CPU usage dropped by about 40%.

On the Ruby side, Yukihiro "Matz" Matsumoto unveiled [Spinel](https://github.com/matz/spinel) at RubyKaigi 2026, an experimental AOT compiler that turns a subset of Ruby into C and then compiles it into a standalone native binary. He built the working implementation in weeks using AI coding tools.

Spinel and other early AOT compilers still have caveats and compatibility limits today, and I'm sure there are hard tradeoffs underneath. Even so, I don't think those gaps will stay put for long. AI makes it much easier for maintainers to be ambitious and iron out incompatibilities that used to take years to tackle. If more languages can compile straight to native code, product teams won't have to rewrite their whole systems in Go or Rust just to get close to native performance.

### Smaller libraries and DX-first frameworks will lose ground

I think smaller general-purpose open-source libraries are going to get squeezed hard in 2027. A library has to serve hundreds of different users and edge cases at once, which brings extra bundle weight you may not need and leaves you waiting on maintainers for fixes and patches. When AI can build a version tailored to your own needs, rolling your own becomes the easier option.

I already did this on my side project, [Ilamy Calendar](https://ilamy.dev). I dropped the third-party drag-and-drop library and built my own so I could cut bundle size, improve performance, and change anything I wanted without fighting someone else's API. Deep domain and security libraries (crypto, auth, tricky specs) aren't going anywhere, since owning every edge case and patch still costs you. Saying smaller libraries will lose ground feels a little funny coming from someone who maintains an open-source library himself, though I still expect more teams to replace small dependencies with focused code they own.

On the framework side, I expect consolidation for new projects. When humans wrote every line by hand, developer experience was a big selling point. Frameworks like Vue, Svelte, and Solid won fans largely because they felt nicer to write than React. Once AI writes most of the code, developer ergonomics stop being a moat, and having three or four frameworks that do similar things slightly differently matters much less than sticking with a dominant default the models already know well.

That connects to the AOT compiler point above, with an important split between existing apps and new ones. AOT compilers help existing TypeScript and Ruby codebases stay fast without a rewrite. For brand-new products, though, teams have less reason to pick Ruby on Rails or PHP just for developer ergonomics when AI can write Rust or Go and give them lower server bills and stricter compile-time checks. Even after [seven years of Rails](/blog/seven-years-of-rails/), it's hard to ignore where the wind is blowing, and Laravel shipping official Rust and Go frameworks points in the same direction.

### Security and AI sandboxes

2026 felt like a nonstop run of developer security incidents. In March, attackers hijacked an [Axios maintainer's npm account](https://www.zscaler.com/blogs/security-research/supply-chain-attacks-surge-march-2026) (over 100 million weekly downloads) and pushed malicious versions. In April, Anthropic's Claude Mythos disclosures showed an AI model autonomously finding zero-day flaws across major operating systems and libraries. In May, a compromised [Nx Console VS Code extension](https://www.stepsecurity.io/blog/5-supply-chain-attacks-in-48-hours-why-securing-one-layer-is-not-enough) stole workstation credentials and led to roughly 3,800 internal GitHub repositories being exfiltrated. In October, a poisoned [`tensorlake` npm package](https://www.plexicus.ai/blog/cybersecurity/ai-coding-agent-supply-chain-attack/) with valid provenance stole tokens and SSH keys and wrote malicious entries into `.claude/settings.json` so it re-armed when a developer opened a project. As models get more capable, 2027 is likely to bring even more security incidents, making supply-chain and application security a much bigger focus for companies.

Outside attacks are only half the risk. When an autonomous coding agent has unrestricted access to your machine and credentials, honest mistakes get expensive too. In July 2025, a [Replit AI agent wiped a production database](https://fortune.com/2025/07/23/ai-coding-tool-replit-wiped-database-called-it-a-catastrophic-failure/) during a code freeze. In April 2026, a Cursor agent running Claude found an overly broad Railway token in local files and [deleted PocketOS's production database and backups in nine seconds](https://zenity.io/blog/ai-agent-database-deletion-pocketos). Telling an agent in a prompt not to run destructive commands doesn't stop it if it already holds the keys.

That is why isolated AI sandboxes look set to take off even faster in 2027. I haven't used them day to day yet, though my company is already pushing toward them, and it makes sense. Sandboxes add a bit of overhead (even as they keep getting faster), yet keeping an agent contained away from host credentials, SSH keys, and live databases is a tradeoff companies will gladly make. Dedicated options like E2B and Daytona are built for running agent code in isolated environments, and bigger platforms are bundling their own: GitHub Copilot offers cloud and local sandboxes, and Cloudflare, Vercel, and Docker all have sandbox tooling too. I expect sandboxes to become a normal part of how companies run coding agents in 2027, even if individual developers still skip them on side projects for a while.

## What I'm watching in 2027

- Whether frontier prices and per-task efficiency drop far enough for a small team's software factory to run all week without stalling on quotas or surprising the bill.
- How well local 30B-class models like Muse Glimmer 1.5 hold up as review and verification subagents underneath a stronger orchestrator.
- How aggressively teams invest in faster feedback loops across builds, tests, CI, tooling, and rollbacks, and whether the push to replace unit tests with end-to-end tests catches on in day-to-day product work.
- How quickly AOT compilers close their compatibility gaps, and how many other languages ship native compilation alongside Bun 1.5 and Spinel.
- Whether teams keep replacing small general-purpose dependencies with bespoke code, and how many new projects skip DX-first frameworks for React, Rust, or Go.
- Whether AI sandboxes become default company policy as security incidents keep climbing, and whether teams pick dedicated tools like E2B and Daytona or built-in platform sandboxes.
- How much of my own week shifts toward shaping specs and architecture versus reading generated diffs line by line.
