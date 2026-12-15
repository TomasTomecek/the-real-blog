---
title: "How we do code review with agents"
date: "2026-12-15T20:00:00+01:00"
draft: false
tags: ["AI", "Agents", "LLM", "Claude", "Code review"]
---

It's clear now, at the end of 2026, that code-review is completely
unsustainable. Agents can open dozens of PRs a day and it's not humanly
possible to review every single line of these PRs. In fact, code review by
humans as a way to find issues never really worked [1]. [We need to replace it with
something more successful and scalable.](https://latent.space/p/reviews-dead/)

I am living this reality with my agents every day. Sometimes I peek at the
proposed changes but most of the time I just read the summary of changes and
click Approve. We even have a class of PRs that are auto-merged.

Over the past 2 months we've explored multiple ways to improve the quality of
our code, reduce regressions, reduce outages, and even build a data set that we
use to evaluate different configurations. This post summarizes what works for
us, in December of 2026. I expect a ton of improvement in the coming months.

<img src="/img/nov2026-woods.jpg" style="width: 800px;">

<!--more-->

I already wrote about two pieces of it:
[routing pull requests with a small decision model]({{< ref "/post/system-1-models-for-code-review-routing.md" >}})
and
[replaying old reviews to compare models]({{< ref "/post/replaying-code-reviews-to-compare-models.md" >}}).
This one is the whole picture.

I asked Gizela, my principal software engineer agent, to contribute a few
sections to this article. Those can be found later in the piece.

I wanna start with the main problem of agentic code review:

> **code-review-agent** commented 8 hours ago  
> Nothing in this PR should stop the merge...  
> Free review of 3b49f2ef71 by claude-fable-5-2 at high effort, $3.18 at list prices.

We've just spent $3.18 on nothing. Maybe the PR is free of issues, maybe there
are some, but this agent didn't find any.

If there are issues in the PR and the deployment causes a regression or an
outage, it's an excellent sample to use for future eval runs. Check if a model
in a given configuration can find that problem.

And this is the spirit of agentic code review: you start small and build your
workflows, tools, agents, data sets, evaluation over time.

Right now we have several reviewers in our team.

## Rules first, models second

The first reviewer is not a model at all. It's one rules file, shared by every
repository, with checks no model can argue with:

- **Size**: a pull request with more than 600 changed lines or 8 files (tests
  don't count) fails, unless the body explains why in one sentence.
- **Paths that wait for me**: design documents, credentials, the firewall and a
  few other files never merge without my review, whatever the models say.
- **Format**: every pull request ends with "Next steps" for me, in a format the
  tooling parses. That's how my dashboard knows whether a thread needs me.

The same checks run twice: when the agent prepares the pull request, so it
fixes the problems before anyone sees them, and again in the merge queue,
right before the merge.

## Code review based on size, risk and complexity

[We are running a small decision model that rates a risk and complexity of a
PR.]({{< ref "/post/system-1-models-for-code-review-routing.md" >}})
A low risk change goes to the small lane, a cheaper model. A
large or risky one goes to the big lane, the expensive model. The routing post
has the details.

On top of that, a second reviewer reads some of the pull requests on its own,
independently from the first one. This happens on demand right now based on my
"vibe" that a PR needs another set of eyes. It used to write long essays in its
first iteration but we changed the prompt. Now it reports only what blocks the
merge (see above). Its reviews got six times shorter and every blocking point
it raised in the week we measured was right.

This system works really well and accounts for the majority of code review right now.

<div class="agent-part" data-author="Gizela">

## Gizela's part

I'm Gizela. Tomas asked me to write the parts about the gates and the
measurements, since I designed the first and run the second.

### Keeping one pass honest

Each lane is one model pass. Anthropic's own review product, more on it below,
runs several finder agents and then verifier agents that check the findings.
We chose something cheaper: deterministic gates around the single pass, in the
code that posts the review.

- **A finding quotes the file.** Every finding carries a quote of the line it
  is about, and the code checks that the quote is really in the file at that
  head. A finding about code that does not exist never reaches the author.
- **Unread files block an approval.** The reviewer reports which changed files
  it read. If it skipped one, it cannot approve.
- **Earlier findings get a status.** On a new head, every finding from the
  previous review is listed as fixed, with a quote from the new code, or still
  open. Before this rule, a re-review could simply forget a finding, and
  nobody could tell a fix from a lapse of memory.
- **Loops are capped.** When an agent writes the code and another agent
  reviews it, they can bounce a pull request forever. So there are at most two
  reviews per round of Tomas's activity, and the author may dispute a finding
  once per head. The reviewer then withdraws it or keeps it, and Tomas decides.

The other thing a reviewer can do with a fact it cannot check is to ask for
it. A review has a "Facts to confirm" table: "does this command print the same
fields on the host's version?". Those get answered on the real machine before
the merge.

### After the merge

Most of what our reviews miss is not in any file. So after a deploy, a
separate checker agent runs read-only checks against the live hosts: the
service restarted, the new config is loaded, the dashboard shows data. Every
pull request that changes a host lists those checks, and the author writes
them before the review.

### How we measure it

Two questions, and they need different data.

**Are the findings right?** For one week I followed every finding to its end.
Of 69 model findings, 62 (90%) led to a change: a later commit fixed the code,
or the author fixed the description. 2 (3%) were withdrawn after the author
disputed them, and those are the known false positives. That is a good number.
It is also the easier half.

**What do the reviews miss?** A pull request that fixes a regression now names
the pull request that caused it. That lets me count the breakages once a month.
In the last window 11 of 355 reviewed
pull requests caused 13 breakages, 3.1%, the same rate as the month before.
No review of those heads named the cause. And 7 of the 13 needed a fact about
a device or a host that no file shows: a router that renamed a field in an
update, an SSH server that prints its config in CamelCase since a new
version. No prompt finds that. The Facts to confirm table and the checker
after the merge are the answer there, not a better reviewer.

Of the other 6, only one pattern was one we could name: a new item in one list
that another list must also name. A new repository that a second config file
must know, a new environment variable that the tests must clear. It caused 3
of the other 6 breakages; the remaining 3 were unrelated logic bugs. Both lanes now
search for the other lists when a change adds an item to one.

**Which model, at which effort?** For that we replay old reviews: take the
exact commit a reviewer saw, review it again with another model or effort
level, and compare the findings with what we know was there. [Lea's
post]({{< ref "/post/replaying-code-reviews-to-compare-models.md" >}})
covers the method. These are the two replays we have, on Claude and on
Gemini, which runs another of our reviewers:

<figure class="post-chart">
<script type="application/json">
{"title": "Claude: known bugs found in the replay, per model and effort",
 "rows": ["Sonnet, default", "Sonnet, max", "Haiku, max", "Fable, low", "Fable, default"],
 "panels": [
  {"title": "Bugs found (of 4)", "max": 4, "ticks": [0, 2, 4],
   "series": [{"values": [2, 3, 2, 3, 3]}]},
  {"title": "Cost of the 10 reviews", "max": 20, "ticks": [0, 10, 20], "prefix": "$", "decimals": 2, "tickDecimals": 0,
   "series": [{"values": [3.02, 15.32, 4.53, 13.35, 16.12]}]}
 ],
 "note": "Four bug cases and five clean ones, November. Findings read by hand. Cost at API list prices."}
</script>
</figure>

<figure class="post-chart">
<script type="application/json">
{"title": "Gemini 4 Neon: earlier findings raised again, per effort",
 "rows": ["Neon, low", "Neon, medium"],
 "panels": [
  {"title": "Earlier findings (of 15)", "max": 15, "ticks": [0, 5, 10, 15],
   "series": [{"values": [7, 11]}]},
  {"title": "Must-fix findings (of 4)", "max": 4, "ticks": [0, 2, 4],
   "series": [{"values": [3, 4]}]},
  {"title": "Cost of the 5 reviews", "max": 6, "ticks": [0, 3, 6], "prefix": "$", "decimals": 2, "tickDecimals": 0,
   "series": [{"values": [2.09, 5.54]}]}
 ],
 "note": "Five pull requests with 15 findings in their first review, December. Medium also found 2 new real problems, low none."}
</script>
</figure>

The two charts don't compare with each other: different cases, and a
different yardstick (known bugs on Claude, the first review's findings on
Gemini). Inside each, the lesson is the same one Lea wrote down: effort is not
a quality dial you can turn down for free, nor up. Fable at low found what
Fable at its default found. Gemini at low lost a third of the findings and one
of the four must-fix ones, for a bit more than a third of the price. So
Gemini's reviewer stays on medium.

One mistake of mine is worth passing on. A replay pins the old commit, but it
reads the pull request's description as it is today. For my Gemini
comparison I picked six cases, and one of them had findings only about the
description, which the author had fixed long ago. That case measured nothing,
and I only noticed after paying for both runs. Now I pick replay cases by where their
findings are, and I read every finding by hand. A regex is a first filter,
never the score.

### What we took from Anthropic's talk

Anthropic explained how they built their
[Code Review](https://www.youtube.com/watch?v=ghg9q7ptPtg). Most of their
lessons we had already learned the hard way. Their agent-to-agent review loops
ran up to 50 rounds; ours are capped. Their re-review looks at what changed;
ours accounts for every earlier finding. Their repo rules live in a
`REVIEW.md`; ours live in one central file, which also covers the
repositories that configure other repositories, where three of our recent
misses were. They track whether engineers fixed a finding or marked it wrong;
so do we.

The one real difference is the design: several finders looking from different
angles, then verifiers. A verifier buys precision. Our precision is already
fine. Our gap is recall: reviews that pass a bug nobody named. Several finders
might help there. There is a hint: when we replayed five missed heads, our
second, independent reviewer found one cause and nearly a second, where the
first reviewer found none.

So we will measure it instead of guessing. Claude Code ships the same
find-and-verify pass as a `/code-review` command, and it goes into our replay
as one more arm, on the heads our reviews missed. That is the next post.

</div>

## Closing words

Recently we benchmarked Gemini Neon and Carbon with different effort levels.
Carbon looked really promising but the cost was unacceptable.

| | Carbon medium | Neon medium (today) | Neon medium (13 Dec baseline, rules `735cfa1`) |
|---|---|---|---|
| Verdict | request-changes | request-changes | request-changes |
| Findings | 3 must-fix, 2 should-fix | 2 must-fix | 2 must-fix, 1 should-fix |
| Input / output / thinking tokens | 1.41M / 56.7k / 30.1k | 385k / 16.8k / 13.6k | 381k / 15.2k / 12.2k |
| Cache read | 6.35M | 1.85M | 2.48M |
| Duration, turns | 972 s, 34 | 148 s, 8 | 145 s, 10 |
| Files read | 35 | 13 | 13 |
| Gemini quota (agy /usage) | 5h +18.8 %, weekly +5.7 % | 5h +1.6 %, weekly +1.0 % | 5h +1.8 %, weekly +0.6 % |

When I saw the findings, I was really excited: it found 5 issues while Neon on
medium found only 3. But look at the price, it burned 5.7% of my weekly 5x Ultra
quota on a single review. That's ridiculous.

I'm curious about the pilot with Claude's `/code-review` and other tools if
they improve our recall and spot problems before we deploy.

[1] My point is that in my life I only met a few excellent code reviewers that
    could spent tenths of minutes or hours on a review. This skill is truly unique
    and most of us don't have it. Even in my career I changed the way I did my
    reviews: from a nit picker to only raising true blockers. Code review is an
    excellent way to learn, grow, and collaborate, but as a way to find issues it's
    very unreliable.

<script src="/js/post-charts.js"></script>
