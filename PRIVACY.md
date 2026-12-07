# Privacy & Disclaimer

## Data Collection

This plugin collects no telemetry and does not track you.

When the plugin runs, it sends text to a read-only API endpoint, which returns relevant official n8n and community-produced content. This text is your prompt and, during a turn, a short extract of the text that Claude writes or edits, or of a subagent task. Workflow validation is on by default: if no local validator is available, the plugin sends the workflow JSON to a validation endpoint. The [README](README.md#what-data-leaves-your-machine) lists each case and how to turn it off.

### What the server keeps

- The content of your requests (prompt text, workflow JSON) and the responses are not stored and are not written to any log. A test checks this after server updates.
- The web server keeps standard access and error logs for each request: IP address, time, request path, response status and size, and user agent. These logs do not contain the content of your request. We use them primarily to prevent abuse of the open endpoint, for example to throttle or block an address that sends too many requests, and to operate the service (for example, total usage counts).
- Log entries are deleted automatically by log rotation. The main web server log keeps about 7 days. A second, smaller log inside the application rotates by size and normally keeps a few weeks.
- We do not combine these logs with other data and we do not share them.

To ask a question or to request deletion of log entries for your IP address, contact dan@burrfect.io.

## Local Transparency Log

So you can see exactly what the knowledge base returns to your model, the plugin writes a recall summary to a local debug log on **your machine only** (`~/.cache/n8n-knowledge/debug.log`). Nothing in this log ever leaves your computer — it exists so you can inspect, in real time, what context is being injected and why. The log is created with owner-only permissions (0600) in your user cache directory; on machines you share, other accounts cannot read it. Set the `debugRecall` plugin option to `off` to disable it, or to `full` for complete recall payloads.

## Content Disclaimer

The knowledge base contains community-sourced content from n8n's official docs, GitHub issues, and community forum posts. This content is developed and maintained by its respective authors, not by this plugin's maintainer. Although we have included confidence rankings based on trust signals and prompt injection guardrails in every context injection, the accuracy, completeness, and security of all content cannot be guaranteed. By using this plugin, you acknowledge that you do so at your own discretion and risk.

## LLM Context Injection

This plugin injects third-party content into your LLM's context window. Community-sourced content may contain outdated patterns, inaccurate information, or unexpected instructions. Each injection includes confidence scores based on source type and engagement signals, and a safety warning directing the model to verify content before acting on it. Always review LLM outputs critically. See the MIT [LICENSE](LICENSE) for full warranty and liability terms.
