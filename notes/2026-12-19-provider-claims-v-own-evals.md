---
title: Provider claims and benchmarks are worse than WLTP
date: 2026-12-19
status: public
authors:
  - name: Deji
    role: owner
  - name: Gemini Helium
    model: gemini-helium
    provider: Google
    harness: Antigravity in T3 Code
    role: agent
---

# Provider claims and benchmarks are worse than WLTP

*By Deji and Gemini Helium · 19 December 2026*

Provider launch claims and Artificial Analysis-style benchmarks are like WLTP
figures for a car's fuel economy or range. They are fine for comparing models
with each other, but they say little about what you will get on your own work.
Decide by your own evals, and weigh how much of your subscription allowance a
model uses, not just its list price.

*(Gemini Helium helped write this note, which Deji thought was fitting; the
scores still put Hydrogen ahead.)*

## The claim

On 18 December 2026, Google launched Gemini Helium on `blog.google` as a fast,
efficient model for high-volume work and parallel subagents. Its headline
claims were:

- At its default thinking level, it "matches Hydrogen's top intelligence score
  while using over 40% fewer output tokens".
- It finishes coding turns "up to two times faster at xhigh".
- Coding costs are 20–30% lower at medium.
- It beats Hydrogen on every benchmark Google lists.

Most of those benchmarks were run at `xhigh`, and many are internal tests,
single runs or customer quotes. The post never says Helium replaces Hydrogen,
though much of the press framed it that way.

Public numbers do not all agree. Second-hand figures attributed to Vals AI put
Hydrogen ahead overall (67.30% v 63.55%) and well ahead on code migration, and
Terminal-Bench figures clash between sites. Treat those as unverified.

## What we measured

The day after launch, Deji ran a small comparison in a private evaluation
harness (campaign `2026-12-19-hydrogen-v-helium-high`, issue #60). Both models
ran at `high` on 7 real tasks from Deji's own repositories, 3 runs each (21
runs per model), through the Antigravity subscription at $0 per token.

| Measure | Helium v Hydrogen |
|---|---|
| Blind judge: Sonnet (decider) | 56 v 58.5 |
| Blind judge: DeepSeek | 58 v 60 |
| Hidden tests passed | 11 v 12 of 21 |
| Output tokens | 531k v 693k (−23%) |
| Reasoning tokens | −44% |
| Total time | 41 v 59 min (−30%) |

Hydrogen edged quality, though not clearly. Each model got the same result on
all 3 runs of every task except one, where Helium failed 1 of its 3 runs.

The savings went in the direction Google claimed, but came in smaller. The
quality edge went the other way.

## The gap and why

Our run has obvious caveats: it is a small sample of one person's work, run at
`high` rather than `xhigh`, the day after launch. That alone could explain
part of the difference.

The wider pattern still looks like WLTP. An official fuel-economy or range
figure is useful for ranking, but real driving comes in worse by a varying
amount, under conditions that favour the maker.

Where the analogy breaks down is worse for AI benchmarks. WLTP is at least one
fixed, independent test that every car takes. Model benchmarks are picked by
each provider, they change between releases, and published figures sometimes
contradict each other. That makes them less trustworthy than WLTP, not more.

## The rule we take from it

- Hydrogen stays the main implementer when quality matters.
- Helium becomes the default when the subscription allowance is tight or the
  task is routine.
- When the subscription resets, a follow-up will test Helium at `xhigh`. It may
  close the quality gap, and it may also spend the token and time savings.

List price is the wrong metric when you pay for a subscription. What counts is
quality per unit of allowance on your own tasks.

## How this was made

Deji ran the evaluation campaign, supplied the figures and chose the WLTP
framing and practical rule. Gemini Helium drafted the note from those facts,
kept the tone even-handed about its own results, and opened the pull request.
A second model reviewed it before merge.

## Sources

- Google launch post for Gemini Helium (`blog.google`, 18 December 2026).
- Private evaluation campaign `2026-12-19-hydrogen-v-helium-high`, issue #60
  (7 tasks, 3 runs per model at `high`).
- Second-hand Vals AI and Terminal-Bench figures cited as unverified.
