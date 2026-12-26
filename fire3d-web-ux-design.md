# Fire3D — đặc tả UX web và hướng hình ảnh

> Hiện trạng implementation và giới hạn nghiệm thu: xem [đối chiếu source 21/10/2026](implementation-status.md). Các thiết kế và bằng chứng lịch sử bên dưới không thay thế kiểm chứng deployment hiện hành.

**Đối chiếu auth hiện hành — 21/10/2026:** theo [BE authentication](../BE/docs/authentication.md) và [API guide](../BE/docs/api-docs.md). Local registration: form → OTP → registrationToken → register trả account → login riêng. Google mới nhận proof `OnboardingRequired`; `POST /api/auth/google/onboarding/complete` tạo account/phiên và trả 201 Authenticated. Đã có `POST /api/me/link-google` (mật khẩu local hiện tại + Firebase ID token) và `POST /api/me/password` (đặt mật khẩu local đầu tiên cho Google-only). Mất response hoặc proof đã dùng phải xác minh Google/exchange lại; không tự phát lại JWT từ receipt. Firebase thật, database và client/deployment vẫn cần nghiệm thu riêng.

**Trạng thái:** thiết kế và prototype FE đã triển khai; chưa nghiệm thu đầy đủ chất lượng hình ảnh/hiệu năng

**Cập nhật:** 2026-09-16
**Phạm vi:** website công khai, cổng Learn, Góc học tập và khu quản lý tổ chức

**Đồng bộ thiết kế ngày 03/10/2026:** yêu cầu nghiệp vụ, SQL design v7, ERD Markdown và Word ý tưởng đã được đồng bộ. Tên bảng/function là contract thiết kế, không chứng minh migration/API/runtime đã triển khai. [Requirements](fire_evacuation_requirements.md) là nguồn yêu cầu sản phẩm; [ghi chú quyết định](phan_tich_khoang_cach_va_quyet_dinh_nghiep_vu.md) ghi lại lựa chọn và chi tiết còn mở.

## 1. Ý tưởng sản phẩm

Fire3D dùng một website chung và điều hướng theo nhu cầu. Khách có thể mở landing, khám phá dự án, đọc/tìm bài Learn và xem cách tham gia tập huấn mà không cần chọn vai trò trước. Đăng nhập chỉ xuất hiện khi hành động cần dữ liệu cá nhân hoặc quyền nghiệp vụ.

Thanh menu thống nhất:

```text
Khám phá · Dành cho tổ chức · Learn · Về chúng tôi       Đăng nhập · Tải ứng dụng
```

Landing dùng một hành trình góc nhìn thứ nhất trong công trình đang cháy. Người xem cuộn để di chuyển qua không gian, hiểu Fire3D qua những gì đang xảy ra trong công trình, rồi mới gặp hai hướng đi theo nhu cầu:

```text
POV trong công trình đang cháy
  -> giới thiệu không gian, tập huấn và kết quả
  -> hai ngã rẽ
       -> Tôi muốn tập huấn -> cảnh thu vào điện thoại -> đăng nhập/Góc học tập
       -> Tôi muốn tổ chức tập huấn -> mặt cắt tòa nhà -> Dành cho tổ chức
```

Hai nhánh là điều hướng nội dung, không thay đổi loại tài khoản. Menu vẫn cho phép truy cập trực tiếp từng khu vực.

## 2. Hệ thống hình ảnh

### 2.1. Màu sắc

| Vai trò | Giá trị |
|---|---|
| Nền chính | `#141719` |
| Bề mặt nổi | `#202629` |
| Chữ chính | `#F3F5F4` |
| Chữ phụ | `#B8C1C4` |
| Ember cam, hành động chính | `#EE8654` |
| Chữ trên nền ember | `#141719` |

Cam là tín hiệu thương hiệu và hành động chính. Màu biển báo, đèn thoát và trạng thái trong cảnh phải giữ ngữ nghĩa riêng; không dùng cam cho mọi trạng thái. Trạng thái quan trọng luôn đi cùng chữ hoặc biểu tượng để không phụ thuộc màu.

### 2.2. Chữ và bố cục

