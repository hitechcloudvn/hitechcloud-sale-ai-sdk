<p align="center"><img src="images/banner-en.png" alt="HiTechCloud Sale AI SDK"></p>

# HiTechCloud Sale AI SDK: showcase

**English** · [Tiếng Việt](SHOWCASE.vi.md) · [Back to README](../../README.md)

Manage sales chatbots, flows, broadcasts and orders of Sale AI from code.

Download: [PowerPoint](hitechcloud-sale-ai-sdk-en.pptx) · [PDF](hitechcloud-sale-ai-sdk-en.pdf)

## From clicking in a console to code

| Before | With this project |
| --- | --- |
| The same bot is rebuilt by hand for every page | Create bots, flows and keywords from a script |
| Orders stay inside the chat window | Read and update orders through the API |
| The bot keeps talking when a person should answer | Hand the conversation over to a person |

## Areas of the API

<img src="images/features-en.png" alt="Flows and keywords; Messages; AI assistant; Subscribers; Products and orders; Signed webhooks">

## How a bot reaches a customer

<img src="images/flow-en.png" alt="Create the bot → Build the flow → Talk → Close the order">

## One folder per language

| Part | What it does |
| --- | --- |
| Node.js / TypeScript | sdk/nodejs, Node.js 18 or newer |
| Python | sdk/python, Python 3.8 or newer |
| PHP | sdk/php, PHP 8.0 or newer |
| Go | sdk/go, Go 1.21 or newer |
| Java | sdk/java, Java 11 or newer |
| mcp, openapi.json | MCP server for AI assistants and the API specification |

## Try it on the sandbox

1. Get a token for sale-ai-sandbox.hitechcloud.vn
2. Install the SDK from this repository
3. List your bots and send a message to a test subscriber

```bash
R=https://github.com/hitechcloudvn/hitechcloud-sale-ai-sdk
git clone $R sale-ai && pip install ./sale-ai/sdk/python
export SALE_AI_TOKEN=... PAGE_TOKEN=...
python3 - <<'PY'
import os
from hitechcloud_sale_ai import SaleAI
client = SaleAI(token=os.environ["SALE_AI_TOKEN"])
print(client.bots.list())
client.messages.send_text("bot_7c1a9f2e", "sub_2a9b8c7d", "Hi!",
    page_access_token=os.environ["PAGE_TOKEN"])
PY
```

## Good to know

- **Not on public registries yet.** Install from the git tag or build from source; the README lists the command for each language
- **Two tokens.** Channel operations need X-Page-Access-Token next to the bearer token
- **Only message people who agreed.** Broadcasts must follow the rules of each network

## Deck preview

[<img src="images/deck-en.png" alt="Deck preview">](hitechcloud-sale-ai-sdk-en.pdf)
