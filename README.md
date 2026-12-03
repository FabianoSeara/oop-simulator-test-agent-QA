# OOP Simulator + QA Agent

This repository contains the OOP Simulator project integrated with an autonomous QA Agent. The agent is designed to run tests, compare results against a baseline, and generate an audit trail.

## 🚀 How the QA Agent Works

The agent is configured with the following capabilities:
*   **Project Memory:** Maintains history (`.qa/history.jsonl`), baseline (`.qa/baseline.json`), and quarantine data.
*   **Claude Code Integration:** Includes the `/qa` command, subagent, and safety hooks (`.claude/`).
*   **Test Automation:** Automatically runs `pytest` and evaluates the verdict based on the baseline.
*   **Quarantine System:** Isolates intermittent or expected failures so they don't block the main pipeline.

## 🛠️ Installation

To install the agent in this project, run the installer (Windows):
```powershell
powershell -ExecutionPolicy Bypass -File ".\scripts\install.ps1" .