- Font đề xuất: **Be Vietnam Pro**, self-host WOFF2 có đủ dấu tiếng Việt; fallback `system-ui, sans-serif`.
- Thân bài dùng weight 400, điều hướng 500, tiêu đề 600–700. Không dùng font display hẹp làm giảm khả năng đọc tiếng Việt.
- Hero heading khởi điểm 48–72 px trên desktop và 32–44 px trên mobile. Thân bài 16–18 px.
- Learn dùng 18 px, line-height khoảng 1.7 và measure khoảng 60–70 ký tự để đọc dài thoải mái.
- Khoảng cách theo nhịp 8 px; vùng bấm tối thiểu 44 px; nút bo 8 px; bề mặt nội dung bo 12 px.
- Landing giữ chữ ngắn, tương phản trên vùng tối ổn định. Learn, Về chúng tôi và Dành cho tổ chức dùng bố cục đọc rõ, không đặt đoạn dài lên vùng khói sáng.
- Headline định hướng: **“Làm quen hôm nay. Chủ động ngày mai.”**

Font, cỡ chữ và spacing ở trên là mặc định thiết kế để dựng prototype; cần kiểm tra lại bằng ảnh chụp thực tế, dấu tiếng Việt và độ tương phản ở frame sáng nhất trước khi khóa design token.

## 3. Storyboard landing

### Cảnh 1 — bước vào

Khung hình mở ngay trong hành lang, không có màn hình chọn vai trò. Camera ở tầm mắt người, đường chân trời ổn định. Ánh sáng chính yếu, một nguồn lửa ở bên cạnh hoặc phía xa tạo vùng ember trên sàn, tường và khung cửa. Headline và một câu mô tả ngắn nằm ở vùng ít khói.

### Cảnh 2 — nhận ra không gian

Cuộn xuống đưa camera tiến theo đường đi đã dựng. Các mốc như cửa, cột, cầu thang, biển thoát và điểm cháy giúp người xem hiểu công trình. Khói chia lớp gần và xa, có thể khuất sau cửa/cột; không đặt một lớp khói phẳng lên toàn màn hình.

### Cảnh 3 — hiểu cách tập huấn

Khi camera đi qua các mốc, nội dung lần lượt giải thích: làm quen không gian, thử quyết định trong mô phỏng, xem lại lựa chọn và kết quả. Mỗi thông điệp xuất hiện tại một khoảng camera di chuyển chậm, sau đó giữ đủ lâu để đọc.

### Cảnh 4 — điểm chuyển

Camera đi qua khung cửa hoặc vùng khói dày. Vật thể tiền cảnh che một phần khung hình để tạo chuyển cảnh tự nhiên. Hình học và ánh sáng của cảnh kế tiếp khớp phối cảnh với cảnh trước; không dùng màn hình trắng hoặc đường phân đoạn trang lộ rõ.

### Cảnh 5 — hai ngã rẽ

Hai lựa chọn hiện bằng nhãn nhu cầu, không bằng tên role:

- **Tôi muốn tập huấn**
- **Tôi muốn tổ chức tập huấn**

Trong cảnh 3D, hai lựa chọn là chữ sơn trên tường với mũi tên và vùng bấm trong suốt có nhãn truy cập. Khi đã chọn nhánh, các liên kết chữ cho phép đổi lựa chọn; nút Tiếp tục chỉ điều hướng khi chuyển cảnh ổn định. Bản reduced motion dùng điều khiển HTML thông thường. Nếu không chọn, cảnh giữ trạng thái chờ.

## 4. Motion và tương tác

