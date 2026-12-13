# DDM setup guide

This guide adapts WACRM for Dream Deal Makers (DDM). It is an implementation plan for a private DDM CRM deployment; it does not contain credentials, customer data, or live WhatsApp messages.

## What this setup is for

Use WACRM as a shared team inbox for inbound property enquiries, with conversation ownership, service and area tags, follow-up stages, and an AI assistant that can help prepare replies and summarize CRM activity.

WACRM connects to the official WhatsApp Business Platform (Cloud API). It does not connect to an ordinary personal WhatsApp inbox or read unrelated chats. The assistant can only read conversations that reach this WACRM account through the connected business number and that the API key is allowed to access.

DDM has an existing official WhatsApp Business number selected for this rollout. Keep the exact number out of this public repository; enter it only in Meta's private onboarding flow and the protected WACRM settings. WACRM's current [WhatsApp setup guide](https://wacrm.tech/docs/whatsapp-setup) requires a number that is not already in use in the regular WhatsApp or WhatsApp Business mobile app. Meta also documents a Business App coexistence option, but WACRM's guide does not document support for that onboarding path. If DDM's number is currently active in the WhatsApp Business app, confirm compatibility with WACRM and complete an end-to-end pilot before any migration or cutover. Do not risk interrupting DDM's customer messaging.

## DDM workflow to configure

### Services

Start with tags or custom fields for:

- Rentals
- Resale
- Primary sales
- Property management
- Documentation
- Home loans
- Interiors and home services

Add service categories only when a team will own the enquiries and follow them through the CRM.

### Areas

Use a consistent area or society field. Initial DDM coverage can include Varthur, Panathur, Whitefield, Hoodi, Bellandur, Kadubeesanahalli, Marathahalli, HSR, Mahadevapura, and Sarjapur. Keep the list editable as coverage changes.

### Contact and conversation fields

Configure fields that help the team respond and follow up:

- Enquiry type: owner, tenant, buyer, or seller
- Service and area/society
- Requirement or property reference
- Budget or expected rent range, when relevant
- Target move-in or transaction date
- Assigned team member
- Next action and follow-up date
- Visit date and outcome, when a visit is arranged

Collect only what the team needs. Keep identity and financial documents in the approved secure storage process, not in public notes or AI prompts.

### Suggested pipeline

Use stages such as **New enquiry → Requirement captured → Visit planned → Visit completed → Negotiation → Token/booking → Closed won / Closed lost**. Adapt the stages to the selected WACRM pipeline features and keep separate pipelines where rental and resale handoffs need different steps.

Assign every active conversation to an owner and set a next action date. Use tags for service and area; use the pipeline for progress. Avoid using WhatsApp broadcasts as a substitute for individual follow-up.

## Team access and routing

Create the account under a DDM-controlled owner login. Give admin access only to people who manage CRM configuration. Add agents individually with the least access needed, and test the workflow with a small pilot team before inviting the full team.

Route enquiries by service and area, then assign each conversation to a named team member inside WACRM. Review access when team responsibilities change. Do not share a single API key among team members.

## AI assistant defaults

WACRM includes an AI reply assistant and can connect to an AI provider using a key configured in the CRM. Add only approved DDM FAQs, service descriptions, process guidance, and response templates to its knowledge base.

Use these operating rules for DDM:

- Reply in the customer's language when practical; keep the tone clear and professional.
- Do not invent availability, prices, legal terms, loan approvals, or property details. If CRM records do not confirm something, ask the assigned agent to verify.
- Draft replies for human review during the pilot. Do not enable automatic replies until DDM has reviewed the content, limits, and handoff behavior.
- Escalate disputes, cancellations, payment issues, legal/documentation questions, and commitments to a DDM employee.
- Do not send bulk messages or broadcasts without an approved recipient list, Meta-approved template, and human confirmation.

AI usage is billed by the selected provider. Keep its credentials in the CRM's protected settings or a secrets manager, never in this repository.

## Claude / MCP connection

WACRM's MCP server can let Claude read CRM contacts, conversations, and messages. It is read-only by default. For the first connection:

1. Deploy and secure the DDM WACRM instance.
2. In WACRM, create an API key with only the required read scopes, such as `contacts:read`, `conversations:read`, and `messages:read`.
3. Add the MCP server to the chosen Claude client using the WACRM instance URL and API key as environment variables. Follow [WACRM's MCP guide](./mcp.md) and [MCP server README](../mcp-server/README.md).
4. Test queries against a small set of pilot conversations and check that the results match the CRM.
5. Keep `WACRM_ENABLE_WRITES` and `WACRM_ENABLE_BROADCASTS` unset. Enable writes only after DDM has approved a separate policy and API key.

The MCP server exposes read tools but does not itself send a daily report. A scheduled end-of-day briefing needs a separate approved scheduler or automation that queries the CRM, summarizes new messages and open follow-ups, and delivers the report to the intended DDM recipients. Start with read-only access and human review.

## Deployment prerequisites

Choose these before production setup:

- A dedicated Supabase project for DDM (database, authentication, and storage)
- A hosting provider and DDM-controlled HTTPS domain
- A Meta Business portfolio and WhatsApp Business Account with an eligible business number
- Meta app credentials and webhook configuration for WACRM
- An AI provider and usage budget, if the reply assistant or knowledge base will be used
- A named DDM owner for access, incident handling, and offboarding

Use the upstream setup documentation for [Supabase](https://wacrm.tech/docs/supabase-setup), [WhatsApp](https://wacrm.tech/docs/whatsapp-setup), [environment variables](https://wacrm.tech/docs/environment-variables), and [deployment](https://wacrm.tech/docs/deployment-hostinger). WACRM requires Node.js 22.12 or later. The repository also includes [Docker instructions](./docker.md).

Keep all production values in the hosting provider's environment settings or a secrets manager. Never commit `.env.local`, Supabase service-role keys, Meta tokens, webhook secrets, AI keys, customer exports, or conversation logs.

## Rollout checklist

1. Complete hosting, domain, Supabase, and Meta setup in a non-production pilot.
2. Confirm webhook receipt and test one inbound and one agent reply with an approved number.
3. Configure service/area fields, pipelines, access roles, and response ownership.
4. Add approved FAQs and test AI drafts on real-world examples with personal details removed.
5. Connect Claude with a read-only MCP key and validate message summaries.
6. Pilot with one DDM team; review assignment gaps, missed follow-ups, and AI errors.
7. Expand access only after the pilot owner signs off. Plan any existing-number cutover separately.
