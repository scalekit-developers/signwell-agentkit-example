# SignWell Contract Desk

![The Contract Desk asking for approval before sending an Agreement, with the Recipient, Template and Deal and Decline and Send Agreement buttons](docs/screenshots/confirm-send.png)

A chat agent that sends SignWell Agreements to the contacts on your HubSpot Deals. It's built with the [Vercel AI SDK](https://ai-sdk.dev) and [Scalekit](https://docs.scalekit.com/agentkit/overview/). Each Sender connects their own SignWell and HubSpot accounts, and the agent acts as that Sender without ever seeing their credentials.

Scalekit provides auth and actions on behalf of users, with 1,100+ connectors and 55,000+ tools.

It runs on your machine only. Agreements are sent in SignWell **Test mode** (unbilled, not legally binding) unless you turn that off.

## What it does

Ask the agent to send an Agreement. It finds the Deal in HubSpot, asks you to confirm, sends the Agreement through SignWell, and adds a note to the Deal:

```
Sender: Send our NDA to the main contact on the Acme deal.

  findDeal          Acme renewal → Jane Doe <jane@acme.example>
  sendAgreement     Send this Agreement in Test mode?
                    Recipient  Jane Doe <jane@acme.example>
                    Template   9f1c…
                    Deal       Acme renewal
                    [Decline] [Send Agreement]  ← you approve
  addDealNote       Note added to Acme renewal

Agent: Sent "NDA for Acme renewal" to Jane Doe in Test mode and noted it on the Deal.

Sender: Has Acme signed?

  checkAgreement    Completed, signed PDF ready
  addDealNote       Signed PDF link added to Acme renewal

Agent: Yes. Jane signed it. I added the signed PDF link to the Deal.
```

The empty desk, with the Sender switcher and connection status:

![The empty Contract Desk](docs/screenshots/empty-desk.png)

The email SignWell sends after you approve. In Test mode it goes to the Sender, with the intended Recipient named in the yellow banner:

![The SignWell Test mode email asking the Recipient to review NDA for Acme](docs/screenshots/signwell-email.png)

| Step | AgentKit tool | Needs approval |
|------|---------------|----------------|
| Find the Deal and its first contact | `hubspot_deals_search`, `hubspot_record_associations_get`, `hubspot_contact_get` | No |
| Create and send the Agreement in one call | `signwell_create_document_from_template` | **Yes** |
| Add a note to the Deal | `hubspot_note_create`, `hubspot_association_create` | No |
| Check whether it's signed and get the signed PDF | `signwell_get_document`, `signwell_get_completed_pdf` | No |

The agent never changes a Deal's stage. It has no tool that can.

