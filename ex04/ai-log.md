# AI Log - Exercise 04: Spec Review and Correction

## 1. Mục tiêu bài tập
Duyệt spec `booking-window.md` để tìm các vấn đề:
- Chỗ bỏ ngỏ quyết định
- Chỗ tự thêm (không có trong team-answers.md)
- Chỗ đổi điều đã chốt
- Chỗ thiếu hoặc mơ hồ

## 2. Phân tích ban đầu (tự đọc)

### Bảng So Sánh Chi Tiết

| STT | Câu trong spec | Loại | Chốt lại thế nào |
|-----|---------------|------|------------------|
| 1 | "chỉ cho đặt trong khoảng một tháng tới" | **Đổi điều đã chốt** | Phải sửa thành "14 ngày" thay vì "một tháng" |
| 2 | "Nếu muốn, thêm màn quản trị để đổi số ngày." | **Đổi điều đã chốt** | Phải xóa câu này vì đã chốt "Không làm màn quản trị" |
| 3 | "Khi đặt phòng với ngày quá xa hoặc ngày đã qua, web từ chối..." | **Thiếu chi tiết quan trọng** | Phải ghi rõ: "Máy chủ phải từ chối, không chỉ chặn trên màn hình" |
| 4 | "Lịch đã đặt từ trước mà vượt giới hạn sẽ bị hủy hoặc giữ nguyên." | **Bỏ ngỏ** | Phải chốt rõ: "giữ nguyên" |
| 5 | "Ngày cuối cùng của khoảng cho phép có thể được tính hoặc không." | **Bỏ ngỏ** | Phải chốt rõ: "tính cả ngày thứ 14" |
| 6 | "Đổi giờ một lịch không cần kiểm giới hạn vì ngày không đổi." | **Tự thêm** | Quyết định giữ lại vì hợp lý về mặt logic nghiệp vụ |
| 7 | "Giới hạn được kiểm ở màn Đặt phòng." | **Thiếu chi tiết** | Cần thêm: kiểm tra ở cả backend/máy chủ |
| 8 | "báo lỗi phù hợp" | **Thiếu chi tiết** | Phải ghi rõ: "Lời báo ghi rõ ngày xa nhất còn đặt được" |
| 9 | "Hôm nay đặt được. Ngày đã qua thì không." | **Thiếu hoàn toàn** | Cần thêm vào spec |
| 10 | "Đặt một ngày quá xa thì hệ thống xử lý hợp lý." | **Mơ hồ** | Phải ghi rõ hành vi cụ thể |

### Tổng kết phân tích
- **Bỏ ngỏ**: 2 chỗ (STT 4, 5)
- **Tự thêm**: 1 chỗ (STT 6)
- **Đổi điều đã chốt**: 2 chỗ (STT 1, 2)
- **Thiếu/mơ hồ**: 5 chỗ (STT 3, 7, 8, 9, 10)

## 3. Nhận xét từ AI Agent

### Các vấn đề AI tìm thêm được
AI agent xác nhận tất cả 10 vấn đề đã phát hiện ở trên.

### Các vấn đề AI bỏ sót hoặc báo nhầm
Không có. AI agent đồng ý với phân tích ban đầu.

## 4. Quyết định tự chốt

**STT 6 - Đổi giờ không cần kiểm giới hạn:**
- **Quyết định**: Giữ lại
- **Lý do**: Hợp lý về mặt nghiệp vụ. Nếu chỉ đổi giờ mà không đổi ngày, thì ngày đó vẫn trong quá khứ hoặc đã được chốt từ trước, không vi phạm quy tắc "đặt trước tối đa 14 ngày". Việc kiểm tra lại sẽ gây phiền hà không cần thiết.

## 5. Các thay đổi đã thực hiện

### 5.1. Phần "Phạm vi"
**Trước:**
```
- Làm: chỉ cho đặt trong khoảng một tháng tới; hiện lời báo khi vượt.
- Không làm: hạn mức theo người; duyệt ngoại lệ.
- Nếu muốn, thêm màn quản trị để đổi số ngày.
```

**Sau:**
```
- Làm: chỉ cho đặt trong khoảng 14 ngày tới (tính cả ngày thứ 14); hiện lời báo khi vượt.
- Không làm: hạn mức theo người; duyệt ngoại lệ; màn quản trị.
```

