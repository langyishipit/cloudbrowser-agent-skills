---
name: cloudbrowser-browser-handoff
description: Attach agent-browser to a running Cloudbrowser Chrome desktop, identify the right tab, and pass navigation state to the next operator. Use when a user supplies a Cloudbrowser CDP URL or asks to resume work in an assigned remote tab.
metadata:
  openclaw:
    homepage: https://cloudbrowser.tv/docs/connections
    requires:
      bins:
        - agent-browser
      env:
        - CLOUDBROWSER_CDP_URL
    primaryEnv: CLOUDBROWSER_CDP_URL
    envVars:
      - name: CLOUDBROWSER_CDP_URL
        required: true
        description: Browser-scoped WSS URL supplied by the owner of the running Cloudbrowser desktop.
---

# Cloudbrowser browser handoff

Use an active Cloudbrowser account and a CDP URL issued for the browser the user assigned. The URL grants control of that browser. Load it through the environment and keep it out of output, screenshots, and handoff notes. Get a link from the owner or use an already authorized Cloudbrowser CLI setup. [Cloudbrowser CLI reference](https://cloudbrowser.tv/docs/cli)

Use a fresh agent-browser session name for each handoff. If the user assigned an existing tab, run `tab list` first and select the matching tab by its reference with `tab <ref>`. Confirm its URL or title before acting. If the user asks to open a page, use `--pin-tab open` to bind the session to its own tab.

```bash
(
  export AGENT_BROWSER_CDP="$CLOUDBROWSER_CDP_URL"
  agent-browser --session cloudbrowser-handoff --pin-tab open https://cloudbrowser.tv/docs/connections
  agent-browser --session cloudbrowser-handoff get text h1
  agent-browser --session cloudbrowser-handoff close
)
```

The example should return `Connect your tools`. Use a different session name if that name is already in use. If a pinned tab disappears, confirm the intended tab before binding again. If attachment fails, verify the assigned browser is running and the link is still active. Ask before starting a stopped browser or creating a replacement.

Record the permitted tab URL with sensitive query parameters removed, the title, and the last verified step. Refresh the snapshot after connecting or navigating. Element references belong to a specific snapshot and client. Use `agent-browser close` to disconnect when the handoff is ready. A runtime pause can clear open tabs and page memory even when the saved Chrome profile survives. [Browser lifecycle](https://cloudbrowser.tv/docs/browsers)