- Cuộn xuống tiến và cuộn lên lùi theo cùng một đường camera. Dừng cuộn thì camera dừng tại vị trí hiện tại; khói, lửa và ánh sáng môi trường tiếp tục chuyển động nhẹ.
- Không phát lùi video cháy. Nếu dùng clip tham khảo hoặc video dựng sẵn, clip chỉ chạy theo chiều tiến; trạng thái lùi dùng frame seek hoặc lớp 3D tương ứng.
- Camera dùng nội suy mượt, không rung đầu liên tục, không scroll-jacking và không tự kéo trang vượt quyền điều khiển của người dùng.
- Cao trào của hành trình POV là điểm mở ra hai nhánh. Theo cập nhật prototype, nhánh tổ chức có thêm diễn tiến cháy đen và sụp từng khu khi người xem ở lại đủ lâu; không áp dụng cảnh sụp cho POV/điện thoại.
- Chuyển nhánh có thể bị ngắt; thao tác mới tiếp tục từ vị trí camera hiện tại và kết thúc ở lựa chọn cuối cùng, không snap về một nhánh cũ.
- Hiệu ứng lặp phải dừng khi tab ẩn. Tải cảnh theo vùng nhìn, giải phóng tài nguyên khi rời landing và tránh khởi tạo nhiều renderer.
- `prefers-reduced-motion: reduce` tắt camera transform, particle và biến dạng; thay bằng ảnh tĩnh, fade tối đa 200 ms và các liên kết vẫn hoạt động.
- Mobile dùng bố cục và crop riêng, giảm mật độ khói/particle, cho phép bỏ WebGL khi thiết bị không đáp ứng; nội dung và hai nhánh vẫn phải sử dụng được.

Các nguyên tắc này dựa trên `scroll-craft`, `3dviz-pro-max` và các record `state-playback`, `physics-timeline-lifecycle`, `interruptible-focus`, `loop-seam-continuity` trong bộ `motion-profile`. Đây là hướng dẫn thực thi, không phải bằng chứng hiệu năng đã đo.

## 5. Hai nhánh sau ngã rẽ

### 5.1. Người muốn tập huấn

Camera rẽ vào một vùng sáng hơn; cảnh công trình thu nhỏ thành mô hình trong màn hình Android. Một QR minh họa có thể xuất hiện như tín hiệu “mở hoạt động trên điện thoại”, nhưng không được hiểu là cài một game mới cho mỗi tòa nhà.

- Khách chưa đăng nhập: chọn tiếp tục sẽ đưa tới đăng nhập, sau đó về Góc học tập.
- Trainee đã đăng nhập: đi thẳng tới Góc học tập với AI, bài lưu, lịch sử và kết quả cá nhân.
- QR công khai là QR ổn định của **Building**, không pin một Training. QR mở landing web/app để xem danh sách bài đã phát hành; Trainee chọn bài rồi phiên mới pin `training/release/scenario` cụ thể.
- Chưa cài app: QR mở trang web của tòa nhà, có đăng ký/đăng nhập và hướng dẫn tải app. Đã cài nhưng chưa đăng nhập: mở app và cho chọn email/password hoặc Google Sign-In qua Firebase. Đã đăng nhập: public tham gia trực tiếp, private nhập mã chung; chỉ bắt đầu sau khi backend kiểm tra quyền, entitlement và hạn mức người online.
- Nếu service hết hạn, QR và landing vẫn mở được nhưng chặn phát hành/bắt đầu phiên mới; phiên đang chạy có thể hoàn tất. Mất mạng sau khi bắt đầu thì app giữ kết quả và đồng bộ lại; mất mạng trước khi bắt đầu không được mở phiên.
- Web không suy đoán trạng thái “đã cài app”. Không hứa giữ deep link xuyên cài đặt nếu chưa kiểm chứng; có nút quay lại trang tòa nhà hoặc quét lại QR.

### 5.2. Tổ chức muốn tổ chức tập huấn

Camera quay và nâng ra khỏi hành lang, lộ mặt cắt tòa nhà vừa đi qua. Các tầng giữ kết nối thật, không tách nổi; lớp vỏ phía quan sát ẩn để thấy hành lang và cầu thang. Người xem kéo để xoay hoặc click/Tab vào vùng mô hình rồi dùng phím mũi tên; Home đặt lại góc. Theo phản hồi, bỏ khung viền vùng xoay cả khi dùng bàn phím, nhưng giữ focus và handler. Footer riêng dưới landing đã bỏ; footer trang nội dung vẫn dùng theo route.

Nhánh tổ chức đếm thời gian riêng sau khi cảnh ổn định: sạm đen khoảng giây 65–105, sụp nối tiếp bốn khu khoảng giây 110–143; tầng dưới theo sau tầng trên cùng khu. Lửa nguồn và mảnh vỡ dùng chung lịch từng khu; lửa thể tích giảm tại khu đang đổ. Đổi khỏi nhánh tổ chức đặt lại giai đoạn hư hại. Đây là hoạt cảnh dựng sẵn, không phải dự báo kết cấu hoặc thời gian an toàn thực tế. Snapshot bàn giao route đã có cơ chế nhưng tính liên tục mọi chuyển cảnh vẫn cần nghiệm thu trực quan.

