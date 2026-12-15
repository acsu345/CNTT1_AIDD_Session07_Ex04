# Exercise 04 - Spec Review and Correction

## 📝 Mô Tả Bài Tập

Duyệt một spec về tính năng "Giới hạn đặt phòng trước" để tìm:
- Chỗ bỏ ngỏ quyết định
- Chỗ tự thêm (không có trong team-answers.md)
- Chỗ đổi điều đã chốt
- Chỗ thiếu hoặc mơ hồ

## 📁 Cấu Trúc Thư Mục

```
ex04/
├── README.md                    # File này - hướng dẫn tổng quan
├── SUMMARY.md                   # Tóm tắt kết quả
├── COMPARISON.md                # So sánh chi tiết trước/sau
├── ai-log.md                    # Log chi tiết quá trình (YÊU CẦU NỘP)
├── docs/
│   ├── team-answers.md          # Input: Điều đã chốt
│   └── specs/
│       └── booking-window.md    # Spec đã sửa (YÊU CẦU NỘP)
└── evidence/                    # Screenshots (YÊU CẦU NỘP)
    └── README.md                # Hướng dẫn chụp ảnh
```

## ✅ Checklist Hoàn Thành

### 1. Phân tích và tìm vấn đề ✓
- [x] Đọc `docs/team-answers.md`
- [x] Đọc `docs/specs/booking-window.md`
- [x] Lập bảng so sánh 10 vấn đề
- [x] Phân loại: bỏ ngỏ (2), tự thêm (1), đổi điều đã chốt (2), thiếu/mơ hồ (5)

### 2. So sánh với AI Agent ✓
- [x] AI xác nhận tất cả 10 vấn đề
- [x] Không có vấn đề bỏ sót hay báo nhầm
- [x] Ghi rõ trong `ai-log.md`

### 3. Tự chốt và sửa spec ✓
- [x] Quyết định giữ quy tắc "đổi giờ" với lý do rõ ràng
- [x] Sửa tất cả 4 phần của spec
- [x] Đọc lại và xác nhận 100% phù hợp với team-answers.md

### 4. Tài liệu ✓
- [x] File `ai-log.md` đầy đủ theo mẫu
- [x] File so sánh trực quan
- [x] File tóm tắt kết quả

### 5. Chuẩn bị nộp bài
- [ ] Chụp screenshots (xem `evidence/README.md`)
- [ ] Đẩy code lên GitHub
- [ ] Đảm bảo thư mục có format: `[TenLop]_AIDD_Session07_Ex04`
- [ ] Nộp link GitHub

## 🎯 Kết Quả Đạt Được

### Vấn đề tìm được: 10/10
1. ✅ "một tháng" → sửa thành "14 ngày"
2. ✅ "Nếu muốn, thêm màn quản trị" → xóa
3. ✅ "web từ chối" → "máy chủ từ chối"
4. ✅ "bị hủy hoặc giữ nguyên" → "giữ nguyên"
5. ✅ "có thể được tính hoặc không" → "được phép đặt"
6. ✅ Quy tắc "đổi giờ" → giữ lại (có lý do)
7. ✅ "màn Đặt phòng" → "cả frontend và backend"
8. ✅ "báo lỗi phù hợp" → chi tiết format
9. ✅ Thêm quy tắc về ngày hôm nay
10. ✅ "xử lý hợp lý" → hành vi cụ thể

### Spec sau khi sửa
- ❌ Bỏ ngỏ: 0
- ❌ Đổi điều đã chốt: 0
- ❌ Mơ hồ: 0
- ✅ Rõ ràng 100%
- ✅ Sẵn sàng implement

## 📚 Tài Liệu Tham Khảo

- **ai-log.md**: Log chi tiết từng bước, bảng phân tích
- **COMPARISON.md**: So sánh trước/sau từng phần
- **SUMMARY.md**: Tóm tắt nhanh kết quả
- **evidence/README.md**: Hướng dẫn chụp screenshots

## ⚠️ Lưu Ý Quan Trọng

1. **KHÔNG VIẾT CODE** - Bài này chỉ review và sửa spec
2. Spec phải khớp 100% với `team-answers.md`
3. Không được bỏ ngỏ bất kỳ quyết định nào
4. Mỗi thay đổi phải có lý do rõ ràng

## 🚀 Bước Tiếp Theo

1. Đọc lại toàn bộ spec đã sửa
2. Chụp screenshots theo hướng dẫn
3. Đẩy lên GitHub với format thư mục đúng
4. Nộp link GitHub

---

**Người thực hiện**: [Tên của bạn]  
**Lớp**: [Tên lớp]  
**Ngày hoàn thành**: 15/12/2026
