## P4. Phản biện trang đăng ký học kèm do AI viết

- Mức: Phân tích (nâng cao, bắt buộc khi được giao)
- Mức AI: AI-2 (được nhờ AI giải thích thông báo của công cụ và đề xuất cách sửa; mọi đề xuất phải tự kiểm chứng và ghi vào nhật ký)
- Kiến thức: cả ba lesson của buổi

**Bối cảnh.** Nhóm học đồng đẳng "Kèm Nhau Qua Môn" nhờ trợ lý AI viết trang đăng ký học kèm. Trang trông ổn, bạn Trâm định gửi cho cả khóa. Người đăng ký để lại họ tên, số điện thoại; nhóm cần biết chắc mỗi bạn học trực tiếp hay trực tuyến. Trâm nhờ bạn soát trước.

**Yêu cầu.** Trang `trang-ai.html` có một số vấn đề thuộc phạm vi buổi học; đề không nói bao nhiêu và ở đâu.

Tự tìm lỗi bằng công cụ trước; không dán cả tệp `trang-ai.html` cho AI để nhờ tìm lỗi, chỉ hỏi AI về thông báo đã tìm thấy.

1. Soát bằng ít nhất bốn cách: trình kiểm W3C; điền thử rồi bấm gửi (xem thanh địa chỉ); bấm thử từng nút chọn; ngăn Accessibility của DevTools.
2. Với mỗi vấn đề: chỉ ra dòng, nêu hậu quả với người dùng hoặc với nhóm, sửa trong tệp.
3. Ghi nhật ký giữ - sửa - loại bỏ, ít nhất 6 dòng, trong đó ít nhất 2 dòng "Giữ" cho đoạn đã soát và thấy đúng.

Tệp phát: `P4.zip` (link sẽ gắn trên LMS).

**Đầu vào.** `trang-ai.html` trong thư mục `P4`.

**Đầu ra.** Tệp `trang-ai.html` đã sửa (trình kiểm không lỗi, không cảnh báo) và `nhat_ky.md` theo mẫu, dòng đầu là ví dụ:

| Đoạn mã (dòng) | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|
| `<label for="ho-ten">` và ô `id="ho-ten"` (dòng 24, 25) | Giữ | `for` trùng `id`, nhãn gắn đúng ô | Bấm chữ "Họ tên", con trỏ vào ô |
| ... | Giữ, Sửa hoặc Loại bỏ | ... | Thông báo của công cụ, địa chỉ sau khi gửi, vai trò trong ngăn Accessibility |
