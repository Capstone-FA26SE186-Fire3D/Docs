# Căn cứ pháp lý PCCC và ánh xạ Mẫu PC06 vào FET3D

> Lập ngày 23/11/2026 theo góp ý của giảng viên hướng dẫn: sản phẩm liên quan tới an toàn con người nên phải bám biểu mẫu của Nhà nước. Tài liệu này là **thiết kế đích**; trạng thái triển khai xem [đối chiếu source](implementation-status.md). Luồng nghiệp vụ dùng tài liệu này: [Flow 1](phan_tich_khoang_cach_va_quyet_dinh_nghiep_vu.md#flow-1---organization-dựng-hạ-tầng-và-tình-huống-theo-phương-án-pc06).

## 1. Nguồn và mức độ đối chiếu

| Văn bản | Dùng để | Mức đối chiếu |
| --- | --- | --- |
| Luật Phòng cháy, chữa cháy và cứu nạn, cứu hộ số 55/2024/QH15 | Luật gốc: khái niệm cơ sở, trách nhiệm người đứng đầu cơ sở | Đã đọc khoản 7, 8 Điều 2, khoản 3 Điều 8 và Điều 10 ngày 26/12/2026 trên [trang luật](https://hethongphapluat.com/law-no-55-2024-qh15-dated-november-29-2024-on-fire-and-rescue/dieu-10) ngoài Công báo; chưa đối chiếu bản Công báo. |
| Luật số 42/2026/QH16, hiệu lực 01/3/2027 | Sửa Luật 55/2024 | Đã đọc ngày 26/12/2026 trên [trang luật](https://luatnguyen.vn/van-ban-phap-luat/luat-so-42-2026-qh16-cua-quoc-hoi-luat-sua-doi-bo-sung-mot-so-dieu-cua-luat-quan-ly-su-dung-vu-khi-vat-lieu-no-va-cong-cu-ho-tro-luat-phong-chay-chua-chay-va-cuu-nan-cuu-ho-5401.html) ngoài Công báo: không sửa các điều khoản ở dòng trên. Phải kiểm tra lại nghị định hướng dẫn khi luật có hiệu lực. |
| Nghị định 105/2025/NĐ-CP ngày 15/5/2025, hiệu lực 01/7/2025 | Điều 4, 15, 16; Phụ lục I, II; Phụ lục VIII (Mẫu PC04, PC06) | **Đã đọc bản gốc** trên Công báo số 717+718 và 719+720 ngày 31/5/2025 (congbao.chinhphu.vn), ngày 23/11/2026. |
| [Nghị định 347/2026/NĐ-CP](https://datafiles.chinhphu.vn/cpp/files/vbpq/2026/9/347_2026_nd-cp_08092026_7-signed.signed.pdf) ngày 08/9/2026 | Sửa đổi nhiều nghị định, có Nghị định 105/2025 về PCCC | Đối chiếu lại bản ký ngày 18/12/2026: nhận định cũ “không liên quan PCCC” là sai. Chương II sửa Nghị định 105; Điều 31 khoản 3 thay Mẫu PC01. Không dùng bản PC01 cũ làm mẫu hiện hành. |
| QCVN 06:2022/BXD, [văn bản hợp nhất 92/2026](https://datafiles.chinhphu.vn/cpp/files/vbpq/2026/10/92-vbhn-bxd.signed.pdf) (an toàn cháy cho nhà và công trình) | Cách đếm số tầng; nhà chung cư hỗn hợp; lối thoát nạn | Đã đọc bản ký mục 1.4.40, 1.4.41 và 1.4.50 ngày 26/12/2026. Yêu cầu về lối thoát nạn **chưa đối chiếu**. |
| TCVN 3890 (trang bị phương tiện PCCC) | Loại và số lượng thiết bị theo loại nhà | Chỉ dẫn chiếu tên; chưa đối chiếu. |

Quy tắc viết báo cáo: mỗi trích dẫn pháp lý ghi số điều, khoản và số Công báo. Nội dung chưa đối chiếu bản gốc phải ghi rõ là chưa đối chiếu.

**Giới hạn đối chiếu Review 3:** Điều 31 của bản ký trên thay Phụ lục III, IV, Mẫu PC01, PC11, PC12 và bổ sung PC24; không nêu thay PC06 hoặc PC08. Điều 41 quy định hiệu lực chung từ 15/9/2026, có ngoại lệ riêng. Việc này không xác nhận toàn bộ tài liệu bên dưới đã được hợp nhất pháp luật. Các ngưỡng trong code vẫn cần kiểm tra độc lập; không tự đổi thuật toán theo ghi chú cũ. Nguồn gốc của Nghị định 105: [Cổng văn bản Chính phủ](https://vanban.chinhphu.vn/?classid=1&docid=213702&pageid=27160).

## 2. Nội dung đã đối chiếu của Nghị định 105/2025/NĐ-CP

### Cơ sở nào phải có phương án PC06

- Khoản 7 Điều 2 Luật 55/2024/QH15 gọi nhà, công trình thuộc danh mục của Chính phủ (Phụ lục I Nghị định 105) là cơ sở. Khoản 3 Điều 8 và khoản 1 Điều 10 giao người đứng đầu mọi cơ sở xây dựng và tổ chức thực tập phương án.
- Nhà chung cư và trường học thuộc Phụ lục I ở **mọi quy mô**. Vì vậy công trình không thuộc Nhóm 1 hoặc Nhóm 2 của Phụ lục II vẫn **phải** có phương án theo Mẫu PC06. Nhóm 1 và Nhóm 2 chỉ thêm phương án PC08 của cơ quan Công an và tần suất kiểm tra khác.

### Điều 4. Hồ sơ về PCCC của cơ sở

- Khoản 1: hồ sơ gồm phiếu thông tin cơ sở (Mẫu PC01, điểm a), **phương án chữa cháy, cứu nạn, cứu hộ của cơ sở theo Mẫu PC06 (điểm đ)**, biên bản tự kiểm tra (Mẫu PC02, điểm g), **báo cáo kết quả thực hiện công tác PCCC theo Mẫu PC04 (điểm h)** và các tài liệu khác.
- Khoản 2: người đứng đầu cơ sở lập, quản lý, cập nhật hồ sơ.
- Khoản 3: hồ sơ quản lý của cơ quan Công an và Ủy ban nhân dân cấp xã gồm các điểm a, h, k, l, m, n, o. Danh sách này **không có điểm đ**: phương án PC06 do cơ sở tự giữ, không nộp để cơ quan nhà nước duyệt.
- Khoản 4: tài liệu được lưu bằng giấy, điện tử hoặc kết hợp.
- Khi kiểm tra, người đứng đầu cơ sở chuẩn bị và xuất trình hồ sơ theo nội dung kiểm tra (Điều 13 khoản 7).

### Điều 15. Nội dung phương án

- Khoản 1: phương án của cơ sở do **người đứng đầu cơ sở tổ chức xây dựng và phê duyệt** theo Mẫu PC06, gồm:
  - a) thông tin cơ sở, lực lượng, phương tiện, hệ thống PCCC tại chỗ, nguồn nước;
  - b) tính chất, đặc điểm nguy hiểm; sơ đồ đường, lối thoát nạn, vị trí trụ, bể, bến lấy nước, vị trí phương tiện và thiết bị theo từng khu vực;
  - c) số điện thoại các cơ quan cần thông báo;
  - d) giả định tình huống cháy, tai nạn, sự cố **trong và ngoài giờ làm việc**; dự kiến sử dụng lực lượng, phương tiện tại chỗ, tổ chức thoát nạn, chữa cháy, cứu nạn, cứu hộ cho từng tình huống;
  - đ) những vấn đề cần lưu ý để bảo đảm an toàn.
- Khoản 3: với cơ sở có nguy hiểm về cháy, nổ (Phụ lục II), cơ quan Công an xây dựng và phê duyệt thêm phương án riêng theo Mẫu PC08.
- Khoản 5: người phê duyệt có trách nhiệm cập nhật, bổ sung, chỉnh lý khi nội dung thay đổi.

### Điều 16. Thực tập phương án

- Khoản 1 điểm a: thực tập định kỳ **ít nhất một lần trong năm**; một lần có thể thực tập một hoặc nhiều tình huống, nhưng **tất cả tình huống giả định trong phương án phải lần lượt được thực tập**.
- Khoản 1 điểm b: thực tập đột xuất khi cơ quan có thẩm quyền yêu cầu.
- Khoản 1 điểm c: kết quả thực tập được thể hiện trong báo cáo Mẫu PC04 hoặc cập nhật trên cơ sở dữ liệu về PCCC.

### Phụ lục I và II

- Phụ lục I (cơ sở thuộc diện quản lý về PCCC): mục 1 "Nhà chung cư; nhà ở tập thể"; mục 2 các loại trường học và cơ sở giáo dục. Hai mục này không kèm ngưỡng quy mô. FET3D chỉ dùng phần trường tiểu học, trung học cơ sở, trung học phổ thông, đại học, cao đẳng, dạy nghề.
- Phụ lục II (cơ sở có nguy hiểm về cháy, nổ):

| Loại hình | Nhóm 1 | Nhóm 2 |
| --- | --- | --- |
| Nhà chung cư, nhà ở tập thể | Cao từ 7 tầng hoặc tổng diện tích sàn từ 3.000 m² | Cao từ 5 đến dưới 7 tầng hoặc tổng diện tích sàn từ 1.000 đến dưới 3.000 m² |
| Trường tiểu học, trung học, đại học, cao đẳng, dạy nghề và cơ sở giáo dục khác | Cao từ 5 tầng hoặc tổng diện tích sàn từ 3.000 m² | Cao từ 3 đến dưới 5 tầng hoặc tổng diện tích sàn từ 1.500 đến dưới 3.000 m² |

### Mẫu số PC06 (Phụ lục VIII)

- Đầu mẫu: tên cơ sở, địa chỉ, số điện thoại liên hệ, năm.
- **I. Sơ đồ tổng mặt bằng:** đường, lối thoát nạn, vị trí trụ, bể, bến lấy nước, vị trí phương tiện và thiết bị theo từng khu vực; vẽ trên khổ A4 hoặc lớn hơn.
- **II. Thông tin cơ sở:**
  1. Tên cơ sở. 2. Địa chỉ. 3. Người đứng đầu và số điện thoại.
  4. Tổ chức lực lượng tại chỗ: đội PCCC cơ sở (số đội viên, đội trưởng), số người được phân công nhiệm vụ, lực lượng huy động được trong và ngoài giờ làm việc.
  5. Bảng thống kê: 5.1 phương tiện (bình bột, bình khí…, số lượng, vị trí); 5.2 hệ thống (báo cháy tự động: tủ trung tâm, đầu báo, nút ấn; chữa cháy tự động; chữa cháy bằng nước: tủ họng nước, trạm bơm, họng tiếp nước).
  6. Nguồn nước trong và ngoài cơ sở (vị trí, trữ lượng hoặc lưu lượng).
  7. Danh sách số điện thoại: 114 và các cơ quan liên quan (Ủy ban nhân dân cấp xã, Công an, điện lực, cấp nước, y tế).
- **III. Tính chất, đặc điểm nguy hiểm về cháy, tai nạn, sự cố:** đánh giá theo công năng sử dụng: a) sản xuất, kinh doanh; **b) để ở**; c) kho, bãi; d) nhà, gara để phương tiện; **đ) văn phòng, nơi làm việc, học tập, thi đấu thể thao**; e) dịch vụ; g) khác. Mỗi mục nêu quy mô và đặc điểm kiến trúc, đặc điểm nguy hiểm cháy nổ, nguồn nhiệt có thể gây cháy. Kèm những vấn đề cần lưu ý (chất kỵ nước, khu vực sinh khói khí độc, khu vực khó tiếp cận, nguy cơ nổ).
- **IV. Giả định tình huống cháy, tai nạn, sự cố:**
  1. Tình huống cháy: Tình huống 1, 2, 3… Mỗi tình huống gồm:
     - a) Giả định: giờ xảy ra hoặc phát hiện cháy, vị trí, nguyên nhân, chất cháy chủ yếu, nguy cơ cháy lan, diện tích đám cháy, số người có mặt.
     - b) Nhiệm vụ của lực lượng PCCC cơ sở, theo năm nhóm: người chỉ huy; **thông tin liên lạc** (báo động, báo người đứng đầu, gọi 114, gọi 115, báo Công an xã, cắt điện khu vực cháy, phát loa yêu cầu sơ tán tới vị trí tập kết); **cứu nạn và hướng dẫn thoát nạn** (di tản, sơ cứu, hướng dẫn ra vị trí tập kết, kiểm đếm người còn mắc kẹt); di chuyển, bảo vệ tài sản; **chữa cháy** (bình xách tay, xe đẩy, lăng phun từ họng nước).
  2. Tình huống tai nạn, sự cố: đuối nước, sập đổ nhà, sự cố phương tiện, sạt lở, tai nạn giao thông.
