---
layout: post
title: "No for Code, and Yes for Spec and Verification"
date: 2026-05-25
---

Code is becoming cheap. Clear, well-defined specs, and verifications will be the key to success.

## What are specs and verifications?

Specs covers the following:
* what the code is trying to achieve, and the key features
* code static structures / organizations
* architecture diagram
* data flows, focusing on the data
* sequence diagram for core logic
* storage and state persistence
* key functionalities walk through
* exception handling, observability/logging
* **dependencies and external contracts** — third-party APIs, SDKs, services the code relies on, and their failure modes (LLMs frequently hallucinate API behavior, so this needs to be explicit)

And what are the verifications?
* e2e smoke test
* unit tests, input / output validations, exception handling and core logic test
* **integration tests** — covers the middle layer that e2e and unit tests miss: service interactions, race conditions, load behavior, security boundaries. This is where LLM-generated code is most likely to introduce silent bugs.

## Caveats and open questions

**Who writes the specs?**
The hardest part of this thesis. If specs are written after the code, they'll be stale or just describe what was built rather than what was intended. If written before, the spec author needs enough precision that generated code is actually correct — a high-skill task. The bottleneck shifts, not disappears. When changing code, we will change the specs and verification first.

**"line-by-line reading is no longer the *primary* mode of understanding, but remains useful for critical paths."**
Off-by-one errors, subtle state mutations, timing issues — don't surface in specs or tests and still require human eyes on the actual code.

**Multi-model review**
Multiple rounds of LLM-based reviews from different frontier models is underrated. Models have different blind spots and one often catches what another misses. This should be a standard step in the verification workflow.
