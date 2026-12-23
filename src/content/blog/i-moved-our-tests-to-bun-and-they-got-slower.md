---
title: "I Moved Our Tests to Bun and They Got Slower"
description: "I wanted our three-minute frontend CI under a minute, so I tried moving it to Bun, and the first run came out slower than Jest. Here's where the time was going, how the slowest job got down to 55 seconds, and the Claude skill I got out of it."
pubDate: 2026-12-23T11:37:16-07:00
tags: ["testing", "bun", "react", "performance", "claude"]
---

A few days ago I wrote about [what I expect in 2027](/blog/looking-back-at-2026-and-predicting-2027), and one of my guesses was that anything slow becomes the bottleneck now that writing code is fast. Our frontend CI at work was the example I had in mind. The slowest job took 3 minutes and 37 seconds, which felt fine back when a change took me an afternoon to type. Now I'm making small tweaks and pushing constantly, and every one of those pushes meant sitting around waiting for the tests.

I wanted every job under a minute, and speed was the main reason I looked at Bun. It wasn't the only fast option, though. [Oxc](https://oxc.rs) has a linter, a formatter, and even a type checker now, and I could have put Vitest next to it for the tests. But that's still a bunch of separate tools, each with its own config files, and we already had plenty of those: pnpm for installs, Jest for tests, Biome for linting and formatting, and tsc for type checks. Bun does all of it with one tool and it's exceptionally fast, so I figured I'd move everything over.

I used Claude for the hands-on work, the same way I do everything else these days. I told it what to try, what to profile, and what to leave alone, and it ran the trials and made the edits.

I started with the tests, since they took the most time, and the first trial came back slower. On a sample of 76 test files, Jest took 11 to 12 seconds and Bun took 19 to 20. I was expecting an easy win, and instead the fast tool was 1.7 times slower than the one I was trying to replace.

## It wasn't Bun's fault

