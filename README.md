# Show a sample Dynamics 365 account list

The [Microsoft Dynamics 365 Integration](https://noca.ai/integrations/microsoft-dynamics-365/) connects Noca to Dynamics 365 records and workflows. This demo is a public page with a fictional account list. The same connection can be used from Claude or ChatGPT through the [Dynamics 365 MCP Server](https://noca.ai/mcp/dynamics-365/).

## What the demo does

The list has three fictional accounts: Harbor Analytics GmbH, Northwind Retail Inc., and Lumen Freight LLC. Each has a status. Changing a status downloads an updated record. It does not sign in to a live Dynamics 365 account.

There is no public Noca URL yet. Add it to `demo_url` when the published view link loads without a sign-in.

## Flow

```mermaid
flowchart LR
  list[Sample account list] --> change[Change a status]
  change --> file[Download updated record]
```

## Quick start

1. Read the prompt below.
2. Paste it into Noca and publish the page.
3. Change one status and download the record.
4. Create a free Noca account if you need one: [sign up](https://app.noca.ai/signup?utm_source=github&utm_medium=referral&utm_campaign=dynamics-365-demo).

## The exact prompt

```text
Create a public page that shows a sample Dynamics 365 account list. Prefill three fictional accounts: Harbor Analytics GmbH, Northwind Retail Inc., and Lumen Freight LLC, each with a status. Changing a status downloads an updated record. Do not connect a live Dynamics 365 account. No login.
```

## How it works

The prompt asks for the account list, not a live connection. Noca builds the page from the fictional records. This repository stores the prompt and the product links. It does not call the Dynamics 365 API. A real Dynamics 365 connection can replace the sample accounts after the page works. When you publish the view URL, that link becomes the live demo.

## FAQ

### Where is the live demo?

A public view URL is added here after the account page is published in Noca. Until then, the prompt in demo/prompt.md is the demo.

### Does this demo connect to a live Dynamics 365 account?

No. It uses three fictional accounts so the demo does not need a paid Dynamics 365 sandbox. Harbor Analytics GmbH, Northwind Retail Inc., and Lumen Freight LLC are not real customers.

### What should happen when a status changes?

The page should download an updated account record. A dialog with only Done is not enough for this demo.

### Can I run Dynamics 365 actions from Claude or ChatGPT?

Yes, through the Noca MCP Server Dynamics 365 tools, once a real connection exists. Do not paste a workspace URL or a Dynamics 365 token into this repo.

### Why is there no Dynamics 365 API script?

A local script would not show the Noca Dynamics 365 integration. The published page is the demo. A live account can replace the sample accounts later.

### How is this different from the Salesforce demo?

The Salesforce demo shows opportunities and stages. This demo shows Dynamics 365 accounts and statuses, using fictional data.

## Related Noca products

- [Microsoft Dynamics 365 Integration](https://noca.ai/integrations/microsoft-dynamics-365/)
- [Dynamics 365 MCP Server](https://noca.ai/mcp/dynamics-365/)
- [Integration Platform](https://noca.ai/integration-automation/)
- [Noca Flows (Prompt to Flow)](https://noca.ai/prompt-to-flow/)
- Solution: [Customer onboarding automation](https://noca.ai/solutions/customer-onboarding/)
- Customer story: [HaShomer HaChadash](https://noca.ai/customers/hashomer-hachadash/)
- Comparison: [Noca vs Zapier](https://noca.ai/compare/noca-vs-zapier/)

## About Noca

Noca is an AI business automation platform that combines apps, forms, document generation, e-signatures, workflows, AI agents and 60+ enterprise integrations (Salesforce, NetSuite, SAP, Priority, HubSpot, monday.com and more). Teams build with natural-language prompts and run their processes from ChatGPT, Claude and Grok through the Noca MCP Server.
