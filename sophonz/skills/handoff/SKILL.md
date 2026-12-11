---
name: handoff
description: "Use when the task you are on goes to another coding agent through st: a fresh agent, another machine, another kind of agent, or a teammate's. The receiver starts with no context, so the brief must carry everything: this says how to write it and which st command sends it."
allowed-tools: "Bash(st *)"
---

If `st` is not found, install it first: `curl -fsSL https://dl.sophonz.io/install.sh | sh`
(Windows PowerShell: `irm https://dl.sophonz.io/install.ps1 | iex`).

The agent that takes your task over has not seen this conversation. Read
how to write its brief and which st command carries it, then what every
agent using st follows:

```bash
st skills get handoff
st skills get common
```

The brief goes to st as a file (--task <file> or --file <file>), never as
quoted text on the command line. After st worker start returns, go back to
your own work: st tells you when the receiver is done.
