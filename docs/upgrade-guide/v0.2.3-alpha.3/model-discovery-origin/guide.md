---
kind: upgrade-guide
description: "Model discovery refuses redirects and scopes saved credentials to the configured origin."
---

# Model discovery endpoint changes

English | [中文](guide.zh.md)

## Change

Model discovery refuses HTTP redirects and does not send a route's saved key or headers to a different origin. Previously discovery followed redirects and used saved credentials for the draft endpoint.

## Migration

1. Set the route's `baseURL` in `cordis.patch.yml` to the final endpoint, and remove any redirect from its model-listing route.
2. Fetch available models in the Models page and confirm the provider returns its list. If the endpoint needs a new key, enter it on that page.
