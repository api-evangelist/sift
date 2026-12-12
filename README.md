# Sift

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

Sift is a digital trust and safety platform that uses machine learning to detect and prevent online fraud and abuse - payment fraud, account takeover, account abuse, content abuse, and promotion abuse. Applications stream user events to the Sift Events API, retrieve real-time risk Sift Scores (0-100) per abuse type, and act on them through the Decisions API, automated Workflows, verification (OTP), and PSP merchant risk management. Sift exposes a documented public REST API over HTTPS at https://api.sift.com with API-key authentication.

**Areas:** Fraud Prevention · Risk Management · Trust and Safety · Machine Learning · Payment Fraud · Account Takeover · Chargebacks · Digital Trust

## Sift on APIs.io

Everything profiled for Sift is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/sift/](https://apis.io/providers/sift/)** — or go straight to one of the APIs or properties below.

### APIs (7)

- [Sift Decisions API](https://apis.io/apis/sift/sift-decisions-api/) — Apply and retrieve decisions against users, orders, sessions, and content.
- [Sift Events API](https://apis.io/apis/sift/sift-events-api/) — Stream user activity to Sift's machine learning models.
- [Sift Labels API](https://apis.io/apis/sift/sift-labels-api/) — Legacy API for labeling users to train models.
- [Sift PSP Merchant Management API](https://apis.io/apis/sift/sift-psp-merchant-management-api/) — Manage sub-merchant profiles for payment service providers.
- [Sift Score API](https://apis.io/apis/sift/sift-score-api/) — Retrieve real-time Sift Scores per abuse type.
- [Sift Verification API](https://apis.io/apis/sift/sift-verification-api/) — One-time passcode (OTP) step-up verification.
- [Sift Workflows API](https://apis.io/apis/sift/sift-workflows-api/) — Retrieve the status and results of Sift Workflow runs.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### MCP servers (1)

Model Context Protocol servers that expose the API to agents.

- [sift](https://apis.io/servers/sift/sift/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [Sift Agentic Access](https://apis.io/agentic-access/sift/sift-agentic-access/)

#### JSON Schema (15)

The data models the API reads and writes.

- [DecisionApplyResponse](https://apis.io/schemas/sift/sift-decision-apply-response/)
- [DecisionList](https://apis.io/schemas/sift/sift-decision-list/)
- [DecisionRequest](https://apis.io/schemas/sift/sift-decision-request/)
- [DecisionStatus](https://apis.io/schemas/sift/sift-decision-status/)
- [Event](https://apis.io/schemas/sift/sift-event/)
- [EventResponse](https://apis.io/schemas/sift/sift-event-response/)
- [Label](https://apis.io/schemas/sift/sift-label/)
- [PspMerchant](https://apis.io/schemas/sift/sift-psp-merchant/)
- [PspMerchantList](https://apis.io/schemas/sift/sift-psp-merchant-list/)
- [ScoreResponse](https://apis.io/schemas/sift/sift-score-response/)
- [VerificationCheckRequest](https://apis.io/schemas/sift/sift-verification-check-request/)
- [VerificationResendRequest](https://apis.io/schemas/sift/sift-verification-resend-request/)
- [VerificationResponse](https://apis.io/schemas/sift/sift-verification-response/)
- [VerificationSendRequest](https://apis.io/schemas/sift/sift-verification-send-request/)
- [WorkflowRun](https://apis.io/schemas/sift/sift-workflow-run/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Sift Context](https://apis.io/jsonld/sift/sift-context/)

#### Collections (8)

Postman and Open Collection request collections.

- [Sift API](https://apis.io/collections/sift/open-sift/)
- [Sift Decisions API](https://apis.io/collections/sift/open-sift-decisions-api/)
- [Sift Decisions Events API](https://apis.io/collections/sift/open-sift-events-api/)
- [Sift Decisions Labels API](https://apis.io/collections/sift/open-sift-labels-api/)
- [Sift Decisions PSP Merchant Management API](https://apis.io/collections/sift/open-sift-psp-merchant-management-api/)
- [Sift Decisions Score API](https://apis.io/collections/sift/open-sift-score-api/)
- [Sift Decisions Verification API](https://apis.io/collections/sift/open-sift-verification-api/)
- [Sift Decisions Workflows API](https://apis.io/collections/sift/open-sift-workflows-api/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [Sift API Rules](https://apis.io/rules/sift/sift-rules/)

#### Security (2)

Authentication, trust centre, and vulnerability disclosure.

- [Sift Authentication](https://apis.io/security/sift/sift-authentication/)
- [Sift Domain Security](https://apis.io/security/sift/sift-domain-security/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [Sift Plans Pricing](https://apis.io/plans/sift/sift-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [Sift Rate Limits](https://apis.io/rate-limits/sift/sift-rate-limits/)

#### FinOps (1)

What the API costs to run, by operation.

- [Sift Finops](https://apis.io/finops/sift/sift-finops/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://sift.com)
- [Documentation](https://developers.sift.com/docs)
- [Sign up](https://sift.com/resources/onepagers/signup-protection-solution-brief/)
- [Support](http://support.sift.com)
- [Blog](https://sift.com/blog)
- [Terms of service](https://community.sift.com/site/terms)
- [Privacy policy](https://sift.com/blog/privacy-rights-api/)
- [GitHub](https://github.com/SiftScience)
- [Status](https://status.sift.com/?_gl=1*1i2xc1z*_gcl_au*MTU1MjA1MDc5Ny4xNzI5MDEwMTg3*_ga*NDU5MTA0MjYwLjE3MjkwMTAxODc.*_ga_R8SV2EK5NZ*MTczMjkxMjI5Ny44NS4xLjE3MzI5MTI3OTguNTkuMC4w)

## API Evangelist rating

**Kin Score 29.4** — thin · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 75.0 |
| Contract quality | 56.6 |
| Contract governance | 13.6 |
| Operational transparency | 11.9 |
| Developer ergonomics | 31.0 |
| Access clarity | 6.4 |

**Agent readiness 35.9** — agent-ready

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | — |
| MCP Server | verified |
| Auth Clarity | bearer (partial credit) |
| Idempotency | — |
| Error Semantics | verified |
| OpenAPI Examples | partial |
| Rate Limit Signal | derived (partial credit) |
| Event Surface Described | — |
| Agent Skills | — |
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

**Regulatory alignment 5.0** — Payments

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/sift/](https://apis.io/providers/sift/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Sift: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/sift/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
