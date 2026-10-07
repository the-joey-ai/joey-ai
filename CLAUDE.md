# Agent Instructions
@AGENTS.md

The line above puts `AGENTS.md`, the single set of instructions for this project, whatever tool you are, into this tool's context at the start of every session: Claude Code loads only `CLAUDE.md`, and does not follow a sentence that says to read another file. This file stays a pointer on purpose. Keeping two instruction files in step is a job nobody does reliably, and the failure is silent — the stale one gets followed.
