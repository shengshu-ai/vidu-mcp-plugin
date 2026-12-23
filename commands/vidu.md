---
name: vidu
description: Quote a Vidu creation, generate media with the user's approval, or retrieve an existing Vidu task.
---

# /vidu

Load the bundled `vidu-media` skill with the connected Vidu international MCP service. Stop if the skill or its compatibility manifest is unavailable. Preserve the user's prompt, model, aspect ratio, reference roles, quantity and spending limit. Use the discovered tool names and schemas. If the account needs attention, direct the user to the connector settings. Never collect credentials in chat.

- **Check the connection** with `get_server_info` and the skill's compatibility manifest. A connection check ends here.
- **Estimate cost** with `quote_generation` or the matching quote tool. For a quote-only request, stop after showing the estimate. Never create a preview task to calculate cost.
- **Create** from text, a single image, ordered first and last frames, or multiple references. For attachments, follow the skill's upload steps first. Present the price and settings. Submit once when authorized. A change in cost or scope needs renewed approval.
- **Retrieve** by task ID with `get_task`; use each finished creation ID for `get_download_info`. A status check or download never calls `generate` or `rerun_task`.

## Try it

```text
/vidu Check my connection and report only the service name and version.
/vidu Quote one 5-second 9:16 video from this photo. Stop before generation.
/vidu Find my latest completed video and show me how to download it.
```
