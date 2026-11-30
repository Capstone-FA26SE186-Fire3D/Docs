# Biên bản bàn giao FET3D

Hồ sơ lập ngày 30/11/2026. Người bàn giao và bên nhận điền thông tin, ngày ký và xác nhận ở mục 5 khi tiếp nhận.

Test Report v1.3 ghi nhận 62 ca đạt, 3 ca lỗi, 2 ca bỏ qua và 23 ca chờ kiểm tra. Lượt 3 ngày 30/11 kiểm tra trực tiếp trên production. D4 và D6 chặn đúng nhưng khác câu thông báo mong đợi. Unit Test v1.3 có 1.396 ca đạt lũy kế. Lượt chạy lại nhóm kiểm thử liên quan đến UT-AI-011 đạt 5/5.

## 1. Thông tin chung

| Mục | Nội dung |
| :--- | :--- |
| Sản phẩm | FET3D — hệ thống tập huấn thoát nạn cháy trên mô hình 3D từ tệp IFC |
| Bản bàn giao | Bản ngày 30/11/2026, Android 1.0.0 (1003250), runtime 2.5.0 |
| Ngày lập biên bản | 30/11/2026 |
| Địa điểm | |

## 2. Nội dung bàn giao

### 2.1. Mã nguồn

Các commit đầu nhánh `main` ngày 30/11. Bản Android được dựng từ Mobile `df45324`, xem [danh mục phát hành](release-manifest.md).

| Repo | Commit `main` | Nội dung | Đã nhận |
| :--- | :--- | :--- | :---: |
| BE | `f1c0790` | API nghiệp vụ .NET | ☐ |
| AI | `c9282c8` | Dịch vụ AI/RAG FastAPI | ☐ |
| FE | `2a57f9c` | Web Next.js | ☐ |
| Mobile | `3382c14` | Ứng dụng Android React Native/Expo, ghim bản Unity 2.5.0 | ☐ |
| Unity | `3fb8ac1` | Runtime 3D, worker IFC, worker dựng gói | ☐ |
| Docs | `5d81279` | Tài liệu dự án | ☐ |

### 2.2. Hệ thống đang chạy

