# TokenGate

API LLM trả trước cho lập trình viên Việt Nam. Nạp tiền bằng chuyển khoản ngân hàng,
gọi model qua API tương thích OpenAI, trả tiền theo lượng token thực dùng.

- Trang chủ / đăng ký: https://llm.hce.vn/shop
- Base URL: `https://llm.hce.vn/shop/v1`
- Xác thực: `Authorization: Bearer sk-tg-...`
- Giá: **10.000₫ / 1 triệu token** (prompt + completion)
- Request lỗi không bị trừ tiền

## Endpoint

| Method | Path | Mô tả |
|---|---|---|
| `GET` | `/models` | Danh sách model đang phục vụ |
| `POST` | `/chat/completions` | Chat completion |
| `GET` | `/usage` | Token đã dùng và số dư của key hiện tại |

## Bắt đầu

1. Đăng ký tại https://llm.hce.vn/shop bằng email + mật khẩu.
2. Vào dashboard, tạo API key (`sk-tg-...`). Key chỉ hiển thị đầy đủ một lần — lưu lại ngay.
3. Nạp tiền (xem bên dưới) rồi gọi API.

### curl

```bash
export TOKENGATE_KEY="sk-tg-..."

curl https://llm.hce.vn/shop/v1/models \
  -H "Authorization: Bearer $TOKENGATE_KEY"
```

```bash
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

| Hạng mục | Giá |
|---|---|
| Token | 10.000₫ / 1 triệu token (prompt + completion) |
| Request lỗi | 0₫ |

Không có phí thuê bao. Số dư trừ dần theo token thực tế của mỗi request thành công.

## Nạp tiền

Các gói: **50.000₫ · 100.000₫ · 200.000₫ · 500.000₫**

1. Trong dashboard, chọn gói và bấm nạp.
2. Hệ thống hiện mã VietQR kèm nội dung chuyển khoản riêng.
3. Mở app ngân hàng, quét mã và chuyển **đúng số tiền, đúng nội dung**.
4. SePay nhận webhook và cộng tiền vào tài khoản tự động.

Chuyển sai nội dung hoặc sai số tiền có thể không được cộng tự động — khi đó liên hệ hỗ trợ
kèm mã giao dịch.

## Dashboard

- Đăng ký / đăng nhập bằng email + mật khẩu
- Tạo và thu hồi nhiều API key
- Xem số dư, tổng token đã dùng
- Biểu đồ sử dụng 7 ngày
- Lịch sử request và lịch sử nạp tiền

## Giới hạn

**60 request/phút/key.** Vượt hạn mức trả về `429`.

## Mã lỗi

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
