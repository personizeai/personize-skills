---
name: personize
description: "Complete Personize platform reference -- memory, governance, analytics, notifications, organizations, MCP servers, destinations, schedules, CRM passthrough (HubSpot/Salesforce), and more. Use this skill for ANY Personize-related task: storing/retrieving knowledge, managing guidelines, monitoring usage, sending notifications, configuring the platform, building AI agent pipelines, scheduling recurring prompts or notifications (cron/rate/one-time), or calling HubSpot/Salesforce REST APIs directly via the org's managed connection. Also triggers when users want to automate a recurring prompt (e.g. 'every morning, score this lead'), set a one-time reminder, manage HubSpot or Salesforce data (contacts, deals, tasks, notes, SOQL) without managing OAuth credentials, or list/edit/cancel existing schedules via the SDK, REST API, or schedule_* / hubspot.* / salesforce.* MCP tools."
license: Apache-2.0
compatibility: "Requires @personize/sdk and a Personize API key (sk_live_...)"
metadata: {"author": "personize-ai", "version": "1.0", "homepage": "https://personize.ai"}
---

# Personize -- Complete Platform Reference

> **This is the only skill you need for Personize.** It covers every API endpoint, SDK method, and MCP tool. Specialized reference docs exist for deep dives but this skill is self-sufficient for 95% of tasks.

## Quick Start

```typescript
import { Personize } from '@personize/sdk';
const client = new Personize({ secretKey: process.env.PERSONIZE_SECRET_KEY! });
const me = await client.me(); // verify auth + see org info
```

## What Can You Do?

