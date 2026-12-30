<p align="center"><img src="docs/presentation/images/banner-en.png" alt="HiTechCloud Sale AI SDK: Manage sales chatbots, flows, broadcasts and orders of Sale AI from code"></p>

# HiTechCloud Sale AI SDK

**English** · [Tiếng Việt](README.vi.md)

Client libraries for HiTechCloud Sale AI, a sales chatbot platform for Facebook Messenger, Instagram, Zalo and websites. Developers use them to create bots and flows, send messages, train the assistant and take orders out of a conversation. Requests need a bearer token; channel operations also need the access token of the page.

**Showcase**: [features, flow, components](docs/presentation/SHOWCASE.md) · **Overview deck**: [PowerPoint](docs/presentation/hitechcloud-sale-ai-sdk-en.pptx), [PDF](docs/presentation/hitechcloud-sale-ai-sdk-en.pdf)

<p align="center"><img src="docs/presentation/images/features-en.png" alt="Areas of the API: Flows and keywords; Messages; AI assistant; Subscribers; Products and orders; Signed webhooks"></p>

## How it works

<p align="center"><img src="docs/presentation/images/flow-en.png" alt="Create the bot → Build the flow → Talk → Close the order"></p>

## API at a glance

[![CI](https://github.com/hitechcloudvn/hitechcloud-sale-ai-sdk/actions/workflows/ci.yml/badge.svg)](https://github.com/hitechcloudvn/hitechcloud-sale-ai-sdk/actions/workflows/ci.yml)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

| Item | Value |
|---|---|
| Production | `https://sale-ai.hitechcloud.vn` |
| Sandbox | `https://sale-ai-sandbox.hitechcloud.vn` |
| Base path | `/api/v1` |
| Authentication | `Authorization: Bearer <token>`, plus `X-Page-Access-Token` for channel operations |
| Webhook signature | `X-SaleAI-Signature` (HMAC-SHA256) |

## What the SDK covers

- Full CRUD: bots, flows (+blocks), keywords, sequences (+steps), broadcasts,
  subscribers (+tags/custom-fields/notes), tags, segments, products, orders,
  comment-rules, widgets, AI intents, knowledge base, users, roles, webhooks.
- Rich message sending: text, image, file, quick-reply, button, carousel.
- AI assistant: configuration, training, suggested replies, human handover.
- Unified inbox (conversations/inbox), analytics, settings.
- HMAC-SHA256 webhook signature verification helpers in all 5 languages.
- Page access token handling and automatic retry for `429`/`5xx`.

## Install

The packages are not on npm, PyPI, Packagist or Maven Central yet, so the short commands you may find in older pages do not work. Install from this repository:

| Language | How |
|---|---|
| Python 3.8+ | `pip install "hitechcloud-sale-ai @ git+https://github.com/hitechcloudvn/hitechcloud-sale-ai-sdk@v1.0.1#subdirectory=sdk/python"` |
| Go 1.21+ | `go get github.com/hitechcloudvn/hitechcloud-sale-ai-sdk/sdk/go@v1.0.1` |
| Node.js 18+ | clone, then `cd sdk/nodejs && npm install && npm run build`, and `npm install /path/to/sdk/nodejs` in your project (`@hitechcloudvn/sale-ai-sdk`) |
| PHP 8.0+ | `composer config repositories.hitechcloud path /path/to/sdk/php && composer require "hitechcloudvn/sale-ai-sdk:*@dev"` |
| Java 11+ | `mvn install` in `sdk/java`, then use `vn.hitechcloud:sale-ai-sdk:1.0.0` |

## Quick start

```python
from hitechcloud_sale_ai import SaleAI

client = SaleAI(token="YOUR_TOKEN")
bots = client.bots.list()
client.messages.send_text("bot_7c1a9f2e", "sub_2a9b8c7d", "Hello!",
                          page_access_token="PAGE_ACCESS_TOKEN")
```

Examples for the other languages: [`examples/`](examples).

## Documentation

- [Getting started](docs/getting-started.md)
- [Authentication](docs/authentication.md)
- [API reference](docs/api-reference.md)
- [Error handling](docs/error-handling.md)
- [Pagination and rate limits](docs/rate-limiting.md)
- [OpenAPI specification](openapi.json)

## MCP server

[`mcp/`](mcp/README.md) holds a Node.js server that gives an AI assistant a small set of tools for this API. It runs on your machine with your own credentials.

## Development

```bash
(cd sdk/python && pip install -e ".[dev]" && pytest -q)
(cd sdk/nodejs && npm install && npm run build)
(cd sdk/go && go vet ./... && go test ./...)
```

CI also validates `openapi.json` and checks the PHP and Java SDKs.

## License

MIT, see [LICENSE](LICENSE). © HiTechCloud Vietnam

## Project documents

[License](LICENSE) · [Security policy](SECURITY.md) · [Contributing](CONTRIBUTING.md) · [Code of conduct](CODE_OF_CONDUCT.md) · [Support](SUPPORT.md) · [Changelog](CHANGELOG.md)
