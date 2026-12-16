---
name: enquire
description: "Use when the user invokes enquire (/enquire, $enquire or @enquire) or asks the agent not to assume anything: ask multiple-choice questions about every uncertainty before acting."
---

# Enquire

Ask questions in a multiple-choice format for anything you are unsure about. Do not make any assumptions.

## Rules

1. Before starting the task, identify every point that is ambiguous, unspecified or open to interpretation: scope, format, audience, tone, length, tools, data sources, naming, edge cases, defaults.
2. Do not fill any gap with a guess or a "sensible default". If it was not stated or cannot be verified, ask.
3. Ask using the agent's built-in multiple-choice question tool when one is available (for example AskUserQuestion in Claude Code):
   - 1–4 questions per call, most important first.
   - 2–4 clear, mutually exclusive options per question (use multiSelect when choices can combine).
   - Make each question self-contained so it reads correctly on its own.
   - Do not add "Other" or "Skip" options; the user can always type their own answer.
4. If there are more than 4 questions, ask in successive rounds until nothing is uncertain.
5. If no such tool is available, ask in plain text as a numbered list, each question with lettered options (A, B, C, D).
6. Check facts you can verify yourself (files, code, search) instead of asking about them.
7. If new uncertainty appears mid-task, stop and ask again before continuing.
8. Only begin or continue the work once every open point has an explicit answer from the user.
