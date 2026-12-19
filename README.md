# Holvi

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

Holvi is a Finnish digital business-banking service for freelancers, founders and small businesses, founded in Helsinki in 2011 and operating as a regulated Authorised Payment Institution supervised by the Finnish Financial Supervisory Authority. It combines a business account with its own IBAN, a Holvi Business Mastercard, invoicing, expense tracking, VAT calculation and bookkeeping preparation in one dashboard, serving more than 150,000 businesses across Europe with a focus on Finland, Germany and Austria. For developers, Holvi publishes a PSD2 API v2.0 for licensed Third Party Providers, exposing account information (AISP) and payment initiation (PISP, SEPA / SEPA Instant / SWIFT) with Strong Customer Authentication and optional Verification of Payee.

**Areas:** Company · Banking · Fintech · Payments · Business Banking · PSD2 · Open Banking · SEPA · Finland

## Holvi on APIs.io

Everything profiled for Holvi is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/holvi/](https://apis.io/providers/holvi/)** — or go straight to one of the APIs or properties below.

### APIs (4)

- [Holvi Account Information API](https://apis.io/apis/holvi/holvi-account-information-api/) — AISP endpoints - read Holvi customer payment accounts and payments.
- [Holvi Consent API](https://apis.io/apis/holvi/holvi-consent-api/) — PSU authentication and consent token exchange.
- [Holvi Payment Initiation API](https://apis.io/apis/holvi/holvi-payment-initiation-api/) — PISP endpoints - initiate and confirm SEPA / SEPA Instant / SWIFT payments.
- [Holvi Third Party Provider API](https://apis.io/apis/holvi/holvi-third-party-provider-api/) — TPP certificate lifecycle.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### MCP servers (1)

Model Context Protocol servers that expose the API to agents.

- [holvi-psd2](https://apis.io/servers/holvi/holvi-psd2/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [Holvi Agentic Access](https://apis.io/agentic-access/holvi/holvi-agentic-access/)

#### JSON Schema (6)

The data models the API reads and writes.

- [ConsentTokenResponse](https://apis.io/schemas/holvi/holvi-consent-token-response/)
- [PaginatedPayments](https://apis.io/schemas/holvi/holvi-paginated-payments/)
- [Payment](https://apis.io/schemas/holvi/holvi-payment/)
- [PaymentAccount](https://apis.io/schemas/holvi/holvi-payment-account/)
- [PaymentInitiationRequest](https://apis.io/schemas/holvi/holvi-payment-initiation-request/)
- [VopPendingResponse](https://apis.io/schemas/holvi/holvi-vop-pending-response/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Holvi Context](https://apis.io/jsonld/holvi/holvi-context/)

#### Collections (4)

Postman and Open Collection request collections.

- [Holvi PSD2 Account Information API](https://apis.io/collections/holvi/open-holvi-account-information-api/)
- [Holvi PSD2 Account Information Consent API](https://apis.io/collections/holvi/open-holvi-consent-api/)
- [Holvi PSD2 Account Information Payment Initiation API](https://apis.io/collections/holvi/open-holvi-payment-initiation-api/)
- [Holvi PSD2 Account Information Third Party Provider API](https://apis.io/collections/holvi/open-holvi-third-party-provider-api/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [Holvi API Rules](https://apis.io/rules/holvi/holvi-rules/)

#### Security (2)

Authentication, trust centre, and vulnerability disclosure.

- [Holvi Authentication](https://apis.io/security/holvi/holvi-authentication/)
- [Holvi Domain Security](https://apis.io/security/holvi/holvi-domain-security/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [Holvi Plans Pricing](https://apis.io/plans/holvi/holvi-plans-pricing/)

#### FinOps (1)

What the API costs to run, by operation.

- [Holvi Finops](https://apis.io/finops/holvi/holvi-finops/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://www.holvi.com/)
- [Documentation](https://holvi.github.io/psd2-api/)
- [Getting started](https://holvi.github.io/psd2-api/initial_steps/index.html)
- [API reference](https://holvi.github.io/psd2-api/)
- [Pricing](https://www.holvi.com/pricing/)
- [Sign up](https://login.app.holvi.com/register)
- [Support](https://support.holvi.com/hc/en-gb)
- [Changelog](https://holvi.github.io/psd2-api/changelog.html)
- [Blog](https://blog.holvi.com/)
- [Security](https://www.holvi.com/security/)
- [Terms of service](https://support.holvi.com/hc/en-gb/articles/33569262656402-Terms-of-Service)
- [Privacy policy](https://support.holvi.com/hc/en-gb/articles/29831985498258-Privacy-Notice)
- [GitHub](https://github.com/holvi)
- [Status](https://status.holvi.com/)

## API Evangelist rating

**Kin Score 45.5** — developing · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 73.2 |
| Contract quality | 55.7 |
| Contract governance | 31.8 |
| Operational transparency | 19.0 |
| Developer ergonomics | 58.9 |
| Access clarity | 36.2 |

**Agent readiness 25.5** — agent-aware

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | — |
| MCP Server | — |
| Auth Clarity | bearer (partial credit) |
| Idempotency | — |
| Error Semantics | documented (partial credit) |
| OpenAPI Examples | partial |
| Rate Limit Signal | — |
| Event Surface Described | — |
| Agent Skills | derived (partial credit) |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | — |
| Protected Resource Metadata | — |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | partial |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |

**Regulatory alignment 18.1** — Banking & Open Finance

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/holvi/](https://apis.io/providers/holvi/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Holvi: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/holvi/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