> **To add Deal notes**, the HubSpot connection needs write scopes. Do this once: (1) use your own HubSpot app as in [step 1](#1-create-the-scalekit-connections), (2) add the scopes listed there to both the HubSpot app and the Scalekit connection, (3) run `pnpm connect <sender>` again so HubSpot grants them. Without these, the Agreement still sends but the note step fails.

## Prerequisites

- **Node.js 20.9+** and [pnpm](https://pnpm.io).
- **A Scalekit account** at [app.scalekit.com](https://app.scalekit.com), with one environment you'll use throughout.
- **A SignWell account** with API access, and an NDA Template (see [Create the SignWell Template](#2-create-the-signwell-template)).
- **A HubSpot account you're free to write to**, with a Deal that has an associated contact. Use a test or developer account, not your company's real CRM, because the agent adds notes to Deals.
- **A model API key:** OpenAI, Anthropic, or Z.ai (see [Choose a model](#choose-a-model)).
- **An email address you can read** for the Deal's contact. The Agreement is sent to it (in Test mode). `you+acme@gmail.com` style addresses work.

## Setup

### 1. Create the Scalekit connections

Everything in this step must come from the **same Scalekit environment**. The environment URL, client ID, client secret and both connections have to match, or you'll get [`connection not found`](#troubleshooting).

1. In [app.scalekit.com](https://app.scalekit.com), select your environment, then go to **Developers → API Credentials**. Keep this page open: you need the Environment URL, Client ID and Client Secret.
2. Go to **AgentKit → Connections → Create Connection**.
3. Create a **SignWell** connection. SignWell uses an API key, so there's nothing else to configure.
4. Create a **HubSpot** connection with **your own HubSpot app**, so you control the scopes the agent needs to add Deal notes:
   1. Copy the connection's **redirect URI** from the Scalekit dashboard.
   2. In your [HubSpot developer account](https://developers.hubspot.com), go to **Manage apps → Create app** and choose a **Public app**. Private apps don't work, because they have no OAuth flow.
   3. Under **Auth → Auth settings**, paste the redirect URI, then add these scopes: `crm.objects.contacts.read`, `crm.objects.deals.read`, `crm.objects.contacts.write`, `crm.objects.deals.write` and `crm.schemas.notes.write`. HubSpot named the last one in a `MISSING_SCOPES` error when a Deal note failed.
   4. Copy the app's **Client ID** and **Client Secret** into the Scalekit connection. In **Permissions**, enter the same five scopes, separated by spaces, exactly as in your HubSpot app. Save.

   If a Deal note still fails with `MISSING_SCOPES`, add the scope named in the error to both places and authorize again (see [Troubleshooting](#troubleshooting)).
5. Note each connection's **name** exactly as shown. It defaults to something like `signwell` and `hubspot`, but yours can differ.

### 2. Create the SignWell Template

The agent creates every Agreement from one Template, because no tool lists Templates. Get this right, or sending fails.

1. In SignWell, open **Templates → New Template** and upload an NDA.
2. When asked for placeholders, add **exactly one**, named `Client`.
3. Assign **every field** (Signature, Date, any others) to `Client`.
4. Delete fields for any second signer, such as a "Company" signature block. A second placeholder with no Recipient makes the send fail.
5. Don't leave a **Document Sender** placeholder in the Template. SignWell adds one if you sign as yourself, and it needs a Recipient the agent doesn't send.
6. Click **Finish Template**, then **Save Template**.
7. Open the Template. Its ID is the last part of the URL in your browser. Editing the Template later keeps the same ID.

### 3. Set up HubSpot

In your HubSpot account, create a contact whose email you can read. Then create a Deal named `Acme` and, in **Associate Deal with**, select that contact. The agent finds the Deal by name and uses the first associated contact as the Recipient.

### 4. Add credentials

Pick one:

**Guided.** The wizard asks for each value, opens the right page, and writes `.env` for you:

```bash
./scripts/setup-env.sh
```

<details>
<summary><strong>By hand</strong></summary>

```bash
cp .env.example .env
```

Fill in `.env`:

```env
SCALEKIT_ENVIRONMENT_URL=https://<your-environment>.scalekit.cloud
SCALEKIT_CLIENT_ID=skc_...
SCALEKIT_CLIENT_SECRET=...

# Must match the names in AgentKit → Connections exactly
SIGNWELL_CONNECTION_NAME=signwell
HUBSPOT_CONNECTION_NAME=hubspot

SENDERS=alice,bob
SIGNWELL_TEMPLATE_ID=...
OPENAI_API_KEY=sk-...
```

Each variable is explained in [`.env.example`](.env.example).

</details>

### 5. Install

```bash
pnpm install
```

### 6. Connect a Sender

A **Sender** is a name from `SENDERS`. It's only a Scalekit identifier that holds that person's Connected accounts, so pick any name you listed. These steps use `alice`.

```bash
pnpm connect alice
```

It prints a link for each app and waits until both Connected accounts are active:

- **SignWell:** the link asks for your SignWell API key, found in SignWell under **Settings → API**.
- **HubSpot:** the link runs OAuth. Sign in to the HubSpot account that has your test Deal.

The links expire after a few minutes. If one has expired, run `pnpm connect alice` again for fresh links. Apps that are already connected are skipped. The command gives up after 10 minutes.

### 7. Check the connections

```bash
pnpm check alice
```

This makes one read-only call to each app and checks that the response has the shape the agent expects:

```
pass  SignWell (signwell_get_me): fields: ...
pass  HubSpot (hubspot_deals_search): 1 Deal(s) returned
```

A pass means the connection works. It doesn't tell you which HubSpot account or Deal came back, so confirm the Deal is yours.

### 8. Run the app

```bash
pnpm dev
```

Open [localhost:3000](http://localhost:3000), pick a Sender in the header, and type: *Send our NDA to the main contact on the Acme deal.*

The header shows each Sender's connections, such as "SignWell ✓ · HubSpot ✗", with a **Connect** link for any app that's missing. After you approve the card, check the Recipient's inbox, including spam, for the Test mode signing email. To try the second flow, sign the Agreement and ask *Has Acme signed?*

## Choose a model

OpenAI is the default. Set `MODEL_PROVIDER` to switch. `MODEL` overrides the model ID for any provider.

| `MODEL_PROVIDER` | API key | Default model | Notes |
|------------------|---------|---------------|-------|
| `openai` (default) | `OPENAI_API_KEY` | `gpt-5.5` | |
| `anthropic` | `ANTHROPIC_API_KEY` | `claude-sonnet-5-5` | |
| `zai` | `ZAI_API_KEY` | `glm-5.3` | Tool calling and the approval round trip work. A GLM Coding Plan key also needs `ZAI_BASE_URL=https://api.z.ai/api/coding/paas/v4`. |

## How it works

```
src/desk/            the agent and its tools, shared by the web app and the CLI
  desk.ts            what the agent can do: findDeal, sendAgreement, addDealNote, checkAgreement
  agent.ts           wraps each one as an AI SDK tool; only sendAgreement needs approval
  scalekit.ts        Connected accounts, authorization links, and running AgentKit tools
  runner.ts          the one interface between the desk and Scalekit (tests use a fake)
  model.ts           picks the model from MODEL_PROVIDER
src/app/api/chat     streams the agent to the browser
src/components/      the chat, built with AI Elements (Conversation, Message, Tool, Confirmation, Prompt Input)
scripts/             pnpm connect, pnpm check, and the setup wizard
```

**Each Sender acts as themselves.** A Sender's name is their Scalekit identifier. `scalekit.ts` looks up that Sender's Connected account for each app, then calls `actions.executeTool` with its ID. SignWell and HubSpot tokens and keys stay in Scalekit.

**Sending needs approval.** The agent sets `toolApproval: { sendAgreement: 'user-approval' }`. When the model calls `sendAgreement`, the AI SDK pauses and the browser shows a Confirmation card with the Recipient, Template and Deal. The Agreement is sent only after the Sender approves. Approvals are HMAC-signed, so a browser can't forge one.

**One call creates and sends.** `signwell_create_document_from_template` runs with `draft: false` and `test_mode: true`, so the Agreement is created and sent in the same request. Set `SIGNWELL_LIVE=true` to send real Agreements.

**Signed status is checked when asked.** There are no webhooks, so the app needs no public URL. When the Sender asks, the agent calls `signwell_get_document`, and once the Agreement is completed, it calls `signwell_get_completed_pdf` for the signed PDF link.

**Bring your own auth.** The header Sender switcher stands in for your app's own auth. In your app, take the Sender's identifier from your session instead. The server only accepts Senders listed in `SENDERS`.

## Tests

```bash
pnpm test
```

The tests drive the desk and the agent against a fake Scalekit runner and a mock model. They check each tool's calls and that only `sendAgreement` waits for approval. They don't call SignWell, HubSpot or a model.

## Troubleshooting

<details>
<summary><code>connection not found for the given key</code></summary>

The connection name in `.env` doesn't exist in the Scalekit environment your credentials belong to. Check that `SCALEKIT_ENVIRONMENT_URL`, the client ID and secret, and both connections come from the same environment, and that `SIGNWELL_CONNECTION_NAME` and `HUBSPOT_CONNECTION_NAME` match the names under **AgentKit → Connections** exactly.

</details>

<details>
<summary>HubSpot: <code>failed_to_exchange_token</code>, <code>invalid_client</code>, "missing or invalid client secret"</summary>

The HubSpot connection has credentials HubSpot rejects. Re-copy the Client ID and Secret from your HubSpot app's **Auth → Auth settings** with no stray spaces, and save. Then run `pnpm connect alice` for a fresh link.

</details>

<details>
<summary>Send fails: "missing a recipient for the Document Sender placeholder" or the <code>client</code> placeholder "isn't present in the template"</summary>

The Template doesn't match what the agent sends. It must have exactly one placeholder named `Client`, with every field assigned to it. Follow [Create the SignWell Template](#2-create-the-signwell-template). The Template ID stays the same after you edit it.

</details>

<details>
<summary>HubSpot: <code>MISSING_SCOPES</code> or "hasn't been granted all required scopes"</summary>

Looking up Deals works, but writing a note needs a scope the connection doesn't have. Notes are the last step of each flow, so the Agreement still goes out. Add the scope named in the error to your HubSpot app (**Auth → Auth settings → Scopes**) and to the Scalekit connection's **Permissions**. The two lists must match exactly, or authorizing fails with `invalid_scope`. Then run `pnpm connect <sender>` again, because an existing authorization keeps its old scopes. If the connection isn't using your own HubSpot app, set one up as in [step 1](#1-create-the-scalekit-connections), because only an app you own lets you choose the scopes.

</details>

<details>
<summary><code>pnpm connect</code> prints a link that doesn't work</summary>

Links expire after a few minutes. Run `pnpm connect alice` again.

</details>

<details>
<summary>The signing email didn't arrive</summary>

Test mode emails can land in spam. The Agreement is still in your SignWell account, and `pnpm check` and the app header show the connections are fine.

</details>

<details>
<summary><code>pnpm check</code> passes but the Deal isn't yours</summary>

The check only proves the call works. Open HubSpot and confirm the connected account is the one with your test Deal. Authorize again with the right account if not.

</details>

## Learn more

- [Scalekit overview](https://docs.scalekit.com/agentkit/overview/)
- [SignWell connector](https://docs.scalekit.com/agentkit/connectors/signwell/)
- [HubSpot connector](https://docs.scalekit.com/agentkit/connectors/hubspot/)
- [SignWell API reference](https://developers.signwell.com/reference)
- [SignWell: creating a Template](https://help.signwell.com/article/246-creating-using-and-deleting-a-template)
- [AI SDK tool approvals](https://ai-sdk.dev/docs/agents/tool-approvals)
- [AI Elements](https://ui.shadcn.com/docs/ai-elements)
