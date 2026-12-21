---
title: Amazon Product Type Definitions API dossier
api: Product Type Definitions API
version: 2020-09-01
checked: 2026-12-21
evidence_status: Official overview, reference, role map, use-case guides, limits page, and versioned model reviewed; no schema retrieval, validation, sandbox, or live-account tests performed
---

| Field | Value |
|---|---|
| Purpose | Search and retrieve marketplace-specific product-type attribute requirements and JSON Schemas. |
| Availability | Sellers and Vendors; Amazon lists a static sandbox. |
| Access | NA, EU, and FE; role map lists Product Listing or Inventory and Order Tracking. |
| Operations | Two GET operations in the v2020-09-01 model. |
| Evidence status | Official references reviewed 2026-12-21. No schema retrieval/validation, API requests, or sandbox/live-account tests were performed. |

## Purpose and boundaries

The Product Type Definitions (PTD) API supplies attribute and data requirements for Amazon catalog product types. The returned JSON Schema can be used with listing workflows such as Listings Items and JSON-based Feeds. Product types and their schemas are marketplace-specific; a schema for one marketplace is not a universal listing contract.[1] [2]

PTD describes requirements and validates structure when used by a client; it does not create a listing, guarantee catalog acceptance, or prove that a seller is approved to list a particular ASIN. Amazon lists Sellers and Vendors as the API audience and a static sandbox. No API, schema retrieval, schema validation, sandbox, or live-account behavior was tested for this dossier.[1]

## Operation inventory

| Operation ID | Method and path | Required inputs | Purpose |
|---|---|---|---|
| `searchDefinitionsProductTypes` | `GET /definitions/2020-09-01/productTypes` | `marketplaceIds` | Search product types available for one or more marketplaces; use `itemName` for product-type recommendations. |
| `getDefinitionsProductType` | `GET /definitions/2020-09-01/productTypes/{productType}` | Path `productType`; exactly one `marketplaceIds` value | Retrieve the selected product-type definition and links to its schema documents. |

The operation count is two, based on the official v2020-09-01 reference and model. Both are synchronous GET operations; the model defines no request bodies.[2] [3]

## Search available product types

`searchDefinitionsProductTypes` requires `marketplaceIds`. Optional `keywords` and `itemName` are mutually exclusive. `keywords` searches product types; `itemName` asks for recommendations based on a product title. Optional `searchLocale` controls the language used for the search terms, while `locale` controls display names; both default to the marketplace's primary locale. The response contains a `productTypes` list, each with a name, localized display name, and marketplace IDs, plus a `productTypeVersion` token.[2] [4] [5]

Treat a recommended or searched product type as a candidate, not proof that it is correct for a particular item or seller. Confirm the product identity and target marketplace before retrieving its definition.[4] [5]

## Retrieve a product-type definition

`getDefinitionsProductType` requires a product-type name in the path and exactly one `marketplaceIds` value. Optional parameters select the seller-specific schema, version, requirements set, enforcement mode, display locale, and parent/child listing context.[2] [6]

| Parameter | Default / allowed values | Purpose and caveat |
|---|---|---|
| `sellerId` | No default | Adds seller-specific requirements and values such as associated brand names. Amazon Business B2B attributes are returned only when the seller is enrolled in that program. |
| `productTypeVersion` | `LATEST`; `RELEASE_CANDIDATE` is also available | Selects the latest live or available prerelease definition; if no prerelease exists, Amazon returns the latest live version. |
| `requirements` | `LISTING`; `LISTING_PRODUCT_ONLY`; `LISTING_OFFER_ONLY` | Selects all listing requirements, product facts only, or offer/sales-term requirements. |
| `requirementsEnforced` | `ENFORCED`; `NOT_ENFORCED` | `NOT_ENFORCED` allows structural validation of individual attributes without requiring every required attribute to be present, such as for partial updates. |
| `locale` | Marketplace default locale | Selects display labels and presentation details. |
| `parentageLevel` | Omitted: full schema with conditional logic; `NONE`, `CHILD`, or `PARENT` | Simplifies the schema for standalone, variation-child, or variation-parent listings. `CHILD` requires the child listing's `parent_sku` attribute according to the use-case guide. |

The response includes product-type metadata and links to the product-type schema and meta-schema documents. Amazon says those links remain valid for seven days. Download the documents while the links are valid; do not treat the temporary links as permanent schema identifiers. Some JSON Schema libraries try to resolve Amazon's meta-schema name online, which Amazon says is unsupported; configure validation with a downloaded copy of the official meta-schema instead.[6] [7]

**Recommended:** cache a downloaded schema using marketplace, product type, returned definition version, requirements/enforcement mode, locale, parentage level, and seller context as applicable. Refresh the definition when those inputs or Amazon's requirements change; this cache strategy is an application recommendation, not an Amazon freshness promise.[6] [7]

## Access and listing-workflow connection

