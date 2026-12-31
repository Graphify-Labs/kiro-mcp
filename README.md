# Graphify for Kiro

This [Kiro Power](https://kiro.dev/docs/powers/) connects Kiro to [Graphify](https://graphify.com), a code knowledge graph and memory layer for developers. Kiro can use it to find code, trace callers, see what a change affects, find related tests, and recall team decisions.

## Before you start

You need a Graphify account and at least one indexed repository. [Sign up for free](https://app.graphify.com), connect your repository, and wait for indexing to finish.

## Install the power (recommended)

1. In Kiro, open the **Powers** panel and choose **Add Custom Power**.
2. Choose **Import power from GitHub** and enter `https://github.com/Graphify-Labs/kiro-mcp`.
3. When Kiro asks, sign in to Graphify in your browser. No API key is needed.
4. Ask Kiro: "List my Graphify repositories."

## Add only the MCP server

[![Add to Kiro](https://kiro.dev/images/add-to-kiro.svg)](https://kiro.dev/launch/mcp/add?name=graphify&config=%7B%22url%22%3A%22https%3A%2F%2Fapi.graphify.com%2Fmcp%22%2C%22disabled%22%3Afalse%2C%22autoApprove%22%3A%5B%5D%7D)

This adds the same MCP server without the power's instructions.

**Use one install path.** Install either the power or the MCP server. Don't use both, and don't add a hand-written Graphify entry to your Kiro `mcp.json` as well, because that registers the server twice.

## What to ask

- "Who calls this function?"
- "What would changing this file affect, and which tests are linked to it?"
- "What has the team recorded about this part of the code?"

See the [tool guide](skills/graphify/SKILL.md), the [Graphify MCP docs](https://docs.graphify.com/platform/graphify-mcp), and [troubleshooting](skills/graphify/SKILL.md#troubleshooting). For headless or CI use, see [headless agents](https://docs.graphify.com/agents/headless).

## Privacy and support

- [Privacy Policy](https://graphify.com/privacy)
- Support: [support@graphify.com](mailto:support@graphify.com) or [contact Graphify](https://graphify.com/contact)

## License

[Apache-2.0](LICENSE)
