---
title: "Give Every Teammate a Scoped SignWell Agent with Scalekit Tool Packs"
seo_title: "Scoped SignWell AI Agents for Teams with Scalekit Tool Packs"
description: "Give each teammate a SignWell agent with their own key and limited tools. Package SignWell and other apps in one Scalekit tool pack, a Virtual MCP server."
slug: scoped-signwell-agent-per-teammate-scalekit-tool-packs
category: Developer Resources
author: "<<FILL: SignWell author>>"
published: "<<FILL: publish date>>"
read_time: "7 min read"
---

# Give Every Teammate a Scoped SignWell Agent with Scalekit Tool Packs

Your SignWell API key is enough to automate eSignature for yourself. It stops being enough when a whole team, or every user of your product, wants an agent that sends and tracks documents. Each agent needs to know who it acts as in SignWell, which tools it may call, and how it works next to the other apps in the same job, such as a CRM.

Scalekit solves this with [tool packs](https://www.scalekit.com/tool-packs). A tool pack is one URL that exposes the tools you choose from SignWell and other apps. In the Scalekit [docs](https://docs.scalekit.com/agentkit/mcp/overview/) and API, a tool pack is called a Virtual MCP server. Each user's agent connects with a short-lived token that acts as that user, with their own SignWell credentials and, if you want, read-only access.

This guide sets one up in Node.js and TypeScript. By the end, two users run the same agent and each one acts as themselves in SignWell.

Prerequisite: a SignWell account (API access is included on every plan, including Free) and a template to send. You also need a Scalekit account and Node.js 20.9 or newer. The examples add HubSpot as the CRM. SignWell also has its own MCP server for your personal AI client, covered in our [MCP setup guide](https://www.signwell.com/resources/signwell-mcp-ai-esignature/).

## Why a team agent needs more than one API key

A SignWell API key acts as the person who created it. You create keys in Settings, then API, under API Keys. That works when you are the only user, but every teammate whose agent uses your key acts as you. A team agent raises four questions:

- Whose key does each run use?
- Where are the keys stored?
- What is the agent allowed to do with them?
- How do the SignWell tools sit next to the tools of other apps?

The permissions question matters most. The SignWell connector in Scalekit has 26 tools: 12 read, 10 write and 4 destructive. An agent that checks signing status needs a few of the read tools, and it should not be able to delete anything.

Every tool on an MCP server also goes into the model's context on every call. A short, role-specific tool list keeps prompts small and keeps the agent on task.

## How Scalekit connections and tool packs fit together

Scalekit sits between your agent and each app. You set up a connection once per app. Each user then approves access once, which creates a [connected account](https://docs.scalekit.com/agentkit/concepts/) that holds their credentials. After that, your agent calls a tool with the user's identifier. Scalekit then makes the call with that user's credentials.

| Layer | May know | Must not hold |
| --- | --- | --- |
| Your app | The user's identifier, such as `user_123` | The user's SignWell API key |
| Your agent | Tool names and tool results | The user's SignWell API key |
| Scalekit | The API key, stored per connected account | |

Use your own stable user ID as the identifier. Do not use an email address, because an email can change or be reassigned to someone else.

A tool pack sits on top of the connections. You create one per agent role, and every user shares it. It gives you four things:

- The agent sees only the tools you list, so it cannot call the rest.
- Prompts stay smaller, because fewer tools go into the model's context.
- One definition serves every user, and each run's token is bound to one user and that user's connected accounts.
- A read-only token on the same server limits a run to tools that change nothing.

Scalekit enforces these limits, not SignWell. A SignWell API key carries the full permissions of the user who created it, so the tool pack and session token are what keep an agent scoped.

## Step 1: Create the connections

In the Scalekit dashboard, go to AgentKit, then Connections, then Create Connection. Search for SignWell and click Create, then note the connection name. The examples use `signwell`.

Do the same for your CRM, with the connection name `hubspot`. You do this once per app, and every user reuses the connection. Check that both connections appear in the list. The [SignWell connector page](https://docs.scalekit.com/agentkit/connectors/signwell/) has the console steps with screenshots.

## Step 2: Let each user connect SignWell

Install the SDK and set the three Scalekit credentials from your dashboard in a `.env` file:

```bash
npm install @scalekit-sdk/node dotenv
```

```ts
import { ConnectorStatus, ScalekitClient } from '@scalekit-sdk/node';
import 'dotenv/config';

const scalekit = new ScalekitClient(
  process.env.SCALEKIT_ENVIRONMENT_URL!,
  process.env.SCALEKIT_CLIENT_ID!,
  process.env.SCALEKIT_CLIENT_SECRET!,
);
const actions = scalekit.actions;
```

Ask Scalekit for an authorization link for one user and send it to them:

```ts
const { link } = await actions.getAuthorizationLink({
  connectionName: 'signwell',
  identifier: 'user_123',
});
console.log('Send this link to the user:', link);
```

The user opens the link and pastes their SignWell API key. They should create a dedicated key for this integration: in SignWell, go to Settings, then API, click Create Key, and give it a clear name such as "Scalekit." On team workspaces, only owners, admins and managers can create keys. They do this once. Check the result before you run an agent for them:

```ts
const { connectedAccounts } = await actions.listConnectedAccounts({
  connectionName: 'signwell',
  identifier: 'user_123',
});
const ready = connectedAccounts.some((a) => a.status === ConnectorStatus.ACTIVE);
console.log(ready ? 'SignWell is connected' : 'Waiting for the user');
```

When the account is active, your agent can call SignWell as this user. Your code never handles their key.

## Step 3: Confirm the call acts as that user

Make one read-only call:

```ts
const result = await actions.executeTool({
  connector: 'signwell',
  identifier: 'user_123',
  toolName: 'signwell_get_me',
  toolInput: {},
});
console.log(result.data);
```

`signwell_get_me` returns the SignWell user who owns the API key, so it shows who answered. Repeat the authorization step for `user_456` and run the same call. You get a different user back. Both users went through one connection, and each one's key stayed with Scalekit.

## Step 4: Create a tool pack for one agent role

In the SDK, you create a tool pack with `createConfig`. Choose the smallest set of tools the role needs. This tool pack finds CRM deals and sends SignWell documents from a template:

```ts
const { config } = await scalekit.actions.mcp.createConfig({
  name: 'contract-assistant',
  description: 'Finds CRM deals and sends SignWell agreements',
  connectionToolMappings: [
    {
      connectionName: 'signwell',
      tools: ['signwell_create_document_from_template', 'signwell_get_document'],
    },
    {
      connectionName: 'hubspot',
      tools: ['hubspot_deals_search', 'hubspot_note_create'],
    },
  ],
});
const configId = config!.id;
const mcpServerUrl = config!.mcpServerUrl;
```

The agent now sees four tools, not dozens. Save `configId` and `mcpServerUrl`. You create the server once, and every user of this agent shares the URL.

## Step 5: Mint a token per user and connect your MCP client

Before each run, mint a session token for the user who is running it:

```ts
const session = await scalekit.actions.mcp.createSessionToken({
  mcpConfigId: configId,
  identifier: 'user_123',
  expirySeconds: 30 * 60,
});
const sessionToken = session.token;
```

For a run that only reads, add one option. The token then sees and calls only the tools that change nothing:

```ts
const readOnlySession = await scalekit.actions.mcp.createSessionToken({
  mcpConfigId: configId,
  identifier: 'user_123',
  accessLevel: 'READ_ONLY',
});
```

Pass `mcpServerUrl` and `Authorization: Bearer <sessionToken>` to your MCP client. The token decides whose SignWell and CRM accounts the agent acts in. One user's run cannot use another user's credentials.

```ts
import { Client } from '@modelcontextprotocol/sdk/client/index.js';
import { StreamableHTTPClientTransport } from '@modelcontextprotocol/sdk/client/streamableHttp.js';

const transport = new StreamableHTTPClientTransport(new URL(mcpServerUrl), {
  requestInit: { headers: { Authorization: `Bearer ${sessionToken}` } },
});
const mcpClient = new Client({ name: 'contract-assistant', version: '1.0.0' });
await mcpClient.connect(transport);
const { tools } = await mcpClient.listTools();
console.log(tools.map((tool) => tool.name));
```

A session token lasts one hour by default and cannot be refreshed. Mint a new one for each run. The `tools/list` result also includes a `connect_account` tool. If a user has not connected an app yet, the agent can call it to get an authorization link and show it to them.

## Patterns worth remembering

A connected account belongs to one user and one connection. Every agent role you build on the SignWell connection acts through the same account, so a second agent does not mean asking the user for their key again.

Map only the tools a role needs. A status-check agent needs `signwell_get_document`, not the tools that send or delete documents.

SignWell's `test_mode` documents are unbilled and not legally binding. Keep it on until you intend to send something real.

Sending a document is the step that cannot be undone. The sample app below puts an approval card in front of it.

A tool pack maps up to 25 connections, and two connections cannot map tools with the same name. For agents that need more, Scalekit offers a mode where the agent searches for tools instead of listing them all.

Removing a teammate from a SignWell workspace deletes their API keys, so any agent runs tied to their connected account stop working. Plan for this when someone leaves.

## Where this goes next

We did not build the full agent in this guide. [SignWell Contract Desk](https://github.com/scalekit-developers/signwell-agentkit-example) does. It is an open-source Next.js app that sends SignWell agreements to the contacts on your HubSpot deals. Each sender connects their own accounts, and the agent asks for approval before it sends.

![The Contract Desk asking for approval before sending an agreement](../screenshots/confirm-send.png)

To check the main claim, run Step 3 for two identifiers and compare the users that `signwell_get_me` returns. They should be two different SignWell users, reached through one connection.

For more, read the Scalekit docs, where tool packs are called Virtual MCP servers: [how they work](https://docs.scalekit.com/agentkit/mcp/overview/), [creating a Virtual MCP server](https://docs.scalekit.com/agentkit/mcp/configure-mcp-server/), [minting session tokens](https://docs.scalekit.com/agentkit/mcp/session-tokens/) and [limiting an agent to read-only tools](https://docs.scalekit.com/agentkit/mcp/read-only-tokens/). For the SignWell side, see the [SignWell API reference](https://developers.signwell.com).
