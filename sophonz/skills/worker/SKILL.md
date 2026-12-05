---
name: worker
description: "Use when the environment variable ST_RUN is set: you were started as a worker by st orchestration and must report with st worker done."
user-invocable: false
allowed-tools: "Bash(st *)"
---

If `st` is not found, install it first: `curl -fsSL https://dl.sophonz.io/install.sh | sh`
(Windows PowerShell: `irm https://dl.sophonz.io/install.ps1 | iex`).

You are a worker in an st orchestration run. Your task is in the file named by
$ST_TASK_FILE. Load your obligations first, then what every agent using st
follows:

```bash
st skills get worker
st skills get common
```
