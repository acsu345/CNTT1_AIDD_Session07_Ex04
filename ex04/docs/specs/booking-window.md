# Spec: Giới hạn đặt phòng trước

## Vấn đề
Có người giữ chỗ trước cả quý rồi không dùng.

## Phạm vi
- Làm: chỉ cho đặt trong khoảng 14 ngày tới (tính cả ngày thứ 14); hiện lời báo khi vượt.
- Không làm: hạn mức theo người; duyệt ngoại lệ; màn quản trị.

## Hành vi
- Hôm nay đặt được. Ngày đã qua thì không.
- Khi đặt phòng với ngày quá xa (> 14 ngày), máy chủ từ chối (không chỉ chặn trên màn hình) và báo lỗi ghi rõ ngày xa nhất còn đặt được (ví dụ: "Chỉ được đặt phòng đến ngày DD/MM/YYYY").
- Lịch đã đặt từ trước giữ nguyên, kể cả khi xa hơn 14 ngày.

## Trường hợp biên
- Ngày thứ 14 kể từ hôm nay được phép đặt.
- Đổi giờ một lịch không cần kiểm giới hạn vì ngày không đổi.
- Giới hạn được kiểm ở cả màn Đặt phòng (frontend) và máy chủ (backend).

## Tiêu chí nghiệm thu
1. Đặt một ngày trong khoảng 14 ngày (bao gồm cả hôm nay và ngày thứ 14) thì thành công.
2. Đặt một ngày quá xa (> 14 ngày) thì máy chủ từ chối và trả về thông báo lỗi có ngày xa nhất được phép đặt.
3. Đặt ngày đã qua thì máy chủ từ chối.
4. Lịch đã đặt trước đây (xa hơn 14 ngày) vẫn giữ nguyên, không bị hủy.
