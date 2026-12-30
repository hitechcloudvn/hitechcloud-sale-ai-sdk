<p align="center"><img src="docs/presentation/images/banner-vi.png" alt="SDK HiTechCloud Sale AI: Quản lý chatbot bán hàng, kịch bản, broadcast và đơn hàng Sale AI bằng mã"></p>

# SDK HiTechCloud Sale AI

[English](README.md) · **Tiếng Việt**

Thư viện gọi HiTechCloud Sale AI, nền tảng chatbot bán hàng cho Facebook Messenger, Instagram, Zalo và website. Lập trình viên dùng để tạo bot và kịch bản, gửi tin, huấn luyện trợ lý và lấy đơn từ hội thoại. Yêu cầu cần bearer token; thao tác trên kênh cần thêm access token của trang.

**Showcase**: [tính năng, luồng xử lý, thành phần](docs/presentation/SHOWCASE.vi.md) · **Bài giới thiệu**: [PowerPoint](docs/presentation/hitechcloud-sale-ai-sdk-vi.pptx), [PDF](docs/presentation/hitechcloud-sale-ai-sdk-vi.pdf)

<p align="center"><img src="docs/presentation/images/features-vi.png" alt="Các mảng của API: Kịch bản và từ khoá; Tin nhắn; Trợ lý AI; Người theo dõi; Sản phẩm và đơn; Webhook có ký"></p>

## Cách hoạt động

<p align="center"><img src="docs/presentation/images/flow-vi.png" alt="Tạo bot → Dựng kịch bản → Trò chuyện → Chốt đơn"></p>

## Tổng quan API

[![CI](https://github.com/hitechcloudvn/hitechcloud-sale-ai-sdk/actions/workflows/ci.yml/badge.svg)](https://github.com/hitechcloudvn/hitechcloud-sale-ai-sdk/actions/workflows/ci.yml)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

| Mục | Giá trị |
|---|---|
| Production | `https://sale-ai.hitechcloud.vn` |
| Sandbox | `https://sale-ai-sandbox.hitechcloud.vn` |
| Tiền tố đường dẫn | `/api/v1` |
| Xác thực | `Authorization: Bearer <token>`, thêm `X-Page-Access-Token` cho thao tác trên kênh |
| Chữ ký webhook | `X-SaleAI-Signature` (HMAC-SHA256) |

## SDK làm được gì

- Tạo, đọc, sửa, xoá: bot, kịch bản (và khối tin), từ khoá, chuỗi tin (và từng bước), broadcast, người theo dõi (nhãn, trường tuỳ chỉnh, ghi chú), nhãn, phân khúc, sản phẩm, đơn hàng, luật bình luận, widget, ý định AI, kho kiến thức, người dùng, vai trò, webhook.
- Gửi tin: chữ, ảnh, tệp, quick reply, nút, carousel.
- Trợ lý AI: cấu hình, huấn luyện, gợi ý trả lời, bàn giao cho nhân viên.
- Hộp thư chung, số liệu và cài đặt.
- Hàm kiểm chữ ký webhook HMAC-SHA256 ở cả năm ngôn ngữ.
- Xử lý page access token và tự thử lại khi gặp `429` hoặc `5xx`.

## Cài đặt

Các gói chưa có trên npm, PyPI, Packagist hay Maven Central nên các lệnh cài ngắn trong tài liệu cũ chưa chạy được. Hãy cài từ kho mã này:

| Ngôn ngữ | Cách cài |
|---|---|
| Python 3.8+ | `pip install "hitechcloud-sale-ai @ git+https://github.com/hitechcloudvn/hitechcloud-sale-ai-sdk@v1.0.1#subdirectory=sdk/python"` |
| Go 1.21+ | `go get github.com/hitechcloudvn/hitechcloud-sale-ai-sdk/sdk/go@v1.0.1` |
| Node.js 18+ | clone kho mã, chạy `cd sdk/nodejs && npm install && npm run build`, rồi `npm install /đường/dẫn/sdk/nodejs` trong dự án của bạn (`@hitechcloudvn/sale-ai-sdk`) |
| PHP 8.0+ | `composer config repositories.hitechcloud path /path/to/sdk/php && composer require "hitechcloudvn/sale-ai-sdk:*@dev"` |
| Java 11+ | `mvn install` trong `sdk/java`, rồi dùng `vn.hitechcloud:sale-ai-sdk:1.0.0` |

## Bắt đầu nhanh

```python
from hitechcloud_sale_ai import SaleAI

client = SaleAI(token="YOUR_TOKEN")
bots = client.bots.list()
client.messages.send_text("bot_7c1a9f2e", "sub_2a9b8c7d", "Chào bạn!",
                          page_access_token="PAGE_ACCESS_TOKEN")
```

Ví dụ cho các ngôn ngữ khác: [`examples/`](examples).

## Tài liệu

- [Bắt đầu nhanh](docs/getting-started.vi.md)
- [Xác thực](docs/authentication.vi.md)
- [Tham chiếu API](docs/api-reference.vi.md)
- [Xử lý lỗi](docs/error-handling.vi.md)
- [Phân trang và giới hạn tần suất](docs/rate-limiting.vi.md)
- [Đặc tả OpenAPI](openapi.json)

## Máy chủ MCP

[`mcp/`](mcp/README.vi.md) là máy chủ Node.js cung cấp cho trợ lý AI một số công cụ gọi API này. Máy chủ chạy trên máy bạn, bằng thông tin xác thực của bạn.

## Phát triển

```bash
(cd sdk/python && pip install -e ".[dev]" && pytest -q)
(cd sdk/nodejs && npm install && npm run build)
(cd sdk/go && go vet ./... && go test ./...)
```

CI còn kiểm tra `openapi.json` và các SDK PHP, Java.

## Giấy phép

MIT, xem [LICENSE](LICENSE). © HiTechCloud Vietnam

## Tài liệu dự án

[Giấy phép](LICENSE) · [Chính sách bảo mật](SECURITY.md) · [Đóng góp](CONTRIBUTING.vi.md) · [Quy tắc ứng xử](CODE_OF_CONDUCT.md) · [Hỗ trợ](SUPPORT.md) · [Nhật ký thay đổi](CHANGELOG.vi.md)