| # | Category | What | Jump To |
|---|----------|------|---------|
| 1 | **Set Up & Configure** | Organizations, Members, Entity Types, Collections, MCPs, Destinations, API Keys | [Section 1](#1-set-up--configure) |
| 2 | **Store & Retrieve Knowledge** | Memorize, Recall, Smart Recall, Search, Digest, Similar, Segment, Batch, Keys | [Section 2](#2-store--retrieve-knowledge) |
| 3 | **Govern & Guide** | Guidelines CRUD, Smart Context, Smart Update, Attachments | [Section 3](#3-govern--guide) |
| 4 | **Monitor & React** | Analytics, Notifications | [Section 4](#4-monitor--react) |
| 5 | **Build & Automate** | Agent Runs, Prompts, Multi-Step Instructions, RAG, Evaluation | [Section 5](#5-build--automate) |

---

## 1. Set Up & Configure

> **Personize Private:** use the granular names instead: `collection_list`, `collection_create`, `collection_update`, `collection_delete`, `collection_delete_property`, `context_manage_list` / `context_manage_read` / `context_manage_history`.

> **Which MCP tools you see depends on the connection profile.** `collection` needs `?profile=agent` or `?profile=admin`; the organization, member, entity type, MCP server and destination tools need `?profile=admin`. See [MCP Tool Reference](#mcp-tool-reference).

| What | SDK Method | MCP Tool | Cost |
|------|-----------|----------|------|
| Get org info | `client.organizations.get()` | `organization_get` | Free |
| Create org | `client.organizations.create({ name })` | `organization_create` | Free |
| Update org | `client.organizations.update({ name })` | `organization_update` | Free |
| List members | `client.members.list()` | `members_list` | Free |
| Invite members | `client.members.invite({ emails })` | `members_invite` | Free |
| Remove member | `client.members.remove(userId)` | `members_remove` | Free |
| Update role | `client.members.updateRole(userId, { role })` | `members_update_role` | Free |
| List invitations | `client.members.listInvitations()` | -- | Free |
| Get entity type | `client.entityTypes.get(id)` | `entity_type_get` | Free |
| Update entity type | `client.entityTypes.update(id, opts)` | `entity_type_update` | Free |
| Archive entity type | `client.entityTypes.archive(id)` | `entity_type_archive` | Free |
| List collections | `client.collections.list()` | `collection({op:'list', ...})` | Free |
| Create collection | `client.collections.create(opts)` | `collection({op:'create', ...})` | Free |
| Update collection | `client.collections.update(id, opts)` | `collection({op:'update', ...})` | Free |
| Delete collection | `client.collections.delete(id)` | `collection({op:'delete', ...})` | Free |
| Collection history | `client.collections.history(id)` | `collection({op:'history', ...})` | Free |
| Test MCP server | `client.mcps.test(opts)` | `mcp_test` | Free |
| Create MCP server | `client.mcps.create(opts)` | `mcp_create` | Free |
| List MCP servers | `client.mcps.list()` | `mcp_list` | Free |
| Get MCP server | `client.mcps.get(id)` | -- | Free |
| Update MCP server | `client.mcps.update(id, opts)` | `mcp_update` | Free |
| Delete MCP server | `client.mcps.delete(id)` | `mcp_delete` | Free |
| Refresh MCP tools | `client.mcps.refreshTools(id)` | -- | Free |
| Update MCP tools | `client.mcps.updateTools(id, opts)` | -- | Free |
| Create destination | `client.destinations.create(opts)` | `destination_create` | Free |
| List destinations | `client.destinations.list()` | `destination_list` | Free |
| Get destination | `client.destinations.get(id)` | `destination_get` | Free |
| Update destination | `client.destinations.update(id, opts)` | `destination_update` | Free |
| Delete destination | `client.destinations.delete(id)` | `destination_delete` | Free |
| Test destination | `client.destinations.test(id)` | `destination_test` | Free |
| Get delivery logs | `client.destinations.getLogs(id)` | -- | Free |

### Workflow: Set Up a New Organization

```typescript
// 1. Create org (returns admin API key -- store securely!)
const { organization, apiKey } = await client.organizations.create({ name: 'Acme Corp' });

// 2. Invite team members
await client.members.invite({ emails: ['alice@acme.com', 'bob@acme.com'] });

// 3. Connect an MCP server
const test = await client.mcps.test({
    serverUrl: 'https://mcp.acme.com/sse',
    transportType: 'sse', authType: 'bearer', apiKey: 'sk-...',
});
if (test.data.connected) {
    await client.mcps.create({
        name: 'Internal Tools',
        serverUrl: 'https://mcp.acme.com/sse',
        transportType: 'sse', authType: 'bearer', apiKey: 'sk-...',
    });
}

// 4. Set up webhook for events
const dest = await client.destinations.create({
    name: 'Event Webhook', type: 'webhook',
    config: { url: 'https://api.acme.com/events', secret: 'my-signing-secret' },
    events: ['prompt.completed', 'memorization.completed'],
});
await client.destinations.test(dest.data.id);
```

---

## 2. Store & Retrieve Knowledge

| What | SDK Method | MCP Tool | Cost |
|------|-----------|----------|------|
| Memorize (AI extraction) | `client.memory.memorize(opts)` | `memory_save` | Tiered |
| Smart Recall (semantic) | `client.memory.smartRecall(opts)` | `retrieve_unified` | Tiered |
| Recall (direct lookup) | `client.memory.recall(opts)` | `memory_get_properties` (property values only) | Free |
| Search / filter records | `client.memory.search(opts)` | `memory_search` | Free |
| Smart Digest (compiled) | `client.memory.smartDigest(opts)` | `retrieve_unified` with a `record` (`mode: 'brief'` adds a written answer) | Tiered |
| Batch memorize | `client.memory.memorizeBatch(opts)` | `memory_save` with `items[]` for a small batch; use the SDK for large imports | Tiered |
| Update property | `client.memory.update(opts)` | `memory_update_property` | Free |
| Bulk update | `client.memory.bulkUpdate(opts)` | -- | Free |
| Get properties | `client.memory.properties(opts)` | `memory_get_properties` | Free |
| Property history | `client.memory.propertyHistory(opts)` | -- | Free |
| Query properties (LLM) | `client.memory.queryProperties(opts)` | -- | Tiered |
| Filter by property | `client.memory.filterByProperty(opts)` | `memory_filter_by_property` | Free |
| Find similar records | `client.memory.similar(opts)` | `memory_find_similar` | Tiered |
| Segment records | `client.memory.segment(opts)` | `memory_segment` | Tiered |
| Delete memories | `client.memory.delete(opts)` | -- | Free |
| Delete record | `client.memory.deleteRecord(opts)` | -- | Free |
| Cancel deletion | `client.memory.cancelDeletion(opts)` | -- | Free |
| Update keys | `client.memory.updateKeys(opts)` | `update_keys` | Free |
| Update keys batch | `client.memory.updateKeysBatch(opts)` | `update_keys_batch` | Free |
| List keys | `client.memory.listKeys(opts)` | `list_keys` | Free |
| Delete keys | `client.memory.deleteKeys(opts)` | `delete_keys` | Free |

### Memorize Intelligence Tiers

| Tier | Use Case | Default |
|------|----------|---------|
| `basic` | High-volume, cost-sensitive | |
| `pro` | Balanced quality and cost | Yes |
| `pro_fast` | Fast LLMs, lower latency | |
| `ultra` | Maximum extraction quality | |

### Workflow: Store Knowledge About a Contact

```typescript
await client.memory.memorize({
    content: 'Meeting notes: Alice is the CTO of Acme, interested in enterprise plan...',
    email: 'alice@acme.com',
    enhanced: true,
    tags: ['call-notes', 'sales'],
    tier: 'pro',
});
```

### Workflow: Recall Everything About a Record

```typescript
// Option A: Compiled digest (properties + memories as markdown)
const digest = await client.memory.smartDigest({
    email: 'alice@acme.com',
    type: 'Contact',
    token_budget: 2000,
    include_properties: true,
    include_memories: true,
});
console.log(digest.data.compiledContext);

// Option B: Semantic search for specific facts
const results = await client.memory.smartRecall({
    query: 'what pain points did this contact mention?',
    email: 'alice@acme.com',
    mode: 'fast',       // 'fast' = no reflection, 'deep' = full reflection
    include_property_values: true,
});

// Option C: Filtered export
const exported = await client.memory.search({
    type: 'Contact',
    returnRecords: true,
    groups: [{
        conditions: [
            { property: 'plan_tier', operator: 'EQ', value: 'enterprise' },
        ],
    }],
});
```

### Workflow: Batch Sync from CRM

```typescript
await client.memory.memorizeBatch({
    source: 'Hubspot',
    mapping: {
        entityType: 'contact',
        email: 'email',
        runName: 'hubspot-contact-sync',
        properties: {
            full_name:  { sourceField: 'firstname', collectionId: 'col_xxx', collectionName: 'Contacts', extractMemories: false },
            job_title:  { sourceField: 'jobtitle',  collectionId: 'col_xxx', collectionName: 'Contacts', extractMemories: false },
            last_notes: { sourceField: 'notes',     collectionId: 'col_xxx', collectionName: 'Contacts', extractMemories: true },
        },
    },
    rows: crmContacts,
    tier: 'pro',
});
// memorizeBatch() is async -- records land in ~1-2 minutes (EventBridge -> Lambda).
```

### Context Assembly Pattern

```typescript
// Combine all three layers before generating content
const [guidelines, digest, recall] = await Promise.all([
    client.ai.smartGuidelines({ message: 'cold email outreach rules', mode: 'fast' }),
    client.memory.smartDigest({ email: 'sarah@acme.com', type: 'Contact', token_budget: 1500 }),
    client.memory.smartRecall({ query: 'recent interactions and preferences', email: 'sarah@acme.com', mode: 'fast' }),
]);
// Use all three as context for your generation prompt
```

---

## 3. Govern & Guide

| What | SDK Method | MCP Tool | Cost |
|------|-----------|----------|------|
| List guidelines | `client.guidelines.list()` | `context_manage({op:'list', ...})` | Free |
| Read structure | `client.guidelines.getStructure(id)` | `context_manage({op:'read', guidelineId})` | Free |
| Read section | `client.guidelines.getSection(id, { header })` | `context_manage({op:'read', guidelineId, header})` | Free |
| Create guideline | `client.guidelines.create(opts)` | `context_manage({op:'create', name, value, ...})` | Free |
| Update guideline | `client.guidelines.update(id, opts)` | `context_manage({op:'update', guidelineId, historyNote, ...})` | Free |
| Delete guideline | `client.guidelines.delete(id)` | `context_manage({op:'delete', guidelineId})` | Free |
| Guideline history | `client.guidelines.history(id)` | `context_manage({op:'history', guidelineId})` | Free |
| Smart Guidelines | `client.ai.smartGuidelines(opts)` | `context_retrieve` | 0.1-0.5 cr |
| **Retrieve (new canonical)** | **`client.context.retrieve(opts)`** | **`context_retrieve`** | **0.1-0.5 cr** |
| Smart Update | `client.context.save(opts)` | `context_save` | Tiered |
| List attachments | `client.guidelines.listAttachments(id)` | `context_attachment_list` | Free |
| Read attachment | `client.guidelines.getAttachmentContent(id, attachId)` | `context_attachment_read` | Free |
| Upload attachment | `client.guidelines.uploadAttachment(id, opts)` | `context_attachment_upload` | Free |
| Delete attachment | `client.guidelines.deleteAttachment(id, attachId)` | `context_attachment_delete` | Free |

> **On a default MCP connection**, `context_retrieve` is the tool for guidelines. `context_manage`, `context_save` and `context_attachment_*` need `?profile=workflow_pro`, `?profile=agent` or `?profile=admin`.

### Smart Guidelines Modes

| Mode | How | Latency | Cost | When |
|------|-----|---------|------|------|
| `fast` | Embedding-only routing | ~200ms | 0.1 cr | Real-time agents, loops, high-volume |
| `deep` | LLM selects + composes | ~3s | 0.5 cr | First call, complex queries |

### `context.retrieve` — Match Modes

`client.context.retrieve()` / `context_retrieve` (MCP) / `POST /api/v1/context/retrieve` supports a `match` parameter:

| `match` | Behavior | When |
|---------|----------|------|
| `balanced` (default) | Standard scoring, flat result list | Most cases |
| `strict` | Abstains if confidence is low; `alwaysOn` docs always included | Auto-injecting guidelines into system prompts |
| `broad` | Hierarchical results (doc → sections), high recall, respects `topK` | Research, surfacing related content |

```typescript
// Strict — safe for auto-injection (returns [] if nothing confident enough)
await client.context.retrieve({ message: 'cold email tone', match: 'strict' });

// Broad — hierarchical, high recall, limit to 30 sections
await client.context.retrieve({ message: 'email standards', match: 'broad', topK: 30 });

// autoInferFilters — LLM classifies the query and injects types/tags automatically (~5s extra)
await client.context.retrieve({ message: 'anything relevant to our onboarding', autoInferFilters: true });

// Tag filtering with tagMode
await client.context.retrieve({ message: 'outreach email', tags: ['voice:outreach', 'playbook:sales'], tagMode: 'all' });
```

### Update Modes

| Mode | When |
|------|------|
| `section` | Modify one section |
| `appendToSection` | Add content to existing section |
| `append` | Add new section at end |
| `replace` | Full rewrite |

### Workflow: Create and Verify a Guideline

```typescript
// 1. Check for overlap
const existing = await client.guidelines.list();
// existing.data.actions -> array of guidelines

// 2. Create with proper structure
await client.guidelines.create({
    name: 'sales-playbook',
    value: '# Sales Playbook\n\n## Cold Outreach\n...\n\n## Follow-Up Cadence\n...',
    tags: ['sales', 'outbound'],
    description: 'Rules and templates for outbound sales sequences',
});

// 3. Verify agents can see it
const check = await client.ai.smartGuidelines({ message: 'cold outreach rules' });
console.log(check.data.compiledContext ? 'Visible' : 'Not visible yet');
```

---

## 4. Monitor & React

### Analytics

| What | SDK Method | MCP Tool | Cost |
|------|-----------|----------|------|
| Org overview | `client.analytics.overview()` | `analytics_overview` | Free |
| Memory metrics | `client.analytics.memory(opts)` | `analytics_memory` | Free |
| Memory history | `client.analytics.memoryHistory(opts)` | -- | Free |
| Credit balance | `client.analytics.credits()` | `analytics_credits` | Free |
| Operations log | `client.analytics.operations(opts)` | `analytics_operations` | Free |

Window options for `memory()` and `operations()`: `'1h'`, `'24h'`, `'7d'` (default), `'30d'`.

### Notifications

| What | SDK Method | MCP Tool | Cost |
|------|-----------|----------|------|
| Send to users | `client.notifications.send(opts)` | `notification_send` | Free |
| Broadcast to role | `client.notifications.broadcast(opts)` | `notification_broadcast` | Free |
| List my notifications | `client.notifications.list()` | `notification_list` | Free |
| Unread count | `client.notifications.unreadCount()` | `notification_unread_count` | Free |
| Mark read | `client.notifications.markRead(id)` | -- | Free |
| Dismiss | `client.notifications.dismiss(id)` | -- | Free |
| Execute action | `client.notifications.executeAction(id, actionId)` | -- | Free |

### Workflow: Monitor Platform Health

```typescript
const credits = await client.analytics.credits();
const memory = await client.analytics.memory({ window: '7d' });
const overview = await client.analytics.overview();
console.log(`Credits: ${credits.data.balance}/${credits.data.included}`);
console.log(`Memorize success rate: ${memory.data.memorize.successRate}`);
console.log(`Active MCPs: ${overview.data.activeMcps}`);
```

### Workflow: AI Agent Sends Approval to Human

```typescript
const members = await client.members.list();
const userId = members.data.members[0].userId;

await client.notifications.send({
    recipients: [userId],
    title: 'Batch ready for review',
    body: '42 leads enriched overnight',
    priority: 'urgent',
    actions: [
        { type: 'callback', label: 'Approve', callbackUrl: 'https://agent.acme.com/approve', callbackPayload: { batchId: '42' } },
        { type: 'link', label: 'View Leads', url: '/records?filter=new' },
        { type: 'dismiss', label: 'Skip' },
    ],
});
```

---

## 5. Build & Automate

| What | SDK Method | MCP Tool | Cost |
|------|-----------|----------|------|
| Agent run (multi-step, tools, durable) | `client.agent.run(body)` | `agent_run` | Own model key (BYOK) |
| Read / wait for an agent run | `client.agent.get(runId)`, `client.agent.waitFor(runId)` | `agent_run_get` | Free |
| AI prompt | `client.ai.prompt(opts)` | -- | Tiered |
| AI prompt (streaming) | `client.ai.promptStream(opts)` | -- | Tiered |
| Multi-step prompt (agent-style run) | `client.ai.prompt({ instructions: [...] })` | -- | Tiered |
| RAG ingest | `client.rag.ingest(opts)` | -- | Tiered |
| RAG search | `client.rag.searchProject(opts)` | -- | Tiered |
| RAG list projects | `client.rag.listProjects()` | -- | Free |
| RAG delete docs | `client.rag.deleteDocuments(opts)` | -- | Free |
| RAG delete project | `client.rag.deleteProject(opts)` | -- | Free |
| Evaluate memorization | `client.evaluate.memorizationAccuracy(opts)` | -- | Tiered |
| Schedule recurring/one-time task | `client.schedules.create(opts)` | `schedule_create` | Free (fires cost ~5cr each) |
| List schedules | `client.schedules.list({recordId?})` | `schedule_list` | Free |
| Get schedule | `client.schedules.get(id)` | `schedule_get` | Free |
| Update / pause schedule | `client.schedules.update(id, patch)` | `schedule_update` | Free |
| Delete schedule | `client.schedules.delete(id)` | `schedule_delete` | Free |
| List schedule executions | `client.schedules.executions(id)` | `schedule_executions` | Free |

> `client.responses.create()`, `client.chat.completions.create()` and their routes (`/api/v1.1/responses`, `/api/v1/chat/completions`) were removed. Use `client.ai.prompt()` for plain generation and `client.agent.run()` (`POST /api/v1.1/agent/runs`) for multi-step or tool-using work.

### Generation Tiers (Prompt)

| Tier | Best For |
|------|----------|
| `basic` | High-volume, cost-sensitive (default) |
| `pro` | Balanced quality and cost |
| `ultra` | Maximum quality, complex reasoning |

### BYOK (Bring Your Own Key)

Supported providers: `openai`, `anthropic`, `google`, `deepseek`, `xai`, `openrouter`, **`bedrock`**.

```typescript
// Standard BYOK — your own API key (model + provider are required with a key)
const result = await client.ai.prompt({
    prompt: 'Analyze this sales pipeline...',
    model: 'claude-sonnet-4-20250514',
    provider: 'anthropic',
    openrouterApiKey: process.env.ANTHROPIC_API_KEY, // OpenRouter or direct provider key
});

// Bedrock IAM — no API key needed when Bedrock is enabled in the deployment
const result = await client.ai.prompt({
    prompt: 'Analyze this sales pipeline...',
    model: 'anthropic.claude-sonnet-4-20250514-v1:0',
    provider: 'bedrock', // no key — uses the deployment's IAM role
});
```

Agent runs use the model key saved on the org (Settings → AI Providers) instead of a key in the request. Without one they answer 403 `byok_required`.

**Bedrock notes:** `provider: 'bedrock'` requires Bedrock to be enabled in your Personize deployment (`BEDROCK_ENABLED`). On BYOC deployments this is configured via Terraform. The API returns HTTP 400 `bedrock_not_enabled` if Bedrock is not available in the deployment.

### Workflow: Multi-Step Work with an Agent Run

An agent run is durable: it runs on the server, can take minutes, and you read the result by `runId`. Managed cloud only (Personize Private does not serve it).

```typescript
const started = await client.agent.run({
    instructions: 'You are a B2B researcher. Use the brand voice guideline.',
    input: 'Research Acme Corp (industry, recent news), then draft a personalized outreach email.',
    personize: {
        record: { email: 'jane@acme.com' },
        context: { recordOverview: true, governance: { auto: true } },
        memoryTools: 'read',          // off | read | read_write
        webSearch: true,
        outputs: [
            { name: 'subject', type: 'string', required: true },
            { name: 'body', type: 'string', required: true },
        ],
        save: { properties: false, summary: false },
        idempotencyKey: 'acme-outreach-2026-11',
    },
});
const run = await client.agent.waitFor(started.runId); // polls every 2 s, up to 10 min
console.log(run.status, run.outcome, run.properties); // properties holds the named outputs
```

- `model` (`provider/model`) is optional; the default is the org's own-key generate model. With no default: 400 `model_required`.
- Your own tools: pass up to 5 remote MCP servers in `tools: [{ type: 'mcp', server_label, server_url, headers }]` (https only). There is no client-executed function tool; for that, call `client.ai.prompt()` in your own loop.
- Many records at once: sweeps (`/api/v1.1/agent/sweeps`, MCP `sweep_preview` / `sweep_launch`).
- Full request, statuses and errors: `POST /api/v1.1/agent/runs` in the API reference.

### Workflow: Schedule a Recurring Prompt

Schedules run any `/api/v1/prompt` body on a cron, rate, or one-time trigger. Results flow out via wired destinations on `prompt.completed` — schedules don't return results synchronously.

> **API path:** `/api/v1/schedules` (v1 only — v1.1 does not yet expose schedules). Tested against `@personize/sdk@0.12.0` and `@personize/cli@0.5.0`. The `/api/v1/*` sunset (2026-07-15) does not apply to schedules.

```typescript
await client.schedules.create({
    name: `weekly-checkin-${recordId}`,        // kebab-case, unique per org
    taskType: 'run_prompt',
    taskPayload: {
        prompt: 'Draft a friendly check-in email based on the latest activity.',
        memorize: { recordId, type: 'Contact' },
        governedMemory: true,
        outputs: [{ name: 'subject' }, { name: 'body', required: true }],
        tier: 'pro',
    },
    recurring: true,
    pattern: 'cron(0 8 ? * TUE *)',            // or 'rate(1 day)'
    timezone: 'UTC',
});
```

Use `taskType: 'send_notification'` for in-app/email reminders (no LLM call). One-time fires set `runAt` instead of `pattern`. Filter `schedules.list({ recordId })` to find what's running for a contact.

Common server errors: `SCHEDULE_CAP_EXCEEDED` (plan limit), `INSUFFICIENT_CREDITS` (can't fund 7 days of fires), `DUPLICATE_NAME` (names unique per-org).

→ Full reference: `reference/schedules.md` (recurrence patterns, filters, recipes, gotchas).

---

## CRM Direct Access (HubSpot & Salesforce)

Call HubSpot and Salesforce REST APIs directly via the org's Personize-managed OAuth connection — your scripts never see provider tokens. One Personize key, both CRMs.

> **API path:** `/api/v1/crm/{provider}/passthrough` (v1 only — v1.1 does not yet expose CRM). Tested against `@personize/sdk@0.12.0` and `@personize/cli@0.5.0`. The `/api/v1/*` sunset (2026-07-15) does not apply to CRM passthrough.

| What | SDK Method | Provider |
|------|-----------|----------|
| List/search/get contacts | `client.hubspot.contacts.list/get/searchByEmail/create/update()` | HubSpot |
| List deals | `client.hubspot.deals.list()` | HubSpot |
| Create task / note | `client.hubspot.tasks.create()`, `client.hubspot.notes.create()` | HubSpot |
| Raw HubSpot REST call | `client.hubspot.request({ method, path, body })` | HubSpot |
| SOQL query (auto-paginated) | `client.salesforce.queryAll<T>(soql)` | Salesforce |
| SObject CRUD | `client.salesforce.sobject('Lead').create/get/update/upsert()` | Salesforce |
| Raw Salesforce REST call | `client.salesforce.request({ method, path, body })` | Salesforce |

```typescript
// Sync recent HubSpot contacts → Personize memory
const contacts = (await client.hubspot.contacts.list({ limit: 100 })).body.results;
await client.memory.memorizeBatch({
    records: contacts.map(c => ({
        email: c.properties.email,
        data: { text: `${c.properties.firstname} ${c.properties.lastname} at ${c.properties.company}` },
    })),
});

// SOQL example
for await (const acct of client.salesforce.queryAll<{ Id: string; Name: string }>(
    'SELECT Id, Name FROM Account WHERE Industry = \'Technology\''
)) {
    console.log(acct.Name);
}
```

**Setup:** Connect HubSpot/Salesforce once at **personize.ai → Integrations → Connect**. After that, the SDK key (`sk_live_...`) is all you need — Personize resolves and refreshes OAuth tokens server-side.

**Path allowlist (SSRF protection):**
- HubSpot: `/crm/`, `/marketing/`, `/cms/`, `/automation/`, `/files/`, `/communication-preferences/`, `/properties/`, `/owners/`, `/oauth/`
- Salesforce: `/services/data/`, `/services/apexrest/`

**Response shape:** Every call returns `{ status, headers, body, meta: { provider, durationMs, rateLimit? } }`. Personize always returns HTTP 200 when the upstream call completes — inspect `result.status` (typed wrappers) or `result.body.status` for the provider's outcome.

**Common error codes:** `connection_not_found` (connect in dashboard), `connection_disconnected` (reconnect), `invalid_path` (use allowlisted path), `rate_limited` (back off, check `Retry-After`).

→ Full reference (typed wrappers, CLI, delta sync, all error codes): `reference/crm-passthrough.md`.

---

## MCP Tool Reference

How the main MCP tools map to SDK methods. The tools you see depend on the connection profile, set with `?profile=` on the MCP URL:

| Profile | What it adds |
|---------|--------------|
| default (`workflow`) | `memory_save`, `memory_upsert`, `retrieve_unified`, `memory_search`, `memory_get_properties`, `memory_update_property`, `memory_update_properties`, `context_retrieve`, `personize_md`, `personize_cookbook`, agent runs and sweeps |
| `workflow_pro` | `context_manage`, `context_save`, `context_attachment_*`, `memory_find_similar`, `memory_segment`, `update_keys`, `data_export` |
| `agent` | `collection`, `delete_resource` (permanent delete), `list_keys`, `delete_keys`, `update_keys_batch`, `memory_filter_by_property` |
| `admin` | Organization, member, entity type, MCP server, destination, notification, schedule and analytics tools |

Each profile includes the ones above it. If a tool is missing, check the profile before anything else. Some connections list `memory_retrieve` instead of `retrieve_unified`; it takes the same `mode`, `record` and `message`.

| MCP Tool | SDK Method | Category |
|----------|-----------|----------|
| `memory_save` | `client.memory.memorize()`; `items[]` for a small `memorizeBatch()` | Memory |
| `retrieve_unified` | `client.memory.smartRecall()` / `client.memory.smartDigest()` | Memory |
| `memory_get_properties` | `client.memory.properties()` | Memory |
| `memory_update_property` | `client.memory.update()` | Memory |
| `memory_search` | `client.memory.search()` | Memory |
| `memory_filter_by_property` | `client.memory.filterByProperty()` | Memory |
| `memory_find_similar` | `client.memory.similar()` | Memory |
| `memory_segment` | `client.memory.segment()` | Memory |
| `update_keys` | `client.memory.updateKeys()` | Memory |
| `list_keys` | `client.memory.listKeys()` | Memory |
| `update_keys_batch` | `client.memory.updateKeysBatch()` | Memory |
| `delete_keys` | `client.memory.deleteKeys()` | Memory |
| `context_retrieve` | `client.context.retrieve()` / `client.ai.smartGuidelines()` | Governance |
| `context_manage({op:'list', ...})` | `client.guidelines.list()` | Governance |
| `context_manage({op:'read', ...})` | `client.guidelines.getStructure()` / `.getSection()` | Governance |
| `context_manage({op:'create', ...})` | `client.guidelines.create()` | Governance |
| `context_manage({op:'update', ...})` | `client.guidelines.update()` | Governance |
| `context_manage({op:'delete', ...})` | `client.guidelines.delete()` | Governance |
| `context_manage({op:'history', ...})` | `client.guidelines.history()` | Governance |
| `context_save` | `client.context.save()` | Governance |
| `context_attachment_list` | `client.guidelines.listAttachments()` | Governance |
| `context_attachment_read` | `client.guidelines.getAttachmentContent()` | Governance |
| `context_attachment_upload` | `client.guidelines.uploadAttachment()` | Governance |
| `context_attachment_delete` | `client.guidelines.deleteAttachment()` | Governance |
| `organization_get` | `client.organizations.get()` | Platform |
| `organization_create` | `client.organizations.create()` | Platform |
| `organization_update` | `client.organizations.update()` | Platform |
| `members_list` | `client.members.list()` | Platform |
| `members_invite` | `client.members.invite()` | Platform |
| `members_remove` | `client.members.remove()` | Platform |
| `members_update_role` | `client.members.updateRole()` | Platform |
| `entity_type_get` | `client.entityTypes.get()` | Platform |
| `entity_type_update` | `client.entityTypes.update()` | Platform |
| `entity_type_archive` | `client.entityTypes.archive()` | Platform |
| `collection({op:'list', ...})` | `client.collections.list()` | Platform |
| `collection({op:'create', ...})` | `client.collections.create()` | Platform |
| `collection({op:'update', ...})` | `client.collections.update()` | Platform |
| `collection({op:'delete', ...})` | `client.collections.delete()` | Platform |
| `collection({op:'history', ...})` | `client.collections.history()` | Platform |
| `mcp_list` | `client.mcps.list()` | Platform |
| `mcp_test` | `client.mcps.test()` | Platform |
| `mcp_create` | `client.mcps.create()` | Platform |
| `mcp_update` | `client.mcps.update()` | Platform |
| `mcp_delete` | `client.mcps.delete()` | Platform |
| `destination_list` | `client.destinations.list()` | Platform |
| `destination_create` | `client.destinations.create()` | Platform |
| `destination_get` | `client.destinations.get()` | Platform |
| `destination_update` | `client.destinations.update()` | Platform |
| `destination_delete` | `client.destinations.delete()` | Platform |
| `destination_test` | `client.destinations.test()` | Platform |
| `analytics_overview` | `client.analytics.overview()` | Analytics |
| `analytics_memory` | `client.analytics.memory()` | Analytics |
| `analytics_credits` | `client.analytics.credits()` | Analytics |
| `analytics_operations` | `client.analytics.operations()` | Analytics |
| `notification_send` | `client.notifications.send()` | Notifications |
| `notification_broadcast` | `client.notifications.broadcast()` | Notifications |
| `notification_list` | `client.notifications.list()` | Notifications |
| `notification_unread_count` | `client.notifications.unreadCount()` | Notifications |
| `schedule_create` | `client.schedules.create()` | Scheduling |
| `schedule_list` | `client.schedules.list()` | Scheduling |
| `schedule_get` | `client.schedules.get()` | Scheduling |
| `schedule_update` | `client.schedules.update()` | Scheduling |
| `schedule_delete` | `client.schedules.delete()` | Scheduling |
| `schedule_executions` | `client.schedules.executions()` | Scheduling |
| `personize_md` | -- (call first: org overview, collections, guideline index) | System |
| `personize_cookbook` | -- (recipes and how-to guidance for a task) | System |
| `list_organizations` | -- (org switcher) | System |
| `select_organization` | -- (org switcher) | System |

---

## Key Constraints

1. **API keys are strictly scoped to one org** -- one key = one org. Multi-org setups need one key per org.
2. **Owner protection** -- the org owner cannot be removed, have their role changed, or be targeted via API.
3. **System entity types** (Contact, Company) cannot be archived or have their slug changed.
4. **SSRF protection** -- all user-provided URLs (MCP serverUrl, destination webhookUrl, notification callbackUrl) are validated. Private/internal addresses are blocked.
5. **Soft deletes** -- destinations use soft-delete (isActive=false). Memory delete has 30-day recovery. Entity type delete = archive.
6. **Notification callbacks expire** after 7 days. Rate limit: 50 notifications/org/hour.
7. **Signing secrets** for destinations are returned only on create (never again). Store securely.
8. **Analytics credits endpoint is always free** -- agents can always check their balance.
9. **`extractMemories` defaults to `false`** in batch memorize -- you MUST set it to `true` on rich text fields or no semantic memories are created.
10. **Always tag memorize calls** -- tags boost property extraction accuracy and enable filtering.
11. **Always call `mcps.test()` before `mcps.create()`** -- misconfigured MCPs fail silently during agent runs.
12. **Always call `destinations.test()` after creating** -- verify delivery before going live.
13. **Verify webhook signatures server-side** -- `X-Personize-Signature` is HMAC-SHA256 of the raw body.
14. **Responses max 20 steps** per request. Max 20 tool roundtrips. Max 200 conversation messages.
15. **BYOK requires both `model` and `provider`** -- no tier-based defaults with your own key.

---

## Diagnostics

Two modes: **VERIFY** (proactive, run after setup) and **FIX** (reactive, jump to the symptom).

### Smoke Test

```typescript
// 1. Auth
const me = await client.me();
console.log(`Auth OK: ${me.data.organization.name}`);

// 2. Memory round-trip
await client.memory.memorize({
    email: 'test@example.com',
    content: 'Test: VP Engineering at Acme Corp.',
    enhanced: true,
});
const recall = await client.memory.smartRecall({
    query: 'Who works at Acme?',
    email: 'test@example.com',
    mode: 'fast',
});
console.log(`Memory: ${recall.data.memories?.length > 0 ? 'OK' : 'indexing (wait 1-2 min)'}`);

// 3. Governance
const guidelines = await client.ai.smartGuidelines({ message: 'test' });
console.log(`Guidelines: ${guidelines.data.compiledContext ? 'OK' : 'none set up'}`);
```

MUST run the smoke test or appropriate VERIFY action after every setup — because untested setups create false confidence. MUST run diagnostic steps before suggesting fixes. SHOULD use real queries that match the actual use case, not generic test strings.

### VERIFY Actions

Run after setting up a capability to prove it works.

| Action | When to Use | Reference |
|---|---|---|
| **VERIFY-MEMORY** | After memorizing data — confirm stored and recallable | `reference/diagnostics/verify-memory.md` |
| **VERIFY-GOVERNANCE** | After setting up guidelines — confirm agents can see them | `reference/diagnostics/verify-governance.md` |
| **VERIFY-PIPELINE** | After wiring a pipeline — run one record end-to-end | `reference/diagnostics/verify-pipeline.md` |
| **VERIFY-WORKSPACE** | After setting up a shared workspace | `reference/diagnostics/verify-workspace.md` |
| **HEALTH-CHECK** | Ongoing quality, performance, and coverage check | `reference/diagnostics/health-check.md` |

### FIX Actions

Jump to the action that matches the symptom.

| Symptom | Action | Reference |
|---|---|---|
| Recall returns irrelevant / empty / noisy | **BAD-RECALL** | `reference/diagnostics/bad-recall.md` |
| Memorized data not extracted correctly | **BAD-EXTRACTION** | `reference/diagnostics/bad-extraction.md` |
| Guidelines not reaching agents | **GOVERNANCE-MISS** | `reference/diagnostics/governance-miss.md` |
| 429 errors or partial batch syncs | **RATE-LIMITS** | `reference/diagnostics/rate-limits.md` |
| Trigger.dev / n8n workflow failing | **PIPELINE-FAILURE** | `reference/diagnostics/pipeline-failure.md` |
| Workspace going stale / agents not contributing | **WORKSPACE-STALE** | `reference/diagnostics/workspace-stale.md` |

---

## Deep Dive References

For edge cases, advanced patterns, and full parameter tables, load the specialized skill:

| Topic | Specialized Skill | Reference Docs |
|-------|------------------|----------------|
| Memory deep dive | `personize-memory` | `reference/memorize.md`, `reference/recall.md`, `reference/crud-operations.md` |
| Governance deep dive | `personize-governance` | `reference/operations.md`, `reference/smart-update.md`, `reference/governance-attachments.md` |
| Solution architecture | `personize-solution-architect` | `reference/architecture.md` |
| Pipelines (code + n8n) | `personize-code` | `reference/triggers.md`, `reference/n8n-reference.md` |
| Workspaces | `personize-agent-workspace` | `reference/architecture.md` |
