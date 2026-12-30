# Danh Mục Tài Liệu Dự Án (Docs)

> Hiện trạng implementation và giới hạn nghiệm thu: xem [đối chiếu source 21/10/2026](implementation-status.md). Các thiết kế và bằng chứng lịch sử bên dưới không thay thế kiểm chứng deployment hiện hành.

**Đối chiếu auth hiện hành — 21/10/2026:** theo [BE authentication](../BE/docs/authentication.md) và [API guide](../BE/docs/api-docs.md). Local registration: form → OTP → registrationToken → register trả account → login riêng. Google mới nhận proof `OnboardingRequired`; `POST /api/auth/google/onboarding/complete` tạo account/phiên và trả 201 Authenticated. Đã có `POST /api/me/link-google` (mật khẩu local hiện tại + Firebase ID token) và `POST /api/me/password` (đặt mật khẩu local đầu tiên cho Google-only). Mất response hoặc proof đã dùng phải xác minh Google/exchange lại; không tự phát lại JWT từ receipt. Firebase thật, database và client/deployment vẫn cần nghiệm thu riêng.

Thư mục này chứa tài liệu sản phẩm và kiến trúc cho **Fire Evacuation Training 3D (FET3D)**, một đồ án hỗ trợ tập huấn PCCC (thoát nạn và xử lý đám cháy ban đầu) và đánh giá trong môi trường 3D của công trình.

## Tài liệu chính

Tài liệu đọc hiểu và kiểm chứng đợt mới: [Review 3 — số liệu IFC, suất học viên và kịch bản demo](review-3/README.md).

