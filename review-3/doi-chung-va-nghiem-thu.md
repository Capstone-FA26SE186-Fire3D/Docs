# Đối chứng và nghiệm thu Review 3

## Chuẩn bị file có đáp án

Mỗi file dùng một mã. Ghi SHA-256 để tránh hai người dùng file trùng tên nhưng khác nội dung. Ghi nguồn và quyền sử dụng; file có dữ liệu nhạy cảm không đưa vào kho công khai.

Đếm độc lập theo từng tầng bằng công cụ xem IFC và kiểm tra cấu kiện. Người kiểm tra phải điền [ifc-oracle.csv](ifc-oracle.csv) trước khi so với kết quả worker. Không sao chép kết quả đang cần kiểm tra vào cột mong đợi.

Tách hai lớp:

- File tự tạo có số lượng biết trước: chứng minh thuật toán xử lý các tình huống nhỏ và sát ngưỡng.
- File thực đã được phép sử dụng: tối thiểu một trường học và một chung cư, có người đối chiếu thủ công. File tự tạo không thay thế lớp này.

Ghi riêng tầng hầm, mái, không gian, cửa, cầu thang, vế thang và dốc. Cột không xác định để trống kèm lý do, không nhập 0. Ghi rõ cách tính tầng và thông tin không có trong file.

## Các nhóm kiểm thử bắt buộc

| Mã | Nhóm | Mong đợi cần kiểm tra |
|---|---|---|
| IFC-01 | File rỗng, đổi đuôi, hỏng nội dung | Báo lý do phù hợp; không báo upload thành công như mô hình dùng được |
| IFC-02 | Câu lệnh nhiều dòng, cắt đoạn đọc; tên IFC trong chuỗi/chú thích | Số lượng không đổi theo cách xuống dòng hoặc chia đoạn |
| IFC-03 | Mét/mm, tầng hầm/mái | Đơn vị và tầng có nguồn rõ; không tự điền số chưa biết |
| IFC-04 | Cửa thường, gợi ý lối thoát, không gian hành lang | Không đánh đồng cửa với lối thoát đã xác nhận hoặc mọi không gian là phòng |
| IFC-05 | Một thang hai vế, dốc, vế thiếu quan hệ | Đếm riêng; không gom tùy ý; hình học và mã cấu kiện được giữ |
| IFC-06 | 19.999/20.000/20.001 phần tử | Danh sách giới hạn không bị hiểu nhầm thành tổng đầy đủ |
| DATA-01 | Thiếu diện tích, 0, âm, sát/đúng ngưỡng | Cùng kết luận giữa công trình và hồ sơ; thiếu dữ liệu được báo rõ |
| DATA-02 | Đổi tỉnh, xã trùng tên, hồ sơ địa chỉ cũ | Mã cấp dưới đúng tỉnh; đọc lịch sử không bị đổi ngầm |
| DATA-03 | Loại hỗ trợ, ngừng dùng, loại thử | Chỉ loại hỗ trợ được chọn cho luồng phát hành thật |
| DATA-04 | Xác nhận, sửa đồng thời, thay revision/lần xử lý | Không ghi đè số nguồn; giữ lịch sử; xác nhận cũ không áp cho nguồn mới |
| ACCESS-01 | Tổ chức khác biết mã tài nguyên | Không đọc/xác nhận/gắn file trái quyền; không lộ dữ liệu qua lỗi |
| FLOW-01 | Reload, mất mạng, job lỗi, thử lại | Khôi phục đúng trạng thái; phân biệt mất kết nối với file hỏng |
| FLOW-02 | Phản hồi cũ đến sau khi đổi công trình/tài khoản | Không cập nhật màn hoặc mở bài cho ngữ cảnh mới |
| SEAT-01 | Quét/xem/tải/bắt đầu/học lại | Số tăng lần lượt 0/0/0/1/0 với cùng tài khoản mới và quyền |
| SEAT-02 | Hai máy cùng tài khoản | Không cấp thêm suất; vẫn giữ quy tắc phiên hiện hành |
| SEAT-03 | Hai người tranh suất cuối | Dùng hai giao dịch DB đồng thời; đúng một người mới được cấp |
| SEAT-04 | Start được chấp nhận rồi mất phản hồi | Thử lại không cấp trùng; không tạo chuẩn bị mới chỉ vì mất phản hồi |
| SEAT-05 | Gói đầy, hết hạn, nâng cấp, gia hạn | Tách người đã có suất/người mới và quyền/thời hạn tương ứng |
| UI-01 | Màn hẹp, nhãn dài, validation, zoom 125%/150% | Không chồng ô/nút; đơn vị người, thời gian, AI, IFC tách rõ |

## Ghi kết quả

Dùng [test-results.csv](test-results.csv). Trạng thái hợp lệ: `Chưa chạy`, `Đạt`, `Không đạt`, `Bị chặn`. Mỗi tổ hợp đầu vào cụ thể là một ca riêng; bảng trên là nhóm ca, không phải số testcase đã đạt.

Chỉ ghi “Đạt” khi có kết quả thực tế và bằng chứng. Ghi rõ test giả lập, test DB thực, test dịch vụ thật hoặc thao tác Android. Test bị skip không được tính đạt. Che thông tin cá nhân, QR, token, URL tải có quyền truy cập và chuỗi kết nối khỏi bằng chứng chia sẻ.

Nguồn pháp lý được kiểm tra riêng với [phap-ly-pccc.md](../phap-ly-pccc.md). Người đếm IFC không mặc nhiên là người xác nhận tính đúng pháp lý của quy tắc.
