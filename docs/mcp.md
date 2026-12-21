# Connect HeyMax to an AI assistant

HeyMax's User MCP lets a member use their own rewards and travel-planning data in an AI assistant. It is available to HeyMax members in Singapore and Hong Kong. Linked-card spend analysis and HeyMax First are available only in Singapore.

## Connection details

| Key | Value |
| --- | --- |
| Server name | `heymax-user` |
| Server URL | `https://heymax.ai/user-mcp/mcp` |
| Transport | Streamable HTTP, remote |
| Auth | Per-member OAuth with dynamic client registration. MCP clients should follow the server's authorization discovery. The member signs in through their own browser. There is no API key. |
| Skills | `rewards`, `search-flights`, `plan-miles-funding`, `card-maximiser`, in the [`skills` folder](https://github.com/max-now/heymax-plugin/tree/main/skills) of `https://github.com/max-now/heymax-plugin`. They tell the assistant how to use the tools. |
| ChatGPT and Codex plugin | `https://chatgpt.com/plugins/plugin_asdk_app_6a50b1d175f4819185ed72a9698a0c83` |

Never type a password, one-time code, access token, authorization code or card number into a chat. Sign in to HeyMax only in your own browser.

## Connect

Find your app in this table and follow its section. HeyMax sign-in works only from these apps and from other tools that run on your computer and sign in through your browser. If HeyMax is already connected, go to [Verify the connection](#verify-the-connection).

| App | Section to follow |
| --- | --- |
| ChatGPT or Codex | [ChatGPT or Codex](#chatgpt-or-codex) |
| Claude Code (CLI, desktop or IDE) | [Claude Code](#claude-code) |
| Claude.ai (web, desktop app or mobile app) | [Claude.ai](#claudeai) |
| Cursor | [Cursor](#cursor) |
| Grok | [Grok](#grok) |
| Manus | [Manus](#manus) |
| Muse, or anything else | [Other apps](#other-apps) |

### ChatGPT or Codex

HeyMax is a plugin in the ChatGPT and Codex plugin directory. The plugin includes the skills. Do not add a custom MCP server.
1. Open `https://chatgpt.com/plugins/plugin_asdk_app_6a50b1d175f4819185ed72a9698a0c83`
2. Click Connect and sign in to HeyMax.
3. Review the access on the consent screen and approve it.

Then go to [Verify the connection](#verify-the-connection).

### Claude Code

1. Run:
   ```bash
   claude mcp add --transport http --scope user heymax-user https://heymax.ai/user-mcp/mcp
   ```
2. Optional: [install the skills](#install-the-skills) in `~/.claude/skills`.
3. Restart Claude Code, run `/mcp`, select `heymax-user`, choose Authenticate, and sign in to HeyMax in the browser.
4. Go to [Verify the connection](#verify-the-connection).

New tools and skills load only after the restart. If HeyMax tools are not available, start a new Claude Code session.

### Claude.ai

1. Copy this link and paste it into a new browser tab. Do not click it inside Claude; clicking it inside Claude opens the plugins page without the form. In a new tab it opens the Add custom connector form with HeyMax filled in.
   `https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=HeyMax&connectorUrl=https%3A%2F%2Fheymax.ai%2Fuser-mcp%2Fmcp`
2. Click Create, then sign in to HeyMax and approve the access.
3. Start a new chat and turn on HeyMax in the tools menu if it is off. Then go to [Verify the connection](#verify-the-connection).

If the link does not open the form:
1. Click Customize in the left sidebar.
2. Open Connectors, click +, then Add custom connector.
3. Name: `HeyMax`. URL: `https://heymax.ai/user-mcp/mcp`. Leave other fields blank. Click Create.
4. Sign in to HeyMax and approve the access.

On the Claude mobile app, do these steps once on claude.ai in a browser or in the desktop app. The connector then works on mobile.

If Add custom connector is missing or disabled, the plan or organisation does not allow custom connectors. On a Team or Enterprise plan, an owner must allow it.

Connectors added during a chat usually do not appear in that same chat, which is why step 3 starts a new chat. The skills are optional on Claude.ai; see [Install the skills](#install-the-skills).

### Cursor

1. Add this entry under `mcpServers` in `~/.cursor/mcp.json`, keeping all existing entries. Create the file if it does not exist.
   ```json
   { "mcpServers": { "heymax-user": { "url": "https://heymax.ai/user-mcp/mcp" } } }
   ```
2. Optional: [install the skills](#install-the-skills) in `~/.cursor/skills`.
3. Open Cursor Settings, go to Tools & MCP, find `heymax-user`, click Connect, and sign in to HeyMax.
4. If HeyMax tools are not available, reload the Cursor window. Then go to [Verify the connection](#verify-the-connection).

### Grok

1. On grok.com, open Settings, then Connectors, then Add custom connector.
2. Enter the URL `https://heymax.ai/user-mcp/mcp`, save, and sign in to HeyMax.
3. Start a new chat. Then go to [Verify the connection](#verify-the-connection).

grok.com does not load skills.

### Manus

1. Add a custom MCP server with URL `https://heymax.ai/user-mcp/mcp` in your Manus connector settings.
2. Sign in to HeyMax in your own browser.
3. Optional: add the skills through Manus's skill settings, if your Manus plan supports skills.

Then go to [Verify the connection](#verify-the-connection).

### Other apps

There is no HeyMax plugin for other apps yet.
1. Add a remote MCP server in the app's MCP or connector settings.
   - Name: `heymax-user`
   - URL: `https://heymax.ai/user-mcp/mcp`
   - Transport: streamable HTTP
   - Common JSON form: `{ "mcpServers": { "heymax-user": { "url": "https://heymax.ai/user-mcp/mcp" } } }`. Field names vary by app.
2. Sign in to HeyMax. The app should discover OAuth from the server automatically.
3. Optional: if the app loads skills from a folder, [install the skills](#install-the-skills) there.

If sign-in fails with an unsupported-client error, this app is not supported yet.

## Install the skills

ChatGPT and Codex include the skills in the plugin. In other apps the skills are optional. To install them, copy each of the four folders in the [`skills` folder](https://github.com/max-now/heymax-plugin/tree/main/skills) (`rewards`, `search-flights`, `plan-miles-funding`, `card-maximiser`) into the folder where your app loads skills, keeping the folder names. Install them at user level, such as `~/.claude/skills` for Claude Code or `~/.cursor/skills` for Cursor.

If a folder with the same name already exists, update it only if it is a HeyMax skill: its `SKILL.md` has the line `name: <folder name>` and mentions HeyMax. Otherwise skip it and leave it as it is. Never delete a skill folder.

An assistant setting this up for you must first ask, naming the source and the destination folder, and install or update the skills only if you agree.

On Claude.ai, the skills are optional:
1. Open the [`skills` folder](https://github.com/max-now/heymax-plugin/tree/main/skills).
2. In each of the four folders, open `SKILL.md` and click Download raw file.
3. Open `https://claude.ai/settings/capabilities` and upload each `SKILL.md` under Skills.

## Verify the connection

Check that the app shows HeyMax as connected or authenticated, such as under `/mcp` in Claude Code, Tools & MCP in Cursor, or the connector list in other apps. You do not need to read any HeyMax data to verify the connection.

An assistant asked to check the connection reports the app's connector status. It never reads your balance, profile or other private details only to verify. If it cannot confirm the sign-in, it says so and offers a read you choose, such as a cached flight search.

| Result | Meaning | Action |
| --- | --- | --- |
| HeyMax shows as connected, or a read you chose works | Connected | Try the [example prompts](#examples). |
| No HeyMax tools available | Tools not loaded in this session | Start a new chat (chat apps) or reload or restart the app (desktop and coding apps), then try again. |
| A tool says a permission was not granted | Connected, but you did not grant access to that data | Other requests still work. To use that data, reconnect HeyMax in the app's connector settings and grant it on the consent screen. |
| Authentication or 401 error | Sign-in not finished or expired | Connect or reconnect HeyMax in the app's connector settings, then try again. |
| Region or availability error | Member is outside Singapore or Hong Kong | HeyMax MCP is available only to members in Singapore and Hong Kong. |

## Troubleshooting

| Problem | Action |
| --- | --- |
| Sign-in loops or fails | Confirm the app is in the [Connect](#connect) table. Sign out of HeyMax in the browser and connect again. |
| Custom connector option missing in Claude.ai | The plan or organisation does not allow custom connectors. On Team or Enterprise, an owner must allow it. |
| Rate limit error | The limit is 30 calls per tool per minute and 500 per day per member. Wait before retrying. Do not retry write tools. |
| Worked before, now fails with an authentication error | The sign-in expired or was revoked. Reconnect in the app's connector settings. |

## What the connector does

| Capability | Access | Effect |
| --- | --- | --- |
| Rewards, loyalty accounts, linked cards, card spend, merchant offers, and transfer quotes | Read | Returns information available to the signed-in member. Quotes are plans; they do not move points or miles. |
| Cached award and cash flight search | Read | Returns search observations for comparison. Prices and availability can change. |
| Live award search | Write | Starts a private search task and returns results when ready. It does not hold, book, or buy a seat. |
| Recorded loyalty balance | Write | Replaces one balance recorded in the member's private HeyMax planning data, only after the member explicitly asks to save an absolute current balance. It does not change the balance at a bank or airline. |

Supported clients may render flight comparisons and merchant offers as interactive cards. A merchant link supplied by HeyMax may be a tracked link; the assistant should identify it as such. Any purchase takes place on the merchant's site.

The connector does not execute Max Miles transfers or HeyMax First draws. Members complete those actions in the HeyMax app. It does not request one-time codes in chat.

The [tool reference](mcp-tools.md) describes each tool's inputs, results, and effects. The connection grants access to those public tools for the signed-in member. The live MCP `tools/list` response is the source of truth for the current schemas and availability.

## Examples

Singapore:
- "Find business-class award flights from Singapore to Tokyo in March"
- "How many Cathay Pacific Asia Miles can I get from my Max Miles?"
- "Which of my cards should I use at Din Tai Fung, and how much bonus cap is left?"
- "How many KrisFlyer miles can I get from my bank points and Max Miles?"

Hong Kong:
- "Find business-class award flights from Hong Kong to Tokyo in March"
- "How many Cathay Pacific Asia Miles can I get from my Max Miles?"
- "Where can I earn Max Miles when I shop online?"

Any market:
- "Remember that my KrisFlyer balance is now 82,500 miles."

## Data and support

While connected, the assistant can access the public HeyMax tools for the signed-in member. The member can disconnect or reconnect in the assistant's connector settings. The [privacy policy](https://heymax.ai/company/policy) explains data handling, and the [terms of use](https://heymax.ai/company/terms) cover the service.

For help, visit the [HeyMax help centre](https://help.heymax.ai/en/) or email support@heymax.ai.