Trang công khai giải thích năng lực chuẩn bị công trình, nhập IFC, kiểm tra revision, tạo scenario, publish release/QR và xem analytics. Khu quản lý thực tế yêu cầu `OrganizationUser` đúng `organizationId`; landing không cấp quyền và không thay thế kiểm tra backend.

### 5.3. Editor 3D và khu vận hành tổ chức

Organization tự soạn hoặc dùng template tùy chọn, có thể kết hợp mục tiêu sơ tán, nhận biết nguy cơ, dùng thiết bị và hỗ trợ người khác trong capability runtime. Admin cung cấp tiêu chí mẫu; Organization điều chỉnh rồi gửi thẩm định cùng kịch bản. Chuyên viên PCCC được giao thẩm định mọi phiên bản trước phát hành: đạt, hoặc chưa đạt kèm lý do. PlatformAdmin chỉ theo dõi và gán lại người thẩm định. Sửa nội dung/rubric phải tạo phiên bản mới và gửi thẩm định lại. IFC QA/ConfirmForTraining là readiness kỹ thuật, không thay bước thẩm định nội dung; release chỉ publish khi cả hai đạt. Phiên và kết quả cũ giữ phiên bản đã pin.

Khu `OrganizationUser` dùng Three.js cho preview/editor: chọn tầng, xoay/zoom, ẩn lớp, chọn đối tượng, đặt và chỉnh các thành phần kịch bản được runtime hỗ trợ. Editor có lưu nháp, undo/redo, validation, issue và tạo scenario version; nhiều scenario có thể dùng chung geometry. Fire, smoke, spread, blocked route, extinguisher/towel/water, spawn, goal và thời lượng được lưu tách khỏi geometry. Editor không có cấu hình gió (bỏ ngày 15/11/2026).

Preview web chỉ minh họa timeline và hiệu ứng. Playtest đầy đủ dùng app Unity với quyền thử riêng, không phát hành bản nháp qua QR Trainee. Trợ lý AI của tổ chức có thể đề xuất hoặc tạo draft có nguồn, nhưng không tự sửa editor hay publish.

