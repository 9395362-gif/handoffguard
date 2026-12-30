# HandoffGuard
**BeyondTomorrow Summit Chapter 2 — Future of Work track**

AI agents now publish, charge, email and delete. HandoffGuard is a pre-flight safety checker for agent task plans: paste a plan, get a risk score, findings, a safe-handoff checklist, and a machine-readable agent contract.

## Problem
Vague delegation ("publish it, charge them, fix it if wrong") causes irreversible mistakes. Teams lack a quick gate before dispatch.

## Solution
- Detects irreversible actions: publish/send, payments, deletion, production changes, secrets, vague scope
- Checks for verification, human owner/gate, stop/rollback
- Verdict: PASS / REVIEW / BLOCK with risk score
- One-click scenario presets for live demo
- Exports Markdown checklist + JSON agent contract for LangChain/CrewAI/MCP-style guardrails
- Runs fully offline, no API key, no data leaves the browser

## Run
Open `index.html` in any browser. No build step.

## Tech
Vanilla HTML/CSS/JS, rule engine, Blob export. Roadmap: semantic LLM intent parsing, sandbox dry-runs, signed audit trails.

## Team
William (solo, 1 member)
