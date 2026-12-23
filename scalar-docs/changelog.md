# Changelog

## Exchange contracts

- Kalshi lines and alternates carry `sourceKey`, the Kalshi market ticker, and `sourceSide`, `yes` or `no`, on the REST odds board and the stream. Other sources do not have these fields yet.

See [exchange contracts](/guides/odds#exchange-contracts).

## Free partner API and live streaming

- Self-service content partner onboarding and API key management.
- Free odds delayed by at least 15 seconds, with one odds request every five seconds per key across odds endpoints.
- Partner attribution through `utm_campaign` on published Gambly deep links.
- REST subscription creation and signed Server-Sent Events connections for Concierge API and Enterprise API customers.
- One documentation site with Free API, Concierge API, and Enterprise API availability on each endpoint.

For the current contract, use the [API reference](/reference). Discover leagues, sportsbooks, and bet types using the [discovery endpoints](/guides/discovery) rather than historical lists.
