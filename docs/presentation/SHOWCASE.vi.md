<p align="center"><img src="images/banner-vi.png" alt="SDK HiTechCloud Sale AI"></p>

# Showcase: SDK HiTechCloud Sale AI

[English](SHOWCASE.md) · **Tiếng Việt** · [Về README](../../README.vi.md)

Quản lý chatbot bán hàng, kịch bản, broadcast và đơn hàng Sale AI bằng mã.

Tải về: [PowerPoint](hitechcloud-sale-ai-sdk-vi.pptx) · [PDF](hitechcloud-sale-ai-sdk-vi.pdf)

## Từ bấm trên giao diện sang viết mã

| Trước đây | Với dự án này |
| --- | --- |
| Dựng lại cùng một bot bằng tay cho từng trang | Tạo bot, kịch bản, từ khoá bằng script |
| Đơn hàng nằm lại trong khung chat | Đọc và cập nhật đơn qua API |
| Bot vẫn trả lời khi cần người thật | Bàn giao hội thoại cho nhân viên |

## Các mảng của API

<img src="images/features-vi.png" alt="Kịch bản và từ khoá; Tin nhắn; Trợ lý AI; Người theo dõi; Sản phẩm và đơn; Webhook có ký">

## Bot tới khách hàng ra sao

<img src="images/flow-vi.png" alt="Tạo bot → Dựng kịch bản → Trò chuyện → Chốt đơn">

## Mỗi ngôn ngữ một thư mục

| Thành phần | Nhiệm vụ |
| --- | --- |
| Node.js / TypeScript | sdk/nodejs, Node.js 18 trở lên |
| Python | sdk/python, Python 3.8 trở lên |
| PHP | sdk/php, PHP 8.0 trở lên |
| Go | sdk/go, Go 1.21 trở lên |
| Java | sdk/java, Java 11 trở lên |
| mcp, openapi.json | Máy chủ MCP cho trợ lý AI và đặc tả API |

## Thử trên sandbox

1. Lấy token cho sale-ai-sandbox.hitechcloud.vn
2. Cài SDK từ kho mã này
3. Lấy danh sách bot và gửi tin cho một tài khoản thử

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

## Điều cần biết

- **Chưa có trên registry công khai.** Cài từ git tag hoặc build từ mã nguồn; README ghi lệnh cho từng ngôn ngữ
- **Hai loại token.** Thao tác trên kênh cần X-Page-Access-Token bên cạnh bearer token
- **Chỉ nhắn cho người đã đồng ý.** Broadcast phải theo quy định của từng nền tảng

## Xem trước bài giới thiệu

[<img src="images/deck-vi.png" alt="Xem trước bài giới thiệu">](hitechcloud-sale-ai-sdk-vi.pdf)
