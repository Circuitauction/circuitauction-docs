# Connecting Claude (MCP)

Your backoffice can be used from Claude (Claude Desktop, claude.ai) or any other AI app that supports the **Model Context Protocol (MCP)**. The app then answers questions about your auction data and, if you allow it, prepares actions, with the same rules as Ask AI.

## What you need

- The MCP server of your backoffice, installed by Circuit Auction on request. Its address looks like `https://mcp.<environment>-<your-site>.app-circuit.com`.
- A backoffice user with the **Use Ask AI** permission (and **Use the Ask AI agent** for actions).

## Connect

1. In Claude, open Settings → Connectors → **Add custom connector**.
2. Enter the MCP address of your backoffice.
3. Sign in with your backoffice account when asked. Claude only gets what your account may see and do.

## What it can do

- Search your data and answer questions, with links to the records.
- Explore the relationship graph.
- Prepare actions. Actions that change data are off unless your administrator allows them, and they follow the same levels as Ask AI.

The **MCP** tab of the [RAG Inspector](inspector.md) shows the connection and lets administrators test it.
