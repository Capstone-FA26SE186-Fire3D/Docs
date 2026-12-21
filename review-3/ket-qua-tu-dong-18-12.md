# Kết quả kiểm tra tự động ngày 18/12/2026

Đây là kết quả đã chạy trên máy phát triển. Chúng giúp phát hiện lỗi trong code; không thay cho việc nhóm mở file IFC thật, sử dụng điện thoại Android và đi hết kịch bản demo.

Các thay đổi được chuẩn bị trên nhánh `feature/review3-ready-for-pr` của từng repo, lấy từ `main`. Mã dưới đây là **mốc gốc**, không phải mã của bản đã sửa. Chưa triển khai ứng dụng; hai migration Review 3 đã áp lên database Supabase FET3D lúc 23:19 ngày 18/12/2026 sau khi sao lưu.

| Phần | Mốc gốc | Đã chạy | Kết quả |
|---|---|---|---|
| IFC worker | `c9282c8` | Toàn bộ bộ kiểm tra Python của worker | 85 đạt, 0 bỏ qua; 155 giây |
| Mobile | `3382c14` | Kiểm tra kiểu dữ liệu và bộ kiểm tra Node sau sửa lỗi đồng thời khi lưu token | Kiểu dữ liệu đạt; 252 test đạt, 0 bỏ qua |
| Web FE | `b700108` | Bộ kiểm tra Node, lint, typecheck, build và trình duyệt | 105 test Node đạt; lint/typecheck/build đạt; lượt trình duyệt xác nhận IFC cuối đạt 13/13 |
| BE | `35a6096` | Bộ kiểm tra chọn theo phạm vi Review 3 và các luồng liên quan, có PostgreSQL thật với tài khoản DB hạn chế quyền | 51/51 đạt, 0 bỏ qua; khoảng 4 phút 48 giây. Không phải toàn bộ bộ test BE |

Worker còn một cảnh báo từ thư viện Starlette. Mobile còn cảnh báo cách Node nhận diện loại module. Hai cảnh báo không làm các lệnh trên thất bại.

## Những lỗi đã có bằng chứng trước và sau khi sửa

Ở worker, đưa các bài kiểm tra mới vào code gốc cho kết quả 9 lỗi và 4 đạt. Sau khi bổ sung xử lý, bộ kiểm tra đầy đủ đạt như bảng trên. Mẫu IFC được tạo có chủ đích để đối chiếu số lượng từng loại cấu kiện; đây là **file tổng hợp phục vụ test**, không phải một công trình thực tế đã được chuyên gia kiểm tra.

Đáp án mẫu tổng hợp được ghi riêng tại `AI/ifc-worker/tests/fixtures/inventory-oracle.json`: 4 tầng (gồm tầng hầm và mái), 2 không gian, 3 cửa, 1 cầu thang, 3 vế thang, 1 dốc và 1 vế dốc. Hai vế có quan hệ rõ với cầu thang; một vế chưa có quan hệ. Bài test so với đáp án xây dựng sẵn này, không lấy số worker trả về làm số mong đợi.

Hai file JSON worker dùng làm mẫu đầu vào kiểm tra BE đã được đối chiếu SHA-256 với bản worker tạo ra: trùng nhau. Việc trùng file đầu vào chưa chứng minh BE lưu/đọc đúng; phần đó có bài kiểm tra riêng.

BE đã chạy các cổng SQL bằng quyền hạn chế để đăng ký đầu ra và hoàn tất xử lý, sau đó đọc lại danh sách lỗi qua API có đăng nhập. Các ca này kiểm tra số lượng, quan hệ cầu thang/vế thang, mã cấu kiện và bước lỗi còn nguyên; thông tin nhạy cảm bị loại; số chưa biết vẫn là chưa biết. Đây chưa phải luồng worker gửi HTTP và tải S3 từ đầu đến cuối.

