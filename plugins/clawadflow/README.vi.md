![ClawAdFlow](assets/logo.png)

# ClawAdFlow

Làm quảng cáo cho sản phẩm của bạn bằng cách nhắn cho Claude. Từ ảnh sản phẩm, ClawAdFlow làm ra ảnh quảng cáo có tiêu đề đúng dấu, video ngắn, giọng đọc tiếng Việt và tiếng Anh, phụ đề và lời quảng cáo. ClawAdFlow cũng đọc được một quảng cáo có sẵn rồi gợi ý nên thử gì tiếp.

*[English](README.md)*

## Bạn có thể nhờ

- "Đây là ảnh sản phẩm của tôi. Làm một quảng cáo vuông, tiêu đề *Tỉnh táo cả ngày*, có nút *Mua ngay*."
- "Thử ba tiêu đề khác nhau trên ảnh đó."
- "Đọc giúp tôi câu này: Giảm 30% trong tuần này, chỉ còn 249.000đ."
- "Làm một video dọc 4 giây từ ảnh sản phẩm. Báo giá cho tôi trước."
- "Thêm phụ đề cho video này, sửa lại tên thương hiệu nếu bị sai."
- "Đọc quảng cáo này rồi cho tôi biết nó nói gì, thiếu gì và nên thử gì."

## Cài đặt

Trong Claude Code:

```
/plugin marketplace add ClawAdFlow/clawadflow-marketplace
/plugin install clawadflow@clawadflow-marketplace
```

Sau đó gõ `/mcp`, chọn `clawadflow` và đăng nhập bằng Google hoặc email. Lúc đăng nhập, bạn chọn kết nối này được tiêu tối đa bao nhiêu credit.

Nếu app Claude của bạn chưa có plugin, hãy thêm một connector với địa chỉ `https://clawadflow.com/mcp`. Bạn có đủ công cụ, chỉ thiếu các hướng dẫn dưới đây.

## Các hướng dẫn đi kèm

| Tên | Dùng khi |
|---|---|
| `start` | Bắt đầu, xem credit, màu và logo thương hiệu, ngân sách từng chiến dịch |
| `ad-image` | Ảnh quảng cáo, nhiều tiêu đề, kích thước từng vị trí, nhân vật dùng lại |
| `ad-video` | Video ngắn, video quảng cáo có lời đọc, chữ chuyển động, phim nhiều cảnh |
| `voice-and-sound` | Giọng đọc, nhạc, hiệu ứng âm thanh, lồng tiếng |
| `edit-video` | Cắt, ghép, đổi khung hình, phụ đề, cắt đoạn ngắn từ bản ghi dài |
| `copy-and-testing` | Lời quảng cáo, đọc một quảng cáo có sẵn, báo cáo bạn đã nhập, kế hoạch thử |

## Chi phí

Làm và sửa ảnh, video, âm thanh thì tốn credit. Claude báo giá trước. Video AI chỉ chạy khi bạn duyệt. Việc bị lỗi thì không mất credit. Credit mua trên trang web, không công cụ nào tự trừ tiền của bạn được.

## Plugin chạy gì và gửi gì

- Plugin chỉ gồm các file chữ và hai tấm ảnh. Không có đoạn mã nào chạy trên máy bạn.
- Plugin nối Claude tới một máy chủ duy nhất, `https://clawadflow.com/mcp`. Bạn đăng nhập ở đó; plugin không giữ khoá hay mật khẩu.
- Máy chủ chỉ nhận những gì cần cho việc bạn nhờ: lời bạn viết và file bạn chọn tải lên.
- Một số việc chạy trên dịch vụ AI làm việc cho chúng tôi. Họ nhận lời và file của việc đó, không nhận tên hay email của bạn.
- File nằm trong thư viện của bạn tới khi bạn xoá. Chi tiết: [quyền riêng tư](https://clawadflow.com/privacy).

## Giới hạn

ClawAdFlow không tự đăng quảng cáo và không đổi ngân sách quảng cáo. Không ghép mặt. Chỉ sao chép giọng của chính bạn, từ bản ghi của bạn, sau khi bạn xác nhận trên trang web. Kết quả là bản nháp: hãy xem lại thông tin, giá và hình trước khi đăng.

## Khi gặp trục trặc

- **Claude báo không thấy công cụ.** Gõ `/mcp`, chọn `clawadflow` rồi đăng nhập lại.
- **"This connection reached its 30-day credit budget."** Kết nối đã dùng hết hạn mức bạn chọn lúc đăng nhập. Mở trang **Kết nối** trên clawadflow.com và bấm **Đổi hạn mức**, không cần kết nối lại.
- **Link tải không mở được.** Link có hạn khoảng 15 phút. Nhờ Claude lấy lại file.
- **Việc khác.** Nhắn Claude "gửi góp ý cho ClawAdFlow", hoặc xem trang [trợ giúp](https://clawadflow.com/support).

[Điều khoản](https://clawadflow.com/terms) · [Quyền riêng tư](https://clawadflow.com/privacy) · [Trợ giúp](https://clawadflow.com/support)
