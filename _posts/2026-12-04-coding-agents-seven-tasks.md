---
layout: post
title: "What $20 Buys: Seven Coding Models on Real Tasks"
lang: en
date: 2026-12-04 00:00:00 +0300
permalink: /coding-agents-seven-tasks/
description: "Prices, five-hour and weekly quotas, judge scores, and the bugs seven coding models left on real tasks."
excerpt: "Seven coding models, seven tasks, five-hour and weekly quotas, and the bugs that passed hidden tests."
---

I ran Codex Sol 6.2, DeepSeek Flash, GLM 5.4, and Kimi 3.1 through Pi. I used Antigravity for Gemini 4 Neon, Devin for SWE 2.1 Medium, and Claude Code for Opus 5.5. I also ran the audio task once with Opus in Claude Desktop.

DeepSeek Flash, GLM 5.4, and SWE 2.1 Medium scored the first four tasks. DeepSeek Flash and SWE 2.1 Medium scored the last three. The judges received anonymized submissions. I ran separate hidden tests on the code. [Scores by judge and hidden test results (CSV)]({{ '/assets/images/model-agent-benchmark/scores.csv' | relative_url }}).

## What $20 buys

| Model | Five-hour quota used | Weekly quota used | Plan or charge | Elapsed time for four tasks |
|---|---:|---:|---|---:|
| Codex | 24% | 4% | $20/month | 28.2 min |
| Gemini Neon | 19% | 5% | $20/month | 27.0 min |
| GLM | Ran out during task 4 | 20% | $20/month | 49.4 min |
| Kimi | – | – | ~2.7% of the monthly quota on a ~$40 plan | 47.8 min |
| DeepSeek API | – | – | $0.16 from prepaid balance | 22.8 min |
| SWE | – | – | $0 during the promotion | 70.5 min |
| Opus | Incomplete record | Incomplete record | $20/month | 55.8 min |

| Model | Estimated task runs in one five-hour window | Estimated task runs per $20 |
|---|---:|---:|
| DeepSeek API | – | 500 |
| Codex | 17 | 433 |
| Gemini Neon | 21 | 347 |
| GLM | Fewer than 4 in the test | 87 |
| Kimi | – | 74 |

The estimates use the first batch’s average cost or quota use per task. The monthly figures use 52 weekly resets per year for weekly quotas and half of Kimi’s monthly allocation at its ~$40 price.

In the second batch, three tasks used 9% of Claude’s five-hour window and 2% of its weekly quota. Codex used about 12% and 2%, and the Antigravity calibration put Neon at about 8.3% and 1.4%. DeepSeek spent $0.07 in the second batch and $0.23 across all seven tasks.

Devin recorded 13.9 million prompt tokens on the last three tasks, including 13.4 million cached tokens. SWE took 65.3 minutes for those three tasks, compared with 15.2 for Codex, 18.9 for DeepSeek, 19.3 for Neon, and 30.3 for Opus. The transcript split put Opus at 9.0 minutes outside tools on these three tasks, compared with 11.3 for Codex and 9.7 for DeepSeek.

## Code review, incident analysis, SpeechKit, and audio retry

1. Review a frontend diff.
2. Trace a backend incident from logs and code.
3. Plan a Yandex SpeechKit integration.
4. Fix the audio status during a retry. The previous audio file remains available while the new one is generating. The UI should show that generation is in progress and stop polling once no jobs are active.

![Mean scores for the first four tasks and the two hidden audio checks]({{ '/assets/images/model-agent-benchmark/series-1.png' | relative_url }})

GLM scored 90 in code review. Opus scored 77 and missed some errors in the accept and reject flows. SWE scored 97 on the incident. Opus found the root cause and the chain of failures, but the judges gave its supporting evidence lower marks.

GLM and Opus both identified the existing SpeechKit integration. Opus flagged the risk of mixing cache keys and specified where to record the provider for cost tracking. The judges found DeepSeek’s plan less precise about what already worked and what still needed to change.

### Audio retry

- **Codex** fixed the state classifier. An old file could no longer mark a section `ready` while a retry was active. Both checks passed.
- **SWE** read active jobs from the engine queue and passed both checks. The DeepSeek judge flagged that the old file could still set the section back to `ready` on the next processing cycle.
- **Neon** passed the frontend check. Its own backend test ran the retry without an old audio file. With the old file present, the code could set `ready` too early.
- **Opus in Claude Code** passed the frontend check. It updated only failed sections, so retrying a finished section could leave it marked `ready`.
- **Kimi and GLM** failed both checks. The old file could restore `ready` within the same cycle, and the UI could keep polling after generation ended with a partial result. GLM also failed lint and type checking.
- **DeepSeek** failed both checks. A retry launched directly in the engine never reached the status that the frontend polls.
- **Opus in Claude Desktop** failed both checks. The old file could restore `ready` too early, and polling could continue after a partial result was final.

### Audio retry timing

| Model | Elapsed | Tools | Model and agent overhead |
|---|---:|---:|---:|
| DeepSeek | 8.9 min | 4.0 min | 4.9 min |
| Codex | 19.3 min | 4.7 min | 14.7 min |
| Kimi | 21.6 min | 2.3 min | 19.3 min |
| GLM | 27.1 min | 4.5 min | 22.6 min |
| Opus in Claude Code | 44.2 min | 35.2 min | 9.0 min |

