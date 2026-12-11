---
agent:
  instructions: Use this search API to find relevant content across this site with keywords or natural-language queries, instead of crawling individual pages. Results are returned in Markdown.
  endpoint: https://www.1password.dev/.well-known/search?q={query}
  method: GET
  documentation: https://developers.cloudflare.com/ai-search/how-to/search-for-agents/
---

> ## Documentation Index
> Fetch the complete documentation index at: https://www.1password.dev/llms.txt
> Use this file to discover all available pages before exploring further.

# Legacy Events API

> [!WARNING]
>
> The legacy Events API v1 and v2 endpoints will stop working on June 30, 2027. [Migrate your existing integration to v3](https://www.1password.dev/events-api/v3/migrate-from-v2.md) before that date. For new integrations, [get started with Events API v3](https://www.1password.dev/events-api/v3/get-started.md).

The legacy Events API follows the [OpenAPI 3.0 specification.](https://spec.openapis.org/oas/v3.0.0.html) All requests use HTTPS.

You can use your preferred language and tools for testing and implementing the Events API. The examples in the [API reference](https://www.1password.dev/events-api/v2/reference.md) use [curl](https://curl.se/) on the command line to demonstrate example requests. You can replace the values in any request with your own to receive information about events in your 1Password account.

The API can access data from the last 120 days. If you need to access data from more than 120 days ago, you can [use the audit log in your 1Password account](https://support.1password.com/audit-log/).

## Requirements

Before you can use the 1Password Events API, you'll need to:

* [Sign up for 1Password Business](https://1password.com/pricing/password-manager).
* [Set up an Events Reporting integration](https://www.1password.dev/events-api/v2/get-started.md) in your 1Password account.
* [Create a bearer token](https://www.1password.dev/events-api/v2/authorization.md#step-1-get-a-bearer-token) and select the event features it can access.


## Related topics

- [Set up a legacy Events API integration](https://www.1password.dev/events-api/v2/get-started.md)
- [Authorization](https://www.1password.dev/events-api/v2/authorization.md)
- [Events Api](https://www.1password.dev/events-api.md)
