# Zeffy

<!-- API-EVANGELIST-PROVENANCE:BEGIN -->
> ### About this repository
>
> **This is not our API.** This repository is an independent, third-party profile of a company's
> **publicly available** API surface, maintained by [API Evangelist](https://apievangelist.com).
> API Evangelist does not operate, host, resell, or support this company's APIs, and is not
> affiliated with or endorsed by the company unless stated on the profile.
>
> **Where the information came from.** Everything here is assembled from material a member of the
> public can reach with a browser and no credentials — the company's own website, developer portal
> and documentation, the specifications it publishes for public use (OpenAPI, AsyncAPI, JSON Schema,
> `apis.json`, `llms.txt` and similar), its public repositories, and its public status, pricing and
> changelog pages. **Nothing here is obtained by breaching a system, defeating an access control, or
> using credentials of any kind.**
>
> **The rating is an independent assessment.** The Kin Score and Agent Readiness rating are
> independently calculated scores of a company's *public* API artifacts, produced by API Evangelist
> against a published rubric. They are not certifications, endorsements, security assessments, or
> audits, and they score published artifacts — not the quality, safety, or security of the software.
>
> **Corrections, re-scores, and removal are free.** No partnership, contract, or purchase is
> required, and you do not need to justify the request.
>
> - **Something wrong?** Open an issue on this repository, or email
>   [info@apievangelist.com](mailto:info@apievangelist.com).
> - **Published something new?** Ask for a re-score and we will re-run the rating.
> - **Want the listing taken down?** Say so and we will honor it. The profile is reduced to your
>   company name, a factual description, and a link to your own site, and the company is recorded as
>   **unrated** — never scored zero for having asked.
>
> **Response times.** Acknowledgement within **one business day**; removal or restriction within
> **two business days**; corrections and re-scores within **five business days**.
>
> **Not from the company, and here with a question?** You are welcome here — we would rather be the
> front line and point you the right way than have a good report go nowhere. What this repository
> can answer is narrow, though, so it is worth knowing who you are actually looking for:
>
> - **A question about how the API works, an account, billing, or a bug in the service** — that is
>   the company's own support, not us. We profile this API; we do not operate it and cannot see
>   your account.
> - **A bug in an open-source project we only catalog** — file it on that project's own repository.
>   This has happened with a real and correct bug report that reached us instead of the people who
>   could fix it, which helped nobody.
> - **Anything about this listing itself** — the description, the tags, the rating, a missing or
>   wrong artifact — is ours. Open an issue here.
> - **Not sure, or something general about API Evangelist or APIs.io** — open an issue on the
>   [APIs.io Inbox](https://github.com/api-search/inbox) and we will route it.
>
> **This repository contains no software, and we will never ask you to download anything.** There is
> no build, release, installer, or binary here — only text and machine-readable API descriptions, so
> there is nothing here that can be "corrupt" or need "repairing". Any issue, comment, or email
> claiming otherwise and offering a download link is not from us and is hostile. Do not follow the
> link; it is a lure. Report it to GitHub and, if you like, tell us at
> [info@apievangelist.com](mailto:info@apievangelist.com) so we can take it down.
>
> **On a security or compliance team?** Email
> [info@apievangelist.com](mailto:info@apievangelist.com) with *security* in the subject line and
> you will get a person, not a form. We will tell you exactly which public URLs this profile was
> built from so your team can see the same surface we did, and we will take the listing down on
> request while you work through it.
>
> Full detail: **[Where this data comes from](https://apievangelist.com/about/where-our-data-comes-from)**
<!-- API-EVANGELIST-PROVENANCE:END -->

Zeffy is a 100% free fundraising platform for nonprofits - donation forms, event ticketing, peer-to-peer campaigns, memberships, e-commerce, and donor management - with no platform, transaction, or credit-card fees, funded entirely by optional tips from donors. Zeffy exposes a free public REST API that gives organization admins read-only access to their Payments, Contacts, and Campaigns data (base https://api.zeffy.com/api/v1), authenticated with a per-organization API key sent as a Bearer token, plus outbound webhooks that POST payment details to a configured URL when a payment is completed. Zeffy also integrates via Zapier, QuickBooks, and WordPress.

**Areas:** Fundraising · Non-Profit · Donations · Payments · Donor Management · Free · Webhook

## Zeffy on APIs.io

Everything profiled for Zeffy is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/zeffy/](https://apis.io/providers/zeffy/)** — or go straight to one of the APIs or properties below.

### APIs (4)

- [Zeffy Webhooks](https://apis.io/apis/zeffy/zeffy-webhooks/) — Outbound webhooks configured under Settings then Integrations. When a payment is completed, Zeffy sends an HTTP POST with the full payment details to the…
- [Zeffy Campaigns API](https://apis.io/apis/zeffy/zeffy-campaigns-api/) — Donation forms, events, and other campaign types.
- [Zeffy Contacts API](https://apis.io/apis/zeffy/zeffy-contacts-api/) — An organization's donors and supporters.
- [Zeffy Payments API](https://apis.io/apis/zeffy/zeffy-payments-api/) — An organization's transactions and donations.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### MCP servers (1)

Model Context Protocol servers that expose the API to agents.

- [zeffy](https://apis.io/servers/zeffy/zeffy/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [Zeffy Agentic Access](https://apis.io/agentic-access/zeffy/zeffy-agentic-access/)

#### JSON Schema (6)

The data models the API reads and writes.

- [Campaign](https://apis.io/schemas/zeffy/zeffy-campaign/)
- [CampaignList](https://apis.io/schemas/zeffy/zeffy-campaign-list/)
- [Contact](https://apis.io/schemas/zeffy/zeffy-contact/)
- [ContactList](https://apis.io/schemas/zeffy/zeffy-contact-list/)
- [Payment](https://apis.io/schemas/zeffy/zeffy-payment/)
- [PaymentList](https://apis.io/schemas/zeffy/zeffy-payment-list/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Zeffy Context](https://apis.io/jsonld/zeffy/zeffy-context/)

#### Collections (3)

Postman and Open Collection request collections.

- [Zeffy Public Campaigns API](https://apis.io/collections/zeffy/open-zeffy-campaigns-api/)
- [Zeffy Public Campaigns Contacts API](https://apis.io/collections/zeffy/open-zeffy-contacts-api/)
- [Zeffy Public Campaigns Payments API](https://apis.io/collections/zeffy/open-zeffy-payments-api/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [Zeffy API Rules](https://apis.io/rules/zeffy/zeffy-rules/)

#### Security (3)

Authentication, trust centre, and vulnerability disclosure.

- [Zeffy Authentication](https://apis.io/security/zeffy/zeffy-authentication/)
- [Zeffy Domain Security](https://apis.io/security/zeffy/zeffy-domain-security/)
- [Zeffy Vulnerability Disclosure](https://apis.io/security/zeffy/zeffy-vulnerability-disclosure/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [Zeffy Plans Pricing](https://apis.io/plans/zeffy/zeffy-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [Zeffy Rate Limits](https://apis.io/rate-limits/zeffy/zeffy-rate-limits/)

#### FinOps (1)

What the API costs to run, by operation.

- [Zeffy Finops](https://apis.io/finops/zeffy/zeffy-finops/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://www.zeffy.com)
- [Documentation](https://www.zeffy.com/integration/api)
- [Getting started](https://support.zeffy.com/de/general-campaign-setup-q12rm)
- [API reference](https://www.zeffy.com/llms.txt)
- [Support](https://support.zeffy.com/)
- [Changelog](https://www.zeffy.com/home/releases)
- [Blog](https://www.zeffy.com/home/blog)
- [Terms of service](https://support.zeffy.com/terms-and-conditions-of-use-users-poi4t)

## API Evangelist rating

**Kin Score 13.6** — emerging · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 68.3 |
| Contract quality | 0.0 |
| Contract governance | 13.6 |
| Operational transparency | 4.8 |
| Developer ergonomics | 28.6 |
| Access clarity | 4.3 |

**Agent readiness 57.5** — agent-native

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | na |
| MCP Server | verified |
| Auth Clarity | served (partial credit) |
| Idempotency | na |
| Error Semantics | verified |
| OpenAPI Examples | — |
| Rate Limit Signal | derived (partial credit) |
| Event Surface Described | — |
| Agent Skills | — |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | na |
| Delegated Identity | served (partial credit) |
| Protected Resource Metadata | verified |
| Dynamic Client Registration | yes |
| Agentic Commerce | — |
| Pagination Ratio | paginated |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |

**Regulatory alignment 5.4** — Payments

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/zeffy/](https://apis.io/providers/zeffy/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Zeffy: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/zeffy/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
