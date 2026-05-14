# Workflows

This directory contains operational workflows for the Review Journal content production system.

## Files

| File | Description |
|------|-------------|
| `PROJECT_INSTRUCTIONS.txt` | Claude operating context for Review Journal |
| `MASTER_CMD_WORKFLOW_S1.txt` | Sprint S1 publication workflow |

## How to Use

These workflows are designed to be used with Claude.ai and the skills in this repository.

1. Load `PROJECT_INSTRUCTIONS.txt` as context in your Claude project
2. Follow `MASTER_CMD_WORKFLOW_S1.txt` for Sprint S1 publication tasks
3. Use CMD skills (cmd-01-pps, cmd-02-mirp, cmd-03-maro) as referenced in the workflows

## Workflow System

The CMD workflow system uses trigger codes:
- `T03` — Package project files
- `T07` — Generate manifest
- `T12` — Push to GitHub
- `W01 [skill]` — Improve a specific skill
- `MAO [topic]` — Multi-agent research on a topic
