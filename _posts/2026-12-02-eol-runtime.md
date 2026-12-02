---
layout: post
title: "The runtime is EOL. The service still has customers."
image: /assets/images/eol-runtime-steps.jpg
tags:
  - Engineering
  - Security
---

A few weeks back now, the [FAA stopped every departure in the country for about four hours](https://www.faa.gov/newsroom/nationwide-ground-stop-questions-and-answers) and more than 16,000 flights were cancelled, and on December 1 [the agency's chief told Congress the cause](https://france24.com/en/live-news/20261201-top-us-aviation-regulator-offers-new-details-on-november-outage): a new router a technician forced through onto a fiber line nobody knew had a fault. The days that followed brought [United holding its departures](https://www.opb.org/article/2026/11/16/united-airlines-says-it-has-a-widespread-system-outage-just-days-after-nationwide-ground-stop/), [Chase transactions slowing on what the bank called a hardware bug](https://www.zawya.com/en/business/jpmorgan-says-software-bug-slows-its-transactions-2301708), [Apple sign-in and the App Store going down](https://abc7news.com/story/apple-joins-parade-technology-hiccups-recent-days/20048749/), and [an NSA network going dark](https://federalnewsnetwork.com/technology-main/2026/11/classified-communications-network-at-the-national-security-agency-goes-down-defense-official-says/) with officials giving two different reasons why. Officials have since called them separate outages tied to maintenance and technical changes, and [one researcher told ABC](https://abcnews.com/Business/us-officials-recent-tech-outages-caused-push-fix/story?id=138373859) she's fairly confident most came from a push to fix newly disclosed vulnerabilities, while admitting there's no smoking gun. The incidents are closed now, the freezes have lifted, and in a lot of shops the upgrade someone deferred during the freeze is still deferred.

Picture a small platform team that owns one of those deferred upgrades. Their service runs on Python 3.10, which [reached end of life on October 1](https://devguide.python.org/versions/), so it gets no more security fixes, and the next CVE against the interpreter or a library that has already dropped 3.10 support will land on a runtime nobody is patching. The supported runtime removes an API the service still calls, the customers who depend on it don't care which version it runs, and the four people who could do the work are the same four from [the last post](https://erict.net/2026/11/24/cve-queue-first.html), where I wrote about choosing which CVE fixes to ship. This is what that decision looks like when the fix means moving off an EOL runtime.

![Five steps off an end-of-life runtime: Python 3.10 with 220 CVEs, same-major patches to 150, Python 3.12 to 90 with 2 call sites to rewrite, library majors to 60 with 1 test gap to cover, and Python 3.14 to 35.](/assets/images/eol-runtime-steps.jpg)

## Why the upgrade keeps waiting

One of our engineers put the reason plainly in a demo last week: teams don't want to upgrade because they're scared of what they'll find. That fear is understandable while counterproductive. An old runtime carries years of dependencies pinned to versions that only work with it, and every one of them may need its own major version bump, each with its own breaking changes, so the honest answer to "how big is this?" is usually "nobody knows," and work nobody can size never makes it onto the roadmap. Meanwhile the cost compounds, as we laid out in [a look at the three-year cost of a dependency](https://www.activestate.com/blog/open-source-dependency-three-year-cost-engineer-weeks/), and the CVE queue from the last post keeps filling with issues whose fixes need a runtime you aren't on yet.

## Size it before you schedule it

Start the same way as the CVE queue, from what you actually ship: the runtime version, every direct and transitive dependency, and the version of each one that supports the runtime you're moving to. From there, list what each move breaks, meaning any API the new versions remove or change, and find the calls in your own code that depend on them. For Python, the ["What's New" pages](https://docs.python.org/3/whatsnew/3.12.html) list every removal by release, and for Java, tools like [OpenRewrite](https://docs.openrewrite.org/) can apply many migrations mechanically, but neither tells you how much of your own code is in the blast radius.

That count sorts the work into two kinds of change. Some roll straight through your existing tests: a patch release, a library major that only renamed things you don't use, a runtime bump your code never noticed. Others need application code to change, because a function you call is gone, a default flipped, or a library's new major version wants a different calling convention. The first kind is a PR. The second is a plan, and the application owner has to write that part of it. I mean, the tests will catch anything that matters, right? Only if something covers the path that breaks, so for every call site the new versions touch, check whether a test exercises it before the upgrade, and write one if not. Your code-graph can help you with the robots as well.

## Ship it in steps

Once you know the size, break the move into steps that each ship on their own, so no single PR carries the whole risk. Take the patch releases that work on your current runtime first, since they close CVEs without touching your code. Then move the runtime one supported version at a time, each with its own release and rollback, and take the library majors that need code changes as separate steps with the call sites and tests listed in the PR, the way we described in [the post on reviewing a dependency PR](https://erict.net/2026/11/23/dependency-pr-review.html). Every step you ship cuts the CVE count, which also means that if the team gets pulled away halfway, you've still made progress instead of leaving a branch that rots.

Not every step will be ready when you need it. If a library you depend on hasn't released a version for the new runtime, or the code change is bigger than this quarter allows, you may need a bridge: extended support for the old runtime, a pinned build with backported fixes, or a compatibility shim. A bridge is fine if it has a named owner and an exit date, and if any fix you make goes back upstream so the next team doesn't make it again. Without an owner and a date, a bridge is just where the next EOL upgrade starts.

## What the PR should show

Each step's PR should answer the questions the reviewer will otherwise have to guess at: which versions move, from what to what, which CVEs that closes, which call sites in your code the new versions touch, which tests cover them and which coverage you added, and how this step rolls out and rolls back. If a step needs an application code change, the PR says so in the first line, so nobody approves it thinking it's a version bump. We learned that one when checkout broke in [the first post](https://erict.net/2026/11/19/faa-ground-stop.html).

## Where ActiveState fits

At ActiveState we supply secure, supported builds of the components teams depend on, including versions back to end of life for the most widely used packages, so a bridge can be a supported build with [evidence of where it came from](https://slsa.dev/) instead of a fork your team maintains. We're also working on the planning side. One of our engineers recently demoed a prototype that reads a project's dependencies from a local checkout, combines our catalog, CVE feed and breaking-change data, and produces a step-by-step upgrade path with the CVE count at each step and the places where code will need to change. It runs deterministically. AI only launches it and summarizes the result. It's a prototype, not a product, and the application owner still makes the code change when an API goes away.

If your team has an EOL runtime it keeps deferring, get in touch, and we'll help you size it.

## The question before the next freeze

Before the next freeze or holiday code-slush, ask whoever owns the service:

> How many steps to get off this runtime, and which one needs a code change?

What's the EOL upgrade your team keeps putting off?
