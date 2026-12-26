---
task: Write per-SKU USD price into Shopify metafields
slug: 20260610-082112_usd-price-metafield-per-sku
effort: extended
phase: complete
progress: 22/22
mode: interactive
started: 2026-06-10T08:21:12Z
updated: 2026-06-10T08:21:12Z
---

## Context

Emanuel's USD storefront price drifts because Shopify Payments is on a single-currency
Israeli gateway, so the International market cannot be set to USD and the exporter's USD
fixed-price-list write fails (swallowed as a warning — see `.claude/PRICE_ISSUE_KNOWN_ROOT_CAUSE.md`).
Per the developer's decision, the workaround is: write the per-SKU USD price into a Shopify
**product metafield** that the storefront theme/currency app reads directly, instead of relying
on Shopify multi-currency.

Decisions (confirmed with user 2026-06-10):
- Metafield owner: **Product**, namespace `custom`, key `usd_price`
- Type: **money** → value `{"amount":"77.01","currency_code":"USD"}`
- **Replace** the dead International USD price-list write with the metafield write.

The USD number already flows through the pipeline (`resolvedPriceInput.USDPrice`), and each
resolved input already has `ProductID` — no extra Shopify lookups needed. The codebase already
has a product-metafield template in `related.go` (`metafieldsSet` + `metafieldDefinitionCreate`
via `listProductMetafieldDefinitions`) to reuse.

### Plan
1. prices.go: add `custom.usd_price` (money, PRODUCT) constants.
2. prices.go: `ensureUSDPriceMetafieldDefinition` — idempotent, guarded by a once-flag on Client.
3. prices.go: `addUSDPriceMetafields(resolved)` — group by ProductID, money JSON, batched, errors propagate.
4. prices.go: replace the International price-list block (L220-227) with `addUSDPriceMetafields`.
5. products.go: add `usdMetaMu`/`usdMetaReady` guard fields to Client.
6. Build + vet.

### Risks
- Product-level metafield holds ONE price; a multi-variant product with differing USD prices
  loses all but one → mitigate with a conflict warning. (Emanuel SKUs are single-variant.)
- A metafield alone renders nothing — the theme/app must read `product.metafields.custom.usd_price`.
  That is the developer's side; out of scope here.
- Making the USD write a hard error (vs swallowed warning) means a metafield failure now fails
  the whole price sync — this is the desired "surface it" behavior from the root-cause doc.

## Criteria

- [x] ISC-1: USD metafield constants define namespace=custom, key=usd_price
- [x] ISC-2: USD metafield type constant equals "money"
- [x] ISC-3: USD metafield definition ownerType is PRODUCT
- [x] ISC-4: ensureUSDPriceMetafieldDefinition lists existing defs before creating
- [x] ISC-5: ensureUSDPriceMetafieldDefinition skips create when key already exists
- [x] ISC-6: definition-ensure runs once per process via Client guard flag
- [x] ISC-7: Client struct has usdMetaMu mutex and usdMetaReady bool
- [x] ISC-8: addUSDPriceMetafields groups resolved inputs by ProductID
- [x] ISC-9: conflicting USD prices for one product logged as warning
- [x] ISC-10: metafield value is money JSON with amount and currency_code USD
- [x] ISC-11: amount formatted via formatMoneyAmount (2 decimals)
- [x] ISC-12: metafieldsSet calls batched at metafieldsSetBatchSize
- [x] ISC-13: metafieldsSet userErrors propagated as a returned error
- [x] ISC-14: per-SKU trace emitted for each USD metafield write
- [x] ISC-15: success log emitted with product count
- [x] ISC-16: International USD price-list write block removed from UpsertPricesBatch
- [x] ISC-17: addUSDPriceMetafields invoked with resolved inputs in UpsertPricesBatch
- [x] ISC-18: USD metafield write failure propagates (return err, not warning)
- [x] ISC-19: encoding/json imported in prices.go
- [x] ISC-20: go build ./... succeeds
- [x] ISC-21: go vet ./internal/adapters/shopify passes
- [x] ISC-A1: existing ILS base-price and Israel price-list flow unchanged
- [x] ISC-A2: international market/catalog helper functions not deleted

## Decisions

- Reuse `metafieldsSetRelatedData` (same package) for the metafieldsSet response — no new DTO.
- Reuse `userErrorsToError`, `listProductMetafieldDefinitions`, `formatMoneyAmount`, `metafieldOwnerProduct`, `metafieldsSetBatchSize` from existing code.
- Leave `ensureInternationalMarketAndCatalog` + intl helpers in place (unused but intentional; Go allows unused methods) per surgical-fix rule — do not delete client-built components.

## Verification

- `go build ./...` → exit 0 (BUILD_EXIT=0).
- `go vet ./internal/adapters/shopify/` → exit 0 (VET_EXIT=0).
- `gofmt -l` on both files → empty (formatted).
- ILS path untouched: `updateBasePrices` + `addFixedPrices(... Israel ... currencyILS)` calls in
  `UpsertPricesBatch` unchanged (ISC-A1).
- International helpers (`ensureInternationalMarketAndCatalog`, `findInternationalMarket`,
  `findUSDMarketFallback`, etc.) still present in prices.go, just no longer called (ISC-A2).
- USD now written via product metafield `custom.usd_price` (money), failure returns error and
  fails the sync instead of being swallowed as a warning (ISC-18) — fixes root-cause doc issue #2.

NOTE: not runtime-verified against live Shopify (would write to prod). Compile + static verified
only. Live run requires: `SYNC_ONLY_STEPS=syncPrices SYNC_TRACE_SKUS=CAJ-4 go run ./cmd/sync-stock-and-price`.
