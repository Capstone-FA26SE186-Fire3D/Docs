---
phase: 2
title: "Diễn tập một hồ sơ xuyên suốt"
status: pending
priority: P1
dependencies: [1]
---

# Diễn tập một hồ sơ xuyên suốt

## Mục tiêu

Bàn giao một bảng chứng cứ có thể truy ngược tới từng góp ý ngoài gameplay.

Chỉ bắt đầu khi có kết quả đối chứng của giai đoạn 1. Dùng lại Docs #40 cho mô hình và #41 cho UAT. Chỉ bổ sung phần còn thiếu cho Review 3.

## Tệp cần đối chiếu

- `README.md`
- `fire_evacuation_requirements.md`

## Công việc

- [ ] Đọc kết quả #40 và #41 trước khi tạo tài liệu bổ sung. Gán người nhập, chuyên viên, Admin và học viên. Chọn file được phép sử dụng với bảng đếm độc lập. Ghi phiên bản, môi trường và từng mốc thời gian.
- [ ] Diễn tập tạo hồ sơ, upload, sửa một lỗi xác định được vị trí, thẩm định, báo giá thử, phát hành thử, quét và đối chiếu suất. Chuẩn bị bản đã dựng từ đúng file, ghi mốc chuyển nếu dùng. Ghi rõ giả định cho góp ý 6.
- [ ] Kiểm tra danh xưng dựa trên mẫu được duyệt, trang 6 đúng bản, bỏ dấu hoàn thành chưa kiểm chứng. Che tên riêng, mã QR, thông tin cơ sở và thanh toán. Không commit file cá nhân. Nếu thiếu bản, ghi chưa kiểm.


<!-- Red team -->
Người thứ hai kiểm tra quyền xem trước khi chia sẻ mỗi liên kết. Loại thông tin nhận dạng và dữ liệu thanh toán cả trong ảnh chụp và tệp đính kèm.

## Kiểm tra và điều kiện hoàn tất

Chạy `git diff --check`. Người kiểm thứ hai chọn ngẫu nhiên một số liệu IFC và một kết quả tính suất, tái tạo từ nguồn. Báo số đạt, lỗi và chưa chạy riêng.

## Giới hạn và xử lý khi có sai lệch

Rút liên kết sai hoặc chưa được phép, khôi phục nội dung gốc bằng lịch sử Git. Không sửa bản cá nhân hoặc ghi đạt khi chưa có bằng chứng.

Chỉ sử dụng môi trường và dữ liệu thử được phép. Lưu kết quả đã ẩn danh theo mã ca, phiên bản, dự kiến, thực tế, người thử và ngày. Đánh dấu rõ ca chưa chạy.
