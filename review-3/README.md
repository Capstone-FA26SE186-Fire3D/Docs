# Review 3 — đọc luồng và kiểm chứng kết quả

Tài liệu này giải thích cách đọc số liệu, cách tính suất và cách chuẩn bị demo. Bộ thay đổi được xây từ `main` của từng repo. Việc có code hoặc một bài test tự động đạt chưa chứng minh toàn bộ luồng đã chạy trên môi trường thật.

## Đọc số IFC như thế nào?

Khi tải file, web kiểm tra sơ bộ trước để báo sớm các trường hợp không phù hợp. Sau đó máy xử lý dựng mô hình và đọc dữ liệu đầy đủ hơn. Hai bước có nguồn khác nhau nên phải ghi rõ nguồn ngay cạnh số liệu.

Ví dụ file có 20 cửa: kết luận ban đầu chỉ là có 20 cấu kiện cửa. Không thể gọi cả 20 là lối thoát nạn. Một số cửa có thể được gợi ý để người có quyền xem xét và xác nhận trong quy trình hiện hành.

Tương tự, 30 không gian chưa chắc là 30 phòng; có thể gồm hành lang. Một cầu thang có hai vế không được trình bày thành ba cầu thang. Nếu file không ghi quan hệ giữa chúng, hệ thống phải nói rõ phần chưa xác định.

| Dữ liệu | Ai tạo? | Dùng để làm gì? |
|---|---|---|
| Quét sơ bộ | Web trên máy người dùng | Kiểm tra sớm nội dung file; chưa phải số liệu đã xác nhận |
| Kết quả xử lý | Worker, gắn với lần chạy và phiên bản IFC | Đối chiếu số liệu và truy tìm cấu kiện |
| Số khai báo | Người dùng nhập | Mô tả công trình; không bị số IFC ghi đè tự động |
| Bản xác nhận | Người có quyền xem xét các nguồn | Ghi người xác nhận, thời điểm, lý do và nguồn đã dùng |

Sửa thông tin đầu vào hoặc thay phiên bản/lần xử lý thì bản xác nhận trước được giữ để xem lịch sử và không còn là xác nhận cho dữ liệu mới. Không gọi việc xác nhận số liệu trong phần mềm là phê duyệt phương án PCCC theo pháp luật.

## Vì sao tải lên 100% mà vẫn phải chờ?

100% ở bước tải nghĩa là máy đã gửi xong dữ liệu. Hệ thống còn phải xác nhận file, chờ máy xử lý, dựng mô hình và kiểm tra lỗi. Những bước chưa đo được phần trăm chỉ hiển thị trạng thái.

Nếu mất mạng trong lúc xem tiến trình, thông báo phải là chưa lấy được trạng thái. Không được kết luận file hỏng. Khi quay lại trang, lấy trạng thái đã lưu ở máy chủ. Nếu file đã lưu, thử lại công việc xử lý thay vì bắt người dùng tải lại từ đầu.

Khi lỗi có mã cấu kiện, người dùng có thể xem vị trí trên đúng phiên bản mô hình. Khi không có vị trí, báo chưa xác định vị trí và giữ mã hỗ trợ. Không tô một cấu kiện không liên quan chỉ để có điểm đánh dấu.

## Khi nào chưa thể phân nhóm công trình?

Thiếu diện tích không có nghĩa diện tích bằng 0. Nếu thông tin thiếu còn làm thay đổi nhóm thì hệ thống ghi “Chưa đủ dữ liệu”, chỉ ra trường cần bổ sung và cho lưu nháp. Nếu thông tin đã có đủ chứng minh nhóm cao nhất theo quy tắc hiện hành thì không yêu cầu thêm diện tích chỉ để kết luận nhóm.

Các ví dụ về ngưỡng phải ghi rõ là kiểm tra quy tắc đang chạy trong code. Căn cứ pháp lý phải đối chiếu tại [tài liệu pháp lý](../phap-ly-pccc.md); không lấy một ca test đạt để khẳng định thuật toán đã được thẩm tra pháp luật.

Loại công trình được đọc từ danh mục. Đợt này School và Apartment là hai loại đang hỗ trợ. Danh mục thử cho loại khác không phải cam kết đã hỗ trợ huấn luyện thực tế.

Địa chỉ mới chọn tỉnh/thành và xã/phường theo mã. Địa chỉ cũ được giữ để đọc lịch sử; không đổi ngầm quận cũ thành phường. Danh mục phải ghi nguồn và phiên bản; bản lấy từ Cục Thống kê là một ảnh chụp dữ liệu tại ngày lấy, không tự bảo đảm cập nhật về sau.

## Gói 100 người được tính thế nào?

Với cùng một tài khoản học viên và cùng một quyền dịch vụ:

| Người học làm gì? | Tăng số suất đã dùng |
|---|---:|
| Quét QR | 0 |
| Xem thông tin bài | 0 |
| Tải bài | 0 |
| Bắt đầu học lần đầu | 1 |
| Học lại | 0 |
| Dùng điện thoại khác | 0 |

Số máy và số lần quét không phải số người. Việc mở phiên vẫn phải qua kiểm tra quyền của máy chủ; không vì đã tải bài mà được bắt đầu một phiên mới khi mất mạng hoặc hết hạn.

Người đã có suất trong gói khác với người chưa được cấp suất. Khi gói đầy, phải kiểm tra riêng hai trường hợp. Quyền dịch vụ khác hoặc gia hạn sang thời hạn mới là trường hợp kiểm tra riêng, không nói một tài khoản chỉ bị tính đúng một lần mãi mãi. Nâng cấp trong cùng thời hạn không được tự đặt lại số đã dùng.

## Phải có bằng chứng gì trước khi nói “đã sửa xong”?

Mỗi ca thử ghi đầu vào, phiên bản code/ứng dụng, mong đợi, thực tế và bằng chứng. Dữ liệu giả để kiểm tra giao diện chỉ chứng minh giao diện phản ứng với dữ liệu đó; phải có một lượt qua worker/BE thật và Android để chứng minh cả luồng.

- [Bảng đối chứng file và kết quả thử](doi-chung-va-nghiem-thu.md).
- [Kịch bản demo từ đầu đến cuối](kich-ban-demo.md).
- [Kết quả kiểm tra tự động đã chạy](ket-qua-tu-dong-18-12.md).
- Mẫu CSV: [đối chứng IFC](ifc-oracle.csv), [kết quả kiểm thử](test-results.csv).

Góp ý số 6 về “trọng điểm” chưa đủ rõ: nhóm cần hỏi người dự buổi review hoặc mentor. Gameplay 2D tiếp tục nằm trong tài liệu riêng.
