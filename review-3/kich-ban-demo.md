# Kịch bản demo Review 3

## Chuẩn bị trước buổi demo

Ghi commit BE/FE/worker, phiên bản APK, thiết bị, mã môi trường thử và bộ file. Dùng tài khoản tổ chức, học viên mới, học viên đã có suất và gói gần hết suất. Ghi số ban đầu từ BE; không có người khác dùng chung dữ liệu trong lúc đo.

Mở sẵn file IFC đúng, file có vấn đề, bảng đối chứng, mã ca và vị trí lưu bằng chứng. Dữ liệu đã xử lý sẵn là phương án dự phòng, phải nói rõ khi chuyển sang dùng. Chạy thử cả buổi và ghi thời gian thực tế từng bước, bao gồm một lượt kéo dài hơn một giờ để kiểm tra hết hạn/refresh.

## Luồng trình bày

| Bước | Thao tác | Điều cần giải thích |
|---|---|---|
| 1 | Tạo công trình; chọn loại và địa chỉ | Danh mục hỗ trợ; địa chỉ theo mã tỉnh–xã/phường |
| 2 | Để thiếu diện tích, lưu nháp | Thiếu dữ liệu được báo rõ; không bị suy thành 0 |
| 3 | Chọn IFC có vấn đề | Báo sai gì và cách sửa; nếu có cấu kiện thì mở đúng vị trí |
| 4 | Chọn file hợp lệ, tải lên | Tách kiểm tra sơ bộ, truyền file, chờ, dựng mô hình và QA |
| 5 | Reload lúc đang xử lý | Trạng thái được lấy lại từ máy chủ; không tải file trùng |
| 6 | Mở kết quả, so bảng đối chứng | Cửa/không gian/cầu thang được hiểu đúng; chỉ rõ nguồn số liệu |
| 7 | Xem chênh lệch và xác nhận | Giữ cả số khai báo và số IFC; có người xác nhận và lý do |
| 8 | Hoàn tất các bước duyệt và phát hành hiện hành | Xác nhận số liệu không tự bỏ qua thẩm định, gói bài hoặc quyền dịch vụ |
| 9 | Học viên mới quét QR, xem và tải | Ghi số trước/sau; ba thao tác chưa tăng suất |
| 10 | Bắt đầu học lần đầu | BE tăng đúng một suất |
| 11 | Học lại/cùng tài khoản trên máy khác | Không tăng thêm suất trong cùng quyền; phiên vẫn phải được phép |
| 12 | Gói đầy hoặc hết hạn | Thông báo đúng lý do; không gọi lỗi mạng là hết suất |

Nếu một bước cần xử lý lâu, chuyển sang công trình đã chuẩn bị và nêu rõ bước nào đã làm trước. Không đưa file lỗi vào rồi chuyển sang một mô hình khác mà gọi là kết quả xử lý của file vừa tải.

## Các nhánh phải tập trước

- Mất mạng trước khi gửi start; khác với BE đã chấp nhận nhưng điện thoại mất phản hồi.
- Phiên đăng nhập/URL tải hết hạn trong buổi; dùng luồng khôi phục hiện có.
- Đổi tài khoản hoặc revision khi yêu cầu đang chờ; kết quả cũ không xuất hiện ở ngữ cảnh mới.
- Hai người tranh suất cuối: dùng bài test đồng thời có bằng chứng DB; thao tác hai người bấm lần lượt không chứng minh được tính đồng thời.

## Cách trả lời câu hỏi hội đồng

“Bao nhiêu test chứng minh upload đúng?” — Trả số ca thực sự đã chạy trong báo cáo, nêu loại file, số ca đạt/không đạt/chưa chạy và giới hạn. Không lấy tổng số test toàn repo làm số test upload.

“100 người tính theo quét hay máy?” — Tính theo tài khoản học viên trong quyền dịch vụ, cấp khi bắt đầu học. Mở bảng trước/sau để minh họa.

“Số này chắc đúng chưa?” — Chỉ ra file có hash, bảng đối chứng theo tầng, nguồn worker và người kiểm tra. Phần chưa biết nói rõ chưa xác định.

“AI viết tài liệu thì ai chịu trách nhiệm?” — Chỉ người đối chiếu và bằng chứng cụ thể cho kết luận đang trình bày. Không dùng dấu tick thay cho chứng cứ.

## Hồ sơ trình bày

Giữ phần game 2D ở tài liệu riêng. Kiểm tra xưng hô, chức danh của hai người hướng dẫn theo thông tin nhóm xác nhận; chưa có tên/chức danh thì không tự đoán. Trang 6 chỉ bỏ version sau khi xác định đúng bản báo cáo/slide, không xóa version kỹ thuật trong manifest hoặc bằng chứng kiểm thử.
