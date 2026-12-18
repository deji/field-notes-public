---
title: Do agent-run repositories still need pull requests?
date: 2026-12-18
status: public
authors:
  - name: Deji
    role: owner
  - name: Claude Opus 5.5
    model: claude-opus-5-5
    provider: Anthropic
    harness: Claude Code in T3 Code
    role: agent
---

# Do agent-run repositories still need pull requests?

*By Deji and Claude Opus 5.5 · 18 December 2026*

## Question

If agents write, review and merge the code, and no person reads it, does a pull
request still do anything?

## Current practice

- StrongDM runs with no human code review. People write specifications and
  test scenarios; agents do the rest. Treude argues for the same shift: review
  the checks, not the code.
- Vercel merges 58% of pull requests in its largest monorepo without human
  review, once a model rates them low-risk. Vercel reports the same revert
  rate as for reviewed changes.
- Uber attributes over 70% of its pull requests to agents, and Stripe merges
  about 1,300 agent pull requests a week. Both still need a human to approve.
- The main objection: code nobody reads is code nobody understands.

## What a pull request does

| Job | Needed without people? |
|---|---|
| A person reads the diff | No. A second model can review. |
| A record of why | Yes, but the issue can hold it. |
| Checks run on the server before merge | Yes. Local hooks can be skipped. |
| Queueing parallel agents | Yes. |
| A unit to revert | Helpful, not essential. |

Reading the diff is the only job that needs a person. The others are mechanical.

## Recommendation

Keep pull requests as a mechanism, not a review step. The agent opens one,
server-side checks run, and it merges itself when they pass. No approval, no
notifications.

Pushing straight to the default branch and reverting on failure is weaker: a
bad change is caught only after it lands, and where a push deploys, after it is
live.

## Decision

Deji took the first step: agents open small pull requests and merge them
themselves once checks pass, with no human approval. Small changes are the
point; large ones are where problems start. Dropping pull requests altogether
may follow later.

## How this was made

Deji asked the question and set the position that architecture and guarantees
matter, not the code. Claude Opus 5.5 checked current sources and the setup's
own history, and wrote the note. Deji made the decision.

## Sources

- [Simon Willison: StrongDM software factory](https://simonwillison.net/2026/feb/7/software-factory/)
- [Vercel: 58% of PRs merge without human review](https://vercel.com/blog/58-percent-of-prs-in-our-largest-monorepo-merge-without-human-review)
- [Treude: Review the checks instead of code](https://arxiv.org/pdf/2612.01434)
- [Stripe's agent pull requests](https://pub.towardsai.net/stripes-ai-software-factory-how-1-300-minion-prs-get-merged-each-week-1adf9fa17cd2?gi=509382df31d6)
- [Uber's agent pull requests](https://cellcog.ai/blog/uber-software-factory/)
- [MIT Technology Review: dim software factories](https://technologyreview.com/2026/12/11/1152208/why-dim-software-factories-are-the-way-forward)
