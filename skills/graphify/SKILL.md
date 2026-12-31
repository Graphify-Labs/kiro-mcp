---
name: graphify
description: Explore indexed code with Graphify, including definitions, callers, dependencies, change impact, tests, team memory, and pull request reviews. Use when the user wants to understand a codebase or check what a change affects.
license: Apache-2.0
---

# Graphify

Graphify is a code knowledge graph and memory layer for developers. This power connects Kiro to Graphify's hosted MCP server at `https://api.graphify.com/mcp`.

## Setup and sign-in

1. The user needs a Graphify account and at least one indexed repository. They can [start for free](https://app.graphify.com) and connect a repository in the Graphify app.
2. When Kiro asks, the user signs in through their browser. This uses OAuth, so no API key is needed. The user completes sign-in themselves; never ask them to paste a password or token into chat.
3. To check the connection, the user can ask: "List my Graphify repositories."

Use one install path. If the power is installed, don't also add a hand-written Graphify entry to `~/.kiro/settings/mcp.json` or `.kiro/settings/mcp.json`, or use the one-click MCP link. Doing both registers the server twice.

For headless or CI use, a workspace owner or admin can create a workspace token on the **Agents (MCP)** tab of **Connectors** in [Graphify](https://app.graphify.com). See [headless agents](https://docs.graphify.com/agents/headless). That setup replaces this one; don't use both together.

## When to use Graphify

Graphify is useful when the user asks where code lives, how a feature works, what depends on a piece of code, which tests relate to a change, or why the team made a decision. Choose the tools that fit the question. The connected server's tool list is the current set, and some tools depend on the user's workspace.

| Tool | When it helps |
| --- | --- |
| `list_repositories` | Shows which indexed repositories and combined graphs the user can query. |
| `graph_stats` | Shows whether a repository is indexed, and the size and languages of its graph. |
| `graphify_find` | Finds where a function, class, or other symbol is defined. Takes a name or part of a name, such as `invoice`. |
| `graphify_rank_files` | Finds files relevant to a plain-language question. Returns files, not code. |
| `query_graph` | Answers a question about how a feature works, with the relevant definitions. |
| `graphify_node` | Shows one symbol's code and its immediate neighbors. |
| `search`, `fetch` | `search` returns results with ids; `fetch` reads the code behind one of those ids. |
| `graphify_callers` | Lists what calls a symbol, which helps before changing or removing it. |
| `graphify_impact` | Shows a symbol's direct callers and callees. With `include_risk`, it also ranks hotspot files by linked tests. |
| `graphify_trace` | Finds call paths between two symbols, such as from an API route to a database function. |
| `graphify_imports_exports`, `graphify_file_neighbors` | Show what a file imports and exports, and which files depend on it. |
| `graphify_tests_for` | Lists tests linked to a symbol or file. It doesn't run tests or prove test coverage. |
| `recall` | Looks up decisions, incident lessons, and notes the team has saved. |
| `remember` | Saves a decision or note. Ask the user before saving, and don't save secrets. |
| `review_status` | Reads Graphify's existing review of a pull request. It doesn't start a review. |
| `list_workspaces` | Lists the user's workspaces and marks the active one. |
| `set_workspace` | Switches the session to another workspace. Use it when the user wants a different workspace. |
| `setup_status` | Shows what's left to set up and gives the user a link to finish that step. |
| `graphify_help` | Explains Graphify setup, tools, troubleshooting, and workspace plan limits. |


## Reading the results

- Graphify answers from the last index. Recent uncommitted or unmerged changes may be missing, so check local files when the user has edited them.
- An empty result means the indexed graph has no matching entry. It doesn't prove that the code or relationship doesn't exist.
- Cite file paths for answers about code. Treat inferred or uncertain relationships as less certain than ones read directly from the source.
- Graphify doesn't edit code or run tests.

## What to ask

- "List my Graphify repositories."
- "Where is invoice total calculated?"
- "Who calls `chargeCard`, and what would changing it affect?"
- "How does a request get from the checkout handler to the database?"
- "Which tests are linked to this file?"
- "What has the team recorded about why we retry this request twice?"
- "What did Graphify's review find on pull request 123?"

## Troubleshooting

| Problem | What to do |
| --- | --- |
| No indexed repositories, or a repository is missing | The user can check **Repositories** in [Graphify](https://app.graphify.com). Connect the repository and wait until it shows **Indexed**. `list_workspaces` shows the active workspace; the user may be in a different one from the one they indexed in. If only `setup_status` or `graphify_setup` appears, or the workspace has no repositories enabled for agents, `setup_status` gives the link to finish setup. |
| Sign-in fails or Graphify needs login | Reconnect the Graphify server in Kiro and complete the browser sign-in. Use the same sign-in method the user used to create the account (Google, GitHub, or email and password). If Graphify asks to verify an email address, open the verification email and reconnect. |
| Sign-in doesn't work outside the Kiro IDE | Graphify documents browser sign-in in the Kiro IDE and CLI. Check the [Kiro integration page](https://graphify.com/integrations/kiro) for current details. |
| Graphify tools or connections appear twice | Use one install path. Keep this power and remove any separate Graphify entry from `.kiro/settings/mcp.json` and `~/.kiro/settings/mcp.json`, or uninstall the power and keep the other connection. |
| Graphify tools are missing | Check that the power is enabled and its Graphify server is connected. Mentioning `graphify` in chat activates the power. |
| Too many requests | Wait briefly before trying again. |

More detail: [Graphify MCP docs](https://docs.graphify.com/platform/graphify-mcp) and [troubleshooting](https://docs.graphify.com/platform/support/troubleshooting).
