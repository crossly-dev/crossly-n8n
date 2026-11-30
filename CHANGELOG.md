# Changelog

All notable changes to this project are documented here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses [Semantic Versioning](https://semver.org/).

## [0.2.1] - 2026-11-30

### Fixed

- **Crossly Trigger**: the signature check accepts any `v1=` value in `Crossly-Signature`. During a secret rotation Crossly sends `t=..,v1=<previous>,v1=<current>`; only the last `v1` was compared, so deliveries signed with the other secret were refused.
- **Crossly Trigger**: deactivating a workflow whose Crossly webhook was already deleted (`404`) now counts as removed instead of failing.
- **Order → Add Tracking**: spaces are removed from the tracking number.

## [0.2.0] - 2026-11-29

### Fixed

- **Condition** now sends Crossly's master values (`new`, `like_new`, `good`, `fair`, `poor`, `refurbished`). The old `good_used`, `new_with_tags` and `new_without_tags` were not master values, so marketplaces fell back to a default condition.
- **Inventory Item → Create / Update** no longer offers *Price* and *Description*: `POST`/`PATCH /v1/inventory` drop both (they are listing fields), so the values were silently lost. Set them on the listing.
- **Order → Add Tracking**: *Carrier* is now required, as the API requires it; the unsupported *Tracking URL* field is replaced by *Label Cost*.

### Added

- Inventory item fields: *Cost (Cents)* (`costBasisCents`), *Labels*, *Storage Bin*, *Weight (Lb/Oz)*; a *Search* filter on Get Many.
- Listing fields: *Quantity* and *Tags*. *Crossly Marketplace* (`crossly`) as a marketplace.
- Order → Update: *Status* is a list of the API's order statuses, plus *Tracking Number*, *Carrier* and *Label Cost*. The Get Many *Status* filter is a list too.
- Crossly Trigger: 9 more events (`inventory.created`, `inventory.low_stock`, `inventory.zero_qty`, `listing.updated`, `listing.sold`, `listing.publish_failed`, `order.disputed`, `tracking.updated`, `payout.sent`), 30 in all.
- The release workflow runs `@n8n/scan-community-package` against each version it publishes.

## [0.1.1] - 2026-11-29

### Fixed

- Release workflow publishes the packed tarball by path, published to npm from GitHub Actions with provenance.

## [0.1.0] - 2026-11-27

### Added

- **Crossly API** credential: personal access token, tested with `GET /v1/me`.
- **Crossly** node with Account, Inventory Item, Listing, Offer, Order and Sale resources: crosspost, update and delist listings; create, update and restock inventory (`bulk-quantity`); get, update and add tracking to orders; list sales; list and respond to offers. Automatic pagination, `Retry-After` handling on 429, idempotency keys on creates, usable as an AI Agent tool.
- **Crossly Trigger** node for 21 webhook events (sales, orders, returns, listings, stock, offers, messages, connection and automation failures), subscribing through `POST /v1/webhooks` and verifying `Crossly-Signature` on every delivery.

[0.2.1]: https://github.com/crossly-dev/crossly-n8n/releases/tag/v0.2.1
[0.2.0]: https://github.com/crossly-dev/crossly-n8n/releases/tag/v0.2.0
[0.1.1]: https://github.com/crossly-dev/crossly-n8n/releases/tag/v0.1.1
[0.1.0]: https://github.com/crossly-dev/crossly-n8n/releases/tag/v0.1.0
