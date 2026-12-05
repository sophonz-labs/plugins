---
name: orchestrate
description: "Use for any work with st (sophonz terminal): this machine's sessions, panes and other machines, documents for the user's phone and vault, the coding agents' hooks, plugin and limits, and handing work to other coding agents in tmux. Start here: it says which st guide fits the job."
allowed-tools: "Bash(st *)"
---

If `st` is not found, install it first: `curl -fsSL https://dl.sophonz.io/install.sh | sh`
(Windows PowerShell: `irm https://dl.sophonz.io/install.ps1 | iex`).

st's guides come from the st that is installed, so they match the commands it
has. Start with the common one:

```bash
st skills get common
```

It says which topic guide to read for the job, and only that one is needed:
`st skills get terminal`, `documents`, `hooks`, `orchestrate`, `handoff` or `worker`.
A question about state is answered by reading it: it does not need st orch
start or a worker. If $ST_RUN is set you are a worker: read
`st skills get worker` and report with st worker done.