Các ca DB còn kiểm tra xác nhận chỉ áp dụng cho đúng phiên bản/lần xử lý, giữ lịch sử bất biến, chặn người không có quyền và yêu cầu đã cũ; địa chỉ hiện tại dùng đúng tỉnh/xã đã chọn. Quét QR, xem và tải bài không tăng suất; bắt đầu lần đầu tăng một suất, học lại không tăng; hai người tranh suất cuối chỉ một người được cấp. Nâng cấp giữ số đã dùng và thời hạn; gia hạn được kiểm tra riêng.

Lượt BE trước có 44/46 đạt, hai lỗi thuộc dữ liệu kiểm thử: mong đợi nhóm cũ khi thiếu diện tích, và thử tạo lần kiểm tra thứ hai cho cùng công việc vốn bị ràng buộc duy nhất. Đã sửa mong đợi theo quy tắc mới và dùng một công việc mới có đầu vào khác, giữ nguyên ràng buộc hệ thống. Kiểm tra thêm đã phát hiện mã địa chỉ mới làm thay đổi dấu nhận diện yêu cầu tạo cũ; đã tái hiện lỗi trước sửa và đạt sau sửa. Lượt cuối 49/49 bao gồm kiểm tra lại các điểm này; không cộng các lượt thử với nhau.

Web có lượt kiểm tra trình duyệt rộng đạt 65/65, rồi lượt tập trung 12/12 cho số cầu thang/vế thang, danh mục/địa chỉ, xác nhận và ngữ cảnh phiên bản xử lý. Hai lượt này diễn ra trước đợt sửa căn hàng form cuối. Việc ô không chồng lên nhau chưa chứng minh chúng thẳng hàng: kiểm tra tọa độ bổ sung đã tái hiện độ lệch 15–18 px. Sau sửa, 4/4 ca căn hàng, báo lỗi khi tạo gói và phản hồi 412 khi chỉnh gói đã đạt. Sau bản build cuối có bổ sung các loại con IFC4, kiểm tra lại căn hàng đạt 2/2: cả ba cặp ô lệch tối đa 1 px ở CSS zoom 125%/150%.

Các lượt trình duyệt có phần trùng nhau, không cộng thành số ca độc lập. CSS zoom trong test chưa thay cho việc thử phóng to bằng trình duyệt thật. Dữ liệu API ở các ca giao diện là dữ liệu giả lập; file IFC nhỏ dùng để thử trình duyệt được ghi rõ là file tổng hợp.

Ở mobile, yêu cầu bắt đầu học có thể trả về sau khi người dùng đã đổi tài khoản hoặc đổi bài. Phần sửa kiểm tra lại ngữ cảnh trước/sau khi lưu quyền tiếp tục và trước khi mở Unity. Bài kiểm tra tái hiện lỗi đã thất bại trước khi sửa và đạt sau khi sửa. Màn chuẩn bị cũng được khởi tạo lại khi đổi tài khoản, bài hoặc QR, tránh dùng thông tin bài cũ trong lúc chờ kiểm tra quyền mới. Khi mất phản hồi, yêu cầu thử lại giữ mã yêu cầu ban đầu. Không đổi cách tính suất hay thuật toán game.

Log trên máy phát triển nằm trong thư mục riêng `.codex/local/` của mỗi worktree: worker có `review3-test-results.txt` là bản ghi lại kết quả terminal; mobile có `review3-mobile-tests.log` là đầu ra bộ test. Các file này không được đưa vào repo dùng chung.

BE có `review3-final-green.log` và `review3-final-methods.txt` ghi kết quả cùng danh sách phương thức đã chọn. Lệnh chạy là `dotnet test Fire3D/Fire3D.AuthTests --no-build --no-restore --filter <danh sách phương thức> --logger console;verbosity=normal`, sau khi đã build bằng lượt kiểm tra hồi quy. OpenAPI đã được xuất lại và danh sách route được sinh lại; `git diff --check` đạt. Build vẫn báo cảnh báo bảo mật ở các phụ thuộc có sẵn; đợt này chưa nâng phiên bản thư viện và không phải một đợt kiểm toán bảo mật.

