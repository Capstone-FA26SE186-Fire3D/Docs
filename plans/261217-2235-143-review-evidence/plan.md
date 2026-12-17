---
title: "Căn cứ PC06 và bằng chứng Review 3"
description: "Nhóm có một kịch bản xuyên suốt, một bộ số liệu đối chứng và bảng truy xuất từng nhận xét tới người kiểm tra và bằng chứng."
status: pending
priority: P1
issue: 143
branch: plan/issue-143-review-evidence
tags: [review-3, docs]
created: 2026-12-17
---

# Căn cứ PC06 và bằng chứng Review 3

[Docs #143](https://github.com/Capstone-FA26SE186-Fire3D/Docs/issues/143) · Review 3 · Góp ý 1, 3, 5, 6, 8, 9, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20 · develop `8ef5636`

Nhóm có một kịch bản xuyên suốt, một bộ số liệu đối chứng và bảng truy xuất từng nhận xét tới người kiểm tra và bằng chứng.

**Điều kiện thực hiện.** Dùng lại Docs #40 cho mô hình và #41 cho UAT. Chỉ bổ sung phần còn thiếu cho Review 3.

## Phases

| # | Phase | Status |
|---|---|---|
| 1 | [Đối chiếu nguồn và thuật ngữ](./phase-01-start.md) | Pending |
| 2 | [Diễn tập một hồ sơ xuyên suốt](./phase-02-verify.md) | Pending |

## Tiêu chí nghiệm thu

- [ ] Đối chiếu PC01, PC06, PC08, Phụ lục I, II và điều khoản sửa đổi. Phân biệt thẩm định trên hệ thống và thẩm quyền phê duyệt. Ghi rõ phần đang hỗ trợ và phần chỉ là đề xuất.
- [ ] Trong tài liệu yêu cầu và hợp đồng dữ liệu, định nghĩa quy ước đếm, bằng chứng xác nhận, trạng thái thiếu dữ liệu, kỳ dịch vụ, thời hạn, suất, lượt quét và lượt học. Đưa ví dụ học lại và đổi công trình.
- [ ] Chọn một file được phép dùng, có bảng đếm độc lập theo tầng. Bấm giờ từ tạo công trình qua IFC, thẩm định, báo giá, phát hành đến quét QR và xác nhận suất. Bài đã có chỉ dùng để minh họa luồng hiện hành. Nếu chuyển sang bản dựng sẵn phải công khai điểm chuyển.
- [ ] Rà danh xưng hai giảng viên theo mẫu, bỏ phiên bản trang 6 đúng bản báo cáo, gỡ khẳng định hoàn tất chưa có chứng cứ. Mỗi ca ghi dữ liệu, dự kiến, thực tế, người kiểm, ngày và bằng chứng đã ẩn thông tin riêng.

## Căn cứ và giới hạn

Trên `develop` tại `8ef5636`, `phap-ly-pccc.md` dòng 11 phủ nhận liên hệ giữa Nghị định 347/2026/NĐ-CP và PCCC. Đối chiếu [Điều 31 của bản Chính phủ](https://datafiles.chinhphu.vn/cpp/files/vbpq/2026/9/347_2026_nd-cp_08092026_7-signed.signed.pdf#page=15). Tận dụng Docs #40 cho dữ liệu mẫu và #41 cho UAT. Issue này chỉ bao phủ phần chênh lệch của Review 3.

Không ghi đè báo cáo cá nhân, không công bố dữ liệu trường học hoặc chung cư thật, không thay đổi gameplay. Câu 6 còn chưa rõ trọng tâm, ghi nhận đây là hướng demo đề xuất.

## Validation Log

Ngày 17/12/2026, chủ dự án xác nhận tạo issue theo bản dự thảo, lập kế hoạch cho sáu repo và hoãn gameplay. Kế hoạch chỉ mô tả công việc, chưa có kết quả chạy sản phẩm.

### Verification Results

Đã so nội dung với issue, phiên bản nguồn, đường dẫn từng tệp, phạm vi ngoài gameplay và tiêu chí của cả hai giai đoạn. Có thể bắt đầu đối chiếu. Các phép đo thật là điều kiện nghiệm thu sau này.

## Red Team Review

**Giai đoạn 1.** Không suy ra loại được phép huấn luyện chỉ từ việc dùng chung biểu mẫu. Căn cứ tại `phap-ly-pccc.md:11,90–102`. Gắn từng dòng đối chiếu với loại đang hỗ trợ, bản thử hoặc đề xuất. Đọc lại văn bản gốc tại thời điểm biên soạn, ghi nhận điểm chưa xác minh thay vì tự kết luận.

Giữ yêu cầu sửa dòng 11. Đã kiểm tra Điều 31 khoản 1–6 của bản Chính phủ, trong đó thay các phụ lục và biểu mẫu của Nghị định 105. Không áp dụng đề nghị giữ nguyên nhận định cũ.

**Kiểm tra dữ liệu trong giai đoạn 2.** Người thứ hai kiểm tra quyền xem trước khi chia sẻ mỗi liên kết. Loại thông tin nhận dạng và dữ liệu thanh toán cả trong ảnh chụp và tệp đính kèm.

### Whole-Plan Consistency Sweep

Đã đọc lại plan.md, phase-01-start.md và phase-02-verify.md. Đã đối chiếu liên kết, thứ tự, trách nhiệm và ranh giới dữ liệu giữa hai giai đoạn. Không phát hiện mâu thuẫn giữa các tệp. Các kết quả chưa đo không được tính là đã đạt.

## Quyết định còn mở

Không có quyết định bổ sung để bắt đầu đối chiếu. Khi thiếu dữ liệu hoặc hợp đồng phụ thuộc, dừng tại điều kiện đã ghi trong từng giai đoạn.
