---
name: gitnexus-impact
description: Run upstream impact analysis on the current symbol via GitNexus
---

# GitNexus Impact

Run upstream impact analysis on the symbol under the cursor and summarize the blast radius.

Usage:

```text
@gitnexus-impact <symbolName>
```

The agent should call `gitnexus_impact` with `direction: "upstream"` and report direct callers, affected processes, and risk level.