- **V. Cập nhật, bổ sung, chỉnh lý phương án:** bảng ngày, nội dung cập nhật, người đứng đầu ký.
- **VI. Theo dõi thực tập phương án:** bảng ngày, tình huống thực tập, người đứng đầu ký.
- Hướng dẫn ghi, chú thích (3): giả định thời gian cháy xảy ra trong và ngoài giờ làm việc tại nơi tập trung đông người và khu vực có nguy hiểm cháy nổ; tình huống xếp theo thứ tự 1, 2, 3.

### Mẫu số PC04 (Phụ lục VIII)

Báo cáo kết quả thực hiện công tác PCCC, gửi cơ quan quản lý trực tiếp (Ủy ban nhân dân cấp xã, cơ quan Công an hoặc cơ quan chuyên môn về xây dựng). Ba mục: 1. Kết quả thực hiện; 2. Kết quả thực hiện các yêu cầu, kiến nghị của cơ quan có thẩm quyền; 3. Đề xuất. Mẫu là văn bản tự do, không có bảng số liệu thực tập cố định.

## 3. Định vị FET3D theo các căn cứ trên

1. **FET3D không phê duyệt phương án.** Người phê duyệt Mẫu PC06 là người đứng đầu cơ sở (Điều 15 khoản 1). Chuyên viên PCCC của nền tảng chỉ **thẩm định nội dung huấn luyện**: hạ tầng và tình huống dựng trên FET3D có hợp lý và khớp với phương án cơ sở đã ký hay không. Tổ chức đính kèm bản PC06 đã ký khi có.
2. **Mô phỏng không thay buổi thực tập phương án.** Điều 16 yêu cầu thực tập thật ít nhất mỗi năm một lần. FET3D hỗ trợ luyện tập trước và giữa các kỳ thực tập.
3. **Lý do tồn tại:** mọi tình huống giả định phải lần lượt được thực tập (Điều 16 khoản 1 điểm a), trong khi hồ sơ PCCC nhiều mục, người không chuyên khó đọc. FET3D biến phương án thành không gian 3D để từng người luyện đúng tình huống và đúng nhiệm vụ của mình.
4. **PC06 đi theo luồng dữ liệu, không phải bước in ấn.** Phương án do cơ sở tự giữ, không nộp cơ quan nhà nước và được lưu điện tử (Điều 4 khoản 3, 4). Trong FET3D, các mục của mẫu là khung nhập liệu của Flow 1.
5. **Đầu ra có giá trị là nhật ký luyện tập.** Cơ sở phải thể hiện kết quả thực tập trong báo cáo PC04. FET3D xuất số liệu luyện tập theo từng tình huống để cơ sở tham khảo khi viết mục 1 của báo cáo, luôn kèm dòng: "Số liệu luyện tập trên mô phỏng, mang tính hỗ trợ, không thay buổi thực tập phương án."
6. **Phạm vi:** chỉ tình huống cháy (mục IV.1). Tình huống tai nạn, sự cố (IV.2) và phương án của cơ quan Công an (PC08) nằm ngoài phạm vi.
7. **Loại công trình trong phạm vi:** nhà chung cư và trường học từ tiểu học trở lên. Nhà trẻ, mẫu giáo, mầm non nằm ngoài phạm vi: trẻ nhỏ không tự thao tác trong game và không tự thoát nạn, nên hệ thống không nhận loại công trình này.
   - **Chung cư có công năng khác:** FET3D hỗ trợ chung cư dùng để ở. Chưa hỗ trợ chung cư có trung tâm thương mại, siêu thị, chợ, hoặc có nhà trẻ từ 50 cháu hay từ 500 m². Cửa hàng và nhà trẻ nhỏ ở tầng dưới không làm công trình ra ngoài phạm vi, nhưng không nằm trong bài luyện: bài luyện dành cho cư dân, bảo vệ và ban quản lý.
   - **Nguồn của ranh giới:** 50 cháu hoặc 500 m² là mức mà riêng nhà trẻ đã tới Nhóm 2 (mục 2 Phụ lục II). Lấy mức này làm ranh giới là lựa chọn của nhóm; nhóm chưa tìm thấy quy định riêng cho chung cư có nhà trẻ bên trong, cần hỏi thêm chuyên gia PCCC.
   - **Cách kiểm soát:** form khai công trình ghi rõ phạm vi, hệ thống **không** tự phát hiện. Chuyên viên PCCC thấy công trình ngoài phạm vi thì chọn Chưa đạt và ghi lý do.
