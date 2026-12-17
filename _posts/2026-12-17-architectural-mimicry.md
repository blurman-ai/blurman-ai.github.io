---
layout: post
title: "Architectural Mimicry: AI Agents Reproduce the Debt They Find"
lang: en
date: 2026-12-17 12:00:00 +0300
permalink: /architectural-mimicry/
description: "An analysis of 408 agent commits in C/C++ projects: existing technical debt predicts new debt of the same kind."
excerpt: "The fitted model predicts nearly four times as much inherited debt when an existing-debt score rises from 3 to 7, and 57% more new debt overall, excluding duplication."
---

In my earlier research with [archcheck](https://github.com/blurman-ai/archcheck), I looked at 484,500 commits across 1,188 open-source C++ repositories. For changes of comparable size, agent commits did not generally introduce more architectural drift than human commits.

That led to another question: **does the quality of the code an agent writes depend on the quality of the code it is working in?**

My hypothesis is simple: the dirtier the existing code, the dirtier the new code an agent produces. I call this **architectural mimicry**.

**The fitted model estimates that moving from an existing-debt score of 3 to 7 is associated with nearly four times as much new debt that reproduces existing bad patterns, and 57% more new debt overall.** Both estimates exclude code duplication.

We tested it on 408 agent-attributed commits from 332 open-source C/C++ repositories. We assessed the code before each change separately from the change itself, identified instances of technical debt, scored their severity from one to three, and normalized the new debt by the number of added lines. Third-party, imported, and generated code were excluded.

## Agents reproduce the same kinds of debt

Consider a project where failures are routinely ignored. Does an agent introduce more error-handling debt in that project than in a project where we detected no such problem?

Rather than divide projects into clean and dirty ones in general, we made that comparison separately for each kind of debt. We excluded code duplication: copying existing code, by itself, tells us nothing about whether an agent is reproducing a bad architectural decision.

![New debt of each kind per 1,000 added lines, with and without existing debt of that kind]({{ '/assets/images/architectural-mimicry/debt-by-kind.svg' | relative_url }})

*Each pair compares the severity of newly introduced debt of that kind per 1,000 added lines. The pairs shown correspond to the largest observed relative differences for each category; the two values in a pair come from the same assessment.*

When error handling was already problematic, agents introduced **2.57 times** as much new debt of that type. When architectural boundaries were already violated, they introduced **2.47 times** as much boundary debt. Unsafe ownership and lifetime management showed a **2.28-fold** difference.

This is not simply a comparison of clean projects with dirty ones. For example, the groups with and without existing error-handling debt had essentially the same average overall debt score: 5.04 and 5.01 out of 10. Yet the former accumulated much more new error-handling debt.

Across the categories, doubling one plus the existing severity density of a particular kind of debt was associated with up to **31% more new debt of that same kind**, even when comparing debt categories within the same commit.

## From debt score 3 to 7: nearly four times as much inherited debt

We also separated newly introduced debt that repeated an existing pattern from debt for which we found no existing precedent.

With duplication excluded, the estimated density of new debt with an existing precedent increased by up to **40% per additional point** of existing debt on our ten-point scale. The corresponding increase for all newly introduced non-duplication debt was up to **12%**. Debt without an identified precedent was approximately flat.

![Model-estimated rates of inherited and all new debt from baseline score 3 to 7: 3.84 and 1.57 times the rates at score 3]({{ '/assets/images/architectural-mimicry/baseline-debt-multiplier.svg' | relative_url }})

A four-point difference in baseline debt compounds the per-point multipliers. Using a baseline score of 3 as the reference, the fitted model estimates that the rate of inherited debt at score 7 is **3.84×** as high (1.40 to the fourth power), while the rate of all new debt is **1.57×** as high (1.12 to the fourth power). These are model-estimated contrasts at the same added code volume.

The same pattern appears even in new code for which the review found no direct precedent. Newly introduced error-handling debt in those cases rose from 1.06 to 2.65 severity points per 1,000 added lines when that kind of debt was already present in the base. New boundary debt rose from 0.88 to 2.44.

Architectural mimicry is not just the act of copying code. It is the repetition of the same kinds of bad decisions.

## Agents also remove technical debt

In a follow-up review of 195 commits, agents removed at least some existing debt in 96 of them. The review identified 478 severity points removed and 1,607 added, counting all debt categories for this separate balance calculation.

That is about 30 points of debt removed for every 100 added.

The ability to remove debt does not cancel the tendency to reproduce it. The net increase was positive in every baseline group. Among the 18 commits in the highest-debt group (8 or above), none qualified as substantial refactoring.

## What this means

An agent can write reasonable code in isolation and still reproduce poor patterns when working inside an existing codebase.

If a project already tolerates ignored errors, broken module boundaries, or unsafe ownership, those same problems are more likely to appear in the next agent-written change. The results support my hypothesis of architectural mimicry: the existing technical debt of a codebase is associated with the new technical debt agents create.

The code agents work in is part of their working context. Keeping that code clean matters even when humans are no longer writing most of the new code.
