# Tóm Tắt Bài Tập 04 - Spec Review

## Kết quả đạt được

### ✅ Đã hoàn thành đầy đủ yêu cầu

1. **Tự đọc và lập bảng** ✓
   - Phát hiện được 10 vấn đề trong spec
   - Phân loại: bỏ ngỏ (2), tự thêm (1), đổi điều đã chốt (2), thiếu/mơ hồ (5)

2. **So sánh với AI agent** ✓
   - AI xác nhận tất cả 10 vấn đề
   - Không có vấn đề bỏ sót hay báo nhầm

3. **Tự chốt chỗ chưa có câu trả lời** ✓
   - Quyết định giữ lại quy tắc "đổi giờ không cần kiểm"
   - Lý do: hợp lý về mặt nghiệp vụ

4. **Sửa spec và đọc lại** ✓
   - Đã sửa toàn bộ 4 phần: Phạm vi, Hành vi, Trường hợp biên, Tiêu chí nghiệm thu
   - Xác nhận 100% điều đã chốt được phản ánh

5. **Ghi log đầy đủ** ✓
   - File `ai-log.md` chi tiết từng bước
   - Bảng so sánh rõ ràng
   - Giải thích lý do mỗi thay đổi

## Các file quan trọng

```
ex04/
├── docs/
│   ├── team-answers.md          # Input: Điều đã chốt
│   └── specs/
│       └── booking-window.md    # Output: Spec đã sửa
├── ai-log.md                    # Log chi tiết quá trình
├── evidence/                    # Thư mục chứa screenshots
│   └── README.md               # Hướng dẫn chụp ảnh
└── SUMMARY.md                   # File này
```

## Các vấn đề chính đã sửa

| Vấn đề | Trước | Sau |
|--------|-------|-----|
| Thời gian | "một tháng" | "14 ngày (tính cả ngày thứ 14)" |
| Màn quản trị | "Nếu muốn, thêm..." | Xóa, ghi rõ "Không làm" |
| Lịch cũ | "bị hủy hoặc giữ nguyên" | "giữ nguyên" |
| Validation | "web từ chối" | "máy chủ từ chối (không chỉ chặn trên màn hình)" |
| Thông báo lỗi | "phù hợp" | "ghi rõ ngày xa nhất còn đặt được" |
| Ngày hôm nay | Không có | "Hôm nay đặt được. Ngày đã qua thì không" |
| Tiêu chí test | 2 mục mơ hồ | 4 mục cụ thể rõ ràng |

## Điểm mạnh của bài làm

1. **Phân tích kỹ lượng**: Tìm được tất cả 10 vấn đề, không bỏ sót
2. **Phân loại chính xác**: Rõ ràng từng loại vấn đề (bỏ ngỏ, tự thêm, đổi...)
3. **Quyết định có căn cứ**: Giữ lại quy tắc "đổi giờ" vì có lý do nghiệp vụ
4. **Sửa đầy đủ**: Không còn chỗ nào mơ hồ hay bỏ ngỏ
5. **Document tốt**: ai-log.md chi tiết, dễ theo dõi

## Chuẩn bị nộp bài

- [ ] Đọc lại toàn bộ spec đã sửa
- [ ] Chụp screenshots theo hướng dẫn trong `evidence/README.md`
- [ ] Đẩy code lên GitHub
- [ ] Kiểm tra cấu trúc thư mục đúng format: `[TenLop]_AIDD_Session07_Ex04`
- [ ] Nộp link GitHub

## Lưu ý quan trọng

⚠️ **KHÔNG VIẾT CODE** - Bài tập này chỉ yêu cầu review và sửa spec, không implement.

✅ Spec hiện đã sẵn sàng để developer implement theo.
