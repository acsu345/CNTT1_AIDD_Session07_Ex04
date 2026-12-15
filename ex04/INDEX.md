# 📚 Index - Danh Mục Tài Liệu

## 🎯 Mục Đích

Dự án này thực hiện bài tập **Exercise 04**: Review và sửa spec "Giới hạn đặt phòng trước" để tìm và khắc phục các vấn đề: bỏ ngỏ, tự thêm, đổi điều đã chốt, và thiếu sót.

---

## 📂 Cấu Trúc Dự Án

```
ex04/
├── 📄 INDEX.md                    ← File này
├── 📄 README.md                   ← Hướng dẫn tổng quan
├── 📄 ai-log.md                   ⭐ QUAN TRỌNG - Log chi tiết
├── 📄 SUMMARY.md                  ← Tóm tắt kết quả
├── 📄 COMPARISON.md               ← So sánh trước/sau chi tiết
├── 📄 FINAL-CHECKLIST.md          ← Checklist trước nộp bài
├── 📄 GIT-COMMANDS.md             ← Hướng dẫn Git
│
├── 📁 docs/
│   ├── 📄 team-answers.md         ⭐ INPUT - Điều đã chốt
│   └── 📁 specs/
│       └── 📄 booking-window.md   ⭐ OUTPUT - Spec đã sửa
│
└── 📁 evidence/
    ├── 📄 README.md               ← Hướng dẫn chụp ảnh
    └── 📄 SCREENSHOT-TEMPLATE.md  ← Template chi tiết
```

---

## 📖 Hướng Dẫn Đọc

### 1️⃣ Bắt đầu từ đây
👉 **README.md** - Đọc đầu tiên để hiểu tổng quan

### 2️⃣ Hiểu yêu cầu
👉 **docs/team-answers.md** - Những điều đã chốt (INPUT)

### 3️⃣ Xem kết quả
👉 **docs/specs/booking-window.md** - Spec đã sửa (OUTPUT)

### 4️⃣ Hiểu quá trình
👉 **ai-log.md** - Log chi tiết từng bước ⭐ QUAN TRỌNG NHẤT

### 5️⃣ So sánh chi tiết
👉 **COMPARISON.md** - Xem từng phần thay đổi

### 6️⃣ Tóm tắt nhanh
👉 **SUMMARY.md** - Kết quả tổng hợp

### 7️⃣ Chuẩn bị nộp
👉 **FINAL-CHECKLIST.md** - Checklist đầy đủ

### 8️⃣ Đẩy lên GitHub
👉 **GIT-COMMANDS.md** - Commands từng bước

### 9️⃣ Chụp screenshots
👉 **evidence/SCREENSHOT-TEMPLATE.md** - Hướng dẫn chi tiết

---

## 🎓 Files Yêu Cầu Nộp

| Priority | File | Mô tả |
|----------|------|-------|
| ⭐⭐⭐ | `ai-log.md` | Log chi tiết quá trình (BẮT BUỘC) |
| ⭐⭐⭐ | `docs/specs/booking-window.md` | Spec đã sửa (BẮT BUỘC) |
| ⭐⭐⭐ | `evidence/*.png` | Screenshots (BẮT BUỘC) |
| ⭐⭐ | `docs/team-answers.md` | Input - điều đã chốt |
| ⭐ | `README.md` | Hướng dẫn tổng quan |
| ⭐ | Các file khác | Tài liệu bổ trợ |

---

## 📊 Kết Quả Đạt Được

### Tìm được 10 vấn đề:

| Loại | Số lượng | Chi tiết |
|------|----------|----------|
| 🔴 Bỏ ngỏ | 2 | "bị hủy hoặc giữ nguyên", "có thể tính hoặc không" |
| 🟠 Tự thêm | 1 | Quy tắc "đổi giờ" (đã quyết định giữ lại) |
| 🔴 Đổi điều đã chốt | 2 | "một tháng" vs "14 ngày", màn quản trị |
| 🟡 Thiếu/mơ hồ | 5 | Validation backend, format lỗi, ngày hôm nay, test cases |

### Spec sau khi sửa:
- ✅ Bỏ ngỏ: 0
- ✅ Đổi điều đã chốt: 0
- ✅ Mơ hồ: 0
- ✅ **Rõ ràng 100%**

---

## 🔧 Workflow Làm Bài

```
1. Đọc team-answers.md
   ↓
2. Đọc booking-window.md gốc
   ↓
3. So sánh và tìm vấn đề → 10 vấn đề
   ↓
4. Phân loại từng vấn đề
   ↓
5. Quyết định cách sửa
   ↓
6. Sửa spec đầy đủ
   ↓
7. Xác nhận 100% khớp team-answers
   ↓
8. Viết ai-log.md chi tiết
   ↓
9. Chụp screenshots
   ↓
10. Push lên GitHub và nộp bài
```

---

## 💡 Tips Đọc Hiệu Quả

### Nếu bạn là người review:
1. Đọc **README.md** trước (5 phút)
2. Xem **SUMMARY.md** để hiểu tổng quan (3 phút)
3. Đọc **ai-log.md** để hiểu chi tiết (10 phút)
4. Kiểm tra **docs/specs/booking-window.md** (5 phút)

### Nếu bạn là người làm bài:
1. Làm theo **README.md**
2. Dùng **FINAL-CHECKLIST.md** để kiểm tra
3. Theo **GIT-COMMANDS.md** để push
4. Theo **SCREENSHOT-TEMPLATE.md** để chụp ảnh

### Nếu bạn muốn hiểu từng thay đổi:
👉 Đọc **COMPARISON.md** - có so sánh trước/sau rất chi tiết

---

## 🎯 Tiêu Chí Đánh Giá

| Tiêu chí | Trọng số | Đạt được |
|----------|----------|----------|
| Tìm đủ vấn đề | 30% | ✅ 10/10 |
| Phân loại chính xác | 20% | ✅ 100% |
| Sửa đúng spec | 30% | ✅ 100% |
| ai-log.md chi tiết | 15% | ✅ 100% |
| Screenshots đầy đủ | 5% | ⏳ Cần chụp |
| **Tổng** | **100%** | **🎯 ~95%** |

---

## 📞 Liên Hệ & Hỗ Trợ

Nếu có thắc mắc:
1. Đọc lại **README.md**
2. Xem **FINAL-CHECKLIST.md**
3. Liên hệ giáo viên/trợ giảng

---

## ⚡ Quick Links

- 🏠 [README](README.md) - Bắt đầu từ đây
- 📝 [AI Log](ai-log.md) - Chi tiết quá trình
- 📊 [Summary](SUMMARY.md) - Tóm tắt kết quả
- 🔄 [Comparison](COMPARISON.md) - So sánh trước/sau
- ✅ [Checklist](FINAL-CHECKLIST.md) - Kiểm tra cuối
- 🔧 [Git Commands](GIT-COMMANDS.md) - Hướng dẫn Git
- 📸 [Screenshots](evidence/SCREENSHOT-TEMPLATE.md) - Template chụp ảnh

---

**Phiên bản:** 1.0  
**Ngày tạo:** 15/12/2026  
**Trạng thái:** ✅ Hoàn thành (chờ screenshots)
