# Personize Private — What It Is and What to Ask About

Self-hosted Personize: one Docker image (`ghcr.io/personizeai/personize-gateway`) plus one Postgres. No AWS, no proprietary vector store, no data leaving the customer's infrastructure.

**This file is a map, not a manual.** It gives you enough to size an opportunity, use the right words, and know what to go read. Anything version-specific (exact endpoints, flags, image tags, caps) changes per release: ask the Personize team rather than quoting from here.

## When it is the answer

Reach for Private when the customer says any of:

- "Our data cannot leave our network."
- "We are not on AWS." (Azure, GCP, DigitalOcean, on-prem, bare metal)
- "It has to run offline / air-gapped."
- "We already have a Postgres and we want to keep our data in it."
- "We need to own the model endpoint too." (pairs with a local Ollama or vLLM)

If the driver is instead *"we want the full hosted platform, in our own AWS account"*, that is BYOC, not Private. See [`deployment-mode.md`](./deployment-mode.md) for the three-way decision tree.

## Vocabulary

Terms an agent needs to recognise and search for. Each one is a real concept in the product, not a synonym for something in SaaS.

| Term | What it means |
|---|---|
| **gateway** | Another name for Personize Private. You will see it in the image name and in the settings. |
| **connected licensing** | The box validates against Personize with a `PERSONIZE_API_KEY`. A free plan is sufficient. This is the supported default. |
| **air-gapped licensing** | A signed JWT license bundle Personize issues, for customers with no outbound network. |
| **entitlements guard** | License state gates the background workers (scheduler, ingest, job runner), not just the HTTP surface. An unlicensed box refuses business routes with `403`. |
| **usage caps** | Saves, retrieves, and prompts per month, enforced by middleware and counted in the customer's own Postgres. |
| **RLS** | Postgres row-level security, the isolation mechanism for multi-principal access control. |
| **PiiGuard** | A pluggable PII egress layer applied at embeddings, document rewrite, and retrieve, with a provenance audit trail. |
| **Dreaming** | Offline memory consolidation. Runs on a stage machine with a write guard, a daily cap, and an emergency stop. |
| **kits** | Declarative schema provisioning. The main onboarding path in Private, and the same kit format as SaaS. |
| **bundled MCP** | A 13-tool MCP server built into the image, served over JSON-RPC at `POST /mcp`. Not the 60+ tool managed surface. |

## The three things architects get wrong

1. **"It is the same API."** It is not. Private serves a focused memory-layer surface: save, retrieve, search, kits, schema, prompt, schedules, and the bundled MCP. Verify any specific endpoint before you promise it.
2. **"It needs AWS."** It does not. That is BYOC. Private is one container and one Postgres, anywhere Docker runs.
3. **"Licensing is a formality."** It is enforced. An unlicensed box will not serve business routes, and license state also gates autonomous background work.

## Where to read

Setup, operations, access control, usage caps, offline install and the kit guide come with the product. **Ask the Personize team for the current Personize Private documentation.** For running CRM AI Operators on it, read `docs/PERSONIZE-PRIVATE.md` in [`crm-ai-operators`](https://github.com/personizeai/crm-ai-operators).

**When a customer commitment depends on the answer, confirm current state with the Personize team.** Private ships on its own release cadence and the feature set moves faster than any summary.