Amazon's role map lists both operations in NA, EU, and FE and requires at least one of **Product Listing** or **Inventory and Order Tracking**. The retrieve-definition tutorial specifically instructs developers to obtain Product Listing approval and select that role in app registration for its described use case. Use the operation role map for general alternatives and the relevant use-case tutorial for the chosen integration; role listing alone does not establish app/account authorization.[1] [8]

**Recommended workflow:** determine the product type and marketplace; optionally search or request a recommendation; retrieve the exact schema for the target marketplace and seller context; validate the proposed listing attributes locally; then use Listings Items or Feeds for the separate listing submission. Product type choice, schema validation, listing eligibility, and downstream submission are distinct checks.[2] [4] [6] [9]

```mermaid How PTD schemas support listing submission
flowchart LR
  A[Resolve item and marketplace] --> B[searchDefinitionsProductTypes]
  B --> C[Choose candidate product type]
  C --> D[getDefinitionsProductType]
  D --> E[Download schema and meta-schema]
  E --> F[Validate proposed listing attributes]
  F --> G[Listings Items or JSON Feed submission]
  G --> H[Read and reconcile listing outcome]
```

The diagram is an API Trail recommendation. Amazon's documentation does not make local schema validation proof that a later listing submission will be accepted or buyable.

## Limits, errors, and handling

The current dedicated PTD limits page lists both operations at 5 requests/second per account-application pair, 100 requests/second per application, and burst 5. The versioned operation model instead lists a default 5 requests/second and burst 10. This is an official-source discrepancy for burst; do not report one unqualified universal quota. For conservative client pacing, avoid exceeding the lower published burst while checking the live limits page and the applied account-application rate header when available. The header does not include other usage-plan thresholds, including the application-wide limit.[2] [10] [11]

| Constraint / error | Officially documented behavior | Handling |
|---|---|---|
| Rate / burst | Dedicated limits page: 5/sec per account-app, 100/sec per app, burst 5; model default says 5/sec, burst 10. | Treat the burst difference as unresolved. Coordinate calls across workers, pace conservatively, and respond to `429` with bounded backoff. |
| Marketplace scope | Search accepts a marketplace ID array; retrieval is limited to one marketplace ID. | Keep marketplace context with every cached definition; retrieve separately for each target marketplace. |
| Temporary schema links | Schema-document links valid for seven days. | Download promptly; refresh rather than relying on an expired URL. |
| `400`, `403`, `404`, `413`, `415`, `429`, `500`, `503` | The operation reference documents invalid request, forbidden, not found, oversized request, unsupported payload, throttling, unexpected server error, and temporary overload/maintenance responses. | Correct permanent request/access issues; use bounded retries for throttling/transient server responses. Do not retry unchanged invalid or denied requests. |

Errors and their meanings are documented by the operation reference. Retry and cache recommendations are implementation guidance, not tested API behavior.[3] [6] [10] [11]

## Verification status

**Official:** Current overview, reference, versioned model, operation role map, retrieval guide, meta-schema guidance, and rate-limits page reviewed on 2026-12-21. **Tested:** none; no API call, schema download, schema validation, sandbox request, seller/vendor authorization, or live-account response was exercised. **Unverified:** schema content and product-type availability for any particular marketplace/account, applied quotas, and subsequent listing acceptance.

## Official references

- [Product Type Definitions API overview](https://developer-docs.amazon.com/sp-api/docs/product-type-definitions-api) and [v2020-09-01 reference](https://developer-docs.amazon.com/sp-api/reference/product-type-definitions-v2020-09-01) — audience, version, and operation reference; checked 2026-12-21.
- [PTD versioned model](https://github.com/amzn/selling-partner-api-models/blob/main/models/product-type-definitions-api-model/definitionsProductTypes_2020-09-01.json) — operation parameters and schemas; checked 2026-12-21.
- [Search available Product Type Definitions](https://developer-docs.amazon.com/sp-api/docs/search-available-product-type-definitions) and [retrieve a Product Type Definition](https://developer-docs.amazon.com/sp-api/docs/retrieve-a-product-type-definition) — use-case guidance; checked 2026-12-21.
- [Amazon Product Type Definitions Meta-Schema](https://developer-docs.amazon.com/sp-api/docs/product-type-definition-meta-schema) — meta-schema handling; checked 2026-12-21.
- [Role mappings](https://developer-docs.amazon.com/sp-api/docs/role-mappings) — operation role alternatives and regions; checked 2026-12-21.
- [Product Type Definitions API rate limits](https://developer-docs.amazon.com/sp-api/docs/product-type-definitions-api-rate-limits) and [usage-plan guidance](https://developer-docs.amazon.com/sp-api/docs/usage-plans-and-rate-limits) — scoped limits and header caveats; checked 2026-12-21.
- [Listings Items API](https://developer-docs.amazon.com/sp-api/docs/listings-items-api) and [Feeds API](https://developer-docs.amazon.com/sp-api/docs/feeds-api) — downstream listing surfaces; checked 2026-12-21.