| Tệp | Nội dung |
| :--- | :--- |
| `fire_evacuation_requirements.md` | Yêu cầu chức năng/phi chức năng của bản cuối và thứ tự phase triển khai. |
| `fire-evacuation-training-features.md` | Tổng hợp tính năng, dẫn chiếu requirements là nguồn yêu cầu sản phẩm. |
| `phan_tich_khoang_cach_va_quyet_dinh_nghiep_vu.md` | Ghi chú các quyết định nghiệp vụ đã chốt và chi tiết còn mở. |
| `phap-ly-pccc.md` | Căn cứ pháp lý PCCC đã đối chiếu Công báo (Nghị định 105/2025/NĐ-CP, Mẫu PC06, PC04) và ánh xạ Mẫu PC06 vào Flow 1. |
| `fire-evacuation-training-workflows.md` | Luồng từ mô hình IFC đến package, QR, buổi tập huấn và dữ liệu kết quả. |
| `fire-evacuation-training-technology.md` | Kiến trúc, pipeline IFC, runtime Android và các quyết định kỹ thuật. |
| `fire_evacuation_schema.sql` | Thiết kế cơ sở dữ liệu. |
| `ERD Logical Physical/` | **ERD hiện hành** cho báo cáo: logical (66 thực thể) và physical (118 bảng ứng dụng). Nguồn gồm snapshot production 27/10/2026 và các thay đổi đến BE `f1c0790` ngày 29/11/2026 (167 tệp migration trong source). Xem [kế hoạch vẽ ERD](ERD%20Logical%20Physical/0-Ke-hoach-ve.md) để biết phạm vi đối chiếu. |
| `fire_evacuation_erd.md` | ERD thiết kế v7 (lịch sử). Còn các bảng đã bỏ khỏi production; vẽ báo cáo thì dùng `ERD Logical Physical/`. |
| `3D-Fire-Evacuation-Training-IDEA2.docx` | Bản ý tưởng đã được bổ sung contract v7 ngày 03/10/2026; requirements vẫn là nguồn yêu cầu chi tiết. |
| `schema_v7_contract.md` | Hợp đồng dữ liệu/gate v7 cho auth, review, private access, thương mại, quota AI, đánh giá và RAG. |
| `fire_evacuation_project_overview.md` | Tổng quan thống nhất về mục tiêu, phạm vi, workflow và giới hạn của FET3D. |
| `fire_evacuation_bim_rag_pccc.md` | Thiết kế RAG Python dùng BIM để tạo gợi ý PCCC cần chuyên gia thẩm tra. |
| `fire3d-web-ux-design.md` | Đặc tả UX web, landing POV 3D, hai hướng nhu cầu, Learn, Góc học tập và ranh giới Android/Unity. |
| `fire3d-web-implementation.md` | Prototype đã triển khai, khác biệt so với thiết kế đầu, lỗi, giải pháp và giới hạn kiểm chứng. |
| `release-manifest.md` | Danh mục ngày 30/11/2026, mã nguồn sáu repo, AAB 1003250 đã ký, runtime 2.5.0 và hai bài v4/v6 đã phát hành. |
| `huong-dan-hoc-vien.md` | Hướng dẫn cho học viên: cài ứng dụng, đăng nhập, quét QR, tải bài, chơi và đọc kết quả. |
| `huong-dan-quan-tri.md` | Hướng dẫn cho quản trị FET3D: theo dõi thẩm định, phiên bản runtime, thư viện mẫu và bài học. |
| [`huong-dan-thao-tac-theo-vai-tro.md`](huong-dan-thao-tac-theo-vai-tro.md) | Hướng dẫn thao tác cho mọi vai trò (Khách, tổ chức, Chuyên viên PCCC, quản trị, học viên, trong game): màn hình nào, nút nào, ở góc nào; kèm luồng chuyển việc giữa các vai trò. Lấy theo mã nguồn ngày 29/11/2026. |
| `kich-ban-uat.md` | Kịch bản kiểm thử chấp nhận (UAT) cho Quản trị, Tổ chức, Chuyên viên PCCC và Học viên, kèm kết quả lượt nhóm tự chạy ngày 26–27/11/2026, gồm các ca bị từ chối quyền, phiếu góp ý, sổ lỗi và biên bản nghiệm thu để điền. |
| `ma-tran-nghiem-thu.md` | Trạng thái và bằng chứng của 89 mã yêu cầu, 9 nhóm NFR và checklist (Docs#37), các yêu cầu mồ côi và việc còn chặn mức 100%. |
| `cau-hinh-va-thu-vien.md` | Mục lục hướng dẫn vận hành của từng repo, tên biến cấu hình (không kèm giá trị) và danh mục thư viện, tài sản kèm giấy phép. |
| `bien-ban-ban-giao.md` | Mẫu biên bản bàn giao bản cuối: nội dung bàn giao, tình trạng tiêu chí D5, phần ký. |
| `ifc_ingestion_visual_interaction.md` | Spike 25 file IFC, hai công trình nghiệm thu, thiết bị thử và số đo trên máy, hướng dẫn xuất IFC, chọn Body, nhận diện thiết bị, thư viện vật liệu PBR, mã issue QA, catalog vật thể tương tác, luật tương tác theo ngữ cảnh và trách nhiệm từng worker/repo. |

Requirements là nguồn yêu cầu sản phẩm; technology mô tả service/transaction boundary và contract kỹ thuật. SQL và ERD v7 là overlay/hợp đồng thiết kế cho các quyết định ngày 03/10/2026, không phải bằng chứng migration, API hay vận hành production; ERD dùng cho báo cáo nằm ở `ERD Logical Physical/`. Phần thay đổi ngày 29/11 đọc từ migration BE và đang chờ đối chiếu với database production. `Mẫu report/` là tài sản mẫu độc lập và không thuộc phạm vi đồng bộ này.

**Thư viện hỗ trợ Organization** gồm template kịch bản tùy chọn, bộ tiêu chí chấm mẫu và danh mục thiết bị game đã được runtime hỗ trợ. PlatformAdmin duy trì các nội dung chuẩn; OrganizationUser dùng để soạn/cấu hình bài trong khu quản lý đã đăng nhập. Thư viện này tách khỏi **Learn công khai** trên web: bài viết, mẹo và video cho mọi người đọc không cần đăng nhập; lưu bài/hỏi AI cần đăng nhập. Learn giữ quy trình biên tập hiện tại và không có bước duyệt bài riêng. Mode Learn trong Unity là trải nghiệm làm quen không gian, không phải blog. IFC, mô hình và kịch bản riêng của Organization không tự được chia sẻ vào thư viện.

Learn là blog công khai theo tình huống, gồm bài viết, tip & trick và video. `PlatformAdmin` quản trị draft, có thể phát hành ngay, ẩn/hiện hoặc xóa mềm/khôi phục bài; Learn không có bước duyệt riêng. `learn_posts`/`learn_post_versions` cùng các bảng liên quan trong SQL/ERD là thiết kế mục tiêu. Learn không phải khóa học có lesson bắt buộc, quiz, chứng chỉ hoặc tiến độ. Published là nội dung công khai; Hidden không công khai nhưng vẫn có thể làm nguồn RAG; Deleted giữ lịch sử nhưng bị loại khỏi public/RAG. FE/BE đã có CMS và media renderer; nghiệm thu provider embed/indexing/deployment riêng theo hiện trạng source.

FET3D hỗ trợ một Organization quản lý nhiều Building. Mỗi Building phải có tên và địa chỉ trước khi đưa vào quotation. Gói chuẩn mua theo từng Building với thời hạn 6 hoặc 12 tháng, phí game, hạn mức người và quota AI; quotation BuildingService có dòng riêng cho từng Building, discount do PlatformAdmin cấu hình và snapshot tại thời điểm phát hành. Header quotation không lặp Building scope; `quotation_building_items` là nguồn chính. Số lượng lớn hoặc công trình ngoài phạm vi chuẩn dùng yêu cầu báo giá Liên hệ. Entitlement vẫn độc lập theo Building; trước hạn 5 ngày có thông báo web/email theo kỳ. Các quyết định billing trên còn cần đối chiếu triển khai riêng. BE đã có profile/avatar source; Google onboarding completion/link và đặt mật khẩu local đầu tiên đã có API, nghiệm thu DB/provider/client theo tài liệu BE.

## Tổng quan công nghệ

| Khối | Công nghệ/nhà cung cấp | Trạng thái quyết định |
| :--- | :--- | :--- |
| Web frontend | Next.js, React, TypeScript; Three.js cho landing và editor/preview 3D | Đã chốt |
| Mobile shell | React Native + Expo; native Android bridge để gọi Unity | Đã chốt |
| 3D training runtime | Unity | Đã chốt |
| Edge/security protection | OneShield thuộc hệ thống OnePortal của iNET | Đã chọn nền tảng; cấu hình gói/SKU, DNS, TLS, WAF, rate limit, log và SLA còn cần xác minh; chưa triển khai |
| Backend | C# và ASP.NET Core trên .NET | Đã chốt |
| Reverse proxy | Caddy (TLS Let's Encrypt) trên từng máy EC2 của BE và AI | Đang chạy production từ 10/11/2026; thay Nginx dự kiến trước đây; chi tiết mục 14.1 của technology |
| AI, RAG và IFC processing | Python + FastAPI; IfcOpenShell cho IFC khi phù hợp | Đã chốt |
| Database | Supabase Database, dùng PostgreSQL | Đã chốt |
| Vector database | `pgvector` trong PostgreSQL/Supabase | Đã chốt; thay cho hướng ChromaDB trong prototype cũ |
| Cache/event transport | Redis cache-aside và Redis Streams | Có source BE cache/Streams/recovery, deployment phải kiểm riêng; client không kết nối trực tiếp, PostgreSQL vẫn là nguồn sự thật |
| Authentication và push | BE email/password; Firebase Authentication cho Google Sign-In; Firebase Cloud Messaging (FCM) | Đã chốt; Mailgun dùng cho OTP đăng ký và reset password |
| LLM | Mô hình Gemini `gemini-3.6-flash` gọi qua một cổng trung gian trả phí tương thích OpenAI (vibi.top); embedding chạy cục bộ trên máy AI bằng `intfloat/multilingual-e5-small` (384 chiều) | Đang chạy production từ 10–13/11/2026 (AI#32); Google AI Studio đã bỏ vì hết hạn mức miễn phí. Chưa có lần đánh giá so sánh nhà cung cấp nào được lưu lại |
| Object storage | Amazon S3 (AWS S3) | Đã chốt |
| AI compute | AWS EC2 Singapore (`ap-southeast-1`), FastAPI chạy dịch vụ systemd `fire3d-ai` sau Caddy (từ 09/11/2026; Azure App Service cũ đã ngừng 06/11/2026) | Đang chạy production; chi phí theo dõi trên AWS |
| BE/worker compute | BE: AWS EC2 `t3.small` Singapore, container Docker image từ GHCR, Caddy giữ TLS cho `api.fet3d.io.vn`, Redis chạy cùng máy. IFC geometry worker và Unity build worker: Azure VM Windows (Azure for Students, Indonesia Central), pull job từ BE | Chuyển 09–10/11/2026 khi subscription Azure cũ hết hạn; VM worker tắt (deallocate) khi không dùng |

OneShield thuộc hệ thống OnePortal của iNET là DNS và lớp edge/bảo vệ cho web `fet3d.io.vn` (proxy sang Vercel); `api.fet3d.io.vn` chỉ dùng DNS tới Caddy trên EC2. Capability, gói/SKU, DNS, TLS termination, WAF/rate limit, logging, SLA, region và chi phí phải xác minh trước production. OneShield không cấp quyền nghiệp vụ và không thay thế kiểm tra identity, tenant hoặc authorization của .NET/PostgreSQL.

Supabase chỉ cung cấp PostgreSQL/`pgvector` trong kiến trúc này, không thay Firebase Authentication. BE quản lý email/password và FET3D session; Firebase chỉ xác minh Google Sign-In, FCM chỉ gửi push, Mailgun gửi OTP đăng ký và reset password. Redis chỉ phục vụ cache-aside và vận chuyển event/job qua backend; FE/Mobile không kết nối Redis và cache không cấp quyền. PostgreSQL outbox là nguồn event/replay, dispatcher có lease riêng, còn worker claim attempt/lease sau khi nhận message; consumer ACK chỉ sau transaction ghi tác động và receipt thành công. Backend vẫn là nơi ánh xạ Firebase UID sang ba vai trò FET3D, kiểm tra `organizationId` và thực thi authorization. Từ 09–10/11/2026 BE và AI/RAG chạy trên AWS EC2 Singapore; Azure chỉ còn máy ảo chạy IFC geometry worker và Unity build worker. Các thông số production còn mở nằm ở bảng quyết định của tổng quan dự án.

Source AI hiện có **RAG v2** tại `AI/rag-api/app/v2`, request store/recovery, `PgVectorIndex`/`MemoryIndex`, OpenAI/Gemini/fake adapters, safety gate và eval offline. ChromaDB cùng `/chat`, `/documents`, `/pccc/*` thuộc legacy (routes tắt mặc định), không đại diện toàn bộ implementation. FE gọi .NET cho AI nghiệp vụ; backend cấp scope/quota rồi mới gọi FastAPI. Có source không chứng minh dữ liệu đã migrate hoặc provider/pgvector/deployment production đã nghiệm thu.

## Định hướng ngày 23/11/2026 (góp ý của giảng viên hướng dẫn)

Các điểm dưới đây là **thiết kế đích**, thay cho nội dung cũ ở những chỗ mâu thuẫn; trạng thái triển khai xem [đối chiếu source](implementation-status.md).

- **Bối cảnh:** hồ sơ PCCC của cơ sở nhiều mục, người không chuyên khó đọc hết. FET3D biến phương án chữa cháy của cơ sở (Mẫu PC06, Nghị định 105/2025/NĐ-CP) thành không gian 3D để từng người luyện đúng tình huống và nhiệm vụ của mình. Căn cứ và ánh xạ: [pháp lý PCCC](phap-ly-pccc.md).
- **Phạm vi công trình:** chỉ nhà chung cư và trường học (tiểu học trở lên). Không nhận nhà trẻ, mẫu giáo, mầm non; chưa hỗ trợ chung cư có trung tâm thương mại, siêu thị, chợ hoặc nhà trẻ lớn (ranh giới ở [pháp lý PCCC](phap-ly-pccc.md#3-định-vị-fet3d-theo-các-căn-cứ-trên) mục 3).
- **Tệp IFC phải đủ chuẩn:** bốn lớp chặn (phần đầu tệp và nội dung tệp ngay trên trình duyệt, hạn mức và trùng lặp ở máy chủ, dừng sớm trong worker) để tệp rác không tiêu tốn lượt xử lý.
- **Flow 1 làm lại:** tiêu chí tệp IFC rõ ràng và chặn tệp sai từ đầu; tách **Hạ tầng** (thiết bị PCCC, lối thoát, điểm tập kết; thẩm định xong thì khóa) khỏi **Tình huống** (nhiều tình huống trên một hạ tầng, mỗi tình huống cho một đối tượng). Chi tiết: [Flow 1](phan_tich_khoang_cach_va_quyet_dinh_nghiep_vu.md#flow-1---organization-dựng-hạ-tầng-và-tình-huống-theo-phương-án-pc06).
- **Vai trò mới:** Chuyên viên PCCC thẩm định hạ tầng và tình huống. PlatformAdmin báo giá và phát hành. Chuyên viên không phê duyệt phương án PC06; việc đó thuộc người đứng đầu cơ sở.
- **Người chơi biết mục tiêu:** mục tiêu luôn hiển thị trong game ở mọi chế độ; đánh giá theo thời gian tới điểm tập kết và hiệu suất quãng đường (hiển thị kèm số bước).
- **Nhật ký luyện tập:** thống kê theo từng tình huống, xuất được để cơ sở tham khảo khi viết báo cáo Mẫu PC04. Mô phỏng không thay buổi thực tập phương án.
- **Ngoài phạm vi đợt này:** AI lập kế hoạch PCCC, xuất bản nháp PC06 dạng Word, tình huống tai nạn sự cố (PC06 mục IV.2), phương án của cơ quan Công an (PC08), nhà trẻ và mầm non.

## Phạm vi thống nhất

- Ba loại tài khoản là PlatformAdmin, OrganizationUser và Trainee. Landing/Learn công khai; game cần đăng nhập. Building public cho mọi Trainee đã đăng nhập tham gia; Building private yêu cầu thêm mã tham gia chung do Organization cung cấp. Mã không tạo role, membership hoặc quyền đọc tài liệu nội bộ. Xác minh mã tạo grant theo tài khoản ở `access_revision` hiện tại; đổi/thu hồi mã hoặc đổi public/private làm grant cũ mất hiệu lực. QR chỉ resolve Building, không thay kiểm tra quyền. Backend kiểm tra quyền trước khi trả bài/package private và kiểm tra lại ở online start.
- `OrganizationUser` sở hữu toàn bộ nghiệp vụ của tổ chức: Building, nhập IFC, scenario, publish, QR, analytics và billing.
- Đầu vào mô hình của sản phẩm là **IFC**. Pipeline dùng IfcOpenShell/IfcConvert, Blender script và Unity build worker để tạo nội dung riêng cho từng Building; chủ tòa chỉ thao tác trên web, không cần cài Blender hoặc Unity.
- Mỗi Building có một QR canonical ổn định. QR mở danh sách bài đã publish; session mới pin `Training`/release/scenario mà Trainee chọn. QR chỉ mang mã opaque/deep link, không chứa model, credential hoặc file cài đặt.
- Three.js dùng cho landing và editor/preview 3D của organization. Gameplay BIM 3D góc nhìn thứ ba (third-person) chạy trong Unity runtime của Mobile; camera bám theo nhân vật và xử lý vật cản, giữ cấu trúc BIM. Chi tiết ở [kiến trúc gameplay](fire-evacuation-training-technology.md#12-gameplay-third-person-và-biểu-diễn-bim). Landing dùng góc nhìn thứ nhất cuộn qua công trình đang cháy, sau đó rẽ theo nhu cầu người tập huấn hoặc tổ chức; chi tiết nằm trong [đặc tả UX web](fire3d-web-ux-design.md).
- Luồng cốt lõi: **IFC → 3D → Unity Android → QR → Training → Result**.
- Lifecycle: IFC QA → scenario draft/version và rubric → Organization playtest/readiness kỹ thuật → Chuyên viên PCCC thẩm định đúng phiên bản → Built/package/Training active + Building entitlement hợp lệ → publish → QR → Trainee được phép prepare → online start kiểm tra suất người → Unity/result. Bản sửa phải thẩm định lại; readiness/thẩm định nội dung không là chứng nhận PCCC.
- Luồng bản cuối bao gồm editor 3D, payment theo từng Building, AI/RAG cho organization và Trainee, IFC processing, Unity runtime, QR, analytics và cơ chế tiếp tục phiên khi mất mạng. Phase chỉ sắp xếp thứ tự triển khai; không dùng Phase 2 để phủ nhận các capability đã chốt.
- Gói từng Building có thời hạn 6 hoặc 12 tháng, gộp phí game, hạn mức người và quota AI. Hạn mức đếm Trainee khác nhau theo mã tài khoản đã start game tại Building trong kỳ; đăng nhập, xem bài, preparation và Organization playtest không tính suất. Chơi lại/nhiều kịch bản cùng tòa trong kỳ chỉ một suất; tòa khác tính riêng. Hết suất chặn người mới, người đã tính suất vẫn chơi lại trong quyền/dịch vụ còn hợp lệ; Organization nâng cấp gói nhiều người hơn. Kỳ gia hạn mới tính hạn mức theo kỳ mới. Giá, mức người và phí nâng cấp giữa kỳ do PlatformAdmin đặt trong từng báo giá ([quyết định 16/11/2026](fire_evacuation_project_overview.md#quyết-định-còn-mở-và-điều-kiện-chốt)); tài liệu không cố định con số. Hết hạn chặn publish/start mới, giữ QR landing và cho phiên đã start hoàn tất.
- Với PayOS, backend tạo request `Pending` qua entry point đặc quyền hẹp. Adapter webhook xác thực bằng SDK `webhooks.verify(req.body)` hoặc thuật toán chính thức trên `data` đã canonicalize theo thứ tự tên trường tăng dần trước khi gọi database; `returnUrl`/`cancelUrl` chỉ dùng điều hướng. Payment mua thêm quota AI chỉ cấp quota đúng một lần; không gia hạn quyền Building.
- Playtest OrganizationUser được pin với draft/version và package đã verify, không dùng QR Trainee, không cấp quyền học viên và không tính vào learner analytics.

## Quyết định đã chốt trong phiên thiết kế

- Organization được import IFC, xem preview/editor trên web và tự chỉnh scenario. AI chỉ trả lời có nguồn hoặc tạo draft; không tự sửa editor và không tự publish.
- Lửa, khói, cháy lan, cửa, bình chữa cháy, khăn, nguồn nước và hành vi nhân vật là thư viện runtime Unity do nhóm xây dựng. Organization chỉ đặt/chọn/cấu hình những capability đã có.
- Khói tác động theo mô hình game có thể kiểm thử, không phải CFD hoặc mô phỏng thông gió kỹ thuật. Gió không có trong sản phẩm: nhóm bỏ tính năng gió ngày 15/11/2026.
- Trainee dùng AI trên web và Mobile ngoài lượt đánh giá, hỏi bài đã duyệt/phát hành có quyền chơi và kết quả cá nhân; quota ngày miễn phí do PlatformAdmin cấu hình và không trừ vào quota AI organization.
- Quota AI đi kèm các Building cộng chung cho Organization; hết quota phải mua thêm và thanh toán trước khi tiếp tục dùng AI tính phí. Không tự cho dùng vượt quota rồi đối soát cuối kỳ. Trainee giữ quota ngày miễn phí riêng, không trừ quỹ Organization. Lượng quota và thời hạn do PlatformAdmin đặt trong báo giá; hết hạn thì hết, không cộng dồn sang kỳ sau ([quyết định 16/11/2026](fire_evacuation_project_overview.md#quyết-định-còn-mở-và-điều-kiện-chốt)). Reserve/settle và retry phải chống trừ/cấp quota trùng; timeout reconcile bằng request ID trước khi hoàn hoặc gọi lại.
- QR ổn định theo Building mở danh sách bài. Session mới phải kiểm tra online; mất mạng sau khi session bắt đầu không làm mất phiên hoặc kết quả.

- Organization tự soạn hoặc dùng template tùy chọn, có thể kết hợp mục tiêu sơ tán, nhận biết nguy cơ, dùng thiết bị và hỗ trợ người khác trong capability runtime. Admin cung cấp tiêu chí mẫu; Organization điều chỉnh rồi gửi thẩm định cùng kịch bản. Chuyên viên PCCC được giao thẩm định mọi phiên bản trước phát hành: đạt, hoặc chưa đạt kèm lý do. PlatformAdmin chỉ theo dõi và gán lại người thẩm định. Sửa nội dung/rubric phải tạo phiên bản mới và gửi thẩm định lại. IFC QA/ConfirmForTraining là readiness kỹ thuật, không thay bước thẩm định nội dung; release chỉ publish khi cả hai đạt. Phiên và kết quả cũ giữ phiên bản đã pin.
- Trainee tự chọn đọc Learn/blog, Learn trong Unity, Guided Drill hoặc vào Assessment ngay; không có prerequisite học/luyện. Assessment giảm/tắt gợi ý, chấm đạt/chưa đạt theo rubric đã duyệt và trả lý do/debrief. Lưu từng lần làm; thi lại không giới hạn và không bắt buộc luyện lại. Hoàn thành session không tự đồng nghĩa đạt; lỗi, hủy và chưa sync phải phân biệt với kết quả hợp lệ. Không cấp chứng nhận, không curriculum/module/sprint. Tiêu chí bắt buộc/tùy chọn, trọng số, ngưỡng điểm và lỗi khiến chưa đạt cần chốt theo từng loại bài, chưa hard-code con số.

## Quyết định còn mở trước khi triển khai production

Bảng nguồn chính về quyết định còn mở, tác động và mốc phải chốt nằm tại [tổng quan dự án — bảng quyết định còn mở](fire_evacuation_project_overview.md). Các tài liệu khác dẫn chiếu bảng đó và không tự đặt giá trị thay thế.

## Lưu ý sử dụng

### Quy trình Git của team

- Docs là repo độc lập. Mỗi task tài liệu mới tạo nhánh `docs/<task>` hoặc `chore/<task>` từ `origin/develop` đã cập nhật; không sửa trực tiếp trên `main` hoặc `develop`.
- Trước task: kiểm tra `git status --short --branch`, `git branch -vv` và `git fetch origin --prune`. Khi worktree an toàn, cập nhật local `develop` theo `origin/develop` bằng fast-forward rồi tạo nhánh task. Nếu đang tiếp tục task, kiểm tra nhánh hiện tại thay vì tạo nhánh trùng.
- Giữ nguyên thay đổi đang dở; không tự stash/reset/clean hoặc bỏ file. Nếu local develop diverged hoặc remote không truy cập được, báo rõ và dừng thao tác đồng bộ/merge/push cần trạng thái mới nhất.
- Fetch lại trước cập nhật PR, merge hoặc push. Nếu nhánh đích có commit mới, merge vào nhánh task, giải quyết conflict theo ý nghĩa tài liệu rồi kiểm tra lại. Không tự rebase/force-push lịch sử đã chia sẻ.
- Task hoàn thành qua PR vào `develop`, có người phụ trách duyệt và bằng chứng kiểm tra. Sau tích hợp, kiểm tra lại tài liệu liên quan trên develop mới nhất: thuật ngữ, vai trò, Phase 1/2, schema, workflow và liên kết theo phạm vi thay đổi.
- Chỉ phát hành qua PR `develop → main` khi được yêu cầu, kiểm tra tích hợp đạt và người có trách nhiệm duyệt. Commit/push/mở PR khi được yêu cầu; không tự merge hay phát hành sau mỗi task.
- Đây là quy tắc team trong tài liệu, không phải branch protection/CI đã được thiết lập. Nếu chưa có CI, ghi rõ kiểm tra thủ công; không báo CI đạt.

### Làm việc với Codex và ghi chú

- Khi mới clone/pull: git chỉ tải file, không tự tạo bộ nhớ. Mở một repo code AI/BE/FE/Mobile đã có hướng dẫn và yêu cầu Codex đọc AGENTS.md cùng .codex/bootstrap.md, tạo các phần còn thiếu và giữ nguyên file đã có. Khi có đủ năm repo Fire3D và quyền ghi ở workspace cha, hướng dẫn sẽ dựng AGENTS.md/.codex của workspace đó; không push bộ cha.
- Nếu chỉ checkout Docs, tiếp tục đọc README và bàn giao trong chat; không tự tạo .codex trong Docs hoặc tạo bộ nhớ trong thư mục cha chưa xác minh.

- Đọc README này và đúng tài liệu trong danh mục trước khi sửa. Không tạo `AGENTS.md`, `.codex` hoặc `.agents/skills` trong Docs; quyết định sản phẩm và sửa lỗi tài liệu cập nhật trực tiếp vào tài liệu tương ứng, tránh tạo bản ghi nhớ nghiệp vụ song song.
- Khi mở Docs độc lập, chủ động yêu cầu Codex đọc README; file này không được bảo đảm tự nạp như AGENTS.md. Khi làm từ workspace chung, AGENTS.md tại gốc định tuyến đến README này.
- Nếu có workspace cha Fire3D, ghi chú phiên Docs nằm tại `.codex/local/handoff.md` và `.codex/local/lessons.md` của workspace. Nếu không có, bàn giao trong chat; không tự tạo thêm bộ nhớ trong Docs. Plan Mode không ghi file.
- Checkpoint sau mốc đáng kể và trước bàn giao; ghi phần đã xong/còn dở, branch/commit, kiểm tra thực tế và bước tiếp theo. Không hứa ghi kịp trước khi hết quota hoặc phiên ngắt đột ngột; không lưu secrets/transcript.
- Giữ nguyên thư mục `Mẫu report/` đang untracked, không stage, xóa hoặc tự chỉnh file mẫu. Kiểm tra danh sách stage cụ thể, không dùng `git add -A` mù quáng.
- Task chỉ sửa tài liệu: kiểm tra liên kết, tính nhất quán và `git diff --check`, không chạy toàn bộ build/test ứng dụng. Không có test chạy không đồng nghĩa đã kiểm thử nghiệp vụ.
- Stack đã chốt cho nhóm nằm ở bảng Tổng quan công nghệ: web Next.js, Mobile React Native/Expo với native Android bridge gọi Unity, backend C#/.NET, AI/IFC Python/FastAPI, BE và AI/RAG trên AWS EC2, worker Unity/IFC trên Azure VM, Supabase PostgreSQL + `pgvector`, Redis cache/Streams ở kiến trúc đích, Firebase Auth/FCM và AWS S3. Không triển khai Flutter. Redis có source cache/Streams/recovery ở BE, nghiệm thu deployment riêng; LLM production đang dùng Gemini, chưa có benchmark so sánh được ghi lại.

### Giới hạn sản phẩm

FET3D phục vụ học tập, tập huấn và hoạt động đánh giá của đồ án. Kết quả mô phỏng, analytics và `ConfirmForTraining` không được dùng để kết luận công trình an toàn, đáp ứng quy chuẩn hay thay thế hướng dẫn khẩn cấp tại hiện trường.

### Giới hạn đã biết của bản phát hành 15/11/2026

Các giới hạn dưới đây là hiện trạng của bản đang chạy (xem [release-manifest.md](release-manifest.md)), không phải lỗi chờ sửa trong đợt này.

| Giới hạn | Chi tiết | Nguồn |
| :--- | :--- | :--- |
| Chỉ có Android | Bài tập huấn 3D chỉ chạy trong ứng dụng Android. Web dùng để đọc bài học, quản lý công trình và soạn kịch bản; không có bản iOS. | `Mobile/app.json` chỉ khai báo Android; [technology mục 12](fire-evacuation-training-technology.md#12-gameplay-third-person-và-biểu-diễn-bim) |
| Không có gió | Tính năng gió bị bỏ ngày 15/11/2026. Lửa và khói vẫn lan theo mô hình game. | Quyết định của nhóm 15/11/2026 |
| Không có nét mặt hoảng loạn | Nhân vật không đổi nét mặt khi hoảng loạn; trạng thái của người trong tòa nhà chỉ hiện bằng biểu tượng trên đầu. | Quyết định của nhóm 15/11/2026; [IFC mục 8](ifc_ingestion_visual_interaction.md#8-hud-trạng-thái) |
| Máy ấm lên khi chơi lâu | Trên điện thoại tầm trung dùng để nghiệm thu (Redmi Note 10S), máy ấm lên khi chơi lâu. Trưởng nhóm chấp nhận mức này; nhiệt độ của lần thử 15/11/2026 chưa đo. | [IFC mục 10.2](ifc_ingestion_visual_interaction.md#102-thiết-bị-nghiệm-thu-và-số-đo-trên-máy) |
| Chưa lên Google Play công khai | Google Play từ chối đưa ứng dụng lên kênh chính thức cho tới khi có đủ 12 người thử trong 14 ngày. Hiện ứng dụng chỉ phát qua kênh thử nghiệm của Google Play hoặc tệp cài do nhóm gửi. | Lần nộp ngày 15/11/2026 (versionCode 1001901) bị từ chối với lý do này |
| Người xem nội dung PCCC | Tác dụng của khăn ướt, chăn ướt, che mũi miệng, chèn khe cửa và chỗ trú tạm trong game là mô phỏng để tập huấn. Hạ tầng và tình huống của tổ chức do vai trò Chuyên viên PCCC thẩm định (BE#211, #242, #245); PlatformAdmin chỉ còn duyệt bài Learn và thư viện mẫu. Nhóm chưa có chuyên gia PCCC bên ngoài, và kết quả thẩm định không phải chứng nhận PCCC. | Quyết định 16/11/2026, [overview](fire_evacuation_project_overview.md#quyết-định-của-trưởng-nhóm-ngày-16112026) |
| Mỗi lần nhập chỉ một tệp IFC | Mỗi phiên bản mô hình của công trình (revision) nhận đúng một tệp IFC. Mô hình tách theo bộ môn phải được gộp khi xuất (ví dụ "Include linked files" trong Revit). | [IFC mục 4](ifc_ingestion_visual_interaction.md#4-nhiều-ifc-cho-một-revision-đề-xuất-chưa-làm) |
| Lưới đi lại dựng trong ứng dụng, không có NavMesh dựng sẵn | Các tài liệu thiết kế ghi worker tạo "NavMesh". Bản đang chạy không dựng NavMesh: worker đóng gói hình học và collider, còn lưới đi lại (chia ô theo từng tầng, dùng cho NPC, chỉ đường và lan lửa khói) do ứng dụng tự quét từ collider khi tải bài. Tên bước `GenNavMesh` trong cơ sở dữ liệu là tên cũ. | `Unity/Assets/_Fire3D/Runtime` (`GridRasterizer`); kết quả rà Unity#6 ngày 15/11/2026 |
| Không giới hạn cứng số người trong tòa nhà (NPC) | Số NPC do người soạn kịch bản đặt, không sinh ngẫu nhiên; ứng dụng tạo đúng số đó. Chưa đo số NPC tối đa mà điện thoại nghiệm thu chịu được. | Quyết định 16/11/2026 (Unity#11) |