8. **Tuổi người luyện tập:** học viên tự dùng tài khoản phải từ đủ 13 tuổi; dưới 16 tuổi cần cha mẹ hoặc người giám hộ đồng ý. Trường tiểu học vẫn dùng được FET3D, nhưng người luyện là giáo viên, bảo vệ và nhân viên. Quy tắc này khớp với [chính sách quyền riêng tư](https://fet3d.io.vn/privacy) mục 8. Hệ thống **chưa** tự kiểm tra tuổi hoặc lưu sự đồng ý của cha mẹ; tổ chức chịu trách nhiệm chọn người tham gia.

## 4. Ánh xạ Mẫu PC06 vào FET3D

| Phần PC06 | Trong FET3D | Người thực hiện |
| --- | --- | --- |
| Đầu mẫu; II.1 đến II.4; II.7 | Phiếu thông tin cơ sở khi tạo Building | Tổ chức |
| I. Sơ đồ tổng mặt bằng | Mặt bằng từng tầng sinh từ IFC, có lối thoát, thiết bị, điểm tập kết | Hệ thống |
| II.5 phương tiện và hệ thống; II.6 nguồn nước | Giai đoạn **Hạ tầng**: đặt bình chữa cháy, nút ấn và đầu báo cháy, tủ họng nước; xác nhận lối thoát, điểm tập kết; thẩm định rồi **khóa** | Tổ chức dựng, Chuyên viên PCCC thẩm định |
| III. Đặc điểm nguy hiểm (mục b hoặc đ) | Hồ sơ nguy cơ theo loại công trình | Tổ chức, có gợi ý sẵn |
| IV.1 Tình huống cháy 1..n | Mỗi **kịch bản** là một tình huống. Phần a) thành giả định của kịch bản; phần b) thành mục tiêu trong game và tiêu chí chấm theo nhóm nhiệm vụ của đối tượng | Tổ chức tạo, Chuyên viên PCCC thẩm định |
| V. Cập nhật, chỉnh lý | Lịch sử phiên bản hạ tầng và kịch bản | Hệ thống |
| VI. Theo dõi thực tập | Nhật ký luyện tập theo từng tình huống | Hệ thống |

