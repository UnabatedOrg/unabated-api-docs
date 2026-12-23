# Changelog

## Kalshi contracts and fair prices

- Kalshi lines and alternates carry `kalshi`, the market ticker and side behind the line, on the REST odds board and the stream.
- The REST odds board carries `unabatedPriceAtBook` and `pegModifiedOn` for API access that includes edge data. The stream already sent them.

See [prices, alternates, and links](/guides/odds#prices-alternates-and-links).

## Free partner API and live streaming

- Self-service content partner onboarding and API key management.
- Free odds delayed by at least 15 seconds, with one odds request every five seconds per key across odds endpoints.
- Partner attribution through `utm_campaign` on published Gambly deep links.
- REST subscription creation and signed Server-Sent Events connections for Concierge API and Enterprise API customers.
- One documentation site with Free API, Concierge API, and Enterprise API availability on each endpoint.

For the current contract, use the [API reference](/reference). Discover leagues, sportsbooks, and bet types using the [discovery endpoints](/guides/discovery) rather than historical lists.
