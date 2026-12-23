# Vidu AI

MCP plugin integrating Vidu's AI video generation capabilities into AI Agents.

Ask Grok Bot to price a video, animate a product photo or recover an earlier Vidu creation. This plugin connects to the [Vidu international Creation Platform](https://www.vidu.com/mcp) over remote HTTP MCP. No local Vidu CLI is needed.

## Connect your account

1. Sign in at [Vidu](https://www.vidu.com/home/). Select your avatar in the upper right and choose **Vidu Token → Copy**. Use a Creation Platform account. API Platform keys and credentials for other regions are incompatible.
2. In **Connect apps**, add **Vidu AI**. Open the plugin's personal settings. Look for **Edit Values** if setup does not appear during installation.
3. Paste the raw value in **Vidu Token** (`VIDU_TOKEN`). Leave out the word `Token`, quotes and spaces. The plugin supplies the prefix automatically. Save and start a new private thread with Vidu enabled.
4. Ask “Use Vidu to check compatibility and report the service name and version. Stop there.” To verify access to your account, ask “Use Vidu to check my credit balance privately. Only tell me whether access succeeded.”

Keep your token out of chat, project files, screenshots and team-wide settings. If there is no personal value field, stop and check the client or workspace policy. If authentication fails, replace the value in the same account's settings and reconnect. Remove the connection when you no longer need it. Replace an exposed token through Vidu.

## Try it

- “Use Vidu to quote one vertical five-second video of a paper boat crossing a puddle. Ask about any missing settings. Stop before generation.”
- “Animate this photo with Vidu. Keep the label readable. Show the model, duration and cost for approval first.”
- “Check my last Vidu task. If it finished, download the result. Do not start a new task.”

The [vidu-media skill](skills/vidu-media/SKILL.md) checks the [supported server versions](skills/vidu-media/compatibility.json) before work. The optional [`/vidu` command](commands/vidu.md) provides a shortcut in clients that load commands. In Grok Bot, mention Vidu in your request.

## Data and charges

The connector sends authenticated requests to `https://service.vidu.com/vidu/mcp`. Vidu receives the prompts, settings and files you send for processing. Transfers require a workspace that can read your selected files and make HTTPS requests to the storage URLs returned by Vidu. A remote workspace cannot directly access a path on your device.

Available tools depend on the connected account and server. They can include account and asset queries, paid generation, reruns, voice cloning, cancellation and deletion. Review requested actions before approval. Only upload material you have permission to use. A quote is an estimate. Paid actions consume your Vidu credits or plan benefits. After an interruption, check the original task ID before authorizing another submission.

See the [Vidu MCP guide](https://www.vidu.com/mcp/guide), [Terms of Service](https://www.vidu.com/terms) and [Privacy Policy](https://www.vidu.com/privacy).
