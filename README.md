# TokenGate

API LLM trả trước cho lập trình viên Việt Nam. Nạp bằng chuyển khoản ngân hàng (VietQR),
gọi model qua API tương thích OpenAI, trả tiền theo lượng token thực dùng.

- Trang chủ / đăng ký: https://llm.hce.vn/shop
- Base URL: `https://llm.hce.vn/shop/v1`
- Giá: từ **333₫ / 1 triệu token** (gói 30 ngày), tính cả prompt + completion
- Request lỗi không bị trừ tiền
- Số dư **không hết hạn**

## Endpoint

| Method | Path | Mô tả |
|---|---|---|
| `GET` | `/models` | Danh sách model đang phục vụ |
| `POST` | `/chat/completions` | Chat completion (hỗ trợ stream) |
| `GET` | `/usage` | Token đã dùng, số request và số dư của tài khoản |

## Bắt đầu

1. Đăng ký tại https://llm.hce.vn/shop bằng email + mật khẩu.
2. Vào dashboard, tạo API key (`sk-tg-...`). Key chỉ hiển thị đầy đủ một lần — lưu lại ngay.
3. Nạp tiền (xem bên dưới) rồi gọi API. Có thể thử model ngay trong playground
   trên web trước khi viết code.

### curl

```bash
export TOKENGATE_KEY="sk-tg-..."

curl https://llm.hce.vn/shop/v1/chat/completions \
  -H "Authorization: Bearer $TOKENGATE_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "<model lấy từ /models>",
    "messages": [{"role": "user", "content": "Xin chào"}]
  }'
```

### Python

Dùng SDK `openai` (`pip install openai`), chỉ đổi `base_url`:

```python
import os
from openai import OpenAI

client = OpenAI(
    base_url="https://llm.hce.vn/shop/v1",
    api_key=os.environ["TOKENGATE_KEY"],
)

for m in client.models.list():
    print(m.id)

resp = client.chat.completions.create(
    model="<model lấy từ /models>",
    messages=[{"role": "user", "content": "Xin chào"}],
)
print(resp.choices[0].message.content)
```

Mọi client nhận `base_url` đều dùng được: LangChain, LlamaIndex, Continue, Cline...

## Bảng giá

Bán theo gói thời hạn. Mỗi gói có hạn mức token riêng và hết hạn sau số ngày đã mua.

| Gói | Token | Giá | ₫ / 1 triệu token | Hạn mức / ngày |
|---|---|---|---|---|
| 7 ngày | 10.000.000 | 5.000₫ | 500₫ | ~1,4M |
| 14 ngày | 40.000.000 | 15.000₫ | 375₫ | ~2,9M |
| 30 ngày | 120.000.000 | 40.000₫ | 333₫ | ~4M |

Gói dài hơn: giá mỗi token thấp hơn và hạn mức mỗi ngày cao hơn. Không có phí thuê bao,
không tự động gia hạn. Hết hạn gói thì token còn lại không dùng tiếp được.

Mua nhiều gói cùng lúc: mỗi gói là một khoản riêng, hệ thống trừ gói **hết hạn sớm nhất trước**
(FEFO). Xem chi tiết từng gói ở trang **Mua gói** hoặc qua `GET /v1/usage`.

Request lỗi không bị trừ token.

## Nạp tiền

1. Trong dashboard, mở **Nạp tiền**, chọn gói và bấm tạo đơn.
2. Hệ thống hiện mã VietQR kèm **nội dung chuyển khoản riêng** cho đơn đó.
3. Mở app ngân hàng, quét mã và chuyển **đúng số tiền, đúng nội dung**.
4. SePay gửi webhook về hệ thống, đơn được đánh dấu đã trả và số dư cộng tự động.

Mỗi đơn giữ chỗ **15 phút**; quá hạn thì đơn hết hiệu lực và phải tạo đơn mới.
Chuyển thiếu tiền hoặc sai nội dung sẽ không được cộng tự động — khi đó liên hệ hỗ trợ
kèm mã giao dịch, admin duyệt tay.

## Dashboard

- Đăng ký / đăng nhập bằng email + mật khẩu
- Tạo và thu hồi nhiều API key, mỗi key có nhãn riêng
- Xem token còn lại theo từng gói và hạn sử dụng
- AI Chat: gọi thử model ngay trong trình duyệt, trừ token như API
- Sử dụng: request / token / tỉ lệ lỗi trong 30 ngày, biểu đồ 14 ngày, thống kê theo model
- Thống kê theo model
- Playground gọi thử model ngay trong trình duyệt
- Lịch sử request và lịch sử nạp tiền
- Trang admin duyệt đơn tay khi webhook lỗi

## Mã lỗi

Giới hạn **60 request/phút/key**; vượt hạn mức trả về `429`.

| Mã | Ý nghĩa | Cách xử lý |
|---|---|---|
| `401` | Thiếu hoặc sai API key | Kiểm tra header `Authorization: Bearer sk-tg-...`; key có thể đã bị thu hồi |
| `402` | Hết số dư | Nạp thêm tiền trong dashboard |
| `429` | Vượt 60 request/phút | Chờ rồi thử lại, dùng backoff |
| `502` | Lỗi từ nhà cung cấp model | Thử lại sau; request lỗi không bị trừ tiền |

## Bảo mật và dữ liệu

- Key là thông tin xác thực đầy đủ. Không commit key vào git, không nhúng vào code chạy
  trên client (frontend, app mobile) — gọi qua backend của bạn.
- Đặt key trong biến môi trường hoặc secret manager, không hard-code.
- Lộ key thì thu hồi ngay trong dashboard và tạo key mới.
- Nội dung request được chuyển tới nhà cung cấp model để sinh kết quả. Không gửi dữ liệu
  nhạy cảm (thông tin cá nhân, khoá bí mật, dữ liệu khách hàng) nếu không cần.
- Luôn gọi qua HTTPS; không log header `Authorization`.

## Liên hệ

https://llm.hce.vn/shop