## Những việc vẫn chưa được coi là đã nghiệm thu

### Cập nhật sau ba lỗi phát hiện khi review

Các lượt 245 test Mobile và 49 test BE ở phần diễn giải trên là kết quả trước đợt sửa cuối. Lượt mới nhất trong bảng đầu tài liệu đã thay thế các số đó; không cộng số test giữa các lượt.

- Mobile tuần tự hóa thao tác lưu, đọc và dọn token theo từng phiên; yêu cầu của màn hình cũ không xóa token vừa gia hạn. Bài thử dùng SecureStore mô phỏng để điều khiển thứ tự thao tác. Toàn bộ 252 test và typecheck đạt.
- Web giữ nguyên khóa chống trùng, nội dung và ETag ban đầu khi thử lại sau mất phản hồi; tải lại trạng thái sau thành công. Lỗi 412 giữ ghi chú để người dùng đối chiếu lại; đổi revision không nhận phản hồi muộn của màn hình cũ. Lượt trình duyệt cuối đạt 13/13, sau một lượt 12/13 bị hết thời gian chờ request GET đầu tiên; đã chờ đúng sự kiện request và chạy lại toàn bộ.
- Ghi chú được xuống dòng và dùng tab, giới hạn 1–2.000 ký tự sau khi bỏ khoảng trắng ASCII ở hai đầu. Lỗi gắn vào trường reason, hiển thị dạng văn bản an toàn và giữ xuống dòng. API chặn NUL trước khi gửi PostgreSQL.
- Hai bài thử PostgreSQL bổ sung kiểm tra dữ liệu đọc lại, số bản xác nhận và audit thật khi thử lại, tính bất biến và nâng cấp từ database đã có migration Review 3. Toàn bộ bộ hồi quy chọn theo phạm vi đạt 51/51. Bài thử nâng cấp chép fixture vào database độc lập; không coi đó là nghiệm thu toàn bộ quan hệ khóa ngoại.
- Đã áp `20261218100000_BuildingReview3` và `20261218110000_Review3ConfirmationReason` lên Supabase sau khi sao lưu. Kiểm tra sau commit cho thấy dữ liệu công trình cũ và quyền các hàm cũ giữ nguyên, danh mục đủ 34 tỉnh/thành và 3.321 xã/phường, RLS và trigger bất biến được bật. Đăng nhập runtime thực đọc được danh mục, gọi được gate và không có quyền ghi trực tiếp bảng xác nhận. Việc này chưa chứng minh luồng ứng dụng sau triển khai.

Log mới trong `.codex/local/` của từng repo: Mobile `review3-mobile-fixes-tests.log`; FE `review3-fe-fixes-tests.log`, `review3-confirmation-verified.log`, các log lint/typecheck/build `review3-fe-fixes-*`; BE `review3-fixes-final.log`, `review3-reason-final.log`. Log và archive sao lưu không đưa vào repo dùng chung.

### Các phần cần chạy thực tế

- Đối chiếu số liệu của một công trình IFC thật với bảng đếm độc lập do người kiểm tra lập.
- Upload qua web, xử lý bằng worker, lưu tại BE và kiểm tra kết quả trên mô hình trong cùng một lượt chạy thực tế.
- Chạy Android trên thiết bị thật, gồm đổi tài khoản, mất mạng và thử lại khi bắt đầu học. Lúc kiểm tra chưa có thiết bị kết nối.
- Dựng và chạy gói qua Blender/Unity; thử một buổi demo dài hơn một giờ.
- Thẩm tra căn cứ pháp luật của toàn bộ ngưỡng phân nhóm và các mẫu hồ sơ.

Không cộng các nhóm ca trong tài liệu nghiệm thu thành số test đã đạt. Những mục chưa chạy thực tế ở trên vẫn cần bằng chứng riêng trước khi kết luận đã nghiệm thu toàn hệ thống.