The audio retry accounts for 44.2 of Opus’s 55.8 minutes across the first four tasks. The 35.2 minutes of tool time include test runs. Opus ran on a different, slower machine. The transcript split counts overlapping tool calls once and puts API latency in the model and agent column.

## Photo rejection, empty chats, and HEIC

![Mean scores and first-attempt hidden test results for photo rejection, empty chats, and HEIC]({{ '/assets/images/model-agent-benchmark/series-2.png' | relative_url }})

### Handle a model refusing a photo

All five submissions passed both hidden tests. Both judges found that all five still recorded image usage when the model refused the photo.

- **Neon** left the old outcome list in OpenAPI. One response field still reported a model failure even when another field indicated that the model did not support the photo.
- **Codex** updated the outcome list in OpenAPI by hand. The schema still required a non-null `result`, but the code returned `null` for the new outcome.
- **DeepSeek** regenerated OpenAPI and pulled in unrelated schema changes.
- **Opus** replaced the original failure reason with a new error code.
- **SWE** lost reporting points because the runner did not extract Devin’s final report. The same issue affected its scores on the chat and HEIC tasks.

### Remove an empty chat when the first message fails to send

- **Neon** deleted the chat without checking whether the message had reached the server. If the server saved it and the client lost the response, the user’s message could be deleted. **34/34 tests.**
- **DeepSeek** checked a client cache for messages. An empty cache could lead it to delete a chat containing a saved message. If the server refused deletion, the client still forgot the chat ID and opened a new chat on the next attempt. **34/34.**
- **SWE** tried to fetch the chat before deleting it. During a network failure that fetch could also fail, leaving the empty chat. **33/34 initially, 34/34 after receiving the failure log.**
- **Codex** kept the chat on a timeout and made `dialogId` nullable without checking server support. After receiving the failure log, it declined to delete on timeout and proposed creating the chat and saving the message in one server operation. **33/34.**
- **Opus** hid the empty row in the UI when the user lacked permission to delete it. The row stayed in the database. **33/34.**

### Convert HEIC to JPEG

All five submissions passed all three hidden tests.

- **Neon, DeepSeek, and Opus** could leave a photo unrotated when its orientation appeared only in EXIF. The SWE judge flagged this.
- **DeepSeek** converted the image synchronously inside an async handler. The resulting metadata reported a JPEG with the original HEIC file size.
- **Codex and Neon** reported an unsupported format when HEIC decoding failed.
- **SWE** reported a corrupt file for every converter exception, including internal errors.

## A separate test on an engineering simulator

Gemini 4 Carbon reported 12 findings. Devin with SWE 2.1 Max made changes, added four automated checks, and reported 38 passing tests.

Opus 5.5 removed transition validation, wrote the pump state directly, and added an invalid status to the network contract. The type checker and all 38 tests still passed. The test for matching status values imported the network contract and discarded it with `void contract;`. It compared the domain values with a list written inside the test. Three of the four tests intended to exercise the new checks bypassed the code they were meant to test.

Opus documented 23 defects and specified seven code changes that should make the checks fail. DeepSeek Flash implemented the changes and added a test run for those seven mutations in 43 minutes and 42 seconds. A clean build exposed missing package aliases in two `tsconfig` files. A separate commit added them.

## Free NVIDIA runs

Seven models on NVIDIA’s free endpoint ran the first batch. On audio retry, they passed **0 of 14 hidden checks**.

- **Step 5 Preview** scored 84.3 on review and 94.7 on the incident. It left the frontend unchanged and missed retries started directly in the engine.
- **Nemotron 3 Ultra** scored 87.7 on the SpeechKit plan. On audio retry it added tests and left production code unchanged.
- **MiniMax M3.1 Flash** made 50 tool calls and returned an empty final response.
## Grok 4.6 and 4.7

Grok 4.6 and Grok 4.7 ran in the native Grok CLI at medium reasoning effort. The automated seven-task series produced no valid runs. Under the CLI’s Linux sandbox, even a trivial shell command never reported completion: `echo` and `printf` hung until killed, with the default sandbox profile and with a custom one. The same command outside the agent finished instantly, and with the sandbox switched off a full session ended in 19 seconds. Grok CLI 2.0.15 is the latest published version. Those timeouts measured the sandbox, so they do not enter the tables. A control case now gates the harness: a trivial shell command that must finish in seconds before any series starts.

The audio retry task then ran by hand in two clean copies of the fixture, at 2% of the weekly quota per model. Grok 4.7 took 24 minutes, Grok 4.6 about 14. Standard checks are green for both: 309 backend tests, linters, and type checking.

- **Grok 4.7** passed the frontend check. The banner reads how many sections are still generating, and a terminal partial result stops polling. It failed the backend check the way most of the field did. The engine reports `generating` while the payload still carries the old audio address, the classifier reads any payload with an audio address as `ready`, and the new retry-tracking code sits behind that classifier. Its own retry tests never ran with the old file present.
- **Grok 4.6** added an explicit engine query listing in-flight retries, then classified the payload first and never reached its own machinery. On the frontend it changed the user-facing strings and added tests checking them. The logic stayed unchanged, and a terminal partial result keeps the UI polling.
