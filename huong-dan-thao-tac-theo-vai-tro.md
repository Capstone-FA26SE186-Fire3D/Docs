# Hướng dẫn thao tác theo vai trò

Tài liệu này chỉ đúng màn hình, đúng nút, đúng góc màn hình cho từng vai trò. Người chưa dùng FET3D lần nào làm theo từng bước là xong việc.

- Nguồn: mã nguồn ngày 29/11/2026. Web lấy từ FE `main` (a94b0d6). Game lấy từ Unity `main` (90b9273). Ứng dụng điện thoại lấy từ Mobile `develop` (7dd2d0c).
- Chữ **in đậm** là chữ hiện trên giao diện, chép nguyên văn.
- "(chưa xác minh)" nghĩa là mã nguồn chưa cho biết chắc chắn. Hãy xem trên máy thật trước khi dựa vào chi tiết đó.
- Vị trí trên web tính khi mở bằng máy tính, màn hình rộng. Trên điện thoại, thanh bên trái của web thu vào nút **☰** ở góc trên bên trái.
- Hướng dẫn riêng đã có: [Học viên](huong-dan-hoc-vien.md), [Quản trị](huong-dan-quan-tri.md). Kịch bản kiểm thử: [UAT](kich-ban-uat.md).

## Mục lục

- [Luồng tổng: ai chuyển việc cho ai](#luồng-tổng-ai-chuyển-việc-cho-ai)
- [Tên chế độ chơi ở từng nơi](#tên-chế-độ-chơi-ở-từng-nơi)
- [Chương 1. Khách (chưa đăng nhập)](#chương-1-khách-chưa-đăng-nhập)
- [Chương 2. Quản trị tổ chức (web)](#chương-2-quản-trị-tổ-chức-web)
- [Chương 3. Chuyên viên PCCC (web)](#chương-3-chuyên-viên-pccc-web)
- [Chương 4. Quản trị nền tảng (web)](#chương-4-quản-trị-nền-tảng-web)
- [Chương 5. Học viên (ứng dụng điện thoại)](#chương-5-học-viên-ứng-dụng-điện-thoại)
- [Chương 6. Trong game (màn chơi trên điện thoại)](#chương-6-trong-game-màn-chơi-trên-điện-thoại)
- [Phụ lục. Những điều mã nguồn chưa xác nhận](#phụ-lục-những-điều-mã-nguồn-chưa-xác-nhận)

## Luồng tổng: ai chuyển việc cho ai

```text
 TỔ CHỨC (web)                 CHUYÊN VIÊN PCCC (web)        QUẢN TRỊ NỀN TẢNG (web)
 1. Tạo công trình
 2. Tải IFC, chờ xử lý xong
 3. Lập hạ tầng PCCC  ──Gửi thẩm định──►  4. Đạt / Chưa đạt
    (bị khóa khi Đạt)  ◄──────────────────   (Chưa đạt: kèm lý do)
 5. Soạn kịch bản trên hạ tầng đã khóa
 6. Tạo phiên bản, dựng gói, chốt gói
 7. Gửi thẩm định ─────────────────────►  8. Đạt / Chưa đạt
 9. Tạo báo giá (nháp) ──────────────────────────────────────►  10. Phát hành báo giá
11. Chấp nhận báo giá, thanh toán PayOS → dịch vụ được kích hoạt
12. Tạo bản phát hành → Phát hành
13. Tạo mã QR (và mã tham gia nếu riêng tư), in hoặc gửi cho học viên
                                │
                                ▼
 HỌC VIÊN (điện thoại): quét QR → (nhập mã tham gia) → chọn bài → chọn chế độ → tải gói → chơi
                                │
                                ▼
 KẾT QUẢ: học viên xem ở tab "Kết quả"; tổ chức xem ở "Báo cáo" (lọc theo công trình, xuất CSV)
```

| Bàn giao | Người gửi bấm | Người nhận thấy ở đâu |
| :--- | :--- | :--- |
| Hạ tầng PCCC cần thẩm định | Tổ chức: **Gửi thẩm định** trong danh sách phiên bản hạ tầng | Chuyên viên: **Hàng chờ thẩm định**, loại **Hạ tầng PCCC** |
| Kịch bản cần thẩm định | Tổ chức: tab **Gửi thẩm định** ở trang phiên bản | Chuyên viên: **Hàng chờ thẩm định**, loại **Tình huống** |
| Kết quả thẩm định | Chuyên viên: **Đạt thẩm định** hoặc **Chưa đạt** (kèm lý do) | Tổ chức: nhãn trạng thái của phiên bản. Khi chưa đạt có dòng **Lý do: …** |
| Báo giá | Tổ chức: **Tạo báo giá** (nháp) | Quản trị: tab **Báo giá**, nút **Phát hành báo giá** |
| Báo giá đã phát hành | Quản trị: **Phát hành báo giá** | Tổ chức: **Chấp nhận báo giá**, rồi **Thanh toán qua PayOS** |
| Bài cho học viên | Tổ chức: **Phát hành**, rồi tạo **Mã QR công trình** | Học viên: nút **QUÉT** giữa thanh tab của ứng dụng |
| Kết quả luyện tập | Học viên chơi xong, ứng dụng tự gửi | Tổ chức: **Báo cáo**, tab **Huấn luyện** và **Nhật ký luyện tập** |

Lưu ý:

- Chuyên viên PCCC thẩm định trên mô phỏng. Việc này không thay việc người đứng đầu cơ sở phê duyệt phương án PC06.
- Quản trị nền tảng chỉ theo dõi thẩm định và gán lại người thẩm định. Quản trị không bấm Đạt hoặc Chưa đạt, và không phát hành kịch bản thay tổ chức.

## Tên chế độ chơi ở từng nơi

Cùng một chế độ có tên hơi khác nhau trên ba giao diện:

| Chế độ | Trình soạn kịch bản (web) | Ứng dụng điện thoại | Thẻ giới thiệu trong game |
| :--- | :--- | :--- | :--- |
| Làm quen, không chấm điểm | **Học** | **Học** | **LÀM QUEN** |
| Có gợi ý từng bước, không chấm điểm | **Có hướng dẫn** | **Diễn tập** | **LUYỆN TẬP CÓ HƯỚNG DẪN** |
| Tự xử lý, được chấm Đạt/Chưa đạt | **Đánh giá** | **Đánh giá** | **ĐÁNH GIÁ** |

---

## Chương 1. Khách (chưa đăng nhập)

Trang web: `fet3d.io.vn`.

| Nút / mục | Vị trí | Dùng để làm gì |
| :--- | :--- | :--- |
| Logo FET3D | Góc trên bên trái | Về trang chủ |
| **Khám phá**, **Dành cho tổ chức**, **Bài học**, **Về chúng tôi** | Thanh trên cùng, bên phải | Mở các trang công khai |
| **Đăng nhập** | Góc trên bên phải | Mở trang đăng nhập và tạo tài khoản |
| **Tải ứng dụng ↗** | Góc trên bên phải, sát mép | Mở trang hướng dẫn nhận ứng dụng Android |
| **☰** | Góc trên bên phải (màn hình hẹp) | Mở menu điều hướng trên điện thoại |
| **Bỏ qua hành trình ›** | Góc trên bên phải, trên khung cảnh 3D | Bỏ qua đoạn cuộn, tới bước chọn hướng |
| **Tôi muốn tập huấn** / **Tôi muốn tổ chức tập huấn** | Giữa màn hình, cuối trang chủ | Chọn hướng đi tiếp |

### 1.1. Xem trang chủ

1. Mở `fet3d.io.vn`. Trang chủ là một khung cảnh 3D toàn màn hình.
2. Cuộn xuống. Lần lượt hiện **Làm quen hôm nay. Chủ động ngày mai.**, rồi ba đoạn **01 / Làm quen không gian**, **02 / Thử quyết định**, **03 / Xem lại kết quả**. Góc dưới bên trái hiện số đoạn, ví dụ **02 / 04**.
3. Muốn đi nhanh, bấm **Bỏ qua hành trình ›** ở góc trên bên phải.
4. Cuối trang hiện **Bạn muốn bắt đầu từ đâu?** với hai nút ở giữa:
   - **Tôi muốn tập huấn**: bấm **Tiếp tục ↗**. Nếu chưa đăng nhập, web chuyển tới trang đăng nhập.
   - **Tôi muốn tổ chức tập huấn**: bấm **Tiếp tục ↗** để mở trang **Dành cho tổ chức**.
5. Muốn chọn lại, bấm **← Quay lại điểm lựa chọn**.

Máy yếu có thể hiện **Chế độ ảnh tĩnh · trải nghiệm 3D hiện chưa khả dụng** hoặc **Chế độ tiết kiệm · giảm hiệu ứng để giữ độ mượt**. Đây không phải lỗi.

### 1.2. Đọc bài học (Learn)

1. Bấm **Bài học** trên thanh trên cùng. Trang có tiêu đề **Bài viết, mẹo và video về an toàn cháy nổ**.
2. Tìm bài: gõ vào ô **Tìm bài học**, rồi bấm **Tìm**. Cần ít nhất 2 ký tự, nếu không sẽ hiện **Nhập ít nhất 2 ký tự để tìm.**
3. Lọc bài: bấm các nút trong nhóm **Loại bài** (**Bài viết**, **Mẹo**, **Video**) hoặc nhóm **Tình huống**. Bấm **Xóa bộ lọc** để bỏ lọc. Trên điện thoại, các bộ lọc nằm sau nút **Bộ lọc ▾**.
4. Bấm một bài để đọc. Dưới tiêu đề có hai nút:
   - **Lưu bài viết**: khi chưa đăng nhập, nút này đưa tới trang đăng nhập rồi quay lại bài.
   - **Đăng nhập để hỏi Trợ lý AI**: cũng đưa tới trang đăng nhập.
5. Bên phải bài có **Trong bài này** (mục lục) và **Nguồn tham khảo**. Cuối bài có **Bài liên quan**.

Chỉ tài khoản học viên lưu được bài và hỏi Trợ lý AI về bài.

### 1.3. Đăng ký tài khoản tổ chức

Trang **Dành cho tổ chức** chỉ giới thiệu quy trình. Trang này không có biểu mẫu đăng ký hay xin báo giá. Việc đăng ký làm ở trang đăng nhập.

1. Bấm **Đăng nhập** ở góc trên bên phải.
2. Ở đầu khung biểu mẫu (bên phải màn hình), bấm thẻ **Tạo tài khoản**. Tiêu đề hiện **Bước 1 / 2 · Thông tin tài khoản**.
3. Ở mục **Loại tài khoản**, chọn thẻ **Tổ chức**.
4. Điền **Tên tổ chức**, **Địa chỉ tổ chức**, **Điện thoại tổ chức**, **Email**, **Mật khẩu** (ít nhất 6 ký tự), **Xác nhận mật khẩu**. Ô **Họ và tên (không bắt buộc)** có thể bỏ trống.
5. Bấm **Gửi mã OTP**. Hiện thông báo **Yêu cầu gửi mã OTP đã được tiếp nhận. Nhập mã gồm 6 chữ số trong email của bạn.** Tiêu đề đổi thành **Bước 2 / 2 · Xác minh email**.
6. Mở email, gõ mã vào ô **Mã OTP**. Chưa nhận được thì bấm **Gửi lại mã OTP**. Cần sửa thông tin thì bấm **Sửa thông tin**.
7. Bấm **Xác thực và tạo tài khoản**. Web tự đăng nhập và mở trang **Công trình của tổ chức**.

Lỗi thường gặp:

- **Mã OTP không hợp lệ hoặc đã hết hạn.**: gửi lại mã rồi nhập mã mới.
- **Email đã có tài khoản**: bấm **Đăng nhập** trong khung báo lỗi.

Có thể dùng **Tiếp tục với Google** ở thẻ **Đăng nhập**. Lần đầu, web mở **Hoàn thiện tài khoản Google**. Chọn **Tổ chức**, điền thông tin, rồi bấm **Hoàn tất tài khoản**.

### 1.4. Nhận ứng dụng điện thoại

1. Bấm **Tải ứng dụng ↗** ở góc trên bên phải.
2. Trang **Tập thoát nạn trên điện thoại.** cho biết ứng dụng đang **Đang thử nghiệm trên Google Play**. Ứng dụng chưa tìm thấy được trên cửa hàng. Trang này không có tệp để tải.
3. Làm theo ba bước ở mục **Khi đã có lời mời**:
   1. Cài ứng dụng từ lời mời thử nghiệm.
   2. Đăng nhập.
   3. Quét mã QR của công trình trong ứng dụng.
4. Điện thoại cần Android 10 trở lên. Chưa có bản iOS.

### 1.5. Mở liên kết QR bằng trình duyệt

Nếu quét mã QR bằng camera thường, trình duyệt mở trang `fet3d.io.vn/qr/…`.

1. Chưa đăng nhập: trang hiện **Đăng nhập để xem công trình**. Bấm **Đăng nhập**. Đăng nhập xong, web quay lại đúng trang này.
2. Đã đăng nhập: trang hiện thẻ công trình với các nhãn **Riêng tư** / **Công khai** và **Dịch vụ đang hiệu lực** / **Dịch vụ đã hết hạn**.
3. Công trình riêng tư, học viên chưa có quyền: gõ mã vào ô **Mã tham gia**, bấm **Xác minh mã**. Đúng mã sẽ hiện **Đã xác minh mã tham gia**.
4. Có quyền rồi thì trang liệt kê **Bài tập huấn**. Web không có nút bắt đầu chơi. Làm theo khung **Mở trên điện thoại** ở cuối trang để chơi bằng ứng dụng.

---

## Chương 2. Quản trị tổ chức (web)

Sau khi đăng nhập, tài khoản tổ chức vào **Không gian tổ chức**, trang đầu là **Công trình của tổ chức**.

| Nút / mục | Vị trí | Dùng để làm gì |
| :--- | :--- | :--- |
| **Công trình**, **Thư viện mẫu**, **Trợ lý AI** | Thanh bên trái, nhóm **Huấn luyện** | Quản lý công trình, mẫu kịch bản, hỏi AI |
| **Báo cáo** | Thanh bên trái, nhóm **Theo dõi** | Xem kết quả học viên, xuất CSV |
| **Dịch vụ & thanh toán**, **Hỗ trợ & phản hồi**, **Hồ sơ tổ chức** | Thanh bên trái, nhóm **Quản lý** | Mua gói, gửi hỗ trợ, sửa hồ sơ |
| **Quét mô hình IFC** | Thanh bên trái, nhóm **Công cụ** | Kiểm tra nhanh một tệp IFC |
| **Thu gọn**, **Đăng xuất** | Đáy thanh bên trái | Thu thanh bên thành cột biểu tượng; đăng xuất |
| **Tìm nhanh ⌘K** | Thanh trên cùng, bên phải | Tìm và nhảy tới trang (Ctrl+K) |
| **?** | Thanh trên cùng, bên phải | Xem lại phần hướng dẫn nhanh |
| Nút sáng / tối / theo hệ thống | Thanh trên cùng, bên phải | Đổi giao diện |
| Ô tên người dùng | Góc trên bên phải | Mở **Hồ sơ tổ chức** |
| **Hỏi Trợ lý AI** | Bong bóng nổi, góc dưới bên phải | Hỏi đáp hoặc xin đề xuất kịch bản |
| **+ Thêm công trình** | Bên phải tiêu đề trang Công trình | Tạo công trình mới |
| **Mã QR công trình** và **···** | Bên phải tiêu đề trang chi tiết công trình | Mở mã QR; các thao tác khác |
| Thẻ **Hành trình**, **IFC**, **Kịch bản**, **Truy cập**, **Dịch vụ** | Hàng thẻ dưới tiêu đề công trình | Chuyển giữa các phần của công trình |

### 2.1. Đăng nhập

1. Bấm **Đăng nhập** ở góc trên bên phải trang chủ.
2. Ở thẻ **Đăng nhập**, gõ **Email** và **Mật khẩu**, bấm **Đăng nhập**. Hoặc bấm **Tiếp tục với Google**.
3. Web mở trang **Công trình của tổ chức**.

Trang đăng nhập không có liên kết quên mật khẩu. Trang `fet3d.io.vn/forgot-password` vẫn tồn tại nhưng phải gõ địa chỉ trực tiếp.

### 2.2. Tạo công trình

1. Bấm **Công trình** ở thanh bên trái.
2. Bấm **+ Thêm công trình** ở bên phải tiêu đề. Hộp thoại **Tạo công trình** mở ra.
3. Điền **Tên công trình**, chọn **Loại công trình** (**Chung cư** hoặc **Trường học**), điền **Số tầng**, **Tỉnh / Thành phố**, **Quận / Huyện**, **Địa chỉ**.
   - Chọn **Chung cư** khi công trình dùng để ở. FET3D chưa hỗ trợ chung cư có trung tâm thương mại, siêu thị, chợ, hoặc có nhà trẻ từ 50 cháu hay từ 500 m². Cửa hàng và nhà trẻ nhỏ ở tầng dưới không nằm trong bài luyện.
4. Mục **Thông tin cơ sở theo Mẫu PC06 (không bắt buộc)** có thể mở ra để điền người đứng đầu cơ sở, lực lượng PCCC tại chỗ và **Danh bạ khẩn cấp**.
5. Bấm **Tạo công trình** ở chân hộp thoại. Web mở ngay công trình mới ở thẻ **IFC**.

Ở danh sách công trình, mỗi hàng có cột **Bước hiện tại** và nút **Việc tiếp theo** ở cuối hàng. Ví dụ **Chưa có IFC** đi với nút **Tải IFC**, **Đã phát hành** đi với nút **Mở mã QR**. Bấm vào hàng để mở công trình.

### 2.3. Tải IFC và chờ xử lý

1. Mở công trình, chọn thẻ **IFC**.
2. Bấm **Tải IFC** ở thanh trên cùng của thẻ. Hộp thoại **Tải IFC mới** mở ra.
3. Kéo tệp vào ô **Kéo thả tệp .ifc vào đây**, hoặc bấm vào ô để chọn tệp.
4. Web kiểm tra tệp ngay trên máy. Tệp phải đạt các điều kiện **Đơn vị đo là mét**, **Có khai báo tầng**, **Có phòng, không gian**, **Có cửa**, **Có tường hoặc sàn**, và **Nhiều tầng thì có cầu thang**. Tệp không đạt hiện **Tệp chưa đủ điều kiện để tải lên** và không được gửi đi.
5. Gõ **Tên bản IFC**, rồi bấm **Tải lên và xử lý**. Hộp thoại chạy qua năm bước **Chọn tệp**, **Kiểm tra**, **Tải lên**, **Xác nhận**, **Xử lý**.
6. Xong thì hiện **Đã gửi xử lý IFC**. Bấm **Đóng**.
7. Theo dõi ở thẻ con **Tiến trình**. Các bước lần lượt là **Tải lên**, **Kiểm tra tệp**, **Dựng mô hình 3D**, **Kiểm tra tự động**, **Xác nhận cửa thoát**, **Sẵn sàng soạn kịch bản**. Mỗi bước có trạng thái **Chờ**, **Đang chạy**, **Xong**, **Lỗi** hoặc **Bỏ qua**.
8. Nếu hiện **Chọn cửa thoát ra ngoài**, bấm **Chọn cửa thoát**. Nếu lỗi, bấm **Chạy lại lượt xử lý bị lỗi**, ghi **Lý do chạy lại**, bấm **Chạy lại**.
9. Xem mô hình ở thẻ con **Xem trước 3D**.
10. Ở thẻ con **Thiết bị**, xem **Thiết bị phát hiện từ IFC**. Với từng thiết bị, bấm **Xác nhận**, **Đổi loại…**, **Làm cửa thoát** hoặc **Loại bỏ**. Cuối cùng bấm **Lưu quyết định (N)**.

### 2.4. Lập hạ tầng PCCC và gửi thẩm định

Hạ tầng PCCC gồm lối thoát, điểm tập kết, thiết bị và nguồn nước. Mọi kịch bản của bản IFC dùng chung hạ tầng này.

1. Ở thẻ **IFC**, chọn thẻ con **Hạ tầng PCCC**.
2. Bấm **Lập hạ tầng PCCC** ở góc phải khung **Hạ tầng PCCC**. Lần sau nút này là **Tạo phiên bản mới**. Trình soạn 3D mở ra.
3. Trong trình soạn, ở thanh đặt đối tượng phía dưới khung nhìn, chọn **Điểm đến** hoặc **Thiết bị**, rồi bấm lên mô hình để đặt.
   - Lối thoát là một **Điểm đến**.
   - Điểm tập kết là một **Điểm đến** có khả năng **Điểm tập kết**.
   - Nguồn nước là một **Thiết bị**.
   - Ở cột trái có thêm nút **Thêm thiết bị đã xác nhận** để lấy thiết bị đã duyệt ở bước 2.3.
4. Bấm **Lưu** ở góc trên bên phải. Bấm **Kiểm tra** để xem lỗi. Xong thì bấm **Xong, về danh sách**.
5. Về danh sách, trong thẻ phiên bản (đang là **Bản nháp**), bấm **Kiểm tra**. Kết quả là **Đủ điều kiện gửi thẩm định** hoặc **Còn N vấn đề cần sửa**.
6. Bấm **Gửi thẩm định**, rồi bấm **Gửi thẩm định** lần nữa trong hộp xác nhận. Hiện **Đã gửi thẩm định**. Nhãn đổi thành **Chờ thẩm định**. Lúc này không sửa được nữa.
7. Chờ Chuyên viên PCCC:
   - Đạt: nhãn **Đã khoá** (có biểu tượng ổ khóa). Muốn đổi thì tạo phiên bản mới.
   - Chưa đạt: khung **Chưa đạt thẩm định** với dòng **Lý do: …**. Tạo phiên bản mới, sửa, rồi gửi lại.

Nút **Gửi thẩm định** chỉ có ở danh sách phiên bản, không có trong trình soạn.

### 2.5. Tạo kịch bản và soạn trong trình soạn

Chỉ soạn được khi bản IFC đã có hạ tầng PCCC đạt thẩm định. Nếu chưa có, trình soạn hiện **Bản IFC này chưa có Hạ tầng PCCC đạt thẩm định** và nút **Mở Hạ tầng PCCC**.

1. Mở công trình, chọn thẻ **Kịch bản**.
2. Bấm **+ Tạo kịch bản** ở bên phải thanh công cụ. Gõ **Tên kịch bản**, bấm **Tạo và mở trình soạn**.
3. Ở trang **Soạn kịch bản**, mục **Tạo bản nháp mới**, chọn **Bản IFC**, bấm **Tạo bản nháp**. Trang ghi **Dùng Hạ tầng PCCC phiên bản N (đã khoá)**. Lần sau, mở lại bản đã lưu bằng **Mở bản nháp**.

Bố cục trình soạn:

| Khu vực | Vị trí | Nội dung |
| :--- | :--- | :--- |
| Thanh trên cùng | Trên cùng | **‹ Kịch bản** (quay lại) bên trái. Bên phải là trạng thái lưu (**Đã lưu** / **Chưa lưu** / **Đang lưu…**), **Kiểm tra**, **Lưu**, **Chạy thử**, **Phiên bản** |
| **Tầng và đối tượng** | Cột trái | Cây tầng: **Tất cả** và từng tầng. Mục **Lớp hiển thị**. Danh sách đối tượng, nút **+ Thêm …** |
| Khung nhìn 3D | Giữa | Phía trên: **Chọn**, **Di chuyển**, **Xoay**. Phía dưới: thanh đặt đối tượng. Cạnh bên: **Phóng to**, **Thu nhỏ**, **Vừa khung nhìn**, **Khóa khung nhìn**, **Ẩn mô hình** |
| **Thuộc tính** | Cột phải | Thẻ **Đối tượng**, **Kịch bản**, **Thư viện**, **Kiểm tra (N)**, **Mô hình**, **Khả dụng** |

Các bước soạn:

1. Chọn tầng ở cây tầng bên trái. Tên tầng đang soạn hiện trên thanh trên cùng.
2. Ở thanh dưới khung nhìn, bấm loại đối tượng: **Điểm xuất phát**, **Nguy cơ**, **Người trong tòa nhà**, **Cấu kiện bị chặn** hoặc **Thiết bị**. Bấm lên mô hình để đặt.
3. Muốn dời đối tượng, dùng công cụ **Chọn**, giữ đối tượng rồi kéo. Với thiết bị treo tường, bấm **Áp vào tường gần nhất** ở thẻ **Đối tượng**.
4. Khi chọn một đối tượng, có thêm **Nhân bản đối tượng**, **Căn camera vào đối tượng**, **Xóa đối tượng**. **Hoàn tác** và **Làm lại** nằm trên viên nút nổi.
5. Ở thẻ **Kịch bản** (cột phải):
   - **Thông tin kịch bản**: **Phiên bản ứng dụng**, **Thời gian tối đa**, **Biến thể đám cháy**.
   - **Chế độ huấn luyện**: tích **Học**, **Có hướng dẫn**, **Đánh giá**.
   - **Mục tiêu và hướng dẫn**: bấm **Thêm mục tiêu**, điền **Hướng dẫn cho người học**.
   - **Giả định của tình huống**.
6. Đặt tiêu chí chấm ở nhóm **Chấm điểm** của cùng thẻ:
   1. Bấm **Thêm phần chấm điểm**, chọn **Kiểu bảng chấm điểm** và **Điểm đạt tối thiểu**.
   2. Với mỗi **Tiêu chí N**, chọn **Chỉ số chấm điểm**, **Điều kiện**, **Giá trị so sánh**, **Mức quan trọng**. Tích **Tiêu chí bắt buộc** nếu cần.
   3. Bấm **+ Thêm tiêu chí** để thêm dòng.
7. Muốn dùng mẫu có sẵn: thẻ **Thư viện** → **Xem lại và áp dụng** → xác nhận **Áp dụng vào bản nháp?**.
8. Bấm **Lưu** (hoặc Ctrl+S). Hiện **Đã lưu bản nháp**.

Nếu rời trang khi chưa lưu, web hỏi **Rời khỏi trình soạn thảo?**. Chọn **Ở lại và tiếp tục sửa** để không mất thay đổi.

### 2.6. Nhờ AI gợi ý kịch bản

Trình soạn không có nút "AI gợi ý" riêng. AI nằm ở bong bóng nổi và trang **Trợ lý AI**.

1. Bấm bong bóng **Hỏi Trợ lý AI** ở góc dưới bên phải.
2. Chọn chế độ **Đề xuất kịch bản** (chế độ còn lại là **Hỏi đáp**).
3. Gõ yêu cầu. Ví dụ: "Sơ tán khi báo cháy ở tầng 2 cho học sinh lớp 10". Gửi đi.
4. Ở đề xuất trả về, bấm **Áp dụng vào bản nháp**, rồi chọn bản nháp cần áp dụng.
5. Trình soạn mở hộp **Áp dụng đề xuất AI vào bản nháp này**. Bấm **Áp dụng N thay đổi (chưa lưu)**.
6. Kiểm tra lại, rồi bấm **Lưu**. AI không tự lưu và không tự phát hành.

Trang **Trợ lý AI** (thanh bên trái) có thẻ **Lịch sử hội thoại**, **Đề xuất đã lưu**, **Hạn mức & giới hạn**. Hết hạn mức thì hiện **Hạn mức AI đã hết**; bấm **Nạp thêm hạn mức**.

### 2.7. Tạo phiên bản, dựng gói và gửi thẩm định kịch bản

1. Trong trình soạn, bấm **Phiên bản** ở góc trên bên phải. Trang **Bước 4–5 · Phiên bản và phát hành** mở ra.
2. Bấm **Tạo phiên bản mới** ở bên phải tiêu đề. Làm hai bước **1. Chọn bản nháp** và **2. Kiểm tra**, rồi bấm **Tạo phiên bản**. Hiện **Đã tạo phiên bản mới**.
3. Chọn phiên bản ở danh sách **Các phiên bản** bên trái. Phía trên có ba cổng: **Cổng 1 · Kiểm tra kỹ thuật**, **Cổng 2 · Thẩm định nội dung**, **Cổng 3 · Phát hành**.
4. Thẻ **Dựng gói**: chọn **Loại gói** là **Gói phát hành**, bấm **Dựng gói**. Trạng thái đi từ **Đang chờ máy dựng** sang **Đang dựng**, rồi **Dựng xong**.
5. Thẻ **Kiểm tra**: bấm **Chốt gói phát hành**. Hiện **Đã chốt gói phát hành**.
6. Muốn tự thử trên điện thoại trước: thẻ **Chạy thử** → **Bắt đầu chạy thử** → **Tạo mã QR mở trên điện thoại**. Mã dùng được 5 phút.
7. Thẻ **Gửi thẩm định**: bấm **Gửi thẩm định**, xác nhận **Gửi phiên bản này để thẩm định?**. Hiện **Đã gửi thẩm định**.
8. Kết quả hiện ở cột **Phiên bản gần nhất** của thẻ **Kịch bản**: **vN · Đạt thẩm định**, **Chờ thẩm định** hoặc **Chưa đạt thẩm định**.

Ở thẻ **IFC**, thẻ con **Tiến trình**, có thẻ bên phải **Xác nhận mô hình dùng được cho huấn luyện**. Chọn **Phiên bản kịch bản**, bấm **Xác nhận dùng cho huấn luyện**, rồi **Xác nhận**. Đây là một trong các điều kiện để phát hành.

### 2.8. Mua gói dịch vụ và thanh toán

1. Bấm **Dịch vụ & thanh toán** ở thanh bên trái.
2. Bấm **+ Mua gói công trình** ở bên phải tiêu đề. Hoặc bấm **Mua gói**, **Gia hạn**, **Nâng cấp** trên hàng của công trình.
3. Trong hộp **Tạo báo giá**, chọn **Mua mới / gia hạn**, **Nâng cấp** hoặc **Hạn mức AI**. Chọn **1. Công trình** và **2. Gói**, rồi bấm **Tạo báo giá (N)**. Hiện **Đã tạo báo giá nháp**.
4. Chờ quản trị FET3D phát hành báo giá. Trong lúc chờ, báo giá ghi **Đang chờ quản trị FET3D phát hành**.
5. Khi báo giá đổi sang **Đã phát hành · chờ chấp nhận**, bấm vào hàng để mở **Chi tiết báo giá** bên phải.
6. Tích **Tôi đã đọc điều khoản và đồng ý với tổng thanh toán …**, rồi bấm **Chấp nhận báo giá**.
7. Bấm **Thanh toán qua PayOS**, rồi **Mở trang thanh toán PayOS**. Thanh toán trên trang PayOS.
8. PayOS đưa về trang **Đang kiểm tra thanh toán**, rồi về báo giá. Khi xong sẽ hiện **Đã thanh toán và kích hoạt dịch vụ**.

Dịch vụ chỉ được kích hoạt sau khi PayOS xác nhận đã nhận tiền. Không ai bật tay thay được. Trạng thái dịch vụ còn hiện ở thẻ **Dịch vụ** của công trình và trên các nhãn dưới tiêu đề công trình, ví dụ **Dịch vụ đến … · còn N ngày**.

### 2.9. Phát hành kịch bản

Điều kiện: phiên bản đã **Đạt thẩm định**, gói đã chốt, công trình có dịch vụ đang hiệu lực.

1. Mở trang phiên bản (nút **Phiên bản** trong trình soạn), chọn phiên bản đã đạt.
2. Chọn thẻ **Phát hành**. Bấm **Tạo bản phát hành**. Hiện **Đã tạo bản phát hành** với ghi chú **Học viên chưa dùng được cho tới khi bạn bấm Phát hành.**
3. Bấm **Phát hành**. Hiện **Đã phát hành**.
4. Muốn rút bài về: bấm **Thu hồi bản phát hành**, ghi **Lý do thu hồi**, bấm **Thu hồi**.

### 2.10. Mã QR và mã tham gia

1. Bấm **Mã QR công trình** ở bên phải tiêu đề công trình. Hoặc mở thẻ **Truy cập**, thẻ con **Mã QR**.
2. Chưa có mã: bấm **Tạo mã QR**. Có thể ghi **Nhãn (không bắt buộc)**. Hiện **Đã tạo mã QR**.
3. Mã mới hiện kèm ba nút: **Sao chép liên kết**, **In mã QR**, **Ẩn mã**. Bản in có dòng **Quét mã bằng ứng dụng FET3D** và ba bước hướng dẫn.
4. Mã chỉ hiện một lần. Lần sau muốn có ảnh mã, phải bấm **Tạo mã mới**; mã cũ hết hiệu lực. Bấm **Thu hồi mã** để vô hiệu mã đang dùng. **Lịch sử mã (N)** cho xem các mã trước.
5. Chọn ai được vào: thẻ con **Quyền tham gia**, chọn **Chế độ truy cập**:
   - **Công khai (chỉ cần đăng nhập)**
   - **Riêng tư (cần mã tham gia)**

   Bấm **Áp dụng chế độ**, rồi **Đổi chế độ**.
6. Với công trình riêng tư, ở thẻ **Mã tham gia**:
   1. Bấm **Tạo mã tham gia**.
   2. Mã hiện kèm cảnh báo **Mã này chỉ hiển thị một lần**. Bấm **Sao chép**, gửi mã cho học viên.
   3. Bấm **Tôi đã lưu mã, ẩn đi**.
7. Đổi chế độ, tạo mã mới hoặc **Thu hồi mã** đều làm mất quyền cũ của học viên. Thông báo kèm câu **Quyền cũ của học viên đã bị vô hiệu.**

### 2.11. Học viên và kết quả

Web không có trang danh sách học viên cho tổ chức. Số học viên chỉ hiện dưới dạng con số trong **Báo cáo** và trong gói dịch vụ.

1. Bấm **Báo cáo** ở thanh bên trái.
2. Chọn thẻ:
   - **Huấn luyện**: các ô **Lượt chơi (trong kỳ)**, **Học viên khác nhau**, **Đã có kết quả**, **Đang chơi (hiện tại)**.
   - **Vận hành**.
   - **Nhật ký luyện tập**: bảng **Nhật ký luyện tập theo tình huống** trong 12 tháng. Cột gồm **Tình huống**, **Đối tượng**, **Lần luyện gần nhất**, **Số lượt**, **Số người**. Tình huống chưa luyện có nhãn **Chưa luyện trong năm**.
3. Lọc theo **Công trình**, **Kịch bản**, **Nhóm theo**, và khoảng ngày (tối đa 90 ngày). Muốn xem kết quả một công trình, chọn công trình đó ở bộ lọc **Công trình**.
4. Bấm **Xuất CSV** ở góc trên bên phải để tải số liệu. Nút này có ở thẻ **Huấn luyện** và **Nhật ký luyện tập**. Nhật ký này dùng tham khảo khi viết báo cáo Mẫu PC04.

---

## Chương 3. Chuyên viên PCCC (web)

Quản trị nền tảng tạo tài khoản và đưa mật khẩu ban đầu qua kênh riêng. Chuyên viên chỉ dùng web. Ứng dụng điện thoại sẽ báo **Tài khoản Chuyên viên PCCC dùng trên web tại fet3d.io.vn, không dùng trên ứng dụng điện thoại.**

| Nút / mục | Vị trí | Dùng để làm gì |
| :--- | :--- | :--- |
| **Tổng quan** | Thanh bên trái, nhóm **Thẩm định** | Xem số việc và kết quả của mình |
| **Hàng chờ thẩm định** | Thanh bên trái, nhóm **Thẩm định** | Danh sách mục cần thẩm định |
| **Tài khoản** | Thanh bên trái, nhóm **Cá nhân** | Hồ sơ cá nhân, đổi mật khẩu |
| **Đăng xuất** | Đáy thanh bên trái | Đăng xuất |
| **Tải lại** | Bên phải tiêu đề mỗi trang | Lấy dữ liệu mới |
| **Được giao cho bạn** / **Tất cả** | Hàng thẻ trên bảng hàng chờ | Đổi giữa việc của mình và cả hàng chờ |
| **Chưa đạt** / **Đạt thẩm định** | Thanh cố định ở đáy trang thẩm định | Ghi kết quả |

### 3.1. Lần đăng nhập đầu

1. Vào trang **Đăng nhập**, gõ **Email** và mật khẩu ban đầu, bấm **Đăng nhập**.
2. Web hiện **Xác minh email** với dòng **Đây là lần đăng nhập đầu của tài khoản. Nhập mã 6 chữ số vừa gửi đến …**. Mã có hiệu lực 10 phút.
3. Mở email, gõ mã vào ô **Mã xác minh**, bấm **Xác minh**.
   - Sai mã: **Mã xác minh chưa đúng. Bạn còn N lần thử.**
   - Chưa nhận được mã: chờ hết đếm ngược **Gửi lại mã sau N giây**, rồi bấm **Gửi lại mã**. Nhớ xem cả hộp thư rác.
   - Email sai: báo quản trị FET3D sửa.
4. Màn **Đổi mật khẩu ban đầu** hiện ở giữa trang. Điền **Mật khẩu ban đầu**, **Mật khẩu mới** (6 đến 128 ký tự, khác mật khẩu ban đầu), **Xác nhận mật khẩu mới**. Bấm **Đổi mật khẩu**.
5. Web đăng xuất và hiện **Mật khẩu đã được đổi. Hãy đăng nhập lại bằng email và mật khẩu mới.**
6. Đăng nhập lại bằng mật khẩu mới. Web mở **Tổng quan thẩm định**.

### 3.2. Xem Tổng quan

1. Bấm **Tổng quan** ở thanh bên trái.
2. Hai ô trên cùng: **Đang chờ bạn** (bấm để mở việc của mình) và **Cả hàng chờ** (việc của mọi Chuyên viên).
3. Hàng số liệu: **Bạn đã thẩm định**, **Đạt**, **Chưa đạt**, **Thời gian xử lý**.
4. Bên dưới có các biểu đồ **Kết quả theo tuần**, **Tỉ lệ kết quả**, **Theo loại nội dung**, **Tổ chức gửi tới bạn**, và danh sách **Chờ lâu nhất**. Bấm một dòng trong **Chờ lâu nhất** để mở mục đó.

### 3.3. Dùng Hàng chờ thẩm định

1. Bấm **Hàng chờ thẩm định** ở thanh bên trái.
2. Thẻ **Được giao cho bạn** mở sẵn. Mỗi mục được giao lần lượt cho một Chuyên viên. Thẻ **Tất cả** chỉ để xem.
3. Lọc bằng các nút phía trên bảng:
   - **Loại**: **Tình huống** hoặc **Hạ tầng PCCC**.
   - **Trạng thái**: **Chờ thẩm định**, **Đạt thẩm định**, **Chưa đạt**.
4. Bấm vào một hàng để mở trang thẩm định.

Chưa có việc thì hiện **Chưa có mục nào giao cho bạn**.

### 3.4. Thẩm định một mục

1. Đầu trang có tên mục, tổ chức, công trình, **Người gửi**, **Gửi lúc** và nhãn trạng thái.
2. Khung **Vị trí trên mô hình 3D**:
   - Kéo để xoay, cuộn để phóng to.
   - Bấm nút tầng (**Tất cả** hoặc tên từng tầng) để xem từng tầng.
   - Bảng **Các đối tượng cần thẩm định** liệt kê **Loại**, **Tên**, **Tầng**. Hạ tầng PCCC gồm **Lối thoát nạn**, **Điểm tập kết**, **Thiết bị cố định**, **Nguồn nước**.
3. Nếu mục là tình huống, xem thêm các khung **Mục tiêu học tập**, **Hướng dẫn cho người học**, **Tiêu chí chấm điểm** (có **Điểm đạt tối thiểu**) và **Nội dung kịch bản**.
4. Ra quyết định ở thanh cố định cuối trang:
   - **Đạt thẩm định**: hộp **Ghi kết quả: Đạt thẩm định?** mở ra. Bấm **Ghi: Đạt thẩm định**. Với hạ tầng, hộp nhắc rằng hạ tầng sẽ bị khóa và mọi tình huống của bản IFC dùng chung nó.
   - **Chưa đạt**: hộp **Ghi kết quả: Chưa đạt?** mở ra. Bắt buộc ghi **Lý do chưa đạt** (1 đến 2000 ký tự, nêu rõ cần sửa gì). Bấm **Ghi: Chưa đạt**.
5. Hiện **Đã ghi: Đạt thẩm định** hoặc **Đã ghi: Chưa đạt**. Mục **Kết quả** ở trang hiện người thẩm định, thời điểm, và lý do nếu chưa đạt.

Lưu ý:

- Công trình ngoài phạm vi (ví dụ chung cư có trung tâm thương mại, siêu thị, chợ hoặc nhà trẻ lớn) thì chọn **Chưa đạt** và ghi rõ lý do. Phạm vi đầy đủ ở [bước tạo công trình](#22-tạo-công-trình).
- Kết quả không đổi được sau khi ghi. Muốn sửa, tổ chức phải tạo phiên bản mới và gửi lại.
- Mục giao cho người khác chỉ xem được. Trang hiện **Mục này đang giao cho … Bạn chỉ xem được.** và không có nút quyết định.
- Nếu người khác đã thẩm định trước, sẽ hiện **Kết quả của bạn chưa được ghi**.

### 3.5. Tài khoản

1. Bấm **Tài khoản** ở thanh bên trái. Trang **Tài khoản của bạn** mở ra.
2. Sửa **Thông tin cá nhân**, bấm **Lưu hồ sơ cá nhân**. Đổi ảnh bằng **Đổi ảnh đại diện**.
3. Đổi mật khẩu ở khung **Bảo mật**: điền **Mật khẩu hiện tại**, **Mật khẩu mới**, **Xác nhận mật khẩu mới**, bấm **Đổi mật khẩu**. Web đăng xuất mọi thiết bị và đưa về trang đăng nhập.

---

## Chương 4. Quản trị nền tảng (web)

Sau khi đăng nhập, quản trị vào **Tổng quan hệ thống**.

| Nút / mục | Vị trí | Dùng để làm gì |
| :--- | :--- | :--- |
| **Tổng quan**, **Theo dõi thẩm định**, **Hỗ trợ & nhật ký** | Thanh bên trái, nhóm **Xử lý công việc** | Việc cần xử lý hằng ngày |
| **Tài khoản**, **Tổ chức**, **Phiên bản runtime** | Thanh bên trái, nhóm **Quản lý hệ thống** | Quản lý người dùng, tổ chức, phiên bản game |
| **Bài học**, **Thư viện mẫu**, **AI & nguồn tri thức** | Thanh bên trái, nhóm **Quản lý nội dung** | Nội dung công khai và mẫu cho tổ chức |
| **Dịch vụ & thanh toán** | Thanh bên trái, nhóm **Thương mại** | Gói, giảm giá, báo giá, đối soát |
| **Tải lại** và nút tạo mới | Bên phải tiêu đề mỗi trang | Lấy dữ liệu mới; tạo mục mới |
| **···** | Cuối mỗi hàng của bảng | Thao tác với hàng đó |
| Ngăn chi tiết | Trượt ra từ bên phải khi bấm vào hàng | Xem chi tiết, khóa hoặc mở lại |

### 4.1. Xem Tổng quan

1. Bấm **Tổng quan** ở thanh bên trái.
2. Các ô việc cần làm: **Theo dõi thẩm định**, **Hỗ trợ**, **Đối soát thanh toán**, **Bài học chưa xuất bản**. Bấm ô để mở trang tương ứng.
3. Hàng số liệu: **Tổ chức**, **Tài khoản**, **Lượt chơi 30 ngày**, **Thanh toán 30 ngày**.

### 4.2. Quản lý tổ chức

1. Bấm **Tổ chức** ở thanh bên trái.
2. Tìm ở ô **Tìm theo tên hoặc mã**, hoặc lọc **Trạng thái** (**Hoạt động** / **Vô hiệu**).
3. Tạo tổ chức: bấm **Tạo tổ chức** ở bên phải tiêu đề. Điền **Tên tổ chức** và **Đường dẫn rút gọn**. Hiện **Đã tạo tổ chức**. Sau đó tạo tài khoản chủ tổ chức (mục 4.3).
4. Bấm vào một hàng để mở ngăn chi tiết bên phải:
   - **Sửa hồ sơ**, rồi **Lưu hồ sơ**.
   - **Hạn mức xử lý mô hình IFC**: **Đổi hạn mức**, **Lưu hạn mức**, hoặc **Dùng lại mức chung**.
   - Các nút **Xem công trình**, **Xem báo cáo**, **Tạo tài khoản tổ chức**.
5. Khóa tổ chức: bấm **Vô hiệu hóa tổ chức** ở chân ngăn, rồi xác nhận **Vô hiệu hóa**. Mọi tài khoản của tổ chức bị đăng xuất. Mở lại bằng **Kích hoạt tổ chức**.
6. Menu **···** cuối hàng có **Mở công trình** và **Mở tài khoản**.

### 4.3. Quản lý tài khoản và tạo Chuyên viên PCCC

1. Bấm **Tài khoản** ở thanh bên trái.
2. Bấm **Tạo tài khoản** ở bên phải tiêu đề.
3. Điền **Email** (phải đúng, vì mã lần đăng nhập đầu gửi về đây), **Mật khẩu** (12 đến 128 ký tự), **Họ và tên**.
4. Ở **Vai trò**, chọn **Chuyên viên PCCC**. Các lựa chọn khác là **Tài khoản tổ chức** và **Học viên**.
5. Bấm **Tạo tài khoản**. Hiện **Đã tạo tài khoản** với lời nhắc đưa mật khẩu ban đầu cho chuyên viên qua kênh riêng.
6. Trạng thái tài khoản mới là **Chưa xác minh email**, sau đó **Chưa đổi mật khẩu ban đầu**, cuối cùng **Hoạt động**.
7. Sửa email khi chuyên viên chưa xác minh: bấm vào hàng → **Sửa email** → **Email mới** → **Lưu email**.
8. Khóa tài khoản: ngăn chi tiết → **Khóa tài khoản** → xác nhận **Vô hiệu hóa**. Mở lại bằng **Kích hoạt tài khoản**.

Vai trò và tổ chức của tài khoản không đổi được sau khi tạo.

### 4.4. Theo dõi thẩm định

1. Bấm **Theo dõi thẩm định** ở thanh bên trái.
2. Chọn thẻ **Tình huống** hoặc **Hạ tầng PCCC**. Mỗi thẻ có số mục đang chờ.
3. Hàng số liệu: **Chờ thẩm định**, **Đạt thẩm định**, **Chưa đạt**.
4. Lọc trên thanh công cụ:
   - **Trạng thái**.
   - **Chuyên viên: tất cả**.
   - **Tổ chức: tất cả**: gõ vào **Tìm tổ chức…** rồi chọn trong nhóm **Tổ chức đang hoạt động**.

   Bấm **Về mặc định (chờ thẩm định)** để bỏ lọc.
5. Xem chi tiết hạ tầng: bấm vào hàng ở thẻ **Hạ tầng PCCC**. Ngăn **Hạ tầng PCCC · {công trình}** mở ra bên phải, có khung **Vị trí trên mô hình 3D** và danh sách đối tượng. Nếu chưa đạt có khung **Lý do chưa đạt**.
6. Gán lại người thẩm định:
   1. Ở mục đang chờ, bấm **···** cuối hàng → **Gán lại**.
   2. Hộp **Gán lại cho Chuyên viên khác** mở ra. Chọn **Chuyên viên PCCC**, ghi **Lý do gán lại** (ví dụ người đang giữ nghỉ phép).
   3. Bấm **Gán lại**. Hiện **Đã gán lại**.

Quản trị chỉ theo dõi và gán lại. Chỉ người được giao mới bấm được Đạt hoặc Chưa đạt.

### 4.5. Báo giá và thanh toán

1. Bấm **Dịch vụ & thanh toán** ở thanh bên trái.
2. Các thẻ: **Thanh toán**, **Gói dịch vụ**, **Chính sách hạn mức**, **Giảm giá**, **Báo giá**, **Liên hệ**, **Hạn mức AI**.
3. Đặt giá:
   - Thẻ **Gói dịch vụ**: **Tạo gói** hoặc **Sửa gói**. Điền **Đơn giá/tháng (VND)**, **Thời hạn (tháng)** (6 hoặc 12), **Học viên mỗi kỳ**, **Hạn mức AI kèm gói**. Bấm **Lưu gói**.
   - Thẻ **Giảm giá**: **Tạo quy tắc**, chọn **Loại giảm** (**Phần trăm** hoặc **Số tiền cố định (VND)**).
4. Phát hành báo giá do tổ chức tạo:
   1. Thẻ **Báo giá**, bấm vào báo giá nháp. Ngăn **Chi tiết báo giá** mở ra.
   2. Điền **Bắt đầu dịch vụ** cho từng công trình, mục **Giá và điều khoản** (**Thuế (VND)**, **Hạn chấp nhận**, **Điều khoản**).
   3. Xem **Tổng thanh toán dự kiến**, bấm **Phát hành báo giá**. Hiện **Đã phát hành báo giá**.
   4. Báo giá chuyển sang **Đang chờ tổ chức chấp nhận**.
5. Yêu cầu số lượng lớn: thẻ **Liên hệ** → **Tạo báo giá từ yêu cầu** → rồi phát hành như bước 4.
6. Hủy báo giá: **Hủy báo giá**, bắt buộc ghi **Lý do hủy**.
7. Thanh toán bị kẹt: bấm **Xem đơn cần đối soát** trên dải cảnh báo, hoặc **Tra cứu thanh toán** ở bên phải tiêu đề. Trong chi tiết thanh toán, bấm **Yêu cầu đối soát**.

Quản trị không chấp nhận báo giá và không thanh toán thay tổ chức. Không có nút kích hoạt dịch vụ bằng tay.

### 4.6. Thư viện mẫu

1. Bấm **Thư viện mẫu** ở thanh bên trái. Trang có tiêu đề **Thư viện tổ chức**.
2. Các thẻ: **Tất cả**, **Kịch bản mẫu**, **Tiêu chí chấm mẫu**, **Thiết bị**.
3. Thêm mục: bấm **Thêm mục** ở bên phải tiêu đề. Chọn **Loại**, điền **Mã**, bấm **Tạo mục**.
4. Bấm vào một mục để mở cửa sổ giữa màn hình:
   1. Bấm **Tạo phiên bản**, sửa nội dung, bấm **Lưu bản nháp**.
   2. Bấm **Xuất bản**, xác nhận **Xuất bản phiên bản này?**. Phiên bản đã xuất bản dùng chung cho mọi tổ chức và không sửa được nữa.
5. Ngừng một mục bằng **Ngừng dùng**. Bật lại bằng **Dùng lại**.

### 4.7. Bài học (Learn)

1. Bấm **Bài học** ở thanh bên trái. Trang **Quản lý bài học** có hai thẻ **Bài viết** và **Tình huống**.
2. Tạo bài:
   1. Bấm **Tạo bài** ở bên phải tiêu đề.
   2. Chọn loại, điền **Tiêu đề**, **Tóm tắt**, **Đường dẫn rút gọn**, và **Đoạn mở đầu** hoặc **Liên kết video**.
   3. Bấm **Tạo và mở trình soạn**. Muốn đăng ngay thì bật **Xuất bản ngay**.
3. Trong trình soạn có thẻ **Nội dung** và **Phiên bản & Xuất bản**. Bấm **Xuất bản v{n}** để đăng.
4. Menu **···** của bài có **Ẩn bài**, **Hiện lại**, **Xóa bài**, **Khôi phục**. Bài học không cần qua bước duyệt riêng.

### 4.8. Phiên bản runtime

1. Bấm **Phiên bản runtime** ở thanh bên trái.
2. Đăng ký bản mới: bấm **Đăng ký phiên bản** ở bên phải tiêu đề, **Chọn tệp phiên bản** (.json), bấm **Đăng ký**.
3. Ở cột **Bật / tắt** cuối hàng, bấm **Bật** hoặc **Tắt**, rồi xác nhận **Bật phiên bản** / **Tắt phiên bản**. Học viên chỉ bắt đầu được bài khi phiên bản game của bài đang bật.
4. Phiên bản đã đăng ký không sửa được, chỉ bật hoặc tắt.

---

## Chương 5. Học viên (ứng dụng điện thoại)

Ứng dụng FET3D chỉ có trên Android.

| Nút / mục | Vị trí | Dùng để làm gì |
| :--- | :--- | :--- |
| **Nhà** | Thanh tab dưới cùng, ô 1 | Trang chính, bài đang dở, kết quả gần đây |
| **Bài học** | Thanh tab dưới cùng, ô 2 | Đọc bài học |
| Nút tròn cam **QUÉT** | Giữa thanh tab dưới cùng, nhô lên | Quét QR của tòa nhà |
| **Kết quả** | Thanh tab dưới cùng, ô 4 | Lịch sử các lượt chơi |
| **Tôi** | Thanh tab dưới cùng, ô 5 | Tài khoản, cài đặt, đăng xuất |
| **Hỏi AI** | Nút nổi, góc dưới bên phải (ở tab Bài học và Kết quả) | Hỏi Trợ lý AI |
| Nút quay lại | Góc trên bên trái mỗi màn con | Về màn trước |
| Nút chính của màn | Cố định ở đáy màn hình | Bước tiếp theo, ví dụ **Chuẩn bị phiên** |

### 5.1. Đăng nhập

1. Mở ứng dụng. Màn đăng nhập có tiêu đề **Chào mừng trở lại!**.
2. Gõ **Email** và **Mật khẩu**. Biểu tượng con mắt ở mép phải ô mật khẩu để hiện hoặc ẩn mật khẩu.
3. Bấm **Vào game**. Hoặc bấm **Tiếp tục với Google**.
4. Chưa có tài khoản: bấm **Đăng ký**.
   1. Bước 1: điền thông tin, bấm **Gửi mã xác minh**.
   2. Bước 2: nhập mã 6 số, bấm **Xác thực**.
   3. Bước 3: đặt mật khẩu (12 ký tự trở lên), tích ô xác nhận đây là công cụ học tập, bấm **Tạo tài khoản**.
5. Quên mật khẩu: bấm **Quên mật khẩu?** dưới ô mật khẩu, gõ email, bấm **Gửi liên kết**. Nhớ xem cả mục thư rác.

Lỗi thường gặp: **Email hoặc mật khẩu không đúng.** và **Không kết nối được máy chủ FET3D. Kiểm tra mạng rồi thử lại.**

### 5.2. Quét QR hoặc nhập mã

1. Bấm nút tròn **QUÉT** giữa thanh tab. Hoặc ở tab **Nhà**, bấm **Quét QR để vào**.
2. Cho phép ứng dụng dùng camera. Hướng mã QR vào khung giữa màn hình (**Đưa mã QR vào khung**).
   - Trời tối: bấm nút đèn pin ở góc trên bên phải.
   - Muốn thoát: bấm **X** ở góc trên bên trái.
3. Không quét được: bấm **Nhập mã thủ công** ở khung dưới cùng. Dán liên kết `https://fet3d.io.vn/qr/…` vào ô **Liên kết hoặc mã QR**, bấm **Mở tòa nhà**.
4. Màn tòa nhà hiện tên tòa nhà và trạng thái (**Hoạt động**, **Hết hạn**, **Chưa kích hoạt**). Dòng dưới ghi **Riêng tư** hoặc **Công khai**.
5. Tòa nhà riêng tư:
   1. Khung **Tòa nhà riêng tư** hiện ra.
   2. Gõ mã tổ chức đưa vào ô **Mã tham gia** (ví dụ **VD: FIRE-2026**), bấm **Xác minh mã**.
   3. Sai mã: **Mã tham gia không đúng hoặc đã bị đổi/thu hồi.**
6. Mục **BẢNG NHIỆM VỤ** liệt kê các bài. Mỗi bài có nhãn chế độ **Học**, **Diễn tập**, **Đánh giá**. Bấm vào bài để chuẩn bị.

Lỗi về mã QR:

- **Không tìm thấy tòa nhà**: kiểm tra lại mã.
- **Mã QR này đã bị thu hồi**: xin tổ chức mã mới.

Cả hai màn có nút **Quét lại** và **Về trang chủ**.

### 5.3. Chọn chế độ, tải gói và bắt đầu

1. Trong mục **CHỌN CÁCH CHƠI**, chọn một thẻ:
   - **Học**: **Làm quen tòa nhà, có hướng dẫn. Không chấm điểm.**
   - **Diễn tập**: **Gợi ý từng bước. Không chấm điểm.**
   - **Đánh giá**: **Tự xử lý, không có AI. Được chấm theo tiêu chí.**
2. Bấm **Chuẩn bị phiên** ở đáy màn hình. Chuẩn bị và tải gói chưa tính suất học viên.
3. Màn **Sẵn sàng tải gói nhiệm vụ** hiện dung lượng. Nên dùng Wi-Fi. Bấm **Tải gói nhiệm vụ** ở đáy màn hình.
   - Vòng tròn hiện phần trăm đã tải.
   - Muốn dừng thì bấm **Hủy tải**. Phần đã tải được giữ lại để tải tiếp.
   - Lỗi thì bấm **Thử tải lại**.
4. Tải xong hiện **Gói sẵn sàng** và **Đã tải và kiểm tra toàn vẹn**. Bấm **Bắt đầu phiên** ở đáy màn hình. Bắt đầu cần có mạng. Sau khi đã vào chơi, mất mạng vẫn chơi tiếp được.
5. Màn **Đang mở màn chơi…** hiện ra, rồi vào game (xem Chương 6).

Các trường hợp bị chặn:

- **Tòa nhà đã hết suất**: liên hệ tổ chức.
- **Máy không đủ bộ nhớ trống để tải bài…**: xóa bớt dữ liệu trên máy rồi tải lại.
- Màn chơi bị lỗi: **Màn chơi gặp lỗi và đã dừng. Hãy thử lại; nếu vẫn lỗi, hãy tải lại gói nhiệm vụ.**

### 5.4. Chơi lại bài đã tải

1. Ở tab **Nhà**, bấm thẻ **Bài đã tải**. Màn này cũng hiện khi máy offline.
2. Mỗi bài có nhãn **Sẵn sàng trên máy** hoặc **Tải dở, sẽ tải tiếp**.
3. Bấm **Chơi lại**. Ứng dụng mở lại bước chọn chế độ. Chơi lại cần mạng để kiểm tra quyền.

Mỗi lần chơi lại là một lượt mới. Nếu bài có phiên bản mới, ứng dụng tự tải gói mới.

### 5.5. Xem kết quả

1. Chơi xong, ứng dụng mở **Kết quả phiên**.
   - Chưa có mạng: hiện **Kết quả đã lưu trên máy**. Kết quả sẽ tự gửi khi có mạng.
   - Chờ lâu: bấm **Đồng bộ lại** ở đáy màn hình.
2. Kết quả hiện nhãn **Đạt**, **Chưa đạt**, **Chưa hoàn thành** hoặc **Không chấm điểm**, kèm điểm phần trăm và một dòng lý do. Ví dụ:
   - **Bạn đạt mọi yêu cầu của bài đánh giá.**
   - **Còn một tiêu chí bắt buộc chưa đạt.**
   - **Học và Diễn tập không chấm Đạt/Chưa đạt. Chọn Đánh giá để được chấm.**
3. Khung **TIÊU CHÍ** liệt kê từng tiêu chí với dấu ✓ hoặc ✗. Ví dụ **Số bước** kèm **N bước**, hoặc **Mức đi đúng đường ngắn nhất**.
4. Nút ở đáy màn hình:
   - **Chơi lại**, hoặc **Thử Đánh giá** nếu lượt vừa rồi không được chấm.
   - **Hỏi AI**.
   - **Trang chủ**.
5. Xem lại sau: tab **Kết quả**. Lọc bằng các nút **Tất cả**, **Đánh giá**, **Diễn tập**, **Học**. Bấm vào một dòng để mở chi tiết.

Kết quả do FET3D chấm cho mục đích học tập, không phải chứng nhận an toàn PCCC. Chơi lại không giới hạn.

### 5.6. Tab Tôi

1. Bấm **Tôi** ở ô ngoài cùng bên phải của thanh tab.
2. Các dòng:
   - **Bài đã lưu**.
   - **Hỏi AI**: hiện số lượt còn lại trong ngày.
   - **Hỗ trợ & phản hồi**.
   - **Cài đặt tài khoản**.
3. Đổi mật khẩu: **Cài đặt tài khoản** → mục **BẢO MẬT** → **Đổi mật khẩu**. Đổi xong, mọi thiết bị bị đăng xuất.
4. Bấm **Đăng xuất** (nút đỏ cuối trang). Ứng dụng đăng xuất ngay, không hỏi lại.

Lưu ý về AI: AI bị khóa khi đang làm bài **Đánh giá**. Ứng dụng hiện **AI tạm khóa**.

---

## Chương 6. Trong game (màn chơi trên điện thoại)

Màn chơi nằm ngang. Vị trí dưới đây tính theo màn hình ngang.

| Nút / mục | Vị trí | Dùng để làm gì |
| :--- | :--- | :--- |
| **Bắt đầu** | Giữa, đáy thẻ giới thiệu | Vào chơi |
| Cần điều khiển (**Kéo để di chuyển**) | Góc dưới bên trái | Đi; đẩy hết cỡ để chạy |
| Vùng còn lại của màn hình | Bất kỳ chỗ trống | Kéo một ngón để xoay góc nhìn; chụm hai ngón để phóng to, thu nhỏ |
| Đồng hồ (**00:00**) | Giữa, trên cùng | Thời gian đếm ngược hoặc đếm lên |
| Dải mục tiêu | Giữa, dưới đồng hồ | Mục tiêu hiện tại; bấm để mở hoặc gập thẻ **Nhiệm vụ** |
| Thẻ đồ cầm tay | Góc trên bên trái | Đồ đang cầm và tình trạng của nó; nút đặt đồ xuống |
| Thẻ **Nhiệm vụ** | Bên trái, dưới thẻ đồ cầm tay | Danh sách việc cần làm |
| Bốn nút tròn | Góc trên bên phải | Tạm dừng; đổi góc nhìn; gọi 114; đèn pin |
| Bản đồ nhỏ | Góc trên bên phải, dưới bốn nút tròn | Vị trí của bạn và tên tầng; bấm để mở bản đồ lớn |
| Máu, thể lực, **Khói N%**, **Nhiệt N°** | Giữa, đáy màn hình | Tình trạng nhân vật |
| Nút hành động với đồ cầm tay | Góc dưới bên phải | Ví dụ **Rút chốt**, **Phun**, **Che mũi** |
| **Cúi thấp** / **Bò** / **Đứng dậy**, **Nhảy** / **Leo lên** | Góc dưới bên phải, phía trên | Đổi tư thế; nhảy hoặc leo |
| Ô hành động trên đồ vật | Ngay trên đồ vật đang nhìn | Ví dụ **Mở cửa**, **Lấy bình**, **Nhấn báo cháy** |
| **Kết thúc lượt** | Giữa, đáy màn hình (khi đã ra ngoài) | Kết thúc ngay, không cần tới điểm tập kết |

Bốn nút tròn ở góc trên bên phải không có chữ, chỉ có biểu tượng. Thứ tự từ mép phải vào: tạm dừng, đổi góc nhìn, điện thoại 114, đèn pin. Hình biểu tượng: (chưa xác minh).

### 6.1. Thẻ giới thiệu và bắt đầu

1. Khi vào màn chơi, một thẻ hiện ở giữa màn hình:
   - Góc trên bên trái thẻ: tên chế độ, **LÀM QUEN**, **LUYỆN TẬP CÓ HƯỚNG DẪN** hoặc **ĐÁNH GIÁ**.
   - Thân thẻ: tên bài và hướng dẫn.
   - Bên phải thẻ: khung **NHIỆM VỤ CỦA BẠN** với danh sách đánh số.
2. Nếu có, chọn **Nhân vật** **Nam** hoặc **Nữ** ở góc trên bên phải thẻ.
3. Chế độ **ĐÁNH GIÁ** có thêm dòng **Chế độ đánh giá: không có gợi ý, kết quả do hệ thống chấm sau khi đồng bộ.** Chế độ có hướng dẫn có thêm dòng **Nút nên bấm sẽ phát sáng và có gợi ý trên màn hình.**
4. Bấm **Bắt đầu** ở đáy thẻ.

### 6.2. Di chuyển và góc nhìn

1. Đặt ngón cái vào nửa trái màn hình (khoảng 45% bên trái) rồi kéo. Cần điều khiển hiện ngay chỗ ngón tay chạm.
2. Đẩy cần gần hết cỡ để chạy. Viên **Chạy** hiện phía trên cần điều khiển. Chạy tốn thể lực, thể hiện ở thanh mảnh dưới thanh máu.
3. Kéo một ngón ở vùng trống bên phải để xoay góc nhìn. Chụm hai ngón để phóng to, thu nhỏ.
4. Bấm nút đổi góc nhìn (nút thứ hai từ mép phải, góc trên) để chuyển giữa góc nhìn thứ nhất và thứ ba.
5. Khói xuống thấp: bấm **Cúi thấp**. Bấm tiếp để **Bò**. Bấm lần nữa để **Đứng dậy**.
6. Có gờ trước mặt: nút **Nhảy** đổi thành **Leo lên** và phát sáng.

### 6.3. Thẻ Nhiệm vụ và dấu tích

1. Thẻ nằm bên trái, dưới thẻ đồ cầm tay. Thẻ tự mở 8 giây khi bắt đầu, và 3 giây mỗi khi xong một việc.
2. Bấm tiêu đề thẻ, hoặc bấm dải mục tiêu ở giữa trên cùng, để mở hoặc gập thẻ.
3. Ở chế độ **Học** và chế độ có hướng dẫn:
   - Tiêu đề ghi **Nhiệm vụ d/n**, ví dụ "Nhiệm vụ 2/5".
   - Mỗi dòng có dấu: vòng rỗng là chưa làm, dấu tích xanh là đã xong, cảnh báo đỏ là đã vượt giới hạn.
   - Xong một việc hiện **Đã xong: …**. Phạm lỗi hiện **Chưa đạt: …**.
4. Ở chế độ **Đánh giá**, thẻ chỉ ghi **Nhiệm vụ**. Các dòng là chấm xám, không đếm số, không đánh dấu tích, không báo xong. Kết quả chỉ có sau khi chơi xong và đồng bộ.
5. Việc không bắt buộc có đuôi **(nên làm)**.

### 6.4. Bản đồ nhỏ, tên tầng và bản đồ lớn

1. Bản đồ nhỏ ở góc trên bên phải, dưới bốn nút tròn. Hướng bắc ở phía trên, mũi tên giữa là bạn.
2. Tên tầng ở góc dưới bên trái bản đồ: **Tầng trệt**, **Tầng 2**, **Hầm 1**, …
3. Bấm bản đồ nhỏ để mở bản đồ lớn:
   - Góc trên bên trái: **Bản đồ** và **Bạn đang ở …**.
   - Góc trên bên phải: nút **×** để đóng.
   - Cột giữa bên phải: lên tầng, tên tầng, xuống tầng, **+** và **−** để phóng to, thu nhỏ.
   - Góc dưới bên phải: **Vị trí của tôi**.
   - Góc dưới bên trái: **Chú giải** (bấm để mở).
4. Kéo để di bản đồ, chụm hai ngón để phóng to. Trận vẫn chạy khi đang mở bản đồ.
5. Ở chế độ **Đánh giá**, bản đồ không hiện đám cháy và đường thoát gợi ý.

### 6.5. Đồ cầm tay

1. Đi tới đồ vật. Tên đồ vật hiện ngay trên đồ, kèm các ô hành động, ví dụ **Lấy bình**, **Nhặt khăn**, **Nhúng nước**. Bấm ô để làm.
2. Thẻ ở góc trên bên trái hiện đồ đang cầm:
   - Tay không: **Tay không**.
   - Bình chữa cháy: **Bình chữa cháy**, kèm **Chưa rút chốt** hoặc **Còn N%**.
   - Khăn: **Khăn ướt** hoặc **Khăn khô**. Khăn ướt kèm **Còn Ns**. Khăn khô kèm **Nhúng nước trước khi dùng**.
3. Dùng đồ bằng các nút tròn ở góc dưới bên phải, ví dụ **Rút chốt**, **Phun**, **Mở van**, **Phun nước**, **Che mũi**, **Đeo mặt nạ**, **Trùm lên lửa**. Nút có chữ **· giữ** thì phải giữ ngón tay.
4. Đặt đồ xuống: bấm nút tròn ở mép phải thẻ đồ cầm tay.
5. Cầm đồ ở tay trái: thẻ thứ hai **Tay trái: …** hiện bên dưới. Nút tròn bên phải thẻ này để đổi tay.

### 6.6. Gọi 114 và đèn pin

1. Gọi 114: bấm nút điện thoại (nút thứ ba từ mép phải, góc trên). Hiện **Đang gọi 114…**, rồi **Đã gọi 114: báo địa chỉ, tầng đang cháy và số người còn kẹt**.
2. Đèn pin: bấm nút ngoài cùng bên trái trong bốn nút tròn. Hai tay đều đang cầm đồ thì không bật được. Mất điện ở chế độ có hướng dẫn sẽ có gợi ý **Mất điện: bấm nút đèn pin ở góc trên để soi đường.**

### 6.7. Thang máy

1. Vào cabin thang máy. Danh sách tầng hiện ở giữa mép phải màn hình. Tầng cao nhất ở trên cùng.
2. Tầng đang đứng ghi **(đang ở đây)**. Bấm tên tầng cần tới. Không chọn gì thì danh sách tự đóng sau 15 giây.
3. Khi có cháy, đừng dùng thang máy. Dùng thang máy bị trừ điểm. Cabin có thể dừng giữa tầng: **Thang máy dừng giữa tầng vì mất điện, khói lùa vào cabin. Khi có cháy không bao giờ dùng thang máy!**
4. Hãy đi cầu thang bộ. Ở chế độ **Học** và chế độ có hướng dẫn, dòng chỉ đường dưới dải mục tiêu ghi **Xuống tầng · cầu thang N m**.

### 6.8. Thoát ra, điểm tập kết và kết thúc

1. Ở chế độ **Học** và chế độ có hướng dẫn, dòng chỉ đường ở giữa trên cùng ghi **Lối thoát · N m**. Một vệt chỉ đường hiện trên sàn. Chế độ **Đánh giá** không có dòng và vệt này.
2. Ra khỏi tòa nhà:
   - Bài không có điểm tập kết: hiện **Bạn đã thoát ra an toàn**, lượt kết thúc.
   - Bài có điểm tập kết: hiện **Bạn đã ra ngoài. Đi tới điểm tập kết.** Tới điểm tập kết thì lượt kết thúc sau 2 giây.
3. Muốn dừng ngay sau khi đã ra ngoài: bấm **Kết thúc lượt** ở giữa đáy màn hình.
4. Tạm dừng: bấm nút ngoài cùng bên phải trong bốn nút tròn. Thẻ **Tạm dừng** có hai nút:
   - **Tiếp tục**.
   - **Bỏ bài tập**: dừng ngay, không hỏi lại. Khi đã ra ngoài, nút này đổi thành **Kết thúc lượt**.
5. Thẻ kết quả hiện ở giữa màn hình:
   - Tiêu đề, ví dụ **Bạn đã thoát ra và tới điểm tập kết.** hoặc **Hết thời gian.**
   - **Thời gian: mm:ss**.
   - **Số bước: khoảng N bước (X m)**.
   - **Đường ngắn nhất: X m**.
6. Bấm **Thoát** ở đáy thẻ. Ứng dụng mở màn **Kết quả phiên** (xem mục 5.5). Đạt hay chưa đạt chỉ có sau khi ứng dụng đồng bộ với máy chủ.

Lượt cũng kết thúc khi hết giờ, hoặc khi nhân vật gục ngã. Gục ngã hiện **Bạn đã gục ngã vì khói và nhiệt**.

---

## Phụ lục. Những điều mã nguồn chưa xác nhận

Các mục dưới đây không ghi vào hướng dẫn, hoặc ghi kèm "(chưa xác minh)":

- Hình vẽ các biểu tượng không có chữ trong game: bốn nút tròn góc trên bên phải, nút đặt đồ xuống, nút đổi tay. Chỉ biết thứ tự và chức năng.
- Nút Back của Android có mở thẻ **Tạm dừng** trong game không.
- Vị trí điểm ảnh chính xác trên từng điện thoại. Vị trí trong hướng dẫn tính theo khung chuẩn 1920×1080 và vùng an toàn của màn hình.
- Danh sách đầy đủ các thông báo khi thao tác với cửa, khăn, bình chữa cháy trong game (khoảng 85 câu).
- Nội dung trang báo cáo của một tổ chức trong khu quản trị, mục **Báo cáo theo kỳ** ở tổng quan quản trị, trang **Hỗ trợ & nhật ký**, **AI & nguồn tri thức** và thẻ **Hạn mức AI**.
- Các thẻ con **Hồ sơ phương án**, **Kỹ thuật**, **Ghi chú** của thẻ **IFC**. Các trang **Hồ sơ tổ chức**, **Hỗ trợ & phản hồi**, **Quét mô hình IFC** của tổ chức.
- Toàn bộ nội dung tab **Bài học** trong ứng dụng điện thoại.

Những thứ mã nguồn cho thấy **không có**, nên hướng dẫn không chỉ tới:

- Liên kết "Quên mật khẩu" trên trang đăng nhập web.
- Biểu mẫu đăng ký hoặc xin báo giá trên trang **Dành cho tổ chức**.
- Liên kết Google Play, tệp cài đặt hoặc mã QR tải ứng dụng trên trang **Tải ứng dụng**.
- Nút "AI gợi ý" riêng trong trình soạn kịch bản.
- Lựa chọn mẫu khi bấm **+ Tạo kịch bản**. Mẫu lấy từ **Thư viện mẫu** hoặc thẻ **Thư viện** trong trình soạn.
- Nút tải ảnh mã QR. Chỉ có **In mã QR** và **Sao chép liên kết**.
- Trang danh sách học viên cho tổ chức, và trang kết quả riêng cho từng công trình.
- Nút bắt đầu chơi trên web.
- Bộ đếm bước trong lúc chơi. Số bước chỉ hiện ở thẻ kết quả.
- Hộp hỏi lại khi bấm **Bỏ bài tập** trong game hoặc **Đăng xuất** trong ứng dụng.