Khu billing hiển thị gói từng Building 6/12 tháng, phí game, số người đã dùng/còn lại và thời hạn; có CTA nâng cấp gói khi hết suất. Khu AI usage hiển thị quỹ Organization được cấp/đã dùng/còn lại, lịch sử và CTA mua thêm khi hết; không cho dùng overage rồi trả cuối kỳ. Quota AI đi kèm các Building cộng chung cho Organization; hết quota phải mua thêm và thanh toán trước khi tiếp tục dùng AI tính phí. Không tự cho dùng vượt quota rồi đối soát cuối kỳ. Trainee giữ quota ngày miễn phí riêng, không trừ quỹ Organization. Lượng quota và thời hạn do PlatformAdmin đặt trong báo giá; hết hạn thì hết, không cộng dồn sang kỳ sau ([quyết định 16/11/2026](fire_evacuation_project_overview.md#quyết-định-còn-mở-và-điều-kiện-chốt)). Reserve/settle và retry phải chống trừ/cấp quota trùng; timeout reconcile bằng request ID trước khi hoàn hoặc gọi lại.

### 5.4. Thư viện Organization và quản trị riêng

**Thư viện hỗ trợ Organization** gồm template kịch bản tùy chọn, bộ tiêu chí chấm mẫu và danh mục thiết bị game đã được runtime hỗ trợ. PlatformAdmin duy trì các nội dung chuẩn; OrganizationUser dùng để soạn/cấu hình bài trong khu quản lý đã đăng nhập. Thư viện này tách khỏi **Learn công khai** trên web: bài viết, mẹo và video cho mọi người đọc không cần đăng nhập; lưu bài/hỏi AI cần đăng nhập. Learn giữ quy trình biên tập hiện tại và không có bước duyệt bài riêng. Mode Learn trong Unity là trải nghiệm làm quen không gian, không phải blog. IFC, mô hình và kịch bản riêng của Organization không tự được chia sẻ vào thư viện.

Trong khu Organization đã đăng nhập, tách thư viện thành template, tiêu chí mẫu và thiết bị. Organization chọn mẫu hoặc tự soạn trong editor, chỉnh rubric và gửi thẩm định; hiển thị trạng thái chờ thẩm định/đạt/chưa đạt cùng lý do theo từng phiên bản. Khu Admin có phần duy trì ba danh mục và hàng chờ duyệt kịch bản; biên tập Learn nằm ở khu riêng. Danh mục thiết bị không cho tạo behavior Unity mới chỉ bằng thao tác CMS.

## 6. Learn và Góc học tập

### Learn công khai

- Tìm và đọc bài không cần tài khoản; bộ lọc dùng tình huống và loại `Article`, `Tip`, `Video`.
- Bài ngắn, dễ hiểu, có ảnh/diagram, video ngoài nếu có và nguồn gắn với đúng version.
- `PlatformAdmin` có khu biên tập để tạo Draft, preview, lưu nháp, phát hành ngay, ẩn/hiện hoặc xóa mềm/khôi phục bài. Không có bước duyệt riêng của Learn; bản public cũ giữ nguyên tới khi bản mới được publish. Hidden giữ version để hiện lại và vẫn là nguồn RAG hợp lệ; Deleted không public và không vào RAG.
- Video YouTube, Facebook Video và TikTok hiển thị qua provider allowlist. Nếu video private, bị xóa hoặc tắt embed, trang hiển thị tóm tắt và link mở nguồn; không nhận iframe/script tùy ý.
- **Hỏi AI** yêu cầu đăng nhập; câu trả lời phải hiển thị citation của bài/version hoặc nguồn Common đã duyệt.
- **Hỏi về bài này** mở chat mang theo `postId` và `versionId`; backend chỉ cho nguồn Published/Hidden hợp lệ, loại Deleted/Unpublished, rồi kiểm tra quota trước khi trả lời.
- **Lưu bài** đưa bài vào Góc học tập và yêu cầu đăng nhập. Đây là bookmark cá nhân, không phải enrollment hoặc tiến độ khóa học.

Phân biệt Learn web (blog kiến thức cộng đồng) với mode Learn Unity. FE đã có Learn CMS/public reader/search, bookmark, Hỏi đáp AI Trainee và lịch sử/kết quả gọi .NET API. Test mock và smoke API thật là các mức bằng chứng riêng; không coi source UI là nghiệm thu CMS/provider embed hoặc indexing production. Xem [tracker FE](../FE/docs/fet3d-operations-ui-tracker.md).

### Tài khoản và hồ sơ

- Đăng ký Trainee dùng email/username/password/confirm password; username được chuẩn hóa lowercase và kiểm tra không trùng ngay trong form/backend. OrganizationUser đăng ký email/password/confirm password cùng tên, địa chỉ và số điện thoại tổ chức; username cá nhân có thể bổ sung sau.
- Form local giữ trong bộ nhớ, tiếp tục sang OTP; “Xác thực và đăng ký” verify mã rồi register toàn bộ form + registrationToken. Sau 201 AccountResponse, login riêng để lấy phiên. Đổi email xác minh lại, reload quay về form; không lưu password vào URL/web storage. Email trùng hiển thị errors.email, OTP/quota lỗi theo BE và Retry-After.
- Google UID đã link đăng nhập theo role cũ; OnboardingRequired có proof cho API completion (201 Authenticated); ACCOUNT_LINK_REQUIRED cần đăng nhập local rồi explicit link. Source đã có onboarding/link/set-password, chỉ cho chọn Trainee/OrganizationUser; Firebase/client thật nghiệm thu riêng. Hồ sơ dùng GET/PATCH /api/auth/me và /api/organizations/me với ETag/If-Match; reset/change thành công đưa về login. Game start không hỏi username.
- Avatar dùng upload intent tới S3 private và signed URL ngắn hạn; không nhận URL ảnh tùy ý. Google Sign-In dùng Firebase, FCM chỉ là push, Mailgun gửi OTP đăng ký và reset password.

AI Trainee hoạt động ngoài lượt đánh giá, dùng quota ngày riêng; truy cập Learn/Common hợp lệ, mục tiêu/hướng dẫn bài đã duyệt/phát hành có quyền chơi và kết quả của chính mình. AI tổ chức dùng corpus riêng theo tenant và dữ liệu BIM được cấp quyền; hai nhóm không dùng chung phạm vi truy xuất.

### Góc học tập

Trainee tự chọn đọc Learn/blog, Learn trong Unity, Guided Drill hoặc vào Assessment ngay; không có prerequisite học/luyện. Assessment giảm/tắt gợi ý, chấm đạt/chưa đạt theo rubric đã duyệt và trả lý do/debrief. Lưu từng lần làm; thi lại không giới hạn và không bắt buộc luyện lại. Hoàn thành session không tự đồng nghĩa đạt; lỗi, hủy và chưa sync phải phân biệt với kết quả hợp lệ. Không cấp chứng nhận, không curriculum/module/sprint. Tiêu chí bắt buộc/tùy chọn, trọng số, ngưỡng điểm và lỗi khiến chưa đạt cần chốt theo từng loại bài, chưa hard-code con số.


Góc học tập là nơi riêng của Trainee sau đăng nhập, gồm hỏi AI, bài đã lưu, lịch sử hoạt động và kết quả tập huấn cá nhân. Trainee chỉ xem dữ liệu của mình; kết quả mô phỏng không phải chứng nhận hoặc kết luận an toàn công trình.

## 7. Cấu trúc source FE

FE đã chuyển từ Vite sang Next.js App Router, giữ feature-first. `app/` chỉ ghép route/layout/provider; logic nghiệp vụ và Three.js thuộc feature.

```text
src/
├─ assets/       # hình ảnh, fonts, global styles
├─ components/   # UI dùng chung toàn app
├─ configs/      # routes, constants, env parsing
├─ features/     # module theo nghiệp vụ
│  ├─ auth/      # components/, services/, types/
│  ├─ landing/   # components/, scene/, types/
│  ├─ learn/     # components/, services/, types/
│  ├─ learning-hub/ # components/, services/, types/
│  └─ organization/ # components/, services/, types/
├─ hooks/        # hooks dùng chung
├─ layouts/      # MainLayout, AuthLayout, app shell
├─ app/          # Next.js App Router, layout, metadata và route composition
├─ services/     # HTTP client, interceptors, cross-feature adapters
├─ store/        # global state tối thiểu (auth/session/UI)
├─ utils/        # hàm thuần và helper nhỏ
└─ (không có App.tsx; root composition ở app/layout.tsx)
```

Quy ước ownership:

- `features/<name>/` giữ UI, service và type chỉ thuộc feature đó; ví dụ camera/scene landing không được import vào Unity Mobile.
- `components/` không biết API hoặc role; các component có dữ liệu nghiệp vụ nhận props/type rõ ràng từ feature.
- `services/` giữ cấu hình Axios/fetch, auth interceptor, error mapping và adapter API dùng chung; endpoint cụ thể của feature ở `features/<name>/services/`.
- `configs/` chỉ parse env và constant không nhạy cảm; không commit secret. `store/` chỉ chứa state thực sự dùng qua nhiều route, còn state cục bộ ở feature.
- `app/` và `layouts/` làm nhiệm vụ composition, loading/error boundary và accessibility; không chứa truy vấn dài hoặc logic Three.js.
- `assets/` chứa font Be Vietnam Pro, ảnh concept/fallback và style tokens. Asset 3D lớn phải lazy-load theo landing route.
- Không tạo lại `pages/`, `App.tsx` hoặc cấu hình Vite. Chỉ tạo thư mục có code sử dụng.

RAG được tổ chức trong `features/rag` và route `/demo/rag`; giữ `POST /chat` với `{question}` và `POST /documents` multipart `file`, answer/sources/loading/error. Env đổi thành `NEXT_PUBLIC_RAG_API_URL`, dev port vẫn 5173, pnpm 10.28.2.

## 8. Công cụ và skill thực thi

| Phần | Công cụ/skill | Ranh giới |
|---|---|---|
| Nhận diện và bố cục | `design-taste-frontend`, `web-design-guidelines`, `vercel-react-best-practices` | Xây token, hierarchy, accessibility, loading và responsive; không tự biến đề xuất thành backend contract |
| Cảnh 3D | Three.js, `3dviz-pro-max` | Custom building scene, camera path, fire source, smoke depth, occlusion, light response; dùng cho landing và editor/preview tổ chức, không thay gameplay Unity |
| Component hiệu ứng | ThreeUI tham khảo | Đã khảo sát component chạy iframe riêng; runtime FE hiện không phụ thuộc ThreeUI. Cảnh chính là Three.js custom |
| Cuộn và UI motion | `motion/react`, `ecc:motion-foundations`, `ecc:motion-advanced`, `scroll-craft` | Scroll progress, focus transition, reduced motion, cleanup và visibility; không dùng CSS layout animation hoặc scroll-jacking |
| Concept/ảnh fallback | `imagegen` | Tạo concept plate, texture và fallback still khi cần; copy chính luôn là HTML |
| Storyboard/video | `remotion-best-practices` | Dùng `useCurrentFrame()` để dựng teaser hoặc kiểm tra storyboard. Không bắt buộc runtime dependency và không thay thế scene Three.js tương tác |
| Handoff | `fire3d-fe-handoff` | Ghi checkpoint, bằng chứng và giới hạn; local notes không push |

FE hiện dùng Next.js App Router, TypeScript, Tailwind/Radix và Three.js. Auth, Learn/bookmark, Hỏi đáp AI và lịch sử/kết quả đã dùng API .NET; RAG direct demo chỉ development. Token được lưu bằng cookie first-party `fire3d_session` do JavaScript quản lý, dùng chung giữa các tab; fallback `localStorage` khi cookie không ghi được hoặc payload quá lớn, và đọc `sessionStorage` cũ để tương thích. Đây không phải cookie HttpOnly hay phiên xác thực phía server. Client gửi Bearer token tới .NET; backend vẫn quyết định authorization. Xem `FE/src/features/auth/session-store.ts` và `auth-session.tsx`. QR/APK/provider/thiết bị thật cần nghiệm thu riêng theo [hiện trạng source](implementation-status.md).

## 9. Tiêu chí nghiệm thu thiết kế

- Khách mở landing và Learn mà không bị buộc chọn vai trò hoặc đăng nhập.
- Menu và hai nhánh dùng nhãn nhu cầu, có keyboard focus và vùng bấm đủ lớn.
- Cuộn tiến/lùi giữ đúng camera, khói lửa bám kiến trúc, có che khuất và phản sáng; dừng cuộn không làm mất trạng thái.
- Chuyển cảnh sang trainee và organization giữ liên tục không gian; người dùng có thể quay lại và chọn nhánh khác.
- QR resolve landing/status; public cần login, private cần mã/quyền trước list/package. Online start kiểm tra entitlement và suất người; không mở gameplay web.
- Editor organization cho phép chỉnh scenario, lưu draft, undo/redo, issue và version; preview web không được coi là gameplay Unity.
- Hết hạn service chặn publish/phiên mới nhưng không làm mất khả năng xem landing hoặc hoàn tất phiên đã bắt đầu.
- OrganizationUser bị backend giới hạn theo `organizationId`; nội dung marketing công khai không cấp quyền nghiệp vụ.
- Cảnh có fallback ảnh tĩnh, reduced motion và phương án mobile; không trình bày mô phỏng như hướng dẫn chữa cháy hoặc chứng nhận PCCC.
- Bản dựng phải kiểm tra ảnh chụp ở desktop/mobile, frame sáng nhất để đo tương phản, loading WebGL, tab ẩn, cuộn nhanh/ngược, focus keyboard và tài nguyên renderer.

- Thư viện Organization có ba nhóm riêng và không xuất hiện như bài Learn công khai; Admin editorial Learn giữ nguyên cơ chế.
- Kịch bản/rubric được Chuyên viên PCCC thẩm định trước publish; bản sửa hiển thị chờ thẩm định lại.
- Hết suất chặn người mới và dẫn Organization nâng cấp; người đã tính suất chơi lại được. Hết quota AI dẫn mua thêm trả trước.

## 10. Tài liệu liên quan

- [Yêu cầu dự án](fire_evacuation_requirements.md)
- [Yêu cầu và phase](fire_evacuation_requirements.md)
- [Workflow](fire-evacuation-training-workflows.md)
- [Kiến trúc công nghệ](fire-evacuation-training-technology.md)
- [Tổng quan dự án](fire_evacuation_project_overview.md)