| Phần | Địa chỉ | Đã nhận |
| :--- | :--- | :---: |
| Web | https://fet3d.io.vn | ☐ |
| API | https://api.fet3d.io.vn | ☐ |
| AI/RAG, worker IFC và dựng gói, cơ sở dữ liệu, lưu trữ tệp | Không có địa chỉ công khai; nơi chạy ở [release-manifest mục 4](release-manifest.md#4-máy-chủ-production) | ☐ |
| Quyền quản trị: tài khoản PlatformAdmin, AWS, Azure, Vercel, Supabase, Firebase, Google Play Console, Expo, tên miền | Bàn giao riêng, không ghi vào tài liệu | ☐ |
| Giá trị bí mật (chỉ tên biến ở [cau-hinh-va-thu-vien mục 2](cau-hinh-va-thu-vien.md#2-biến-cấu-hình-chỉ-tên)) và khóa tải lên Google Play | Bàn giao riêng, không ghi vào tài liệu | ☐ |

### 2.3. Sản phẩm dựng sẵn

| Sản phẩm | Nhận dạng | Đã nhận |
| :--- | :--- | :---: |
| Gói Android đã ký (AAB) | versionCode 1003250, Mobile `df45324`, SHA-256 `f77209018064e2ed3e98f5b5c48ce0e74f174466da871bf33fca6b5a91191515` | ☐ |
| Bản Unity ghim trong ứng dụng | Thẻ `unity-runtime-2.5.0-202611300432-portable.1`, sha256 `b4013b6d605986f6ac7cd0772cf63c3cb1c7d85eab4e78fde98d83e2cb8a6428` | ☐ |
| Danh mục năng lực runtime | `Unity/Tools/RuntimeCatalog/runtime-2.5.0.json` | ☐ |

### 2.4. Tài liệu

| Tài liệu | Đã nhận |
| :--- | :---: |
| [README](README.md): mục lục, công nghệ, quyết định, giới hạn đã biết | ☐ |
| Yêu cầu, công nghệ, luồng nghiệp vụ, schema, ERD: [requirements](fire_evacuation_requirements.md), [technology](fire-evacuation-training-technology.md), [workflows](fire-evacuation-training-workflows.md), [schema v7](schema_v7_contract.md), [ERD](fire_evacuation_erd.md), thư mục `ERD Logical Physical/` | ☐ |
| IFC, tương tác và số đo nghiệm thu: [ifc_ingestion_visual_interaction.md](ifc_ingestion_visual_interaction.md) | ☐ |
| Hướng dẫn: [học viên](huong-dan-hoc-vien.md), [quản trị](huong-dan-quan-tri.md), tổ chức (`FE/public/guides/fet3d-huong-dan-v1.md`) | ☐ |
| Kịch bản kiểm thử chấp nhận: [kich-ban-uat.md](kich-ban-uat.md) | ☐ |
| [release-manifest.md](release-manifest.md) | ☐ |
| [cau-hinh-va-thu-vien.md](cau-hinh-va-thu-vien.md): hướng dẫn vận hành, tên biến cấu hình, thư viện và giấy phép | ☐ |
| Báo cáo Review 2 (R1–R5, tài liệu kiểm thử, hai workbook): đang ở máy trưởng nhóm, không nằm trong repo | ☐ |

Bảo xác nhận đã tải AAB lên Google Play và kiểm thử đạt, gồm chế độ Đánh giá. Hai bài v4 ban đêm và v6 trong giờ đã phát hành cho Chung cư UAT 27/11.

## 3. Tình trạng tiêu chí D5 (Docs#42) ngày 16/11/2026

| Tiêu chí | Tình trạng | Còn thiếu / chờ ai |
| :--- | :--- | :--- |
| Requirements, technology, workflows, schema, ERD khớp mã nguồn và quyết định đã chốt; liên kết kiểm tra được | Gần xong | Docs#9 (đồng bộ tài liệu với mã) đã đóng; quyết định 16/11/2026 đã ghi vào [overview](fire_evacuation_project_overview.md#quyết-định-của-trưởng-nhóm-ngày-16112026). Còn các quyết định mở ở Docs#10. Chờ trưởng nhóm xác nhận |
| Có hướng dẫn từng vai trò, cài APK, vận hành, migration, sao lưu/khôi phục và xử lý lỗi | Có, chưa nghiệm thu | Hướng dẫn viết từ mã nguồn, chưa bấm lại trên màn hình thật. Thiếu tài liệu chạy AI trên AWS EC2 (tiến trình, TLS, luật mạng) trong repo AI. Chờ nhóm AI và người thử |
| Có test report, UAT/khảo sát người dùng, danh mục thư viện và giấy phép, release manifest ghim commit sáu repo và mã băm sản phẩm | Một phần | Đã có: release manifest, mã băm AAB và bản Unity, danh mục thư viện và giấy phép. Thiếu: báo cáo UAT/khảo sát (Docs#41), test report nằm trong báo cáo Review 2 chưa đưa vào repo, mã băm các gói bài trên production. Chờ trưởng nhóm |
| Ghi cấu hình cần thiết dạng tên biến không kèm bí mật, giới hạn đã biết và người xác nhận; không sửa `Mẫu report/` chưa track | Một phần | Đã có tên biến và [giới hạn đã biết](README.md#giới-hạn-đã-biết-của-bản-phát-hành-15112026); `Mẫu report/` không bị sửa. Thiếu người xác nhận (mục 5 để trống). Chờ trưởng nhóm |
| D0 không còn yêu cầu thiếu bằng chứng hoặc quyết định treo trước khi ký | Chưa | Phụ thuộc Docs#37 (D0), #40 (ngưỡng RAM, thời gian tải, kích thước gói, số NPC, biên bản đo 15 phút), #41 (UAT), #10 (quyết định mở). Chờ trưởng nhóm |

Các issue chặn D5: Docs#41 (mở), Docs#10 (mở), Docs#9 (đã đóng), BE#103 (đã đóng).

## 4. Giới hạn ghi nhận ngày 16/11/2026

- Giới hạn của bản đang chạy (chỉ Android, không có gió, không có nét mặt hoảng loạn, máy ấm lên khi chơi lâu, chưa lên Google Play công khai, …): [README, Giới hạn đã biết](README.md#giới-hạn-đã-biết-của-bản-phát-hành-15112026).
- Những gì chưa kiểm trực tiếp (commit đang chạy trên máy chủ, runtime đang bật, AAB đã lên kênh thử nghiệm chưa, …): [release-manifest mục 6](release-manifest.md#6-chưa-xác-nhận-trong-lần-rà-này).
- Giấy phép: tài sản 3D, động tác và hai tệp IFC nghiệm thu không rà thêm theo quyết định 16/11/2026; dòng ghi tên tác giả cho mô hình CC BY 4.0 chưa có trong ứng dụng ([cau-hinh-va-thu-vien mục 4](cau-hinh-va-thu-vien.md#4-tài-sản-3d-động-tác-âm-thanh-và-ảnh)).
- Lượt dựng Android miễn phí của Expo hết tới 01/12/2026; trước ngày đó gói Android phải dựng trên máy.

## 5. Xác nhận

Bên nhận xác nhận đã nhận đủ các mục đánh dấu ☑ ở mục 2. Mục chưa đánh dấu ghi rõ lý do vào phần ghi chú.

Ghi chú: ______________________________________________________________

| | Người bàn giao | Người nhận | Người xác nhận |
| :--- | :--- | :--- | :--- |
| Họ và tên | | | |
| Vai trò | | | |
| Ngày | ____/____/________ | ____/____/________ | ____/____/________ |
| Chữ ký | | | |
