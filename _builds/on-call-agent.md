---
layout: build
title: "The On-Call Agent That Ships Its Own Fixes"
description: "An autonomous agent that reads logs and distributed traces, finds root cause, and opens a tested fix as a PR. Propose-don't-merge, evidence-first, gated by a human."
---

On-call is mostly pattern matching. An alert fires, you open the dashboard, you follow the trace, you find the one service that threw, you read the stack, you recognize the shape of it, and you write the three-line fix you've written before. The hard part is rarely the fix. It's the 2am context-rebuild that gets you there.

So the question I kept asking: how much of that first pass can an agent do, and where exactly does a human have to stay in the loop?

## What it does

The agent sits behind the alerting pipeline. When something fires, it:

1. Pulls the relevant **errors, logs, and distributed traces** for the failing request path.
2. Does **root-cause analysis**: follows the trace to the service and the line that actually broke, not just the one that surfaced the error.
3. Proposes a fix, **writes or updates a test** that reproduces the failure, and runs the suite.
4. Opens a **pull request** with the fix, the failing-then-passing test, and its reasoning attached.
5. Stops. A human reviews and merges.

The orchestration is a state machine in LangGraph: gather evidence, hypothesize, patch, test, and loop back if the test still fails, up to a bounded number of attempts before it gives up and escalates to a human with everything it found.

## The principles that keep it safe

**Propose, don't merge.** The agent never merges anything consequential on its own. It opens a PR. The merge is the human-in-the-loop gate, and it's deliberate: the point is to collapse the 2am context-rebuild, not to remove the human judgment about whether a change should ship.

**Evidence first.** The PR isn't "trust me, here's a diff." It carries the trace, the logs, the hypothesis, and the test that now passes. A reviewer is reviewing a *case*, not a black box. That's what makes the approval fast instead of suspicious.

**Bounded, not open-ended.** It gets a fixed number of fix-and-test attempts. If it can't make a red test green, it doesn't keep guessing, it escalates with its notes. A loud, honest "I couldn't fix this, here's what I know" beats a confident wrong patch.

## How I know it's any good

An agent that writes code you merge has to be measured, not vibed. There's an **LLM-as-judge evaluation layer** behind it, instrumented with LangSmith and Langfuse: offline evals over past incidents, regression tests when I change a prompt or a model, and tracing so I can see exactly where a run went wrong. If a change to the agent makes it worse at a class of incidents, I want a number telling me before it ever opens a PR.

(This is also why I ended up building a separate tool to audit the judges themselves, because an eval you can't trust is worse than no eval.)

## What it doesn't do

It doesn't touch infra, it doesn't roll back deploys, it doesn't merge. It's a first responder that hands you a well-evidenced draft, not an autonomous operator. The scope is the safety model: a small set of things it's allowed to do, each one reviewable, none of them irreversible without a human. That boundary is the whole design, the same way a tiny API vocabulary is the boundary for an agent acting on a platform.
