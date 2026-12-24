![ClawAdFlow](images/logo.png)

# ClawAdFlow cho Claude

**Làm quảng cáo cho sản phẩm của bạn bằng cách nhắn cho Claude.** Gửi ảnh sản phẩm và nói bạn muốn gì. Bạn nhận về ảnh quảng cáo có tiêu đề đúng dấu, video ngắn, giọng đọc tiếng Việt và tiếng Anh, phụ đề và lời quảng cáo.

[clawadflow.com](https://clawadflow.com) · [Cách kết nối](https://clawadflow.com/how-to-connect) · [Hỗ trợ](https://clawadflow.com/support) · [English](README.md)

![Ba quảng cáo làm bằng ClawAdFlow: giày chạy bộ, nến thơm và cà phê đá](images/ads-vi.jpg)

*Làm bằng ClawAdFlow. Các thương hiệu trong ảnh là tên đặt ra.*

## Có gì trong này

Repo này là một marketplace plugin cho Claude, gồm một plugin là [`clawadflow`](plugins/clawadflow/README.vi.md). Plugin mang theo hai thứ:

- **Kết nối tới máy chủ ClawAdFlow**, `https://clawadflow.com/mcp`. Bạn đăng nhập bằng Google hoặc email, không phải chép khoá nào.
- **Sáu bộ hướng dẫn** chỉ cho Claude cách làm từng việc cho tốt.

| Tên | Dùng khi |
|---|---|
| [`start`](plugins/clawadflow/skills/start/SKILL.md) | Bắt đầu, xem credit, màu và logo thương hiệu, ngân sách từng chiến dịch |
| [`ad-image`](plugins/clawadflow/skills/ad-image/SKILL.md) | Ảnh quảng cáo, nhiều tiêu đề, kích thước từng vị trí, nhân vật dùng lại |
| [`ad-video`](plugins/clawadflow/skills/ad-video/SKILL.md) | Video ngắn, video quảng cáo có lời đọc, chữ chuyển động, phim nhiều cảnh |
| [`voice-and-sound`](plugins/clawadflow/skills/voice-and-sound/SKILL.md) | Giọng đọc, nhạc, hiệu ứng âm thanh, lồng tiếng |
| [`edit-video`](plugins/clawadflow/skills/edit-video/SKILL.md) | Cắt, ghép, đổi khung hình, phụ đề, cắt đoạn ngắn từ bản ghi dài |
| [`copy-and-testing`](plugins/clawadflow/skills/copy-and-testing/SKILL.md) | Lời quảng cáo, đọc một quảng cáo có sẵn, báo cáo bạn đã nhập, kế hoạch thử |

## Cài đặt

Trong Claude Code:

```
/plugin marketplace add ClawAdFlow/clawadflow-marketplace
/plugin install clawadflow@clawadflow-marketplace
```

Sau đó gõ `/mcp`, chọn `clawadflow` và đăng nhập.

Nếu app Claude của bạn chưa có plugin, hãy thêm một connector với địa chỉ `https://clawadflow.com/mcp`. Bạn có đủ công cụ, chỉ thiếu các hướng dẫn.

## Thử ngay

- "Đây là ảnh sản phẩm của tôi. Làm một quảng cáo vuông, tiêu đề *Tỉnh táo cả ngày*, có nút *Mua ngay*."
- "Đọc giúp tôi câu này: Giảm 30% trong tuần này, chỉ còn 249.000đ."
- "Làm một video dọc 4 giây từ ảnh sản phẩm. Báo giá cho tôi trước."
- "Đọc quảng cáo này rồi cho tôi biết nó nói gì, thiếu gì và nên thử gì."

## Chi phí, quyền riêng tư và an toàn

- Claude báo giá bằng credit trước khi làm. Video AI chỉ chạy khi bạn duyệt, và việc bị lỗi thì không mất credit.
- Plugin chỉ gồm file chữ và ảnh: không có đoạn mã nào chạy trên máy bạn, không giữ khoá nào.
- ClawAdFlow không tự đăng quảng cáo, không đổi ngân sách quảng cáo và không ghép mặt.
- Máy chủ nhận gì và giữ bao lâu: xem [README của plugin](plugins/clawadflow/README.vi.md#plugin-chạy-gì-và-gửi-gì) và [quyền riêng tư](https://clawadflow.com/privacy).

[Giấy phép MIT](LICENSE) · [Điều khoản](https://clawadflow.com/terms) · [Quyền riêng tư](https://clawadflow.com/privacy)
