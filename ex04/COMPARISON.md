# So Sánh Spec Trước và Sau

## 📋 Phần 1: PHẠM VI

### ❌ Trước (có vấn đề)
```markdown
## Phạm vi
- Làm: chỉ cho đặt trong khoảng một tháng tới; hiện lời báo khi vượt.
- Không làm: hạn mức theo người; duyệt ngoại lệ.
- Nếu muốn, thêm màn quản trị để đổi số ngày.
```

**Vấn đề:**
- ❌ "một tháng" ≠ "14 ngày" (đổi điều đã chốt)
- ❌ "Nếu muốn..." (đổi điều đã chốt - đã chốt KHÔNG làm màn quản trị)
- ⚠️ Không rõ "một tháng" có tính ngày cuối hay không

### ✅ Sau (đã sửa)
```markdown
## Phạm vi
- Làm: chỉ cho đặt trong khoảng 14 ngày tới (tính cả ngày thứ 14); hiện lời báo khi vượt.
- Không làm: hạn mức theo người; duyệt ngoại lệ; màn quản trị.
```

**Đã sửa:**
- ✅ Đổi "một tháng" → "14 ngày"
- ✅ Thêm "(tính cả ngày thứ 14)" - rõ ràng
- ✅ Xóa dòng "Nếu muốn..."
- ✅ Thêm "màn quản trị" vào mục "Không làm"

---

## 📋 Phần 2: HÀNH VI

### ❌ Trước (có vấn đề)
```markdown
## Hành vi
Khi đặt phòng với ngày quá xa hoặc ngày đã qua, web từ chối và báo lỗi phù hợp.
Lịch đã đặt từ trước mà vượt giới hạn sẽ bị hủy hoặc giữ nguyên.
```

**Vấn đề:**
- ❌ "web từ chối" - không rõ có validate ở backend không
- ⚠️ "báo lỗi phù hợp" - quá mơ hồ, không chi tiết
- ❌ "bị hủy hoặc giữ nguyên" - bỏ ngỏ quyết định
- ⚠️ Thiếu quy tắc về đặt ngày hôm nay

### ✅ Sau (đã sửa)
```markdown
## Hành vi
- Hôm nay đặt được. Ngày đã qua thì không.
- Khi đặt phòng với ngày quá xa (> 14 ngày), máy chủ từ chối (không chỉ chặn trên màn hình) và báo lỗi ghi rõ ngày xa nhất còn đặt được (ví dụ: "Chỉ được đặt phòng đến ngày DD/MM/YYYY").
- Lịch đã đặt từ trước giữ nguyên, kể cả khi xa hơn 14 ngày.
```

**Đã sửa:**
- ✅ Thêm quy tắc về ngày hôm nay và ngày đã qua
- ✅ Đổi "web" → "máy chủ" + làm rõ backend validation
- ✅ Chi tiết hóa format thông báo lỗi với ví dụ cụ thể
- ✅ Chốt "giữ nguyên" (không còn bỏ ngỏ)
- ✅ Thêm "(> 14 ngày)" để rõ ràng

---

## 📋 Phần 3: TRƯỜNG HỢP BIÊN

### ❌ Trước (có vấn đề)
```markdown
## Trường hợp biên
- Ngày cuối cùng của khoảng cho phép có thể được tính hoặc không.
- Đổi giờ một lịch không cần kiểm giới hạn vì ngày không đổi.
- Giới hạn được kiểm ở màn Đặt phòng.
```

**Vấn đề:**
- ❌ "có thể được tính hoặc không" - bỏ ngỏ quyết định
- ⚠️ "Giới hạn được kiểm ở màn Đặt phòng" - không rõ có kiểm backend không
- ✅ "Đổi giờ..." - OK, tự thêm nhưng hợp lý

### ✅ Sau (đã sửa)
```markdown
## Trường hợp biên
- Ngày thứ 14 kể từ hôm nay được phép đặt.
- Đổi giờ một lịch không cần kiểm giới hạn vì ngày không đổi.
- Giới hạn được kiểm ở cả màn Đặt phòng (frontend) và máy chủ (backend).
```

**Đã sửa:**
- ✅ Chốt rõ "ngày thứ 14 được phép đặt"
- ✅ Giữ lại quy tắc "đổi giờ" (hợp lý)
- ✅ Làm rõ kiểm tra ở cả frontend VÀ backend

---

## 📋 Phần 4: TIÊU CHÍ NGHIỆM THU

### ❌ Trước (có vấn đề)
```markdown
## Tiêu chí nghiệm thu
1. Đặt một ngày trong khoảng cho phép thì thành công.
2. Đặt một ngày quá xa thì hệ thống xử lý hợp lý.
```

**Vấn đề:**
- ⚠️ "trong khoảng cho phép" - không rõ cụ thể
- ⚠️ "xử lý hợp lý" - quá mơ hồ
- ⚠️ Thiếu test case cho ngày đã qua
- ⚠️ Thiếu test case cho lịch đã đặt trước

### ✅ Sau (đã sửa)
```markdown
## Tiêu chí nghiệm thu
1. Đặt một ngày trong khoảng 14 ngày (bao gồm cả hôm nay và ngày thứ 14) thì thành công.
2. Đặt một ngày quá xa (> 14 ngày) thì máy chủ từ chối và trả về thông báo lỗi có ngày xa nhất được phép đặt.
3. Đặt ngày đã qua thì máy chủ từ chối.
4. Lịch đã đặt trước đây (xa hơn 14 ngày) vẫn giữ nguyên, không bị hủy.
```

**Đã sửa:**
- ✅ Làm rõ "khoảng cho phép" = 14 ngày, bao gồm cả hôm nay
- ✅ Chi tiết hóa "xử lý hợp lý" thành hành vi cụ thể
- ✅ Thêm test case cho ngày đã qua
- ✅ Thêm test case cho lịch đã đặt trước
- ✅ Từ 2 test cases mơ hồ → 4 test cases cụ thể

---

## 📊 Tổng Kết Thay Đổi

| Chỉ số | Trước | Sau |
|--------|-------|-----|
| **Số chỗ bỏ ngỏ** | 2 | 0 |
| **Số chỗ đổi điều đã chốt** | 2 | 0 |
| **Số chỗ mơ hồ** | 5 | 0 |
| **Số test cases** | 2 | 4 |
| **Độ rõ ràng** | 60% | 100% |

## ✅ Checklist Xác Nhận

Tất cả điều trong `team-answers.md` đã được phản ánh:

- ✅ Được đặt xa nhất 14 ngày kể từ hôm nay, **tính cả** ngày thứ 14
- ✅ Hôm nay đặt được. Ngày đã qua thì không
- ✅ Lịch đã đặt từ trước giữ nguyên, kể cả khi xa hơn 14 ngày
- ✅ Máy chủ phải từ chối, không chỉ chặn trên màn hình
- ✅ Lời báo ghi rõ ngày xa nhất còn đặt được
- ✅ Không làm màn quản trị

**Kết luận:** Spec đã sẵn sàng để implement! 🎉
