# The RAG Inspector (administrators)

The **RAG Inspector**, in the menu, is where administrators look after Ask AI. It needs the **Administer Ask AI** permission.

<video class="release-video" controls preload="metadata" playsinline src="https://video.circuitauction.com/tutorials/ask-ai-inspector/final.mp4">Your browser does not support the video tag. <a href="https://video.circuitauction.com/tutorials/ask-ai-inspector/final.mp4">Download the video</a>.</video>

| Tab | What it shows |
|---|---|
| **Status** | The services Ask AI uses and how much of your data is indexed. |
| **Models** | Which AI model does each job: routing the question, writing the answer, charts, the graph, the agent. |
| **Playground** | Ask a question and see every step the answer went through: the search, the records found, the final prompt. |
| **MCP** | The connection for Claude and other AI apps (see [Connecting Claude, ChatGPT or Grok](mcp.md)). |
| **Agent activity** | The latest questions and actions, by user, with their timing. |
| **Action catalog** | Every action Ask AI can take, with its level and risk. |
| **Help coverage** | Which screens have a help article. |

## Settings

The settings are under Server Settings → **Ai Agent**:

- **Enable RAG question answering**: the on switch for Ask AI.
- **Enable the agent**: lets Ask AI find records and prepare actions, for users with the *Use the Ask AI agent* permission.
- **Agent rollout wave**: how far the agent may go (see [Finding things and actions](actions.md#safety)).
- **Generate charts** and **Neo4j relationship graphs**: the charts and the graph.
- **Index client emails**: off by default; on, Ask AI can look a client up by email. Emails, phone numbers and street addresses are never part of the text Ask AI searches.
