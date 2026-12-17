---
phase: 1
title: "Đối chiếu nguồn và thuật ngữ"
status: pending
priority: P1
dependencies: []
---

# Đối chiếu nguồn và thuật ngữ

## Mục tiêu

Để người đọc phân biệt nghĩa vụ của cơ sở, phạm vi phần mềm và những khả năng còn đề xuất.

Dùng lại Docs #40 cho mô hình và #41 cho UAT. Chỉ bổ sung phần còn thiếu cho Review 3.

## Tệp cần đối chiếu

- `phap-ly-pccc.md`
- `fire_evacuation_requirements.md`
- `schema_v7_contract.md`

## Công việc

- [ ] So Điều 15, Phụ lục I, II và mẫu PC06 của [Nghị định 105](https://vanban.chinhphu.vn/?classid=1&docid=213702&pageid=27160) với [Điều 31 Nghị định 347](https://datafiles.chinhphu.vn/cpp/files/vbpq/2026/9/347_2026_nd-cp_08092026_7-signed.signed.pdf#page=15). Sửa nhận định sai tại dòng 11 và truy mọi chỗ dẫn lại. Đánh dấu ngày, văn bản, điều khoản và người đối chiếu.
- [ ] Phân biệt PC01, PC06, PC08 và hành động thẩm định của chuyên viên. Ghi rõ ranh giới mô phỏng. Tách Nhà ở tập thể trong bản thử khỏi danh sách đã hỗ trợ. Không biến phương án thử thành cam kết sản phẩm.
- [ ] Thống nhất với BE #257 và FE #321 cách đếm, nguồn, đơn vị, trạng thái thiếu dữ liệu và điều kiện xác nhận. Cho ví dụ cùng người học lại cùng quyền, khác công trình, kỳ mới. Phân biệt thời hạn, kỳ, lượt quét, lượt học, AI và lượt xử lý.


<!-- Red team -->
Gắn từng dòng đối chiếu với loại đang hỗ trợ, bản thử hoặc đề xuất. Đọc lại văn bản gốc tại thời điểm biên soạn, ghi nhận điểm chưa xác minh thay vì tự kết luận.


<!-- Red team -->
Ngay từ giai đoạn 1, xuất bảng đối chứng dùng chung từ dữ liệu #40 với SHA-256 IFC, revision, SHA worker và bảng đếm độc lập theo tầng. Cho nhóm khác đối chiếu trước buổi demo. Không đưa file nhạy cảm vào kho công khai.

## Kiểm tra và điều kiện hoàn tất

Chạy `git grep -n -E "347/2026|PC01|PC06|PC08|suất học viên|kỳ dịch vụ" -- "*.md"` và kiểm tra các liên kết gốc. Có bảng thuật ngữ được đối chiếu với màn và mã phiên bản thật.

## Giới hạn và xử lý khi có sai lệch

Không ghi đè báo cáo cá nhân, không công bố dữ liệu trường học hoặc chung cư thật, không thay đổi gameplay. Câu 6 còn chưa rõ trọng tâm, ghi nhận đây là hướng demo đề xuất.

Chỉ sử dụng môi trường và dữ liệu thử được phép. Lưu kết quả đã ẩn danh theo mã ca, phiên bản, dự kiến, thực tế, người thử và ngày. Đánh dấu rõ ca chưa chạy.
