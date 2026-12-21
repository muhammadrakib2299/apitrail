# Amazon SP-API changelog

Substantive updates to this marketplace guide, newest first. Dates are when content was reviewed and published here, not Amazon release dates. Every entry is a documentation review; no sandbox or production tests have been performed.

## 2026-12-21

- **Changed:** Added operation dossiers for [Sellers](apis/sellers.md), [Listings Restrictions](apis/listings-restrictions.md), and [Product Type Definitions](apis/product-type-definitions.md); integrated their sources and routes into the catalog, index, guide directory, and [active listing migration workflow](workflows/active-listing-migration.md). Corrected the Catalog Items reference URL and current rate-limit statement, fixed the Amazon Orders reference host, and reconciled the dated 57-entry snapshot wording.
- **Reason/source:** Rechecked Amazon's current API references, versioned models, role mappings, use-case guides, and operation-specific rate-limit pages; sources are linked in the affected dossiers.
- **Scope:** Seller-side listing-migration prerequisites and selected SP-API operation references; versions are listed in each dossier.
- **Migration/impact:** No integration or API behavior was tested. PTD burst sources and Sellers role guidance contain scope/direction distinctions that are recorded in the dossiers; verify current app and account eligibility before implementation.

## 2026-11-06

- **Changed:** Added operation-level dossiers for [Catalog Items](apis/catalog-items-reference.md), [Listings Items](apis/listings-items.md), [Orders](apis/orders.md), [Reports](apis/reports.md), [Finances](apis/finances.md), [Feeds](apis/feeds.md), and [FBA Inventory](apis/fba-inventory.md); the [seller-versus-vendor API comparison](apis/seller-vendor-comparison.md); and the [Notifications integration guide](guides/notifications-integration.md).
- **Reason/source:** Amazon's official SP-API references and versioned models, linked from each page.
- **Scope:** Seller-side SP-API; the version covered is stated at the top of each dossier.
- **Migration/impact:** The Orders dossier covers v2026-01-01 only. Amazon lists Orders API v0 as deprecated; the [order synchronization workflow](workflows/order-lifecycle.md) records the published removal date.

## 2026-11-05

- **Changed:** Added the [seller onboarding guide](guides/seller-onboarding.md), the [active listing migration workflow](workflows/active-listing-migration.md), the [API directory](apis/index.md), and the [Catalog Items integration guide](apis/catalog-items.md); linked the official API references from the overview.
- **Reason/source:** Amazon's developer onboarding, listings management, and SP-API Models documentation, linked from each page.
- **Scope:** Seller authorization, listing migration, and catalog enrichment.
- **Migration/impact:** None; new pages.

## 2026-11-04

- **Changed:** Published the [overview](./), the [development guide](guides/development-guide.md), and the [order synchronization](workflows/order-lifecycle.md) and [seller-fulfilled listings and inventory](workflows/inventory-and-listings.md) workflows.
- **Reason/source:** Amazon's official SP-API documentation, linked from each page.
- **Scope:** Seller-side SP-API; regions as stated in each guide.
- **Migration/impact:** None; first version of this guide.
