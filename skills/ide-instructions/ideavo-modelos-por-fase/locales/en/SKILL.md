# Model selection by phase in Ideavo

## Purpose

Reduce the context sent to the implementation model without losing decisions or tests.

## When to Use

Use this workflow for new features in selected projects once you have verified that the projects gating adoption have closed their outstanding work and are in production. Until then, keep the approved DeepSeek model for work in progress. Having Astra configured does not authorize selecting it or making a test call.

## When Not to Use

Do not use this workflow to introduce Astra in an unselected project or as a shortcut for promoting changes.

## Required Information

Project, production status, scope, starting revision, and approved model and provider.

## Procedure

1. **Plan with DeepSeek.** Open a task in Plan Mode to find the relevant files and symbols, identify constraints and edge cases, and define the tests that will show the change works. Do not edit code in this phase.
2. **Prepare the handoff.** Include the goal, scope, starting branch or revision, essential files and excerpts, open decisions, and tests. Do not copy the full history or include secrets or unnecessary private data.
3. **Build with GPT 6.3 Astra only where approved.** Open a separate Build Mode task and select the approved model manually. Check the model ID and provider in the selector before sending the first message and when resuming a session. Keep the implementation within scope and run the agreed tests. Keep DeepSeek for routine work.

## Validation

Check that the diff matches the scope, record which tests ran, and distinguish a prepared change from an integrated or deployed one. Model choice does not change permissions or promotion steps.

## Expected Result

A short plan, a focused change, and reviewable test results.

## Safety

- Separate tasks allow a clean handoff. Manually switching models in the same chat does not guarantee that less history is sent to the model.
- Do not assume automatic model assignment by mode or mistake provider fallback for phase selection. Input and output for a single call are not split between two models.
- If the exact model or approved provider is unavailable, or spending is not approved, stop that step and confirm the alternative. Do not change shared routes or make a paid test call to settle the question.

References: [Plan Mode](https://docs.ideavo.ai/docs/features/plan-mode) and [Tasks](https://docs.ideavo.ai/docs/features/tasks).