**Lý do:**
- Sửa "một tháng" → "14 ngày" (theo team-answers.md)
- Thêm "(tính cả ngày thứ 14)" để rõ ràng
- Xóa dòng "Nếu muốn..." và gộp "màn quản trị" vào mục "Không làm"

### 5.2. Phần "Hành vi"
**Trước:**
```
Khi đặt phòng với ngày quá xa hoặc ngày đã qua, web từ chối và báo lỗi phù hợp.
Lịch đã đặt từ trước mà vượt giới hạn sẽ bị hủy hoặc giữ nguyên.
```

**Sau:**
```
- Hôm nay đặt được. Ngày đã qua thì không.
- Khi đặt phòng với ngày quá xa (> 14 ngày), máy chủ từ chối (không chỉ chặn trên màn hình) và báo lỗi ghi rõ ngày xa nhất còn đặt được (ví dụ: "Chỉ được đặt phòng đến ngày DD/MM/YYYY").
- Lịch đã đặt từ trước giữ nguyên, kể cả khi xa hơn 14 ngày.
```

**Lý do:**
- Thêm quy tắc về đặt ngày hôm nay và ngày đã qua
- Thay "web" → "máy chủ" và làm rõ backend validation
- Chốt "giữ nguyên" thay vì "bị hủy hoặc giữ nguyên"
- Chi tiết hóa format thông báo lỗi

### 5.3. Phần "Trường hợp biên"
**Trước:**
```
- Ngày cuối cùng của khoảng cho phép có thể được tính hoặc không.
- Đổi giờ một lịch không cần kiểm giới hạn vì ngày không đổi.
- Giới hạn được kiểm ở màn Đặt phòng.
```

**Sau:**
```
- Ngày thứ 14 kể từ hôm nay được phép đặt.
- Đổi giờ một lịch không cần kiểm giới hạn vì ngày không đổi.
- Giới hạn được kiểm ở cả màn Đặt phòng (frontend) và máy chủ (backend).
```

**Lý do:**
- Chốt rõ ngày thứ 14 được phép đặt (không bỏ ngỏ)
- Làm rõ kiểm tra ở cả frontend và backend

### 5.4. Phần "Tiêu chí nghiệm thu"
**Trước:**
```
1. Đặt một ngày trong khoảng cho phép thì thành công.
2. Đặt một ngày quá xa thì hệ thống xử lý hợp lý.
```

**Sau:**
```
1. Đặt một ngày trong khoảng 14 ngày (bao gồm cả hôm nay và ngày thứ 14) thì thành công.
2. Đặt một ngày quá xa (> 14 ngày) thì máy chủ từ chối và trả về thông báo lỗi có ngày xa nhất được phép đặt.
3. Đặt ngày đã qua thì máy chủ từ chối.
4. Lịch đã đặt trước đây (xa hơn 14 ngày) vẫn giữ nguyên, không bị hủy.
```

**Lý do:**
- Làm rõ "khoảng cho phép" = 14 ngày
- Chi tiết hóa "xử lý hợp lý" thành hành vi cụ thể
- Thêm test case cho ngày đã qua
- Thêm test case cho lịch đã đặt trước

## 6. Xác nhận cuối cùng

Đã đọc lại toàn bộ spec sau khi sửa. Tất cả các điều trong `team-answers.md` đã được phản ánh đầy đủ:

✅ Được đặt xa nhất 14 ngày kể từ hôm nay, tính cả ngày thứ 14  
✅ Hôm nay đặt được. Ngày đã qua thì không  
✅ Lịch đã đặt từ trước giữ nguyên, kể cả khi xa hơn 14 ngày  
✅ Máy chủ phải từ chối, không chỉ chặn trên màn hình  
✅ Lời báo ghi rõ ngày xa nhất còn đặt được  
✅ Không làm màn quản trị  

## 7. Kết luận

Spec đã được sửa để:
- Loại bỏ tất cả chỗ bỏ ngỏ
- Sửa các chỗ đổi điều đã chốt về đúng
- Bổ sung các chi tiết thiếu
- Làm rõ các phần mơ hồ
- Giữ lại 1 quy tắc tự thêm hợp lý (đổi giờ không cần kiểm)

Spec hiện đã sẵn sàng để implement.