Claude's recommendation was to stay on Jest, because Bun was slower. I didn't buy it. I follow [Jarred Sumner](https://x.com/jarredsumner), the creator of Bun, on Twitter, and the guy is a maniac when it comes to performance. He's obsessed with speed, so there was no chance I was going to accept that Bun was just slow. I pushed back and told Claude to profile it properly and find out what Bun was doing with all that time.

It turned out every single test file was loading our entire icon library. That's 10,752 files, just to draw a handful of icons. Our Jest setup had a small step that rewrote those imports so only the icons you use get loaded, and my Bun trial didn't have it. I had Claude fix the imports, and after that the two were about level.

Then I tried it on more files and Bun fell behind again, because it got slower as its memory filled up. What turned it around was letting test files share the code they've already loaded. Jest gives every file a fresh copy of everything, so React and our whole component library get loaded over and over again. With Bun, you can load them once and reuse them. Bun 1.5 also came with a new parallel runner that didn't have the memory problem, and moving to a newer jsdom (the fake browser our tests run in) helped a bit more on top of that.

![Bar chart of Bun's speed against Jest in six local trials, where 1 is as fast as Jest: first try 0.6 times on 76 files, icon imports fixed 1.0 on 76 files, more files 0.8 on 542 files, shared code 1.8 on 542 files, Bun 1.5 2.8 on 704 files, and a newer jsdom 3.1 on 704 files.](./images/faster-tests-bun-vs-jest.png)

So the same tool that looked 1.7 times slower ended up about 3 times faster on my laptop, and most of that first bad result came from my own setup.

## More machines felt like a shortcut

Moving everything to Bun (installs, tests, linting, formatting, and type checks) brought the slowest job from 217 seconds down to 98. That's a big drop, but it was still over a minute, and most of what was left was the tests.

Claude suggested splitting the tests across six jobs instead of three. It would have worked, too, in the sense that the number would have gone down. But the tests themselves would be exactly as slow as before, and we'd just be paying for more machines to hide it. To me that's a shortcut, a band-aid. It came back with more versions of the same idea later, like splitting the tests more evenly, and I kept saying no. I told it that adding jobs was off the table, and to pinpoint what was making the tests slow in the first place.

## We were rendering the same screen over and over

For most of our tests, the answer was rendering. Say you have an order page and you want to check that it shows the order number and the total. We'd write it like this:

```tsx
it("shows the order number", () => {
  renderOrderPage();
  expect(screen.getByText("Order 1042")).toBeInTheDocument();
});

it("shows the total", () => {
  renderOrderPage();
  expect(screen.getByText("$24.00")).toBeInTheDocument();
});
```

There's nothing wrong with this on its own. It's how I've seen most people write tests, and our own testing guide told us to do it: one behavior per test. The problem is that rendering the page is the expensive part, while checking for a piece of text costs almost nothing. A form with ten small things to check gets rendered ten times, and when you have more than 8,000 tests, that adds up fast.

So I had Claude rewrite them to render a screen once and check everything about it in one go:

```tsx
it("shows the order", () => {
  renderOrderPage();
  expect(screen.getByText("Order 1042")).toBeInTheDocument();
  expect(screen.getByText("$24.00")).toBeInTheDocument();
});
```

![Diagram of three checks on the same screen. Before, three tests each render the screen and then make one check. After, one test renders the screen once and makes all three checks.](./images/faster-tests-render-once.png)

A different state still gets its own test, and so does a click that takes you somewhere else, because those need their own render anyway.

The more I had it profile, the more of the same kind of waste came up. One of our forms had 188 tests in a single file, and each of them rendered the whole form, so a test about one date field was also paying for the grid, the custom fields, and the summary next to it. Some tests were waiting in real time for a polling delay or a full second for something that was never supposed to show up. And jsdom was reading the same CSS from scratch for every test, even though that CSS never changes.

None of these were hard to fix once I knew about them. I had Claude go through the slowest files in batches, with a few agents working in parallel. After each batch I looked at the CI times, and if a job was still over a minute, I sent it back to find the slow ones and do another batch.

![Bar chart of the slowest CI job after each step: 217 seconds at the start on pnpm and Jest, 98 after moving to Bun, 86 after reading the CSS once, 75 with cheaper rendering, 72 after merging the first tests, 59 with a lighter setup, 61 and then 55 after merging more tests.](./images/faster-tests-slowest-job.png)

The first bar is the median of 67 CI runs and the rest are one run each, so don't read too much into a few seconds either way. The Bun step also includes the first few test fixes. The 55 seconds is the whole job with setup included; the time spent running tests, added up across all three jobs, went from 468 seconds to 105.

The one that caught me off guard was the package cache. We'd been saving our installed packages between CI runs to make installs faster, and unpacking that cache turned out to be slower than having Bun download everything again. So I had the cache removed, and CI got faster.

## Did I just delete a bunch of tests?

That was my worry too. The suite went from 8,684 tests to 7,710, and if somebody showed me that in a PR, I'd ask what happened to the other thousand.

They were merged, and the checks inside them are nearly all still there: 14,581 before and 14,484 after. The 97 that went away were repeats or already covered by the next step of the same test. Still, a count only tells you the checks exist. It doesn't tell you they still catch anything.

I didn't want to just take Claude's word that nothing was lost, so I had it break the app on purpose. It planted 8,151 small bugs in the code, one at a time, and ran the old and new versions of the merged tests against each of them. The old tests caught 3,780 and the new ones caught 3,777. I had it fix the three that got away (one test was pasting text into a field that reacts to every key press, for example), and now both catch the same 3,780.

![Bar chart comparing the tests before and after. Tests went from 8,684 to 7,710, checks from 14,581 to 14,484, and planted bugs caught stayed at 3,780.](./images/faster-tests-nothing-lost.png)

There is a tradeoff. When a merged test fails, everything after the failing line doesn't run, so you might fix one thing only to find another one behind it. I can live with that for a CI that finishes in under a minute.

## So, was it worth moving to Bun?

I wanted to know how much of this was really Bun, so I had Claude run the same tests three ways:

![Bar chart of total test time over three jobs: Jest 265 seconds, Bun with each file isolated like Jest 205 seconds, Bun with files sharing a process 79 seconds.](./images/faster-tests-how-much-is-bun.png)

When Bun isolates every file the way Jest does, it's only about 1.3 times faster, and part of that is our lighter test setup. The big jump comes from letting files share a process, and that comes with its own catch: something one test file leaves behind can now break a completely different file. I ran into three of those, and each one had to be tracked down.

Speed was the main thing I was after, but having one tool is a very nice bonus. On that branch, Bun installs our packages, runs our tests, lints and formats our code, and checks our types, where we used to need four tools for that.

The branch is still an experiment, and I'm not merging it as it is. The test cleanup is a different story, because it doesn't need Bun at all. The first batch makes our tests faster on Jest too, so I pulled it into its own PR, and that one is in review right now. I went in thinking the new tool would be the whole story, but a good part of the win came from fixing how our tests were written.

## I turned the whole thing into a skill

This took a lot of back and forth. More than once Claude was ready to call it done, or came back with another way to split the work, and I had to keep pushing it to profile more and find out why things were slow. I don't want to repeat all of that the next time something is slow, so at the end I had it turn everything from this run into a skill called [`optimize`](https://github.com/kcsujeet/kc-claude-kit/blob/main/plugins/kc-dev/skills/optimize/SKILL.md) in [kc-claude-kit](https://github.com/kcsujeet/kc-claude-kit).

Now when I say "make it faster", Claude has to find where the time goes, take the biggest part, and keep asking why until it has a real cause. "The library is slow" doesn't count as one. It has to time the old and new versions against each other, prove that nothing was lost, and leave "add more machines" for last.

The part I went back and forth on was when it's allowed to stop. The first version of the skill asked me to agree on a number up front, but how would you know what number is even possible before you start? So now it aims for five times faster unless I say otherwise, and treats that as a direction. I didn't get there myself, by the way: 217 to 55 seconds is about 3.9 times. It can only call it a day when it can show, with measurements, why each part that's left can't go any lower with the tools out there.

The skill also carries [the notes from this whole run](https://github.com/kcsujeet/kc-claude-kit/blob/main/plugins/kc-dev/skills/optimize/references/typescript-ci.md), including the things I tried that didn't work. It's brand new, so I can't tell you yet how well it does on a slow page or a slow query.

## What I do differently now

- When a new tool looks slow, check your own setup before blaming the tool. Mine was loading 10,752 icon files for every test file.
- Render a screen once and check everything about it, and save a new test for a new state or a new action.
- Render only the part the test is about, and don't make tests wait in real time.
- Time your package cache. It might be slower than downloading everything again.
- Fix the slow tests before paying for more machines.
- Don't settle for the first answer Claude gives you. Tell it to profile again and show you the cause.
- If you change a lot of tests at once, break the app on purpose and see if they still notice.
