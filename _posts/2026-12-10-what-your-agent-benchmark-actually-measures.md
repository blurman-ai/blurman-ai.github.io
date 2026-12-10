---
layout: post
title: "What your agent benchmark actually measures"
lang: en
date: 2026-12-10
permalink: /what-your-agent-benchmark-actually-measures/
description: "Grok 4.6 and 4.7 on the seven-task benchmark: the CLI sandbox failed before the models did, and green test suites hid the decisive case."
excerpt: "Grok 4.6 and 4.7 on real tasks: a broken sandbox nearly became a model verdict, and both models passed every standard check while missing the same hidden trap as most of the field."
---

The benchmark from [What $20 Buys: Seven Coding Models on Real Tasks]({% post_url 2026-12-04-coding-agents-seven-tasks %}) keeps acquiring candidates. This week: Grok 4.6 and Grok 4.7, running in the native Grok CLI at medium reasoning effort. The series produced two measurements I did not expect, and neither of them is about how smart the models are.

## The harness lied first

The automated series: seven tasks, one at a time, in isolated copies of the fixture repos. Every task hit its timeout. The review task burned 57 agent turns, 77 tool calls and 32,773 output tokens in 15 minutes without a finished answer. The codegen task ran the full 45 minutes: 174 turns, 251 tool calls, 93,685 output tokens, 18.1 million cache-read tokens. My first reading was that the models work hard but never finish the job. Then I looked at the transcripts and found a smell: even `echo hi` never completed. Commands started, went to background, and stayed "running" forever.

Control test. A tiny project, one trivial shell command. Under the default sandbox profile the command hangs and gets killed after 90 seconds. Under my custom profile, same. The same command outside the agent finishes instantly. With the sandbox switched off, the whole session, model round-trips included, finishes in 19 seconds. Grok CLI 2.0.15 is the latest published version, so there is nothing to update to. On this machine the sandboxed shell never reports completion, and any task that needs a shell is doomed before the model gets a chance.

Every timeout in that series measured the sandbox. None of them measured the model. I nearly scored the table on those numbers.

A benchmark is a measurement instrument, and instruments get calibrated against a known input. Mine now has a control case: a tiny task with a trivial shell command that must finish in seconds. If the control case hangs, the series does not start, and the failure is recorded as infrastructure, not as a model result.

## The tests lied second

With the harness question settled, I ran the audio retry task by hand in two clean copies of the same fixture. The task is the one from the first batch: the previous audio file remains available while the new one is generating, the UI should show generation in progress and stop polling once no jobs are active.

| | Grok 4.7 | Grok 4.6 |
|---|---:|---:|
| Elapsed | 24 min | ~14 min |
| Weekly quota cost | 2 percentage points | 2 percentage points |
| Backend test suite | 309 passed | 309 passed |
| Linters and type check | green | green |
| Hidden backend check | **fail** | **fail** |
| Hidden frontend check | **pass** | **fail** |

Start with the standard checks, because they are green across the board: 309 backend tests pass for both models, ruff passes, the frontend test files pass, eslint and the type checker pass. Had I stopped there, both runs would read as successes.

The hidden checks say otherwise. Both models fail the decisive backend case, in exactly the same way as most of the field before them. When a section is retried, the engine reports raw state "generating", but the payload still carries the address of the old audio file. The product's classifier treats any payload with an audio address as `ready`. Both models built new machinery to surface active retries, and both placed the check behind the classifier, so the stale audio won every time. Grok 4.6 is the clearest case: it added an explicit engine query listing in-flight retries, then classified the payload first and never reached its own machinery.

Their own tests show how this happens. Each model wrote tests for the cases it had already handled, and the retrying payload in those tests never carried an old audio address. The trap case appeared in neither suite. The published table shows the same pattern across the field: of the eight earlier submissions on this task, only Codex fixed the classifier itself, and Neon shipped a retry test that never ran with the old file present. Both Groks repeat that blind spot. A green test run proves one thing: the tests the model wrote pass. Tests written by the solution measure the solution's imagination.

The frontend split the two Groks. Grok 4.7 changed the actual logic: the banner now reads how many sections are still generating, and a terminal mixed result stops the spinner. Grok 4.6 changed the user-facing strings and added tests checking the new strings. The logic stayed as it was, the terminal state still spins. And 4.6 finished in nearly half the time at exactly the same quota cost: ~14 minutes against Codex's 19.3 and DeepSeek's 8.9 on the same task. Speed here measured how little of the problem the model picked up.

## What changed in the benchmark

Two rules came out of this series. First, no automated series starts without a control case for the harness itself, and infrastructure failures never enter the score table as model results. Second, scoring reads only the hidden checks; the participant's own green tests count for nothing beyond lint-level hygiene.

The deeper lesson cost me a wasted evening. In agent benchmarks the model is the small part of the system under measurement. The harness, the sandbox, the test suite, the scoring script: each of them can produce a plausible number that measures itself. The numbers above were one distracted afternoon away from becoming a post about how slow Grok is.
