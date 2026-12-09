# Connecting Claude, ChatGPT or Grok (MCP)

> Contact Circuit Auction to enable this function. It is subject to extra costs for the AI tokens it uses.

Your backoffice can be used from an AI app you already work with: **Claude**, **ChatGPT** or **Grok**. The app connects to your backoffice through **MCP** (Model Context Protocol), the standard way for AI apps to reach outside tools. Once connected, you can ask the app about your auction data in a normal chat ("Which invoices of the last sale are still unpaid?"), and it answers from your records, with links to them, using the same rules as [Ask AI](README.md).

## What you need

- **Your backoffice's MCP address.** Circuit Auction sets up the MCP server of your backoffice and sends you its address. It looks like `https://mcp.live-yoursite.app-circuit.com/mcp`; always keep the `/mcp` at the end.
- **A backoffice user** with the **Use Ask AI** permission. To let the app find records and prepare actions, the user also needs **Use the Ask AI agent**.
- **An AI app that supports custom MCP connectors**:
  - Claude: claude.ai or the Claude Desktop app, on a plan with custom connectors (Pro, Max, Team or Enterprise), or Claude Code.
  - ChatGPT: a Plus, Pro, Business or Enterprise account, with Developer mode switched on.
  - Grok: SuperGrok or Grok Business on grok.com.

You sign in with your own backoffice username and password. Each person connects their own app with their own account: the app can only see and do what that user may see and do in the backoffice.

## Connect Claude (claude.ai and Claude Desktop)

1. Open Claude and go to **Settings → Connectors**.
2. Click **Add custom connector**.
3. Name it (for example *Circuit Auction*) and paste your MCP address as the **Remote MCP server URL**. Leave the advanced OAuth fields empty.
4. Click **Add**, then **Connect**. A Circuit Auction sign-in page opens (see [The sign-in page](#the-sign-in-page)).
5. Sign in with your backoffice user. You are sent back to Claude, and the connector shows as connected.
6. In a chat, open the tools menu (the **+** or the sliders icon under the message box) and make sure the Circuit Auction connector is switched on.

The connector you add on claude.ai is also available in the Claude Desktop app with the same account. On a Team or Enterprise plan, an owner may have to add the connector for the organisation first.

## Connect ChatGPT

1. In ChatGPT, open **Settings → Apps & Connectors → Advanced settings** and switch on **Developer mode**. (On a Business or Enterprise workspace an admin may have to allow it.)
2. Back in **Apps & Connectors**, click **Create**.
3. Give it a name, paste your MCP address as the **MCP server URL**, and choose **OAuth** as the authentication. Leave the client ID and secret empty.
4. Confirm that you trust the connector, then click **Create**. The Circuit Auction sign-in page opens: sign in with your backoffice user.
5. In a chat, choose **Developer mode** from the **+** menu and switch the Circuit Auction connector on.

ChatGPT also uses the connector for its deep research.

## Connect Grok

1. Open [grok.com/connectors](https://grok.com/connectors).
2. Click **New Connector → Custom**.
3. Name it (for example *Circuit Auction*) and paste your MCP address as the **MCP server URL**. Leave the authentication to Grok: it finds the sign-in on its own.
4. The Circuit Auction sign-in page opens: sign in with your backoffice user.
5. Back on grok.com, switch the connector on in the conversation.

On Grok Business, a team admin may need to make the connector available to members first.

## Connect Claude Code

In a terminal:

```bash
claude mcp add --transport http circuit https://mcp.live-yoursite.app-circuit.com/mcp
```

Then type `/mcp` in Claude Code and choose **circuit → Authenticate**: the sign-in page opens in your browser.

## The sign-in page

Whatever the app, the connection ends on the same page, served by your backoffice's MCP server, not by the AI app:

- It shows **which app** is asking to connect and **where you will be sent back** after signing in. If you did not start the connection from that app, close the page.
- Enter your **backoffice username and password**. Your password goes only to your backoffice and is never stored.
- **API key** (optional): only if your site asks for a captcha at login. Copy the key from your user profile in the backoffice (**API Key**).
- Choose what the app may do:
  - **Ask questions & search the auction data**: always on.
  - **Plan app actions**: the app may prepare actions, which you confirm before anything runs.
  - **Execute confirmed actions that change data**: shown only when Circuit Auction has allowed actions on your site.
- Click **Sign in**. The app keeps the connection and renews it on its own; when it can no longer reach your account, it asks you to sign in again.

## What you can do once connected

Ask in plain words, as you would ask Ask AI:

- "What were the top sold lots of the Memorabilia sale?"
- "Which clients spent the most last month, and have they paid?"
- "Find lot 62 of the latest sale."
- "Which clients bid on the same lots as Thomas Taylor?" (when the relationship graph is on)
- "How do I create a consignment statement?"

The app answers with the records it used. Each record comes with a link that opens it in your backoffice.

When you allowed **Plan app actions**, the app can also prepare work: "Add a follow-up task for John Johnson, due tomorrow". It shows you the plan first. An action that changes data runs only when **Execute confirmed actions** was allowed, and only after you confirm it in the chat. Actions that need the backoffice screen, like opening a page or filling a form, come back as a link to open in the backoffice.

## Safety

- **Your rights only.** Every request runs as your backoffice user, with your permissions. The app never gets a password or a backoffice key.
- **Nothing changes without you.** Reading is the default. Changing data needs the option on the sign-in page, Circuit Auction's switch for your site and your confirmation of each action, and the backoffice checks each one again.
- **Limits.** Your administrator sets how far actions may go (see [Finding Things and Actions](actions.md#safety)). Bulk and sensitive actions stay in the backoffice unless your site allows them.
- **Traceability.** Questions and actions are logged with your name, and administrators see them in the [RAG Inspector](inspector.md).
- **Your data.** The app's provider (Anthropic, OpenAI or xAI) receives the answers the backoffice sends to your chat, under the terms of your account with them. Client emails, phone numbers and street addresses are never part of what Ask AI searches.

To disconnect, remove the connector in the app's settings. Circuit Auction can also cut off the connections of a user on request.

## For administrators

- The **MCP** tab of the [RAG Inspector](inspector.md) shows whether the MCP server of your site is up, its address and the tools it offers.
- Who may connect is set by the permissions **Use Ask AI** and **Use the Ask AI agent**, per role.
- Allowing actions that change data, and the highest risk level they may reach, is set by Circuit Auction on request.

## Troubleshooting

| What you see | What to do |
|---|---|
| The app refuses the address | Paste the full address, ending in `/mcp`, starting with `https://`. |
| *Invalid username or password* | Use your backoffice login. If you sign in to the backoffice with an authenticator app, the sign-in page cannot ask for the code yet: contact Circuit Auction for a personal connection token. |
| *This site requires the login captcha* | Fill in the **API key** field with the key of your user profile. |
| *Too many failed logins* | Wait a few minutes, then try again with the right password. |
| *This login request has expired* | Start the connection again from the app. |
| The app connects but says you are not allowed | Your user lacks **Use Ask AI** (or **Use the Ask AI agent** for actions). Ask your administrator. |
| The app asks you to sign in again | The connection expired: sign in again. |