## 5. Khác nhau theo loại công trình

Mẫu PC06 là một mẫu chung; khác nhau ở nội dung điền và ngưỡng quy mô.

| | Chung cư | Trường học (tiểu học trở lên) |
| --- | --- | --- |
| Mục III phải điền | b) công năng để ở | đ) nơi làm việc, học tập |
| Nhóm nguy cơ (Phụ lục II) | Theo số tầng và diện tích sàn, bảng ở mục 2 | Theo số tầng và diện tích sàn, bảng ở mục 2 |
| Tình huống ngoài giờ điển hình | Ban đêm, cư dân đang ngủ | Ngoài giờ học, chỉ còn bảo vệ |
| Đối tượng luyện tập | Cư dân (thoát nạn); bảo vệ, ban quản lý (thông tin liên lạc, hướng dẫn thoát nạn, chữa cháy ban đầu) | Học sinh từ đủ 13 tuổi (thoát nạn theo hướng dẫn); giáo viên (hướng dẫn thoát nạn, kiểm đếm); bảo vệ, nhân viên (thông tin liên lạc, chữa cháy ban đầu) |

Hệ thống dùng loại công trình, số tầng và tổng diện tích sàn để xác định cơ sở thuộc Nhóm 1, Nhóm 2 hay không thuộc hai nhóm này của Phụ lục II. Số tầng khai theo mục 1.4.50 QCVN 06: tính tầng trên mặt đất và tầng nửa hầm, không tính tầng hầm và tầng áp mái; Nghị định 105 không tự định nghĩa số tầng. Cơ sở thuộc Nhóm 1 hoặc 2 được nhắc rằng còn có phương án PC08 do cơ quan Công an lập, FET3D không bao phủ.

Yêu cầu về loại, số lượng thiết bị và lối thoát nạn theo từng loại nhà (TCVN 3890, QCVN 06:2022/BXD) chưa được lập trình kiểm tra tự động. Phần này do Chuyên viên PCCC thẩm định.

## 6. Tiêu chí "đủ tình huống"

Mỗi hạ tầng đã khóa cần ít nhất một tình huống trong giờ và một tình huống ngoài giờ trước khi phát hành (Điều 15 khoản 1 điểm d; chú thích (3) của Mẫu PC06). Nhật ký luyện tập cảnh báo tình huống chưa được luyện trong năm (Điều 16 khoản 1 điểm a).

## 7. Hướng phát triển sau

- Xuất bản nháp Mẫu PC06 điền sẵn (Word) từ dữ liệu đã nhập để người đứng đầu cơ sở rà soát và ký.
- AI lập gợi ý kế hoạch hành động cho người chơi theo phương án.
- Đối chiếu tự động với QCVN 06:2022/BXD và TCVN 3890.
