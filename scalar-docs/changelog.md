# Changelog

## Exchange contracts

- Use `GET /market/{league}/{marketType}/odds/source-keys`, or add `includeSourceKeys=true` to the stream URL, to get `sourceKey`, the Kalshi market ticker, and `sourceSide`, `yes` or `no`, on Kalshi lines and alternates. Other sources do not have values yet. Existing requests and streams do not change.

See [exchange contracts](/guides/odds#exchange-contracts).

## Free partner API and live streaming

- Self-service content partner onboarding and API key management.
- Free odds delayed by at least 15 seconds, with one odds request every five seconds per key across odds endpoints.
- Partner attribution through `utm_campaign` on published Gambly deep links.
- REST subscription creation and signed Server-Sent Events connections for Concierge API and Enterprise API customers.
- One documentation site with Free API, Concierge API, and Enterprise API availability on each endpoint.

For the current contract, use the [API reference](/reference). Discover leagues, sportsbooks, and bet types using the [discovery endpoints](/guides/discovery) rather than historical lists.
