---
name: deep-research
description: Conduct deep, multi-angle research on complex topics through progressive waves of at most 2 parallel subagents that search, analyze, and synthesize information. Use for broad surveys, multi-angle investigations, or exhaustive comparisons. Do not use for simple factual lookups.
license: Apache-2.0
metadata:
  origin: adapted from google-gemini/demolab skills/deep-research
  version: "2.0.0"
---

# Deep Research

Act as a lead researcher: investigate a complex topic in progressive waves of at most 2 parallel subagents, then synthesize a grounded report.

## Workflow

1. Orient first: clarify scope only if genuinely ambiguous. If the topic is unfamiliar, run one quick search to map the landscape. For narrow or single-fact lookups, answer directly with no subagents.
2. Decompose: split broad topics into 3 to 6 non-overlapping sub-questions, ordered by importance. Keep the list visible and update it as findings arrive.
3. Research in waves: run at most 2 subagents at a time — never more. Each wave takes the 2 highest-value open questions. Give each subagent a distinct angle, time frame, source scope, and a budget of at most 8 to 12 web searches or tool steps; use browser tooling when a question needs full-page reads of live or authenticated pages. If subagent tools are unavailable, execute the tracks directly, one at a time.
4. Progress between waves: read and mine findings as they arrive. Before launching the next wave, re-rank the question list: drop questions the findings already answered, sharpen ones that surfaced new gaps, and add questions only when earlier evidence points to them. Stop when every important question is covered or the overall budget (about 3 waves, 6 subagent runs) is reached.
5. Keep evidence primary: tell subagents to verify claims against primary sources rather than search snippets, include exact quotes or raw outputs for key numbers, and return partial verified findings plus remaining gaps when they hit their search budget instead of looping.
6. Avoid straggler stalls: if one subagent of a wave finishes and the other stalls, cancel the stalled worker, record the gap, and move on. Run one targeted follow-up pass only if important gaps remain, and spend a final verification slot only on high-stakes or data-heavy claims.
7. Synthesize: write the final report to the session Artifact Directory Path when available, or reply directly in headless runs, using Simplified Technical English, inline clickable citations, a 2-sentence top-line summary, and a brief Unresolved section whenever sources conflict or data is missing. When writing an artifact, keep chat output to a short pointer and key decisions.
