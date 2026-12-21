---
title: Amazon Listings Restrictions API dossier
api: Listings Restrictions API
version: 2021-08-01
checked: 2026-12-21
evidence_status: Official overview, operation reference, role map, use-case guide, limits page, and versioned model reviewed; no sandbox or live-account tests performed
---

| Field | Value |
|---|---|
| Purpose | Read catalog listing restrictions for an ASIN in one or more marketplaces. |
| Availability | Sellers only; Amazon lists a static sandbox. |
| Access | Product Listing role; NA, EU, and FE regions. |
| Operations | One GET operation in the v2021-08-01 model. |
| Evidence status | Official sources reviewed 2026-12-21. No API requests or sandbox/live-account tests were performed. |

## Purpose and boundaries

`getListingsRestrictions` checks restrictions applicable to an ASIN and specified marketplace(s), optionally filtered by item condition and product type. Each returned restriction can include reason codes and related links, which help explain the restriction and may direct the user to an approval path. An empty restrictions list means no restriction was returned for the requested item/condition/marketplace scope; it does **not** guarantee that a listing will be accepted, satisfy all listing requirements, or be buyable.[1] [2] [3]

The operation is a read-only preflight. It does not grant approval, create or update a listing, return the seller's offer state, or replace product-type schema validation. Amazon lists a static sandbox; no sandbox or live account behavior was tested.[1] [2]

## Operation inventory

| Operation ID | Method and path | Required inputs | Optional inputs | Result |
|---|---|---|---|---|
| `getListingsRestrictions` | `GET /listings/2021-08-01/restrictions` | `asin`, `sellerId`, `marketplaceIds` | `conditionType`, `reasonLocale`, `productType` | `200` restrictions response for the requested ASIN and marketplace scope. |

The operation count is one, based on the v2021-08-01 reference and versioned model. `marketplaceIds` is a comma-delimited array. The optional `conditionType` enum includes new, refurbished, used, collectible, and club conditions; use the exact current reference enum. `reasonLocale` defaults to the first marketplace's language, with `en_US` fallback if the requested localization is unavailable.[2] [4]

The reference describes `productType` as enabling evaluation of GTIN-exemption restrictions in addition to brand restrictions when provided with a brand name. However, the current operation request lists no `brandName` query parameter. Do not invent one or model it as an API input; use only fields in the current operation reference.[2] [4]

## Access, region, and response interpretation

Amazon's role map lists the operation in NA, EU, and FE and requires the **Product Listing** role. The overview lists seller availability and a static sandbox. App registration, seller consent, approved roles, seller ID, marketplace, and regional routing must still match the actual call.[1] [5]

| Response signal | Meaning and safe interpretation |
|---|---|
| `restrictions` entries | Restrictions found for the provided ASIN/marketplace/condition context; inspect each reason and its `reasonCode`. |
| `reasons[].links` | Related action or approval information when returned; treat as a provided path, not proof that approval is available or granted. |
| Empty restrictions list | No restriction was returned for this request scope. Other listing validation, catalog, eligibility, or offer checks may still fail. |

**Recommended:** retain the exact seller, ASIN, marketplace IDs, condition, product type, response timestamp, and reason codes used for a migration decision. Recheck shortly before a write when the item's or seller's status may have changed. These are application practices, not Amazon freshness guarantees.[2] [3]

## Listing-migration use

Run the check for known ASINs in each target marketplace before creating or relisting an offer, where the check is relevant. The response is marketplace- and condition-scoped. When several marketplace IDs are submitted together, review every returned result in its own marketplace context; do not treat one marketplace's result as transferable to another.[2] [3]

```mermaid How Listings Restrictions informs a listing write
flowchart LR
  A[Resolve seller and marketplace] --> B[Known ASIN and intended condition?]
  B -->|Yes| C[getListingsRestrictions]
  B -->|No| D[Resolve catalog identity first]
  C --> E{Restrictions returned?}
  E -->|Yes| F[Review reason codes and action links]
  E -->|No| G[Continue other validations]
  F --> H[Seller decision or required approval]
  H --> G
  G --> I[Fetch PTD schema and validate attributes]
  I --> J[Preview or submit through Listings Items]
```

This is an API Trail recommendation, not an Amazon-mandated sequence. Use the [Sellers API dossier](sellers.md) to understand marketplace participation and the [Product Type Definitions dossier](product-type-definitions.md) for marketplace-specific listing schemas. An empty restriction response is only one signal in the workflow.

## Limits, errors, and handling

The versioned model and operation reference show a default rate of 5 requests/second with burst 10. Amazon's dedicated rate-limits page gives scoped thresholds: 5 requests/second per account-application pair, 20 requests/second per application, and burst 10. Each marketplace ID in `marketplaceIds` counts as a separate request against the per-application rate threshold; the multi-ID call remains one billed API request. Rate-limit header data, when available, covers the account-application pair and does not reveal every other threshold.[2] [6] [7]

| Constraint / error | Officially documented behavior | Handling |
|---|---|---|
| Rate / burst | 5/sec per account-application pair; 20/sec per application; burst 10. Each marketplace ID consumes separate usage against the application threshold. | Coordinate calls across workers and account for the number of marketplace IDs. Honor `x-amzn-RateLimit-Limit` when available, but don't assume it reports the application-wide threshold. |
| `400`, `403`, `404`, `413`, `415` | Missing/invalid request, forbidden, not found, request too large, or unsupported payload, respectively. | Correct inputs, authorization, or request form; don't retry unchanged. |
| `429` | Request frequency exceeded the allowed rate. | Apply bounded backoff with jitter; avoid repeated immediate retries. |
| `500`, `503` | Unexpected server condition or temporary overload/maintenance. | Bounded retry may be appropriate after transient failure; preserve request IDs for diagnosis. |

The error meanings are from the operation reference/model. Retry and concurrency guidance is implementation advice, not tested behavior or an Amazon guarantee.[4] [7]

## Verification status

**Official:** Current API overview, operation/model, role mapping, use-case guide, and dedicated limits page were reviewed on 2026-12-21. **Tested:** none; no API call, sandbox request, seller authorization, or live-account response was exercised. **Unverified:** account-specific applied quotas, dynamic restriction decisions, and approval outcomes for any seller or ASIN.

## Official references

- [Listings Restrictions API overview](https://developer-docs.amazon.com/sp-api/docs/listings-restrictions-api) — version, audience, and sandbox; checked 2026-12-21.
- [Listings Restrictions v2021-08-01 reference](https://developer-docs.amazon.com/sp-api/reference/listings-restrictions-v2021-08-01) and [`getListingsRestrictions` operation](https://developer-docs.amazon.com/sp-api/reference/getlistingsrestrictions) — request/response and model-linked details; checked 2026-12-21.
- [Listings Restrictions versioned model](https://github.com/amzn/selling-partner-api-models/blob/main/models/listings-restrictions-api-model/listingsRestrictions_2021-08-01.json) — operation and response schema; checked 2026-12-21.
- [Get listings restrictions for an item in the catalog](https://developer-docs.amazon.com/sp-api/docs/get-listings-restrictions) — use case and interpretation; checked 2026-12-21.
- [Role mappings](https://developer-docs.amazon.com/sp-api/docs/role-mappings) — role and regions; checked 2026-12-21.
- [Listings Restrictions API rate limits](https://developer-docs.amazon.com/sp-api/docs/listings-restrictions-api-rate-limits) and [usage-plan guidance](https://developer-docs.amazon.com/sp-api/docs/usage-plans-and-rate-limits) — scoped limits and headers; checked 2026-12-21.
