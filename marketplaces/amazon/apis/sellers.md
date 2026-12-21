---
title: Amazon Sellers API dossier
api: Sellers API
version: v1
checked: 2026-12-21
evidence_status: Official overview, role mapping, use-case guides, and versioned model reviewed; no sandbox or live-account tests performed
---

| Field | Value |
|---|---|
| Purpose | Read seller account and marketplace participation information. |
| Availability | Sellers only; Amazon lists a static sandbox. |
| Operations | Two GET operations in the official v1 model; no request parameters are defined. |
| Evidence status | Official references and model reviewed 2026-12-21. No API requests or sandbox/live-account tests were performed. |

## Purpose and boundaries

The Sellers API reports marketplaces a seller can list in, marketplace display defaults, seller store names, participation status, and whether listings are suspended. Its `getAccount` operation is limited to the EU and can return business/account information and the selling plan. These reads help establish a seller/marketplace context; they do not enumerate the seller's SKU listings, establish product/category approval, or authorize the calling application.[1] [2] [3]

Amazon documents the sandbox as **static**. A static response is not evidence of a particular seller's current marketplace participation, business details, role entitlement, or live account state. No sandbox or live-account behavior was tested for this dossier.[1] [4]

## Operation inventory

The operation count below is the number of operations in Amazon's current Sellers v1 model. Both operations are GET requests with no model-defined input parameters.[2]

| Operation ID | Method and path | Region | Result and use |
|---|---|---|---|
| `getMarketplaceParticipations` | `GET /sellers/v1/marketplaceParticipations` | NA, EU, FE | Returns marketplace details, store name, `isParticipating`, and `hasSuspendedListings`. Use to resolve the seller's marketplace context before marketplace-scoped reads; the request itself does not accept a marketplace ID. |
| `getAccount` | `GET /sellers/v1/account` | EU only | Returns account information including `businessType`, `sellingPlan`, marketplace participation, and optional business/contact details. Request only when that additional account data is needed. |

The model response for `getMarketplaceParticipations` is a `payload` list; each entry relates a marketplace object to a store name and participation flags. The `getAccount` schema requires `businessType`, `sellingPlan`, and `marketplaceParticipationList`; business and primary-contact information may also be present. Some account fields can be omitted depending on business type.[2] [3]

## Access and roles

Each operation requires at least one role listed for it in Amazon's current role map; role approval and seller authorization are separate prerequisites.[4] The mapping is not a guarantee that a particular app/account has access.

| Operation | Regions | Roles from the operation role map (any one; FE-only alternatives marked) |
|---|---|---|
| `getMarketplaceParticipations` | NA, EU, FE | Product Listing; Selling Partner Insights; or, in FE only, Amazon Fulfillment, Buyer Communication, Finance and Accounting, Inventory and Order Tracking, Pricing, or Direct to Consumer Shipping (Restricted). |
| `getAccount` | EU | Account Information Service Provider or Finance and Accounting. |

Amazon's seller-participation tutorial specifically directs developers to use the Selling Partner Insights role, while the current role-mapping table lists additional alternatives for `getMarketplaceParticipations`. The EU account-information tutorial names Finance and Accounting, while the role map also lists Account Information Service Provider. Follow the live operation role matrix for the app's actual use case and verify that the necessary role is approved and selected in app registration.[3] [4] [5]

## Listing-migration workflow

**Recommended integration sequence (not a provider-mandated workflow):** after seller authorization, call `getMarketplaceParticipations` in the seller's region to discover returned marketplace IDs and participation flags. Use those IDs when requesting marketplace-specific listing reports, Listings Items, Catalog Items, Listings Restrictions, or Product Type Definitions data. Do not infer that a participating marketplace means a specific ASIN, category, or offer is unrestricted.[2] [3] [6]

Call `getAccount` only for an EU seller when the integration needs its account/business or selling-plan details. The response can include registered business information and a primary contact's residential address. **Recommended:** minimize retrieved fields, limit access and retention, and exclude account/contact values from routine logs and examples.[2]

```mermaid How Sellers API data feeds a listing migration
flowchart LR
  A[Seller authorizes app] --> B[getMarketplaceParticipations]
  B --> C[Select participating marketplace IDs]
  C --> D[Reports or Listings Items baseline]
  D --> E[Optional Catalog Items enrichment]
  E --> F[Restrictions preflight and PTD schema]
  F --> G[Listings Items or Feeds workflow]
  H[EU-only account details needed?] --> I[getAccount]
```

The diagram shows an API Trail workflow suggestion, not a guarantee of eligibility or Amazon processing order. For marketplace/ASIN/product-specific restrictions, see the [Listings Restrictions dossier](listings-restrictions.md); for listing attribute requirements, see the [Product Type Definitions dossier](product-type-definitions.md).

## Limits, errors, and handling

| Constraint | Officially documented value | Scope and handling |
|---|---|---|
| Rate / burst | Both operations: default 0.016 requests/second, burst 15. | Operation model defaults. Seller-specific applied plans can be higher; use `x-amzn-RateLimit-Limit` when returned, but do not assume it is always present or complete. |
| Pagination | Not documented for either operation. | The model defines a complete account/participation response, not a token-paginated flow. |
| Error responses | See each operation's current reference/model. | For `403`, verify consent, role, and request authorization; for `429`, use bounded backoff and retry only as appropriate. These are client recommendations, not tested outcomes. |

Amazon's usage-plan guide says the rate-limit header, when available, is for an account-application pair and does not expose every applicable usage-plan threshold. Amazon documents `429` as retryable but recommends backoff rather than repeated immediate retries.[2] [4] [7]

## Verification status

**Official:** Current overview, operation role map, both use-case guides, reference/model, sandbox description, and usage-plan guidance were reviewed on 2026-12-21. **Tested:** none; no API call, sandbox request, seller authorization, or live-account response was exercised. **Unverified:** seller-specific data visibility and applied quotas for any particular app/account.

## Official references

- [Sellers API overview](https://developer-docs.amazon.com/sp-api/docs/sellers-api) — version, audience, sandbox, use cases; checked 2026-12-21.
- [Sellers API v1 reference](https://developer-docs.amazon.com/sp-api/reference/sellers-v1) — operation reference; checked 2026-12-21.
- [Sellers v1 model](https://github.com/amzn/selling-partner-api-models/blob/main/models/sellers-api-model/sellers.json) — operations and schemas; checked 2026-12-21.
- [Role mappings for SP-API operations](https://developer-docs.amazon.com/sp-api/docs/role-mappings) — role alternatives and regions; checked 2026-12-21.
- [Get seller market participation](https://developer-docs.amazon.com/sp-api/docs/get-seller-market-participation) and [Get account information of an EU seller](https://developer-docs.amazon.com/sp-api/docs/get-account-information-eu-seller) — prerequisites and use cases; checked 2026-12-21.
- [Usage plans and rate limits](https://developer-docs.amazon.com/sp-api/docs/usage-plans-and-rate-limits) — dynamic plans, header scope, and throttling; checked 2026-12-21.
