# IFC ingestion, chất lượng hiển thị và tương tác runtime — FET3D

> Hiện trạng implementation và giới hạn nghiệm thu: xem [đối chiếu source 21/10/2026](implementation-status.md). Các thiết kế và bằng chứng lịch sử bên dưới không thay thế kiểm chứng deployment hiện hành.

Tài liệu này bổ sung cho [technology mục 6–8](fire-evacuation-training-technology.md#6-ifc-pipeline-tự-động) và [workflows mục 3–4](fire-evacuation-training-workflows.md#3-workflow-building-và-ifc). Nó gom kết quả spike ngày 14/10/2026 với 25 file IFC công khai thành contract đề xuất cho IFC/Blender worker, Unity build worker, BE, FE editor, Mobile và Unity runtime.

**Trạng thái:** thiết kế đích + bằng chứng spike cục bộ (14–15/10/2026). Từ đó tới nay đã có worker, Unity runtime và số đo trên điện thoại: phần đã làm ghi ở mục 5.2.1, 5.10, 6 và 10. Mọi mục ghi "đề xuất" cần team chốt trước khi triển khai. Tài liệu không thay đổi quyết định đã chốt: IFC là source duy nhất, chủ tòa không làm thủ công trong Blender/Unity, kích thước và cấu trúc công trình được bảo toàn.

## 1. Tóm tắt quyết định đề xuất

1. Giữ **IFC là định dạng duy nhất**. File `.rvt`, `.pln`, `.skp` bị từ chối với thông báo hướng dẫn xuất IFC (mục 3).
2. Worker **chọn representation `Body` theo `RepresentationIdentifier`**, không dựa vào thứ tự representation hay tên context; thiếu Body phải tạo issue chặn.
3. **Ba nguồn vật thể tương tác**: tự động từ IFC, IFC mơ hồ cần OrganizationUser xác nhận, và vật đặt trong editor. Quy tắc: **IFC có thiết bị PCCC/nguồn nước thì pipeline tự tạo vật tương tác (gợi ý sẵn); IFC không có thì OrganizationUser tự đặt trong editor.** Mô hình 3D của thiết bị luôn lấy từ thư viện dùng chung (có thể tạo bằng công cụ AI như Tripo rồi dọn lưới), không lấy hình học thiết bị từ IFC. Trong 25 file đã thử, thiết bị PCCC rất ít, nên đặt trong editor là đường chính.
4. **Vật liệu theo thứ tự**: `IfcStyledItem` → `IfcRelAssociatesMaterial` → mặc định theo class; tên vật liệu đa ngôn ngữ ánh xạ sang **thư viện PBR dùng chung** có texture CC0; worker tự tạo UV box theo mét.
5. **Lọc và thay thế** cho runtime Android: bỏ ống/ống gió/annotation/Default Mass; thay cửa, đèn, thiết bị vệ sinh nặng bằng asset thư viện theo bounding box và giữ `GlobalId`.
6. **Tương tác theo ngữ cảnh** (gần vật + vật đang cầm + trạng thái) với hiệu ứng là tham số trong `ScenarioVersion`, không hard-code tác dụng an toàn.

## 2. Bằng chứng spike

Môi trường: Blender 5.2.1 LTS, Bonsai, IfcOpenShell 0.9.0, EEVEE; Windows 11. Script kiểm kê và file `.blend` nằm ngoài repo (máy local), không đưa source IFC bên thứ ba vào Git.

### 2.1. Kiểm kê 25 file IFC

`Tris` là số tam giác hình học Body (đã loại ống/ống gió, `IfcSpace`, opening, annotation). `Vật liệu %` là tỉ lệ phần tử có `IfcRelAssociatesMaterial`. Không file nào có `IfcImageTexture`.

| File (nguồn) | Phần mềm, schema | Tầng / phòng | Cửa | Vệ sinh tìm được | PCCC tìm được | FireExit / FireRating | Vật liệu % | Tris |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| KIT_Institute_Arch (KIT) | ArchiCAD 11, IFC2X3 | 5 / 82 | 77 | 0 | 0 (`SprinklerProtection=false`) | 3 stair True / 0 | 60 | 40k |
| AC20-FZK-Haus | ArchiCAD 20, IFC4 | 2 / 7 | 5 | 0 | 0 | stair True, door False / 0 | 95 | 22k |
| FM_ARC_DigitalHub | Revit 2019 DEU, IFC4 | 3 / 64 | 70 | 0 | 0 | 0 / 0 | 93 | 332k |
| ISSUE_159_kleine_Wohnung_R22 | Revit 2022 DEU, IFC4 | 4 / 28 | 47 | 0 | 6 bình CO₂ (`IfcBuildingElementProxy`) | 0 / 0 | 99 | 180k |
| Office_A_20110811 (NIBS) | Revit 2011, IFC2X3 | 3 / 99 | 102 | 16 (`IfcFlowTerminal`, `IfcFurnishingElement`) | 0 | 0 / 102 | 71 | 52k |
| dental_clinic (NIBS) | Revit 2011, IFC2X3 | 4 / 269 | 254 | 39 | 10 tủ bình chữa cháy (`IfcFlowTerminal`) | 0 / 254 | 77 | 172k |
| duplex (NIBS) | Revit 2011, IFC2X3 | 4 / 21 | 14 | 7 (`IfcFurnishingElement`) | 0 | 0 / 14 | 45 | 26k |
| Ifc2x3_Duplex_Plumbing | Revit 2013, IFC2X3 | 3 / 1 | 0 | 16 (`IfcFlowTerminal`) | 0 | — | 10 | 220k |
| Ifc4_Revit_ARC_FireRatingAdded | Revit 2021 ENU, IFC4 | 6 / **0** | 16 | 6 (`IfcFlowTerminal`) | 0 | 0 / 0 | 92 | 362k |
| Ifc4_Revit_MEP | Revit 2021 ENU, IFC4 | 4 / 163 | 124 | 11 (`IfcFlowTerminal`) | 6 sprinkler (`IfcFireSuppressionTerminal`) | 0 / 0 | 73 | 461k |
| ISSUE_068_ARK_NUS_skolebygg | Revit 2019 ENG, IFC2X3 | 5 / 307 | 310 | 191 | 0 | 0 / 88 | 95 | **1.42M** |
| S_Office_Integrated Design Archi | ArchiCAD 24, IFC2X3 | 7 / **0** | 65 | 0 | 0 | 0 / 0 | 78 | **1.13M** |

Đợt bổ sung ngày 15/10/2026 (13 file):

| File (nguồn) | Phần mềm, schema | Tầng / phòng | Cửa | Vệ sinh tìm được | PCCC tìm được | Vật liệu % | Tris | Ghi chú |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Ifc2x3_Duplex_Architecture | Revit 2011, IFC2X3 | 4 / 21 | 14 | 7 | 0 | 45 | 26k | Kiến trúc của bộ Duplex |
| Ifc2x3_Duplex_MEP | Revit MEP 2011, IFC2X3 | 3 / 42 | 0 | 16 (`IfcFlowTerminal`) | 1 tủ trung tâm báo cháy | 0 | 80k | Không có tường; phòng tên "… MEP Space" |
| Ifc2s3_Duplex_Electrical | Revit 2013, IFC2X3 | 3 / 1 | 0 | 0 | 1 tủ trung tâm báo cháy (`IfcDistributionControlElement`) | 19 | 30k | Bộ môn điện |
| advanced_model | Revit 2021, IFC2X3 | 4 / **0** | 124 | 11 | 6 sprinkler (`IfcFlowTerminal`) | 82 | 955k | Cùng tòa trường học với Ifc4_Revit_MEP nhưng IFC2X3 |
| AdvancedProject (MIT) | Revit 2021, IFC2X3 | 10 / 8 | 126 | 40 | 0 | 88 | **2.20M** | Cửa sổ 1.07M tam giác |
| ISSUE_098_R8_F1_MAB_AR_M3 | Revit 2022, IFC2X3 | **28** / **0** | 1 458 | 0 | 0 | 98 | **1.57M** | Cửa chiếm 946k tam giác |
| schependomlaan | ArchiCAD 18, IFC2X3 | 6 / 100 | 205 | 0 | 0 | 88 | 245k | Chung cư Hà Lan; phòng badkamer, keuken, toilet |
| ISSUE_034_HouseZ | Rhino (Asuni), IFC2X3 | 3 / 5 | 15 | 0 | 0 | **0** | 243k | Không có liên kết vật liệu; cửa sổ 227k tam giác |
| ISSUE_126_model | ArchiCAD 20, IFC2X3 | 3 / **0** | 16 | 0 | 0 | 96 | 50k | 8 tường không có Body |
| ISSUE_129_N1540 | Revit 2017 FRA, IFC2X3 | 10 / **0** | **0** | 0 | 0 | 90 | 113k | Chỉ kết cấu |
| ISSUE_021_Mini Project | Tekla 2019, IFC2X3 | 1 / **0** | **0** | 0 | 0 | 71 | 241k | Chỉ kết cấu thép |
| LargeBuilding (MIT) | Revit 2021, IFC2X3 | 2 / 8 | 18 | 0 | 0 | 88 | 35k | Phòng chỉ tên "Room" |
| TallBuilding (MIT) | Revit 2021, IFC2X3 | 5 / 3 | 5 | 0 | 0 | 98 | 5k | Khối đơn giản |

Tìm thêm ngày 15/10/2026: 3 file của `viktor-platform/ifc-sample-models` (Revit 2024/2025; `BuildingBIMModel` có 116 phòng, 100 cửa) và 4 file tìm được qua `IfcAlarm` trên GitHub (`OFF-CLN.ifc`, 3 mẫu nhà ga OpenSourceRail). Không file nào có hệ thống báo cháy thật; tổng cộng 32 file đã kiểm tra.

**Không file nào trong 25 file vừa có phòng đặt tên, thiết bị vệ sinh, đầu báo/nút báo cháy và bình chữa cháy cùng lúc.** Bộ fixture gần đủ nhất cho FET3D:

| Mục đích | File đề xuất |
| :--- | :--- |
| Một file kiến trúc có phòng, WC, sprinkler | `Ifc4_Revit_MEP` (trường học, 163 phòng) |
| Nhiều file theo bộ môn (mục 4) | Bộ Duplex: Architecture + MEP + Electrical + Plumbing |
| Bình chữa cháy có sẵn trong IFC | `ISSUE_159_kleine_Wohnung_R22` (6 bình CO₂), `dental_clinic` (10 tủ bình) |
| Lỗi mất hình, thiếu sàn | `KIT_Institute_Arch`, `dental_clinic` |
| Phải bị từ chối hoặc cảnh báo | `ISSUE_021`, `ISSUE_129` (chỉ kết cấu), `ISSUE_098`/`AdvancedProject` (vượt ngân sách) |
| Đa ngôn ngữ | KIT (Đức), NUS_skolebygg (Na Uy), schependomlaan (Hà Lan) |

Đề xuất tạo thêm **một fixture chuẩn của FET3D**: lấy `Ifc4_Revit_MEP`, dùng IfcOpenShell API thêm `IfcAlarm` (nút báo cháy), `IfcSensor` (`SMOKESENSOR`), bình chữa cháy và cờ `FireExit` cho cửa ra ngoài, rồi dùng làm bài kiểm thử end-to-end. Fixture này do team tạo nên có thể kiểm soát license.

Nguồn file: ThatOpen `engine_web-ifc/tests/ifcfiles/public`, `andrewisen/bim-whale-ifc-samples` (MIT), `youshengCode/IfcSampleFiles`, bộ NIBS Common BIM Files, mẫu KIT/FZK. Các kho không ghi rõ license cho từng file; chỉ dùng làm fixture local, **không commit vào repo**.

### 2.2. Phát hiện chính

| Phát hiện | Bằng chứng | Hệ quả cho pipeline |
| :--- | :--- | :--- |
| Representation đầu tiên thường là `Axis` | 20/25 file có Body không đứng đầu; KIT đặt Body trong context `Design` (không phải `Model`) | Bonsai mặc định chỉ dựng đường trục 2D: **cả 119 tường KIT mất hình**. Chọn Body theo identifier thì 119/119 dựng được, kể cả khoét lỗ |
| Thiếu Body | S_Office: 40 tường không có Body | Issue chặn `IFC_NO_BODY_GEOMETRY` |
| Không dùng `IfcSanitaryTerminal` | 0/25 file có occurrence `IfcSanitaryTerminal`; thiết bị vệ sinh nằm ở `IfcFlowTerminal`, `IfcFurnishingElement`, `IfcBuildingElementProxy` | Nhận diện theo class + từ khóa tên đa ngôn ngữ, có độ tin cậy |
| Gần như không có báo cháy | 0/12 có `IfcAlarm` hay đầu báo khói; chỉ 3 file có bình/tủ/sprinkler | Editor bắt buộc có bước đặt thiết bị PCCC; QA cảnh báo khi thiếu |
| Thang máy chỉ là phòng | 1/12 có `IfcTransportElement`; nhiều file chỉ có `IfcSpace` tên Elevator/Lift/Aufzug/heis | Suy ra cửa thang máy từ phòng; OrganizationUser xác nhận |
| Không có phòng | 11/25 file không có `IfcSpace` (kể cả tòa 28 tầng) | Không suy được WC/hành lang/bếp; issue và yêu cầu xuất lại có rooms |
| Tên phòng ở `LongName` | Revit: `Name` là số ("49"), `LongName` là "Corridor"; ngôn ngữ Đức, Na Uy, Anh | Đọc cả `Name` và `LongName`, từ điển đa ngôn ngữ |
| Cờ thoát hiểm hiếm | `FireExit` chỉ có ở 2 file (chủ yếu trên cầu thang); `FireRating` ở 4 file | Cửa ra ngoài được suy từ cửa trên tường ngoài tầng trệt + xác nhận |
| Màu không gắn vào hình | Revit IFC4 Reference View: 0 `IfcStyledItem` dù có 33 surface style | Đọc vật liệu qua `IfcRelAssociatesMaterial` |
| Khối nháp quy hoạch | Revit MEP có 12 proxy `Default Mass` | Loại khỏi runtime; ghi issue thông tin |
| Quá nhiều lỗ trên một tường | Bonsai bỏ qua khoét lỗ cho 50 tường của Revit MEP | Worker dùng IfcOpenShell geom trực tiếp; issue cảnh báo nếu vẫn lỗi |
| Hình học nặng không đều | Tường chỉ chiếm vài nghìn tam giác; cửa kính 2 cánh khoảng 3.7k tam giác mỗi cái, thiết bị vệ sinh/đèn/proxy chiếm phần lớn | Thay thế bằng asset thư viện, lọc MEP, chia theo tầng |
| File theo bộ môn | Duplex Plumbing không có tường, chỉ có thiết bị | Cần hỗ trợ nhiều IFC cho một revision (mục 4) |
| Mất hình không chỉ ở ArchiCAD | dental_clinic (Revit 2011): 175–203 đối tượng không có mesh sau khi Bonsai nhập; dựng lại từ Body thành công | Bước "dựng lại Body cho mọi phần tử rỗng" là bắt buộc, không riêng tường |
| Thiếu sàn dưới phòng | dental_clinic: không có sàn dưới 262 `IfcSpace` (tia dò xuống không chạm vật) | Sinh sàn từ mặt đáy `IfcSpace`, giữ đúng biên phòng; issue `IFC_NO_FLOOR_UNDER_SPACE` |
| Vật liệu nhiều lớp | Revit ghi tường là layer set, lớp đầu có thể là khung thép ("Metal - Stud Layer") → tường ngoài bị gán kim loại tối | Bỏ qua lớp ẩn (stud, air, insulation, dämm, membrane) và lấy lớp hoàn thiện ngoài/trong |
| Thứ tự luật tên vật liệu | "Ceiling Tile 600 x 600" khớp nhầm luật gạch lát trước luật trần | Luật trần (ceiling, decke, himling, akustik) phải đứng trước luật tile |
| Class phụ thuộc schema | IFC2X3 không có occurrence `IfcSanitaryTerminal`/`IfcFireSuppressionTerminal`; thiết bị là `IfcFlowTerminal` gắn type `IfcSanitaryTerminalType`/`IfcFireSuppressionTerminalType` (advanced_model: 6 sprinkler là `IfcFlowTerminal`, bản IFC4 cùng tòa là `IfcFireSuppressionTerminal`) | Phân loại phải đọc cả type object qua `IfcRelDefinesByType`, không chỉ class occurrence |
| Báo cháy chỉ có tủ trung tâm | Bộ Duplex có "Fire Alarm Control Panel"; 0/32 file có đầu báo khói hay nút báo cháy | Editor vẫn bắt buộc đặt đầu báo/nút báo; tủ trung tâm chỉ là thiết bị tham chiếu |
| `IfcAlarm`/`IfcSensor` không chắc là PCCC | Tìm trên GitHub theo `IfcAlarm`: `OFF-CLN.ifc` (MIT) có 2 `IfcAlarm` là thiết bị báo động khẩn cấp cá nhân (duress charger); mẫu nhà ga OpenSourceRail chỉ có một khối tượng trưng "life-safety kit", `IfcSensor` là cảm biến ghi đường ray | Không tự coi `IfcAlarm`/`IfcSensor` là báo cháy; cần `PredefinedType` hoặc tên/type khớp từ khóa cháy, nếu không thì đưa vào danh sách cần xác nhận |
| File chỉ kết cấu | ISSUE_021 (Tekla), ISSUE_129: không cửa, không phòng | Issue chặn `IFC_NOT_ARCHITECTURAL` |
| File rất nặng do cửa/cửa sổ | Tòa 28 tầng: cửa 946k tam giác; AdvancedProject: cửa sổ 1.07M | Thay cửa/cửa sổ bằng asset thư viện là bắt buộc trước khi chia tầng |
| Không có vật liệu | Rhino export: 0% phần tử có vật liệu | Dùng màu surface style + mặc định theo class và loại phòng |
| Cây/đồ ngoại cảnh là proxy | FM_ARC_DigitalHub: hàng cây, xe đạp là `IfcBuildingElementProxy` | Thay bằng asset ngoại cảnh hoặc ẩn trong bản Android; không tô vữa mặc định |

### 2.3. Ba mức chất lượng hiển thị đã thử

| Mức | Nội dung | Kết quả quan sát |
| :--- | :--- | :--- |
| 1 — đúng mô tả Docs trước đây | Parse, giảm polygon, gộp vật liệu | Khối màu phẳng (KIT) hoặc xám toàn bộ (Revit RV), nội thất tối |
| 2 — vật liệu procedural + đèn theo phòng | Ánh xạ tên vật liệu, đèn area theo `IfcSpace`, bầu trời | Sạch, đọc được không gian; vân gỗ sai tỉ lệ khi không có UV |
| 3 — PBR texture thật + UV box | UV box theo mét, texture CC0 (Color/Normal/Roughness/AO) | Hành lang trường học có vân gỗ, gạch bóng phản chiếu, trần có kết cấu; gần cảm giác game |

Mức 3 là mục tiêu đề xuất cho capstone. Ánh sáng cuối cùng phải bake trong Unity (mục 5.6), không dùng render Blender làm chuẩn.

Cùng một pipeline đã chạy trên 5 tòa (KIT, trường học Revit 2021, FZK-Haus, dental_clinic, FM_ARC_DigitalHub). Nguyên nhân "trông chưa thật" chia làm hai nhóm:

| Do dữ liệu IFC | Do pipeline/thiết lập hiển thị |
| :--- | :--- |
| Hình học là khối sạch: không len chân tường, khung cửa đơn giản, không chi tiết trần | Ánh xạ tên vật liệu sai thứ tự hoặc lấy nhầm lớp kết cấu (đã sửa, mục 2.2) |
| Phòng trống, gần như không có đồ vật | Texture chọn chưa hợp (ví dụ gạch caro cho hành lang bệnh viện), normal quá mạnh |
| Thiếu sàn/thiếu hình học ở một số file | Ánh sáng chưa bake, bầu trời làm ám màu, chưa có AO/decal/bụi bẩn |

Thử nghiệm "cháy ban đêm, mất điện" trên cùng hành lang FM_ARC_DigitalHub (chỉ đổi ánh sáng: đèn sự cố đỏ, đèn EXIT xanh, ánh lửa, khói thể tích) cho thấy ánh sáng và không khí quyết định phần lớn cảm giác game, tương tự các asset pack môi trường thương mại. Vì vậy Unity build worker cần preset ánh sáng theo kịch bản (ban ngày, mất điện, khói dày) bên cạnh thư viện vật liệu.

## 3. Chấp nhận IFC và hướng dẫn xuất

- Chấp nhận `.ifc` (IFC2X3, IFC4, IFC4X3). `.ifczip` là đề xuất mở rộng. Từ chối định dạng gốc với thông báo kèm link hướng dẫn.
- Không chuyển đổi RVT phía server: cần license Revit hoặc dịch vụ trả phí bên thứ ba (Autodesk Platform Services, ODA) và phải gửi model riêng tư ra ngoài.

| Phần mềm | Thiết lập khuyến nghị khi xuất |
| :--- | :--- |
| Revit | IFC4 Reference View hoặc IFC2x3 Coordination View 2.0; **Export rooms/spaces**; **Export base quantities**; Split walls and columns by level; **Include linked files** khi PCCC/nước ở model MEP; xuất từ view 3D chứa đầy đủ phần tử |
| ArchiCAD | Translator IFC4 hoặc IFC2x3 Coordination View; bật Zones → `IfcSpace`; bật property set chuẩn; giữ Surface/Material |
| Chung | Đơn vị mét hoặc milimét nhất quán; tầng đặt đúng cao độ; phòng có tên; thiết bị PCCC dùng category/loại đúng nếu có |

FE hiển thị checklist này ở màn hình upload; BE trả issue có mã (mục 5.9) để FE dẫn người dùng tới mục cần sửa.

## 4. Nhiều IFC cho một revision (đề xuất, chưa làm)

Model PCCC/nước thường nằm ở file bộ môn riêng. Đề xuất: một `BuildingRevision` nhận **một file kiến trúc bắt buộc** và **0..n file bộ môn** (MEP, plumbing, fire protection). Worker hợp nhất theo tọa độ chung, kiểm tra cùng đơn vị/gốc tọa độ/tầng, và ghi hash từng file vào provenance. **Hiện trạng 15/11/2026: mỗi revision nhận đúng một tệp IFC.** Bộ chuyển đổi nhận một tệp cho mỗi lượt chạy và `building_metadata.sources` luôn có một mục vai trò `architecture`; đề xuất nhiều tệp chưa được chốt và chưa được làm. Mô hình tách theo bộ môn phải gộp khi xuất ("Include linked files"). Thay đổi này ảnh hưởng FR-IFC-01, schema `IfcSource` và UI upload nên cần cập nhật requirements/SQL trong task riêng.

## 5. Pipeline chi tiết

```text
Upload IFC (1..n) -> validate MIME/size/hash -> private S3
  -> [IFC worker, Python/IfcOpenShell]
       parse units/storeys/spaces -> chọn Body -> phân loại phần tử
       -> resolve vật liệu -> lọc runtime -> facts + interactable candidates + QA issues
  -> [Blender worker]
       mesh từ Body -> UV0 box (mét) + UV1 lightmap -> ánh xạ PBR thư viện
       -> thay thế asset theo bbox -> LOD -> chia theo tầng -> GLB + material map
  -> [Unity build worker]
       import -> URP Lit materials -> collider/NavMesh -> bake lightmap/probes
       -> gắn Interactable theo catalogKey -> package theo tầng + manifest
  -> QA tổng hợp -> ReadyForScenario | NeedsFix
```

### 5.1. Parse và chọn hình học (IFC worker)

- Với mỗi `IfcProduct`, chọn representation có `RepresentationIdentifier == "Body"` ở bất kỳ context nào có `ContextType` 3D. Không chọn `Axis`, `FootPrint`, `Box`, `Annotation`.
- Thiếu Body: dùng `Box` làm placeholder để không vỡ preview nhưng ghi issue `IFC_NO_BODY_GEOMETRY` (chặn với tường/sàn/cửa/cầu thang; cảnh báo với đồ nội thất).
- Body nằm ngoài context `Model`: chấp nhận và ghi `IFC_BODY_NONSTANDARD_CONTEXT` mức thông tin.
- Ghi toolchain (IfcOpenShell version), schema, ứng dụng xuất (`IfcApplication`), đơn vị, cao độ tầng và hash nguồn vào provenance.

### 5.2. Phân loại phần tử và ứng viên tương tác

Thứ tự: class IFC → `PredefinedType` → property set → từ khóa tên (`Name`, `ObjectType`, `LongName`, tên type). Mỗi ứng viên có `confidence` và `source`.

| Mục tiêu | Class ưu tiên | Từ khóa tên (không phân biệt hoa thường) |
| :--- | :--- | :--- |
| Phòng WC/tắm | `IfcSpace` | wc, toilet, bath, restroom, sanit, bad, dusch, toalett, vaskerom, badkamer |
| Bếp | `IfcSpace` | kitchen, pantry, küche, teeküche, kjøkken, keuken |
| Hành lang | `IfcSpace` | corridor, hallway, flur, gang, korridor, gang/hal (NL) |
| Cầu thang, thang máy | `IfcStair`, `IfcStairFlight`, `IfcTransportElement`, `IfcSpace` | stair, treppe, trapp, trap; elevator, lift, aufzug, heis |
| Nguồn nước | `IfcSanitaryTerminal`, `IfcFlowTerminal`, `IfcFurnishingElement`, `IfcBuildingElementProxy` | lavatory, sink, basin, bath, tub, shower, waschbecken, badewanne, dusche, vask, servant, dusj |
| Bồn cầu (vật cản, không phải nguồn nước) | như trên | water closet, toilet, wc pan, urinal, klosett, toalett |
| Thiết bị chữa cháy | `IfcFireSuppressionTerminal`, `IfcFlowTerminal`, `IfcBuildingElementProxy` | extinguisher, fire extinguisher cabinet, hose reel, hydrant, sprinkler, feuerlöscher, slukker |
| Báo cháy | `IfcAlarm`, `IfcSensor` (`SMOKESENSOR`, `HEATSENSOR`), `IfcBuildingElementProxy` | fire alarm, manual call point, smoke detector, rauchmelder, brannalarm |
| Tủ điện, van gas | `IfcElectricDistributionBoard`, `IfcBuildingElementProxy`, `IfcValve` | panelboard, distribution board, verteiler; gas valve, gashahn |
| Cửa thoát hiểm | `IfcDoor` + `Pset_DoorCommon.FireExit`, `IsExternal` | exit, notausgang, nødutgang; suy từ cửa trên tường ngoài ở tầng có lối ra |

- `IfcSensor` chỉ là đầu báo cháy khi `PredefinedType` hoặc tên khớp khói/nhiệt; cảm biến hiện diện (occupancy) không tính.
- `confidence ≥ 0.9` (class chuẩn) được dùng tự động; thấp hơn thì hiện trong danh sách "Thiết bị cần xác nhận" ở FE.
- Từ điển từ khóa là dữ liệu cấu hình có version, không hard-code trong code worker.

#### 5.2.1. Cửa: số cánh và kiểu mở (13/11/2026)

Bề rộng không đủ để biết cửa mở thế nào: một mô hình trường học có cửa một cánh rộng 1,5 m, cửa hai cánh không đều, cửa cuốn, cửa trượt tự động và vách xếp 8 m, và 305/310 cửa để trống `OperationType`. Thứ tự quyết định:

1. **IFC worker** ghi kiểu mở lên node GLB của cửa (`extras.fet3dDoorOperation`): `OperationType` của `IfcDoorStyle`/`IfcDoorType`/`IfcDoor` nếu khác `NOTDEFINED`; nếu trống thì đoán theo tên loại cửa (cuốn/overhead/rolling → `ROLLINGUP`; trượt/sliding/skyve → `SLIDING_*`; xếp/folding/operable → `FOLDING_*`; dobbel/double/hai cánh; enkel/single/một cánh). Không đổi schema `building_metadata.json`.
2. **Unity build worker** dựng cửa theo thứ tự: kiểu cuốn/trượt/xếp của IFC quyết định ngay; nếu không, tìm **tay nắm** trong lưới của cửa (các mảnh rời, nhỏ, cao khoảng 0,8–1,25 m). Hai cụm tay nắm cạnh nhau = cửa hai cánh, hai cánh gặp nhau ở giữa hai cụm (kể cả cánh không đều); một cụm = một cánh dù rộng bao nhiêu. Không có tay nắm thì theo kiểu xoay của IFC, cuối cùng mới theo bề rộng: dưới 1,25 m một cánh, tới 2,3 m hai cánh đều, rộng hơn là cửa trượt (một tấm liền thì cuốn lên). GLB chuyển đổi trước ngày này (chưa có `extras`) vẫn được xử lý bằng bước tay nắm và bề rộng.
3. **Runtime**: cửa trượt và cửa cuốn mở bằng cách trượt ngang hoặc đi lên thay vì xoay bản lề; va chạm đi theo cánh. Gói đã đóng trước đó không đổi cho tới khi đóng gói lại.

Cùng đợt: cánh cửa hai cánh được **cắt** tại chỗ hai cánh gặp nhau (trước đây chia nguyên tam giác theo trọng tâm, tấm kính một ô thành hai nửa tam giác); đèn trần ở khu cầu thang chỉ đặt khi có sàn che phía trên giếng thang; runtime ẩn các vật nhỏ (dưới 2,5 m ngang, thấp hơn một tầng) cách người chơi hơn 20 m trên mặt sàn để tòa thấp tầng nhiều nội thất không làm GPU điện thoại quá tải.

**Lấp chỗ IFC vẽ thiếu (chốt 13/11/2026, user: "IFC thiếu thì thêm thanh chắn, khe do IFC vẽ lỗi thì lấp luôn")**: sau khi dựng cửa, Unity build worker dò từng tầng bằng va chạm vật lý (thấy cả các tầng dưới):
- Khe 0,1–1,1 m giữa cánh cửa và bức tường kế bên (đo ở độ cao 0,45–1,55 m) được lấp bằng một khối cùng vật liệu với bức tường đó; rộng hơn 1,1 m coi là lối đi, để nguyên.
- Mép sàn trên khoảng hụt sâu hơn 1 m (giếng thang, giếng trời, sảnh hai tầng, ban công) mà trong 0,45 m ra ngoài mép không có gì chắn ở độ cao 0,25–1,05 m thì dựng lan can 1,05 m (cột, tay vịn, thanh giữa, va chạm cao 1,15 m). Mép sàn trên khoảng trống hoàn toàn (mô hình không có địa hình) chỉ rào ở các tầng trên tầng trệt; tầng trệt là tầng thấp nhất có cửa thoát `door.exit` (worker dời cao độ nên tầng hầm có thể ở 0). Lối xuống bậc thang không bị rào vì bậc đầu chỉ thấp hơn sàn khoảng một bậc.
- Kết quả trên mô hình trường học: 47 khe được lấp, khoảng 277 m lan can.
- Trần treo (vật liệu trần) và đèn trần do game thêm, nằm cao từ 1,8 m trên sàn, được bỏ mặt hướng lên: camera lùi vào khoảng trống phía trên trần thấp (cạnh giếng thang) nhìn xuyên xuống như mặt cắt, không còn thấy mặt trên tấm trần hay ô trắng của đèn; từ dưới nhìn lên không đổi, va chạm giữ nguyên.

### 5.3. Lọc cho runtime

- Loại khỏi geometry runtime: `IfcDuctSegment/Fitting`, `IfcPipeSegment/Fitting`, `IfcCableCarrier*`, `IfcFlowSegment/Fitting`, `IfcAnnotation`, `IfcOpeningElement`, `IfcSpace` (giữ làm dữ liệu vùng), proxy có vật liệu/tên `Default Mass`.
- Giữ dữ liệu metadata của phần tử bị loại để RAG/editor tra cứu; chỉ không đưa vào mesh Android.

### 5.4. Ngân sách hình học và thay thế asset

- Ngưỡng cảnh báo của IFC worker: **150 000 tam giác mỗi tầng**; tầng vượt ngưỡng nhận `IFC_TRIANGLE_BUDGET_EXCEEDED` (cảnh báo, không chặn). Đã đo trên máy nghiệm thu (mục 10.2): trường học có tầng 642 486 tam giác, tổng khoảng 1,4 triệu, vẫn chơi được ở 30 khung hình/giây sau khi game ẩn vật nhỏ ở xa (Unity PR #114) và chọn mức đồ họa theo máy (Unity PR #87). Mục tiêu cũ ≤ 150 draw call chưa từng đo trên điện thoại nên không dùng làm ngưỡng; ngưỡng đề xuất cho tam giác và draw call nằm ở mục 10.2.
- Thay thế theo bounding box, giữ `GlobalId`, vị trí, hướng và kích thước gốc: cửa (theo số cánh/kính), đèn, thiết bị vệ sinh, tủ/kệ hộp (`Kubus-Einrichtung`), bình/tủ chữa cháy. Không thay tường, sàn, trần, cầu thang, lan can.
- Phần tử vượt ngân sách nhưng không có asset thay: decimate có giới hạn sai số hình học và ghi `IFC_TRIANGLE_BUDGET_EXCEEDED`.
- LOD0/LOD1 cho phần tử lặp nhiều; occlusion culling theo phòng.

### 5.5. Vật liệu và UV

Thứ tự lấy vật liệu: `IfcStyledItem` → `IfcRelAssociatesMaterial` (layer/constituent đầu tiên có tên) → mặc định theo class (`IfcSlab` FLOOR → sàn, ROOF → mái, `IfcCovering` CEILING → trần, tường → vữa sơn).

| Khóa thư viện | Từ khóa tên vật liệu (ví dụ thực tế từ spike) | Texture CC0 (ambientCG) | Kích thước lặp |
| :--- | :--- | :--- | :--- |
| `floor.tile` | fliesen, tiles, ceramic, flis | Tiles074 | 1.2 m |
| `floor.wood` | holzdielen, dielen, parkett, wood floor | WoodFloor051 | 2.0 m |
| `floor.carpet` | teppich, carpet | Carpet016 | 1.0 m |
| `ceiling.tile` | deckenraster, ceiling tile, gipskarton (trần) | OfficeCeiling001 | 1.2 m |
| `wall.plaster` | verputz, plaster, gips, gypsum, plasterboard, malt | PaintedPlaster017 | 2.0 m |
| `wall.brick` | ziegel, brick, masonry, tegl | Bricks097 | 1.5 m |
| `wall.tile` | wc trennwand, wall tile, wandfliesen | Tiles010 | 1.0 m |
| `concrete` | beton, concrete, ortbeton, stb | Concrete034 | 2.0 m |
| `wood` | holz, wood, lamellen, eiche, esche, kiefer | Wood092 | 1.0 m |
| `stone` | naturstein, marble, granite, sandstein | Marble012 | 1.5 m |
| `metal.painted` | metall lack, paint finish, steel, stahl | Metal027 | 1.0 m |
| `metal.brushed` | chrome, aluminium | Metal009 | 0.5 m |
| `metal.stainless` | stainless, edelstahl, inox | Metal012 | 0.5 m |
| `floor.epoxy` | epoxy, polished concrete, beschichtung, sàn epoxy, bê tông mài | Concrete048 | 2.0 m |
| `floor.vinyl` | vinyl, linoleum, pvc, kautschuk, sàn nhựa | Plastic011 | 1.0 m |
| `floor.terrazzo` | terrazzo, granito, đá mài | Tiles040 | 1.2 m |
| `floor.rubber` | rubber, gummi, anti-slip, cao su, chống trơn | Rubber004 | 0.6 m |
| `wall.tile.white` | white tile, weiße fliese, gạch ốp trắng (trên sàn thì về `floor.tile`) | Tiles133A | 0.6 m |
| `wall.paint` | paint, farbe, anstrich, maling, sơn | Paint004 | 2.0 m |
| `glass.clear` / `glass.frosted` | glas, glass, klart / frosted, matt | không texture, shader kính | — |

- Bảy khóa `metal.stainless`, `floor.epoxy`, `floor.vinyl`, `floor.terrazzo`, `floor.rubber`, `wall.tile.white`, `wall.paint` thêm ngày 27/10/2026 (ambientCG CC0); IFC worker trong Unity (`Tools/GeometryWorker`) đã nhận diện các tên trên.
- Tên không khớp: dùng màu gốc của surface style nếu có, ghi `IFC_UNMAPPED_MATERIAL` mức thông tin để PlatformAdmin bổ sung từ điển.
- **Nơi giữ texture (chốt 17/10/2026):** file ảnh PBR chỉ nằm trong project Unity dưới dạng thư viện material URP đã tuyển chọn (Git LFS). GLB từ Blender worker chỉ mang `libraryKey`, biến thể và màu nhuộm, không nhúng texture; BE, IFC worker và Blender worker không lưu file ảnh. Unity build worker gán material theo `libraryKey` trước khi bake, nên mọi tòa dùng chung bộ texture mà không tải trùng. Thư viện được đóng thành một **AssetBundle thư viện dùng chung** cài sẵn trong app (StreamingAssets, có version); AssetBundle của từng tòa khai báo phụ thuộc vào bundle này thay vì chứa lại texture. Phần tải riêng cho mỗi tòa chỉ gồm mesh, collider, lightmap/probe đã bake (ASTC) của chính tòa đó. Đổi version thư viện thì tòa build bằng version cũ phải build lại hoặc giữ bundle thư viện cũ; manifest ghi rõ version thư viện đã dùng.
- **Tránh đơn điệu giữa các tòa.** IFC không mang texture (0/25 file có `IfcImageTexture`); spike dùng một bộ 12 texture cho mọi tòa nên các tòa trông giống nhau. Thiết kế đích:
  - Mỗi khóa thư viện có 5–10 **biến thể**; chọn biến thể xác định bằng hash (`buildingId` + tên vật liệu IFC) để mỗi tòa khác nhau nhưng build lại cho kết quả giống hệt.
  - **Nhuộm texture bằng màu surface style gốc** khi IFC có màu (ví dụ "Verputz blau", "Farbe braun") để giữ ý đồ kiến trúc.
  - **Ưu tiên theo loại phòng** từ `IfcSpace`: WC → gạch ốp + sàn chống trơn; văn phòng → thảm; hành lang bệnh viện/trường → vinyl; lab/xưởng → epoxy; sảnh → đá. Nếu làm, worker tự suy ra từ loại phòng mà IFC worker đã nhận diện (`spaces[].category`), không cần ai chọn.
  - **Không có bộ vật liệu (preset) hay bảng màu (scheme) do người dùng chọn (quyết định 04/11/2026).** Thiết kế cũ (BE STYLE-01, 17/10/2026) cho PlatformAdmin soạn preset theo loại công trình và bảng 4 màu trong Thư viện, OrganizationUser chọn theo từng bản IFC. Không worker nào từng áp lựa chọn đó vào gói nên đã bỏ: FE gỡ khỏi giao diện (FE#214), BE gỡ hai loại Thư viện `StylePreset`/`ColorScheme`, API `/api/revisions/{id}/style` và bảng `revision_style_selections` (BE#194).
  - **Hiện trạng:** vật liệu chọn tự động theo tên vật liệu/kiểu bề mặt trong IFC (từ khóa ở bảng trên), không khớp thì theo class (`Tools/GeometryWorker/fet3d_geometry/classify.py`); Unity build worker gán material thư viện và biến thể theo khóa. Chưa nhuộm màu và chưa đổi vật liệu theo loại phòng.
- **Kết quả spike v2 (15/10/2026)** trên phòng khám, trường học, Digital Hub và Duplex: sàn/trần hoàn thiện sinh từ mặt đáy/đỉnh `IfcSpace` theo loại phòng, màu tường chọn theo tòa, len chân tường bỏ qua ô cửa, tấm đèn âm trần nhìn thấy được; mỗi tòa 15–45 giây trong Blender. Bài học:
  - Lớp hoàn thiện phải đặt ở **mặt sàn/trần thật** (dò tia từ tâm phòng), không ở đáy `IfcSpace`: Revit để đáy phòng thấp hơn mặt sàn nên lớp mới bị che.
  - Thư viện phải **tuyển chọn**: 3/4 mẫu vữa CC0 phổ biến là loại bong tróc/lộ gạch, chỉ hợp cảnh cũ nát; terrazzo hạt to và thảm đỏ cam quá nổi cho hành lang.
  - Nhận diện loại công trình bằng regex dễ nhầm ("Student" chứa "dent", "Gruppenbüro" khớp "gruppe"); cần ranh giới từ và trọng số theo số phòng.
  - Ốp gạch WC phải gán **theo mặt tường quay vào phòng WC**, không gán cả tường (spike ốp cả mặt hành lang).
  - Cần thêm biến thể cho bê tông/vữa của kết cấu IFC; hai tòa khác nhau vẫn giống nhau nếu tường kết cấu dùng cùng một texture.
- **Spike v3 (15/10/2026)** sửa các lỗi trên và chốt cách xử lý màu:
  - **IFC gần như không mang màu dùng được.** `IfcSurfaceStyle` chỉ là màu phẳng RGB, không có texture; trong 25 file đầy đủ chỉ KIT và FZK-Haus có màu kiến trúc thật, các file Revit xuất xám/trắng toàn bộ (phòng khám: 12 tường có style nhưng đều xám, không dùng được). Quy tắc đề xuất lúc đó: IFC có màu thật thì nhuộm texture theo màu đó; không có thì dùng bộ màu phối sẵn (scheme). Phần scheme do người dùng chọn đã bỏ ngày 04/11/2026 (xem trên); nếu làm lại, worker tự chọn màu, không cần ai chọn.
  - Scheme gồm 4 màu phối với nhau: tường, tường nhấn (một mặt dài của hành lang), tông gỗ cửa, len chân tường. Tránh màu bão hòa cao; đây là lý do cảnh thương mại nhìn "có gu" hơn màu ngẫu nhiên.
  - Ốp gạch WC và tường nhấn gán **theo từng mặt** (dò tia từ tâm mặt theo pháp tuyến vào phòng), không gán cả tường.
  - Nhận diện loại công trình dùng **so khớp token nguyên từ** thay vì regex substring; phòng khám (`GEN. DENT.`, `TRICARE OFFICE`) và trường học (`Workshop`, `Student Council`) nhận đúng.
  - Bê tông/kết cấu có 3 biến thể chọn theo tòa; ánh sáng ấm hơn (3200–3500K), bầu trời chỉ dùng cho cửa sổ, nội thất do tấm đèn chiếu.
  - Còn thiếu để đạt mức asset pack thương mại: đồ vật (bàn ghế, biển báo, thiết bị), decal bẩn/mòn, và AO/lightmap bake trong Unity. Ba thứ này nằm ở thư viện asset và Unity build worker, không ở bước IFC.
- **UV0**: chiếu box theo trục pháp tuyến trội, đơn vị mét (texture lặp theo kích thước thật). **UV1**: unwrap riêng cho lightmap, không chồng lấn. Spike tạo UV0 cho 789 mesh duy nhất trong 1.8 giây.
- Texture: 1K cho Android mặc định, 2K cho bề mặt lớn gần camera; nén ASTC; atlas theo tầng nếu cần giảm draw call.
- Độ thật kiểu game (tham khảo các cảnh nội thất game-ready): texture chụp thật + normal/roughness, AO bake, **len chân tường và khung cửa từ asset thư viện**, decal bẩn/mài mòn nhẹ theo khu vực (kho, xưởng, nhà xe), và đồ vật nhỏ chỉ lấy từ thư viện. Không có bước artist chỉnh từng Building.

### 5.6. Ánh sáng (Unity build worker)

- Đèn: ưu tiên `IfcLightFixture` (vị trí thật); nếu không có, đặt đèn area theo `IfcSpace` với công suất chuẩn hóa theo diện tích. Spike cho thấy công suất không chuẩn hóa làm cháy sáng ảnh.
- Bake lightmap (URP), light probe theo phòng, reflection probe cho hành lang/kính; ánh sáng mặt trời theo hướng công trình nếu có `TrueNorth`. Light probe bắt buộc để player và NPC (đối tượng động) nhận đúng ánh sáng đã bake.
- Worker chạy Unity Editor 6000.6.6f1 ở chế độ batch trên Azure VM Windows do BE vận hành (BE#110), đầu ra là AssetBundle theo tầng (lightmap đi kèm bundle) và manifest có hash từng bundle.
- Vận hành (cập nhật 17/10/2026): VM chỉ gọi ra ngoài, không mở cổng vào. Agent `Tools/PackageWorker` của repo Unity kéo job theo hợp đồng pull của BE (`docs/unity-package-worker.md`): lease → tải input qua URL ký sẵn (kiểm SHA-256) → bake/build → renew lease mỗi ~100 giây → upload từng file qua URL ký sẵn có checksum → đăng ký output `manifest` + `unity_package` → complete. VM chỉ giữ `X-Worker-Key` (mã hóa DPAPI), không giữ khóa S3 hay database. Trước mỗi job agent `git pull` nhánh `main` của Unity. Scheduled Task chạy khi VM khởi động, nên có thể Stop (deallocate) VM khi rảnh để tiết kiệm; job tạo lúc VM tắt nằm chờ trong database.
- Đầu vào GLB: nếu một `preview_glb` chứa cả tòa nhà, mỗi tầng phải là một node cấp cao tên theo `storeys[].id`/`name`/`ifcGlobalId` để worker tách bundle theo tầng; nếu không, cả tòa nhà thành một scene. `manifest.json` theo validator BE `fet3d.package/1`: `jobId`, `buildTarget`, `protocolVersion`, `manifestSchemaVersion`, `runtimeVersion`, `minRuntimeVersion`, `requiredCapabilities` (capability của các object trong kịch bản), `floors[].id/bundle/lightingBundle/scene`, `files[]` có SHA-256.
- Biến thể "mất điện": tắt đèn thường, bật đèn sự cố và biển EXIT phát sáng; phục vụ kịch bản có sự kiện mất điện.
- Khói/lửa là VFX đọc trạng thái hazard (technology mục 7), không bake. Hậu kỳ URP ở runtime: tonemapping ACES, bloom cho đèn EXIT/lửa, SSAO nhẹ; đo lại trên Android tầm trung.

### 5.7. Artifact và metadata cho Unity/BE/FE

Ví dụ rút gọn `building_metadata.json` trong package (đề xuất, field cuối cùng chốt cùng contract mục 8.1 của technology):

```json
{
  "schemaVersion": "1.0",
  "revisionId": "...",
  "sources": [{"role": "architecture", "sha256": "...", "schema": "IFC4", "app": "Autodesk Revit 2021"}],
  "units": "m",
  "storeys": [{"ifcGlobalId": "...", "name": "Level 1", "elevation": 0.0, "chunk": "storey_0.glb"}],
  "spaces": [{"ifcGlobalId": "...", "name": "49d", "longName": "Corridor", "category": "corridor", "storey": "...", "bbox": [[10.2, -5.1, 0.1], [53.1, -2.0, 3.8]]}],
  "portals": [{"ifcGlobalId": "...", "type": "door", "fireExit": null, "fireRating": "EI30", "spaces": ["...", "..."], "exitInferred": false}],
  "interactables": [
    {"id": "ifc:2X8...", "ifcGlobalId": "2X8...", "catalogKey": "water.sink", "source": "ifc", "ifcClass": "IfcFlowTerminal",
     "confidence": 0.8, "confirmedBy": null, "position": [12.3, 4.5, 0.9], "rotationY": 90, "bbox": [0.48, 0.36, 0.2]}
  ],
  "materials": {"FET3D_FloorTile": {"libraryKey": "floor.tile", "ifcNames": ["Bodenbelag Fliesen 50 x 50"]}},
  "qaIssues": [{"code": "IFC_NO_FIRE_EQUIPMENT", "severity": "warning", "elements": []}]
}
```

- `interactables` từ IFC chỉ là ứng viên; sau khi OrganizationUser xác nhận, chúng thành object `Equipment` trong state `fet3d.editor/1` của `ScenarioVersion` (mục 7), không sửa artifact revision.
- Quyết định thiết bị (`Confirmed`, `Retyped` kèm `catalogKey`, `Rejected`) được BE lưu theo revision với ETag, có thể được gợi ý lại ở revision sau. Đây là nguồn để Unity gắn component theo `catalogKey` và để giải quyết `IFC_EXIT_UNKNOWN` (mục 5.9). Màn xác nhận thiết bị mở được ngay khi geometry đã accept, kể cả khi revision còn `NeedsFix`.
- Unity không nhận raw IFC; mọi định danh dùng `ifcGlobalId` để truy vết giữa editor, runtime, event và kết quả.

### 5.8. Trách nhiệm theo thành phần

| Thành phần | Việc cần làm |
| :--- | :--- |
| IFC worker (Python/IfcOpenShell, `Unity/Tools/GeometryWorker`, chạy pull trên VM worker — mục 5.10) | Mục 5.1–5.3, từ điển từ khóa có version, xuất facts + ứng viên + issue; test bằng fixture local ở mục 2.1 |
| Blender worker | UV0/UV1, ánh xạ thư viện vật liệu, thay asset theo bbox, LOD, chia tầng, GLB; ghi provenance và số tam giác từng chunk |
| Unity build worker | Import GLB, URP Lit, collider/NavMesh, bake ánh sáng, gắn component theo `catalogKey`, đóng package theo tầng |
| BE | Lưu revision/sources/issues, API danh sách thiết bị cần xác nhận, lưu xác nhận của OrganizationUser, validate object `Equipment`/`Hazard` trong state `fet3d.editor/1` của `ScenarioVersion` theo capability `{id,version}` và schema tham số từ catalog (mục 7); không thêm trường `interactions` riêng |
| FE editor | Checklist xuất IFC, màn hình xác nhận thiết bị, đặt vật dụng/thiết bị PCCC bám bề mặt, dòng thời gian sự kiện, cảnh báo thiếu nguồn nước/báo cháy |
| Mobile | Tải package theo tầng, kiểm tra hash, báo dung lượng; không xử lý IFC |
| Unity runtime | `Interactable`, `InteractionDetector`, `ActionBar`, HUD, gửi event; đọc tham số hiệu ứng từ scenario |

### 5.10. Triển khai đợt 1 — IFC → GLB → Unity (19/10/2026)

Phần đã có code và kiểm thử. Phần còn lại của mục 5 vẫn là thiết kế đích.

- **Vị trí và cách chạy.** Worker ở `Unity/Tools/GeometryWorker`, viết bằng Python 3.11 + IfcOpenShell 0.9 (không dùng LLM/RAG).
  - Agent `Fire3DGeometryWorker.ps1` chạy cạnh Unity package worker trên VM `UNITY-WORKER`, dùng chung `X-Worker-Key`.
  - Mỗi lần xử lý một job, theo pull mode của BE:
    1. lease `POST /internal/processing/geometry-jobs/lease`;
    2. tải IFC qua signed URL và kiểm SHA-256;
    3. renew trong lúc chạy bộ chuyển đổi;
    4. xin `upload-urls` rồi PUT kèm header checksum;
    5. gọi `outputs` cho `preview_glb` (`fet3d.editor/1`) và `building_metadata` (`fet3d.building/1`);
    6. gọi `complete`, hoặc `fail` nếu lỗi.
  - Không cấp credential S3 cho worker.
  - Cờ `ProcessingWorker:GeometryPullEnabled` mặc định tắt; khi bật, dispatcher HTTP không gửi job Geometry.
- **Blender chưa dùng ở đợt 1.** Bộ chuyển đổi tự tạo lưới Body, UV0 chiếu hộp theo mét và GLB không nhúng texture. Unity build worker sinh UV lightmap khi thiếu. Thay asset theo bbox và LOD (mục 5.4) để sau.
- **GLB.** Mỗi node gốc là một tầng, id `L1..Ln` theo cao độ (`floors[].id` của metadata trùng với id này).
  - Mọi phần tử nằm dưới đúng node tầng của nó, giữ cao độ tuyệt đối; node phần tử đặt tên bằng IFC GlobalId (`semanticMapping.nodeId`).
  - Tên material là `FET3D_<libraryKey>` (ví dụ `FET3D_wall_plaster`) và được ánh xạ trong `building_metadata.materials`.
  - Phần tử ngoài cây không gian được gán vào tầng ngay bên dưới theo cao độ.
- **Hệ tọa độ chuẩn của mọi hợp đồng** (`coordinateTransform`, metadata, vị trí đặt trong scenario) là hệ của GLB: mét, trục Y hướng lên, hệ tay phải. Đây cũng là hệ mà editor web dùng để đặt vật.
  - `g = (x − ox, z − oz, −(y − oy))` từ tọa độ thế giới IFC (đơn vị mét, trục Z hướng lên). `o` là tâm ngang của công trình; giữ cao độ gốc trừ khi lệch xa 0.
  - Unity đổi sang hệ tay trái bằng cách đảo dấu X, đúng như glTFast làm khi import (`ContractFrame`).
  - Trong placement, `y` là độ cao so với sàn tầng `floorId`.
- **Metadata.**
  - `spaces[].bbox` là tọa độ tuyệt đối.
  - `portals` gồm cửa (`external`, `fireExit`, `fireRating` chỉ khi có số) và cầu thang (`type: "stair"`, từ IfcStair/IfcStairFlight/IfcRamp). Unity dựng `StairVolume` cho các portal cầu thang.
  - `interactables` lấy từ PredefinedType hoặc tên, gồm bình chữa cháy, báo cháy, sprinkler, nguồn nước, thang máy và cửa (`door.exit` khi `Pset_DoorCommon.FireExit/IsExternal`). Vị trí theo hệ của tầng (đáy, tâm), kèm `confidence`.
- **Không tự sửa mô hình.**
  - Không tự sinh sàn, tường hay cửa thoát.
  - Cửa có phòng ở một phía và trống ở phía kia chỉ được đưa làm gợi ý trong `ifcGlobalIds` của `IFC_EXIT_UNKNOWN`. Nó không được ghi `exitInferred`, vì Unity sẽ treo biển exit lên cửa đó.
  - Phòng không có sàn bên dưới chỉ được báo `IFC_NO_FLOOR_UNDER_SPACE`.
- **Kiểm thử.**
  - `pytest` dùng một fixture IFC4 đơn vị mm, 2 tầng, tọa độ biết trước, để kiểm đơn vị, trục, GlobalId, cách chia tầng và schema của BE.
  - `Test/Run-LocalTest.ps1` chạy agent với fake backend theo 3 đường: thành công, ký lại URL hết hạn, và IFC hỏng.
  - Đã chạy bộ chuyển đổi trên 9 file thật: KIT, Revit ARC, dental clinic, FZK-Haus, duplex, kleine Wohnung, BuildingBIMModel, TallBuilding và LargeBuilding. Metadata của 8 file trong số đó đã qua bước kiểm schema của BE.

### 5.9. Mã issue QA đề xuất

| Mã | Mức | Khi nào | Hành động người dùng |
| :--- | :--- | :--- | :--- |
| `IFC_NO_BODY_GEOMETRY` | Chặn (kết cấu) / Cảnh báo (nội thất) | Phần tử thiếu Body | Xuất lại với 3D Body |
| `IFC_BODY_NONSTANDARD_CONTEXT` | Thông tin | Body trong context khác `Model` | Không cần |
| `IFC_NO_SPACES` | Chặn | Không có `IfcSpace` | Bật xuất rooms/zones |
| `IFC_SPACE_UNNAMED` | Cảnh báo | Phòng thiếu `Name`/`LongName` | Đặt tên phòng hoặc phân loại trong editor |
| `IFC_EXIT_UNKNOWN` | Cảnh báo, giữ `NeedsFix` tới khi có cửa thoát | Không xác định được cửa ra ngoài | Xác nhận một `IfcDoor` có sẵn là `door.exit` trong màn xác nhận thiết bị; không cần upload lại IFC |
| `IFC_NO_FIRE_EQUIPMENT` | Cảnh báo | Không có thiết bị báo cháy/chữa cháy | Đặt trong editor |
| `IFC_NO_WATER_SOURCE` | Cảnh báo | Không có nguồn nước | Đặt trong editor nếu kịch bản cần |
| `IFC_LOW_CONFIDENCE_DEVICE` | Cảnh báo | Ứng viên dưới ngưỡng tin cậy | Xác nhận hoặc bỏ |
| `IFC_UNMAPPED_MATERIAL` | Thông tin | Tên vật liệu không có trong từ điển | PlatformAdmin bổ sung từ điển |
| `IFC_EXCESSIVE_VOIDS` | Cảnh báo | Không khoét được lỗ cửa | Kiểm tra cửa/tường đó |
| `IFC_NOT_ARCHITECTURAL` | Chặn | Không có `IfcDoor` và `IfcSpace` (file chỉ kết cấu/MEP) | Tải file kiến trúc hoặc dùng làm file bộ môn phụ (mục 4) |
| `IFC_NO_FLOOR_UNDER_SPACE` | Cảnh báo | Không có sàn dưới phòng; pipeline đã sinh sàn từ đáy `IfcSpace` | Xác nhận hoặc xuất lại kèm sàn/model kết cấu |
| `IFC_TRIANGLE_BUDGET_EXCEEDED` | Cảnh báo | Chunk vượt ngân sách sau thay thế | Xuất lại ở mức chi tiết thấp hơn |
| `IFC_DEFAULT_MASS_PRESENT` | Thông tin | Có khối nháp quy hoạch | Không cần, đã loại |
| `IFC_UNSUPPORTED_FORMAT` | Chặn | Upload không phải IFC | Xuất IFC theo mục 3 |

Quy tắc riêng cho `IFC_EXIT_UNKNOWN` (chốt 16/10/2026, phương án B): worker vẫn accept geometry và báo mức cảnh báo, nhưng revision đứng ở `NeedsFix` cho tới khi OrganizationUser xác nhận ít nhất một cửa thoát qua quyết định thiết bị. Bằng chứng duy nhất là một ứng viên `IfcDoor` đã có `ifcGlobalId` được quyết định Confirmed hoặc Retyped với `catalogKey = door.exit` (capability kind `Equipment`, nên API equipment-decisions không phải nhận kind khác); không tạo cửa mới, không sửa geometry. Khi có ít nhất một `door.exit` như vậy, revision tự chuyển `ReadyForScenario`; nếu sau đó mọi `door.exit` bị Rejected, revision quay lại `NeedsFix`. `exit.final`/`exit.stair` vẫn là object `Goal` do OrganizationUser đặt trong editor của từng `ScenarioVersion`, không đi qua equipment-decisions. Kiểm tra "còn route từ spawn tới Goal thoát" vẫn thuộc validation scenario (mục 9 bước 8), không thuộc bước này.

## 6. Danh mục vật thể tương tác (catalog)

Catalog do PlatformAdmin quản lý trong Organization Library (FR-LIBRARY-01/02). Mỗi mục có `catalogKey`, asset, thao tác, điều kiện, tham số hiệu ứng và event. **Tác dụng an toàn (khăn ướt, trùm chăn, che mũi, khu vệ sinh làm nơi trú) không mặc định là đúng; con số và lời giải thích phải từ nội dung được duyệt** (features mục Runtime library).

### 6.1. Đợt 1 (capstone)

| catalogKey | Nguồn thường gặp | Thao tác | Event cho rubric |
| :--- | :--- | :--- | :--- |
| `alarm.call_point` | Editor (hiếm có trong IFC) | Nhấn báo cháy | `alarm_raised` |
| `alarm.detector` | `IfcSensor` hoặc editor | Tự kích hoạt theo khói | `detector_triggered` |
| `extinguisher.portable` | Proxy/FlowTerminal theo tên hoặc editor | Lấy bình, rút chốt, giữ để phun. Tham số `agent` quyết định hiệu ứng: `Powder` đám bột, `CO2` luồng khí trắng lạnh có hơi sương, `Foam` dòng bọt trắng (runtime 2.1.0); nhãn có "xe đẩy"/MFTZ dùng mẫu bình xe đẩy | `extinguisher_used`, `extinguish_attempt_large_fire` |
| `water.sink` / `water.bath` / `water.shower` | FlowTerminal/Furnishing theo tên hoặc editor | Nhúng khăn/chăn (chạm một lần, chờ đủ vòng) | `item_wetted` |
| `item.towel` | Editor | Nhặt, che mũi khi ướt | `nose_covered_in_smoke` |
| `door.standard` / `door.fire` / `door.exit` | `IfcDoor` | Sờ cửa, mở, đóng | `checked_door_heat`, `closed_door` |
| `transport.elevator` | **Chỉ từ IFC** (`IfcTransportElement`/`IfcSpace` tên thang máy). Thang máy thuộc tòa nhà: game tự đặt cửa thang ở mặt khối thang nhìn ra sàn đi lại, trong mọi bài của tòa nhà; trình soạn không cho thêm/xóa, bản nháp cũ có thang máy đặt tay bị báo `CAPABILITY_BUILDING_ONLY` (04/11/2026) | Gọi thang: cửa mở ra cabin. Còn điện và lửa, khói chưa tới thang thì thang chạy thật: vào cabin, chọn tầng, ra ở tầng đó, không mất máu; dùng thang vẫn bị ghi nhận để rubric trừ điểm. Mất điện hoặc lửa, khói dày đã tới cửa thang (kể cả giữa chuyến) = thang kẹt giữa tầng, khói lùa vào, mất máu, người chơi trở lại trước cửa tầng xuất phát (Unity, 14/11/2026; trước đó bước vào là kẹt ngay) | `used_elevator` (kịch bản chỉ quyết định có chấm hay không qua rubric) |
| `exit.stair` / `exit.final` | `IfcStair`, cửa ra ngoài | Đi vào | `reached_exit`, thời gian thoát |
| `bait.belongings` | Editor | Nhặt đồ (bẫy) | `went_back_for_belongings` |
| `npc.guide` | Editor (spawn NPC) | Gọi, dẫn đường | `npc_guided` |
| `suppression.sprinkler` | `IfcFireSuppressionTerminal`/`IfcFlowTerminal` theo type/tên hoặc editor | Tự động, không tương tác (xem 6.3) | `sprinkler_activated` (debrief/analytics) |

### 6.2. Đợt 2 (mở rộng)

Chốt 28/10/2026 để Unity (runtime 2.1.0), FE và BE dùng một bộ tên. Event trong catalog viết PascalCase; metric cho rubric là dạng snake_case tương ứng. Payload chung `{objectId}` (+ `npcId` cho hai event NPC). Chưa có trong runtime 2.0.2. Runtime 2.1.0 (Unity, 01/11/2026) đã làm `extinguisher.hose_reel`, `gas.valve`, `event.explosion` và hiệu ứng phun theo `agent`. Runtime 2.2.0 (04/11/2026) làm thêm `phone.emergency`, `firstaid.kit`, `npc.injured`, `npc.wheelchair` + `refuge.area`, `blanket.fire`. Runtime 2.3.0 (05/11/2026) làm nốt các mục còn lại: `power.breaker`, `door.fire_wedged`, `door.exit_locked`, `signal.window`, `window.openable`, `assembly.point`, `item.blanket`, `item.clothing`, `ppe.escape_hood`, chèn khe cửa (`door.standard`/`door.fire`/`door.exit` 1.1.0), nguồn nước 1.1.0 nhận mọi đồ vải, và thêm `furniture.bed`. Hiệu ứng (tỷ lệ hít khói khi che mũi, thời gian khô, tỷ lệ nóng khi trùm chăn, lọc của mặt nạ) đều là tham số nội dung, không mặc định. Bổ sung 01/11/2026: `item.clothing` và hành động "Chèn khe cửa" (`door_gap_sealed`), vì đồ vải nào cũng chèn được, không riêng chăn.

| catalogKey | Tên hiển thị | Thao tác | Event cho rubric |
| :--- | :--- | :--- | :--- |
| `extinguisher.hose_reel` | Tủ chữa cháy vách tường (cuộn vòi) | Kéo vòi (cầm lăng, ống vòi nối về tủ), Mở van, giữ Phun nước; nước không hết; đi xa quá `hoseLengthMeters` (mặc định 20 m) thì vòi tuột khỏi tay | `hose_reel_used` |
| `blanket.fire` | Chăn chữa cháy (bếp) | Lấy chăn khỏi túi treo tường, đứng trước đám cháy nhỏ rồi Trùm lên lửa; lửa khoảng 1,5 m² trở xuống thì tắt, lớn hơn thì chăn không dập được và người chơi được nhắc rời đi | `fire_blanket_used` |
| `item.blanket` | Chăn | Nhặt (đặt sẵn hoặc lấy từ giường), nhúng nước, Trùm chăn: chăn ướt vừa che mũi (`smokeIntakeMultiplierWhenCovered`) vừa chắn nóng (`heatMultiplierWhenWrapped`), chăn khô (chưa nhúng hoặc đã khô sau `dryAfterSeconds`) không che chắn gì, máu giảm như không có chăn; đang trùm vẫn nhúng ướt lại được ở bồn rửa hoặc vòi sen ("Nhúng ướt chăn" / "Nhúng lại chăn") (Unity, 14/11/2026; trước đó chăn khô vẫn chắn nóng) | `blanket_covered` (nhúng dùng `item_wetted`, che mũi dùng `nose_covered_in_smoke`) |
| `furniture.bed` | Giường (từ IFC: `IfcFurniture` loại BED hoặc tên có bed/giường; worker tự nhận) | Lấy chăn rồi Lấy ga giường: mỗi lần sinh một đồ vải vào tay với tham số đặt trên giường trong kịch bản; không có event riêng | — |
| `item.clothing` | Quần áo, đồ vải (áo, quần, khăn trải bàn, rèm) | Nhặt, nhúng nước, che mũi; ga giường, khăn trải bàn, rèm (theo nhãn) đủ lớn để Trùm lên người như chăn | dùng chung `item_wetted`, `nose_covered_in_smoke`; đồ vải lớn thêm `blanket_covered` |
| `door.standard` / `door.fire` / `door.exit` (đang đóng) | Chèn khe cửa | Khi bị kẹt trong phòng: nhét bất kỳ đồ vải nào đang cầm (khăn, quần áo, chăn; ướt càng tốt) vào khe dưới cửa: một cuộn vải hiện ở chân cửa, khói lọt qua cửa chỉ còn một phần nhỏ; mở cửa ra thì khe hết được chèn, đồ vải rơi lại xuống sàn cạnh cửa, nhặt lên dùng lại được | `door_gap_sealed` |
| `power.breaker` | Tủ điện | Ngắt cầu dao: cả tòa mất điện như sự kiện `event.power_outage` (đèn sự cố, biển EXIT vẫn sáng) | `power_cut_off` |
| `gas.valve` | Van gas (bình gas, đường ống gas) | Khóa van gas; khóa kịp thì vụ nổ liên kết không xảy ra | `gas_valve_closed` |
| `event.explosion` | Vụ nổ (sự kiện dòng thời gian, Hazard) | Không tương tác: nổ ở `atSeconds` tại vị trí đặt, bán kính `radius`, để lại đám cháy `fireIntensity`; nếu `gasValveId` trỏ tới van gas đã khóa thì không nổ. Người đứng trong bán kính bị thương theo khoảng cách | Không có event riêng; thương tích tính vào `HazardExposure` |
| `door.fire_wedged` | Cửa chống cháy bị chèn mở (gắn vào một `IfcDoor`) | Gỡ vật chèn giữ cửa mở (nêm dưới mép cánh) cho cửa tự đóng; sau đó cửa là `door.fire` bình thường | `wedge_removed` |
| `door.exit_locked` | Cửa thoát bị khóa (gắn vào một `IfcDoor`, ổ khóa treo ở tay nắm) | Thử mở (bẫy, cửa rung và kêu, phải tìm lối khác); NPC cũng không đi qua | `locked_exit_tried` |
| `phone.emergency` | Gọi 114 | Gọi 114 bằng điện thoại di động của người chơi (nút trên HUD, không đặt máy bàn trong tòa): đứng yên áp điện thoại lên tai khoảng 4 giây; `objectId` luôn là `player-phone` | `emergency_called` |
| `signal.window` | Cửa sổ ra hiệu | Ra hiệu cứu hộ: đứng ở cửa sổ vẫy tay khoảng 3 giây (một chạm, vòng tự chạy) | `signaled_for_help` |
| `ppe.escape_hood` | Mặt nạ thoát hiểm | Lấy rồi Đeo: lọc khói theo `smokeIntakeMultiplierWhenWorn` trong `filterSeconds` (không đặt thì cả lượt); HUD hiện viền mặt nạ | `escape_hood_worn` |
| `firstaid.kit` | Hộp sơ cứu | Lấy và cầm theo; bắt buộc phải có mới sơ cứu được người bị thương | `first_aid_used` |
| `npc.injured` | Người bị thương | Nằm trên sàn, không tự đi được. Cầm hộp sơ cứu tới gần rồi Sơ cứu (quỳ 4 giây, đi khỏi là hỏng); xong người đó đứng dậy và tự sơ tán chậm như một NPC bình tĩnh. Payload `{objectId: hộp sơ cứu, npcId}` | `injured_helped` |
| `npc.wheelchair` + `refuge.area` | Người ngồi xe lăn, chỗ chờ cứu hộ | Đẩy xe lăn (người đẩy đi thẳng lưng, hai tay trên tay đẩy, đi chậm hơn) tới chỗ chờ cứu hộ cạnh cầu thang (Goal `refuge.area`, ô sàn xanh có biểu tượng xe lăn, không kết thúc lượt); xe để lại đó chờ lính cứu hỏa. Payload `{objectId: chỗ chờ, npcId}` | `wheelchair_to_refuge` |
| `assembly.point` | Điểm tập kết (Goal ngoài tòa nhà, biển xanh treo trước cột để cột không che chữ, ô `sizeMeters`) | Ra cửa thoát không kết thúc lượt khi kịch bản có điểm tập kết: người chơi đi tiếp ra điểm tập kết (Learn/Guided có cột sáng, vệt ngắn và dòng "Điểm tập kết · N m"); tới nơi thì lượt kết thúc sau 2 giây. Ra ngoài rồi có nút "Kết thúc lượt" (và nút trong tạm dừng) để dừng mà không bị tính bỏ bài. Kịch bản không có điểm tập kết vẫn kết thúc ngay ở cửa | `assembly_point_reached` |
| `window.openable` | Cửa sổ mở được | Mở thông gió: các ô mô phỏng quanh cửa sổ (`ventRadiusMeters`, mặc định 1 m) thoát khói ra ngoài nhanh | `window_opened` |

BE chấm theo `events[].metric` khai trong runtime catalog (BE #183, production 28/10/2026): mỗi metric đếm số lần event đó xảy ra. Runtime 2.1.0 đã đăng ký mà không khai `metric`, nên `hose_reel_used`/`gas_valve_closed` chỉ chấm được từ runtime 2.2.0 (khai đủ).

#### Di chuyển của người chơi (runtime 2.2.0, 04/11/2026)

Capability `player.movement` (objectKind `Spawn`, không phải vật để đặt) khai các event của chính người chơi để rubric chấm được:

| Event | Metric | Khi nào | Payload |
| :--- | :--- | :--- | :--- |
| `Jumped` | `jumped` | Người chơi nhảy (nút Nhảy) | `{}` |
| `ObstacleClimbed` | `obstacle_climbed` | Leo lên bờ/vật cản cao 0,4–1,3 m (cùng nút, đổi thành "Leo lên" khi có bờ trước mặt; bậc cầu thang không tính) | `{heightMeters}` |
| `FellFromHeight` | `fell_from_height` | Tiếp đất sau khi rơi từ 1,8 m trở lên; mất máu theo độ cao, chế độ Hướng dẫn nhắc "đi cầu thang, đừng nhảy xuống" | `{dropMeters}` |

Gợi ý rubric: `fell_from_height` `eq 0` (bắt buộc) cho bài thoát nạn nhiều tầng; `jumped` `lte` một ngưỡng nhỏ nếu muốn phạt chạy nhảy thay vì đi bình tĩnh; `obstacle_climbed` dùng cho bài có vật cản chắn lối. Nhảy hay leo không thay cầu thang: tòa nhà vẫn chỉ thoát qua lối ra.

#### Runtime 2.5.0 (15/11/2026)

Runtime 2.5.0 giữ nguyên giao thức, manifest, danh sách thiết bị và hợp đồng của 2.4.0; gói đã dựng cho 2.0.0 đến 2.4.0 vẫn chơi được. Bản này chỉ đổi hành vi trong ứng dụng: nhân vật người chơi và NPC mới, chọn nhân vật Nam/Nữ, NPC đi theo tự tránh đường, đèn pin điện thoại, thang máy chạy được cho tới khi mất điện hoặc lửa khói tới thang, chấm điểm tập kết sau khi ra cửa, biển chỉ cầu thang và ghim cầu thang trên bản đồ, chỉ chăn ướt mới che chắn, đồ đang cầm ẩn cùng thân người khi camera sát tường. Mobile cần `APP_RUNTIME_VERSION` 2.5.0 và bản Unity export tương ứng; payload đăng ký là `Unity/Tools/RuntimeCatalog/runtime-2.5.0.json`.

Sửa sau khi thử trên điện thoại (15/11/2026, vẫn là 2.5.0, không đổi hợp đồng):

- **Tay khi mở, đóng, sờ cửa**: đổi Nam/Nữ ở thẻ giới thiệu xong thì nhân vật vẫn đưa tay ra tay nắm cửa (trước đó đổi nhân vật một lần là mất động tác tay ở cả hai nhân vật).
- **Bình bột xách tay**: rút chốt xong, đầu vòi rời thân bình và nằm trong tay trái, tay phải xách bình; bột phun ra từ đầu vòi (như loa phun bình CO2 và lăng bình bọt).
- **Đồ vải chèn khe cửa**: mở cửa đã chèn thì đồ vải rơi xuống sàn cạnh cửa, nhặt lại và chèn lại được (trước đó biến mất).
- **Đèn pin điện thoại**: bật đèn thì tay trái cầm điện thoại giơ ngang ngực để soi (đang bò thì không giơ). Cầm đèn chỉ cần một tay: tay không hoặc đang cầm một món (ở tay phải) đều bật được; chỉ khi hai tay đều đang cầm đồ hoặc đang làm việc hai tay thì chưa bật được, có lời nhắc. Đang bật đèn mà làm việc cần hai tay (phun bình, rút chốt, lấy vòi hoặc chăn chữa cháy, nhúng nước, trùm chăn, đeo mặt nạ, chèn khe cửa, lấy chăn ga, sơ cứu, đẩy xe lăn, phủ chăn lên đám cháy) thì game nhắc tắt đèn pin trước. Đang bật đèn thì món mới nhặt thay cho món ở tay phải, không chuyển sang tay trái.
- **Gọi 114**: tay phải cầm điện thoại, nên món đang ở tay phải chuyển sang tay trái; tay trái cũng bận hoặc món cần hai tay thì món đó được đặt xuống sàn (trước đó bình chữa cháy lơ lửng cạnh tay). Đèn pin tự tắt trong lúc gọi.
- **Hai tay hai món**: món nào ở tay nào hiện đúng tay đó, kể cả sau khi đổi tay (trước đó khăn, đồ vải và búa luôn vẽ ở tay phải nên tay trái trông như trống).
- **Nút thao tác ở góc nhìn thứ nhất**: các nút của vật trước mặt luôn nằm trong màn hình, kể cả khi vật ở dưới chân hoặc sát người (trước đó phải ngước lên mới thấy).
- **Đi qua cửa vừa mở**: mở cửa xong nhân vật đứng lệch về phía tay nắm; đẩy cần đi thẳng thì game tự lái nhân vật vào giữa ô cửa (trước đó ở cửa hẹp 0,8 m nhân vật tì vào mép khung và đứng im).
- **Nút của cửa không hiện xuyên tường**: cửa chỉ hiện nút khi không có gì chắn giữa người chơi và cánh cửa.
- **Cửa vẽ hai lần trong một ô cửa** (mô hình IFC chép trùng, hai cánh cách nhau một gang tay và chặn nhau): game giữ một cánh, bỏ cánh trùng.

#### Phá lối thoát, búa thoát hiểm, cửa sổ và bản đồ (runtime 2.4.0, 12/11/2026)

Runtime 2.4.0 thêm cách xử lý khi lối thoát bị khóa hoặc bị kẹt sau kính, và sửa các điểm người chơi thử trên điện thoại thấy chưa hợp lý.

| catalogKey | Tên hiển thị | Thao tác | Event cho rubric |
| :--- | :--- | :--- | :--- |
| `tool.emergency_hammer` | Búa thoát hiểm (treo trên giá gắn tường, thường cạnh cửa thoát) | Lấy búa: giá ở lại trên tường, búa nằm trong tay phải. Đang cầm búa (hoặc bình chữa cháy xách tay) thì có thêm "Đập khóa" ở cửa thoát bị khóa và "Đập kính" ở tấm kính trước mặt | Không có event riêng |
| `door.exit_locked` 1.1.0 | Cửa thoát bị khóa | Ngoài "Thử mở" có thêm "Đạp cửa" (3 lần mới bung) và "Đập khóa" khi cầm búa hoặc bình (2 lần). Khóa rơi, cửa mở và lối thoát đó được tính lại: người chơi đi qua là thoát, mũi tên dẫn đường và NPC dùng được. Payload `{objectId, by: "kick" hoặc "strike"}` | `door_forced` |
| `door.standard` / `door.fire` / `door.exit` 1.2.0 | Cửa đang bị chặn (cửa hố kỹ thuật, cửa kịch bản chặn) | "Đạp cửa": cửa rung và kêu nhưng không bung, người chơi được nhắc tìm lối khác; không phát event | `door_forced` chỉ có ở cửa thoát bị khóa |
| `glass.pane` | Tấm kính của tòa nhà (không đặt trong kịch bản) | Cầm búa hoặc bình, đứng trước tấm kính: "Đập kính". Kính vỡ, khói quanh đó (bán kính 1,2 m) thoát ra ngoài; ở tầng cao người chơi được nhắc không trèo ra. Payload `{height}` | `glass_broken` |
| `furniture.bed` 1.1.0 | Giường | Giường đặt trong kịch bản (không có sẵn trong IFC) hiện đúng là một chiếc giường đơn: khung gỗ, nệm, ga và chăn; lấy chăn thì chăn biến mất khỏi giường, lấy ga thì còn nệm | — |
| `signal.window` / `window.openable` có `anchorId` là một `IfcWindow` | Cửa sổ | Cửa sổ của game thay đúng ô cửa sổ đó của tòa nhà (cùng vị trí, cùng kích thước), kính IFC được cất đi; "Mở cửa sổ" làm cánh kính xoay vào trong phòng. Hướng xoay của vật trong kịch bản cho biết phía nào là trong phòng | như cũ |

Thay đổi trong ứng dụng, không thêm khóa catalog:

- **Chọn nhân vật** (Unity, 14/11/2026): thẻ giới thiệu bài có nút `Nhân vật: Nam | Nữ`. Bấm là đổi thân người chơi ngay tại chỗ; lựa chọn lưu trên máy và dùng cho các lượt sau. Không đổi điểm, không gửi lên máy chủ.
- **Biển chỉ cầu thang** (Unity, 14/11/2026): mốc chỉ đường ở cầu thang là biển tròn có hình bậc thang kèm mũi tên đi lên hoặc đi xuống (trước là mũi tên ghép từ ba thanh vàng, nhìn như chữ Y ngược). Bản đồ có thêm ghim "Cầu thang" cho từng cầu thang bộ.
- **Bản đồ**: góc phải trên có bản đồ nhỏ (vùng 36 m quanh người chơi, hướng bắc ở trên, mũi tên chỉ hướng người chơi đang quay); chạm vào mở bản đồ toàn màn hình theo từng tầng: kéo, chụm hai ngón để phóng to/thu nhỏ, nút +/−, dải chọn tầng, chú giải. Bản đồ vẽ tường, cửa, cầu thang, lối thoát, tên khu vực, vị trí và hướng người chơi, thiết bị (nút báo cháy, bình, tủ vòi, chăn, mặt nạ, hộp sơ cứu, tủ điện, van gas, búa thoát hiểm), giường, người bị thương và người ngồi xe lăn, cửa thoát bị khóa, lối ra và đường thoát đang gợi ý. Chế độ Đánh giá không hiện vùng cháy/khói trên bản đồ.
- **Hiệu ứng khi phá lối**: kính bể thành mảnh văng ra hai phía rồi rơi xuống sàn, kèm một làn bụi kính; cửa bị đạp hoặc bị đập thì cánh rung theo cú đánh, tung bụi và dăm gỗ, đập vào ổ khóa thì tóe tia lửa; khóa vỡ rơi xuống sàn thay vì biến mất. Khi vung búa hoặc đạp cửa, tay còn lại nắm lại.
- **Khóa van gas**: nhân vật tới sát bình, quỳ xuống khi van nằm thấp (bình gas đặt sàn), tay phải nắm vô lăng van và vặn ba lần theo chiều kim đồng hồ; van chỉ tính là đã khóa (và vụ nổ liên kết được ngăn) khi vặn xong, khoảng 2,5 giây.
- **Vòi chữa cháy**: tia nước dày và mạnh hơn, ra đúng miệng lăng và đi theo hướng lăng đang chĩa, kể cả khi ngước lên hay cúi xuống.
- **Biểu tượng nút**: Đạp cửa, Đập khóa và Đập kính có biểu tượng riêng (trước đây hiện ô vuông trống).
- **Trùm chăn và chèn khe cửa**: chăn dài tới bắp chân, động tác trùm là quàng chăn qua đầu rồi khép trước ngực; chèn khe cửa là quỳ sát chân cửa, hai tay ấn cuộn vải dọc hết khe.
- **Mặt đất ngoài trời** nằm ở tầng có nhiều lối thoát nhất (tòa xây trên dốc có tầng thấp hơn cửa ra thì tầng đó là tầng hầm), nên bước ra khỏi cửa thoát là đứng trên sân, không phải mép vực.
- **Lưới đi lại**: ô cầu thang chỉ nằm trên vế thang thật, tường dày không còn ô đi được ở giữa, hai cầu thang khác nhau chồng lên nhau không bị nối thành một. Tòa IFC không có cầu thang liên tục sẽ báo "Chưa thấy lối thoát an toàn" thay vì vẽ một đường đi không có thật.
- **Chế độ Hướng dẫn** chỉ thêm tới các việc trong rubric: rút chêm cửa chống cháy (`wedge_removed`), phá khóa cửa thoát (`door_forced`), sơ cứu (`injured_helped`), đưa xe lăn vào chỗ chờ (`wheelchair_to_refuge`).

Gợi ý rubric: `door_forced` `gte 1` (không bắt buộc) cho bài có cửa thoát bị khóa kèm búa gần đó; `glass_broken` để ghi nhận, không nên bắt buộc vì đập kính ở tầng cao không phải lối thoát.

Mobile cần `APP_RUNTIME_VERSION` 2.4.0 và bản Unity export tương ứng; kịch bản dùng `tool.emergency_hammer` yêu cầu runtime tối thiểu 2.4.0.

### 6.3. Sprinkler (đợt 1)

`suppression.sprinkler` là thiết bị tự động, người chơi không tương tác trực tiếp:

- Nguồn: `IfcFireSuppressionTerminal` loại `SPRINKLER` (IFC4), hoặc `IfcFlowTerminal` có type `IfcFireSuppressionTerminalType` hay tên chứa "sprinkler" (IFC2X3). Trong spike chỉ `Ifc4_Revit_MEP`/`advanced_model` có (6 đầu phun cho cả tòa); KIT ghi `SprinklerProtection = false`. Không có trong IFC thì OrganizationUser đặt trong editor hoặc chọn phủ theo phòng.
- Hành vi: khi nhiệt ở ô hazard của đầu phun vượt ngưỡng, đầu phun kích hoạt; VFX nước phun và giảm tốc độ lan/cường độ lửa trong bán kính phủ. Ngưỡng, bán kính, mức giảm và thời gian kích hoạt là tham số `ScenarioVersion`, không hard-code.
- Kịch bản có thể đặt sprinkler `Active`, `Disabled` hoặc `Faulty` để tạo tình huống. Event: `sprinkler_activated` (không phải hành động của người chơi; chỉ dùng cho debrief/analytics).

## 7. Luật tương tác theo ngữ cảnh

- Nút chỉ hiện khi người chơi **ở trong vùng chạm** (mặc định 1.2 m) và vật đó là **vật gần nhất phía trước**.
- Nút phụ thuộc **vật đang cầm** và **trạng thái**: bồn nước chỉ hiện "Nhúng nước" khi đang cầm đồ vải khô (khăn, quần áo, chăn; "Nhúng lại" khi đã ướt); cửa đang đóng chỉ hiện "Chèn khe cửa" khi đang cầm đồ vải; bình chỉ hiện "Rút chốt" rồi mới "Phun".
- **Đồ vải dùng chung một luật:** khăn, quần áo và chăn đều nhúng nước, che mũi và chèn khe cửa được; chăn còn trùm người được. Không bắt người chơi tìm đúng một món: món nào trong tầm tay cũng dùng được.
- **Cầm vật không có tác dụng** cho tới khi dùng đúng cách (khăn phải ướt và bấm "Che mũi").
- Một ô tay cầm và một ô che mũi; đang cầm vật khác thì nút đổi thành "Đổi lấy…".
- **Ô tương tác cạnh vật (27/10/2026):** hành động với vật trước mặt hiện thành ô nhỏ gọn kiểu PUBG Mobile ngay cạnh vật, tối đa 3 ô xếp dọc, tên vật ở trên. Chạm một lần là làm (mở/đóng cửa, sờ cửa, nhặt, nhấn báo cháy, gọi thang); không còn nút tròn cho hành động với vật.
- **Thao tác cần thời gian** (nhúng nước khoảng 2 giây) cũng chỉ cần chạm một lần: vòng trên ô tự chạy đủ một vòng là xong. Đi xa quá 0.6 m hoặc quay sang vật khác trước khi đủ vòng thì thất bại, hiện "… chưa xong. Hãy đứng yên và làm lại." và phải làm lại từ đầu.
- Hành động của **vật đang cầm** (phun bình, che mũi) ở nút tròn vùng ngón cái phải; phun bình vẫn là giữ nút.
- **Bẫy vẫn hiện ô/nút bình thường** để đánh giá được hành vi.
- Guided Drill làm nổi bật ô/nút nên bấm và có gợi ý; Assessment hiện đủ nút, không làm nổi bật, không gợi ý (technology mục 1.2).

**Ánh xạ với contract editor hiện có:** BE/FE đã có contract `fet3d.editor/1` (BE `contracts/editor/v1`) với sáu loại object `Spawn`, `Hazard`, `Goal`, `Npc`, `BlockedElement`, `Equipment`; `Equipment`/`Hazard` mang capability `{id,version}` lấy từ `GET /api/scenario-interactions/catalog`. **`catalogKey` trong tài liệu này chính là capability id đó**; vật tương tác và sprinkler là object `Equipment`, nguồn lửa là `Hazard`. Không thêm trường `interactions` riêng: luật hành động bên dưới là metadata của capability trong catalog, tham số đặt trên từng object theo schema tham số của capability.

Ví dụ metadata capability (minh họa, field cuối cùng chốt cùng catalog):

```json
{
  "catalogKey": "water.sink",
  "actions": [
    {"id": "wet_item", "requiresHeld": ["item.towel", "item.clothing", "item.blanket"],
     "hold_s": 2.0, "effect": {"setState": "wet"}, "event": "item_wetted"}
  ]
}
```

```json
{
  "catalogKey": "item.towel",
  "params": {"smokeIntakeMultiplierWhenCovered": "<từ nội dung đã duyệt>", "dryAfter_s": "<từ nội dung đã duyệt>"},
  "actions": [{"id": "cover_nose", "requiresState": "wet", "event": "nose_covered_in_smoke"}]
}
```

## 8. HUD trạng thái

- Người chơi: Sức khỏe, Khói đã hít, Nhiệt, Thể lực; ô vật đang cầm (kèm thời gian khô của khăn); mục tiêu và đồng hồ.
- NPC: chỉ biểu tượng trạng thái trên đầu (bình thường, hoảng loạn, bị thương, bất tỉnh, đang đi theo), không có thanh máu.
- NPC đang đi theo không được chặn người chơi: khi người chơi đi về phía họ trong vòng 1,6 m, họ bước sang một bên; ở chỗ hẹp không còn chỗ tránh (toilet, hành lang cụt) họ lùi ra trước người chơi. Không ai đi xuyên qua ai (Unity, 14/11/2026).
- Đèn pin điện thoại: nút trên HUD cạnh nút gọi 114, bật/tắt một chùm sáng từ ngực theo hướng người chơi. Chỉ là trợ giúp nhìn đường khi mất điện, không chấm điểm và không phát event. Chế độ Hướng dẫn nhắc bật đèn khi mất điện (Unity, 14/11/2026).
- Assessment thu gọn HUD và không hiện gợi ý hay mục tiêu ẩn. Các chỉ số này là dữ liệu tập huấn mô phỏng, không phải chỉ số y khoa.

## 9. Quy trình OrganizationUser dựng kịch bản

Bổ sung cho [workflows mục 4](fire-evacuation-training-workflows.md#4-workflow-scenario-và-readiness):

1. Ngay khi geometry đã accept (revision `NeedsFix` chỉ vì thiếu cửa thoát hoặc đã `ReadyForScenario`), xem **Danh sách thiết bị phát hiện được** kèm độ tin cậy; xác nhận, sửa loại hoặc bỏ. Nếu có issue `IFC_EXIT_UNKNOWN`, chọn cửa thoát trong bước này để revision chuyển `ReadyForScenario`.
2. Khi revision đã `ReadyForScenario`, chọn template (ví dụ cháy bếp giờ hành chính, cháy điện ban đêm) hoặc trang trắng.
3. Đặt spawn người chơi, NPC theo loại và số lượng trong budget.
4. Đặt nguồn lửa (loại điện/dầu/chất rắn, tốc độ lan, thời điểm) và khói.
5. Lập **dòng thời gian sự kiện**: đầu báo kích hoạt hoặc bị vô hiệu, mất điện, cầu thang bị khói chặn.
6. Đặt vật dụng rời và tình huống thử thách (bình hết, cửa thoát hiểm khóa, đồ có giá trị).
7. Chọn mục tiêu và rubric; mỗi tiêu chí gắn với event ở mục 6.
8. Validation tự động: còn route thoát, vật tới được, nguồn nước trong vùng đi được, thiết bị không xuyên tường; playtest; `ConfirmForTraining`; gửi Chuyên viên PCCC thẩm định.

Editor chỉ thêm vật lên artifact; không sửa tường, cửa, sàn hay kích thước công trình.

### 9.1. Quy ước đặt thiết bị (26/11/2026)

Ứng dụng huấn luyện vẽ thiết bị đúng theo `placement.position` và `placement.rotation` đã lưu; nó **không tự xoay, không tự áp tường** và không tự chỉnh độ cao. Vì vậy trình soạn trên web phải cho người soạn thấy đúng thứ sẽ hiện trong ứng dụng.

Quy ước của mô hình thiết bị trong ứng dụng (mã dựng prefab của Unity là nguồn gốc):

- Mặt trước của mọi thiết bị là trục **−Z** của chính nó. Toạ độ hợp đồng ở hệ GLB tay phải; Unity lật trục X khi nạp, và sau phép lật mặt trước vẫn là −Z.
- Thiết bị **gắn tường** có mặt lưng nằm đúng trên điểm đặt (z = 0), thân nhô về phía −Z. Điểm đặt phải nằm trên mặt tường và mặt trước quay vào phòng.
- Thiết bị **đặt sàn hoặc mặt bàn** đứng trên điểm đặt. Thiết bị **gắn trần** treo ngay dưới điểm đặt.
- Cửa, cửa sổ, ô kính, thang máy và trạng thái cửa (cửa thoát bị khoá, cửa chống cháy bị chèn) lấy vị trí và hướng từ cấu kiện của mô hình mà đối tượng neo vào.

Ý nghĩa của `y` (cao so với sàn tầng) khác nhau theo loại, nên trình soạn nói rõ cho từng loại:

| Thiết bị | Kiểu lắp | Kích thước (rộng × cao × sâu, m) | `y` phải là |
| :--- | :--- | :--- | :--- |
| Tủ vòi chữa cháy vách tường | Tường | 0,9 × 0,9 × 0,24 | 0; mô hình tự nâng, tâm tủ cách sàn 1,15 m |
| Nút ấn báo cháy | Tường | 0,12 × 0,12 × 0,06 | 0; nút ở 1,4 m, chuông tự lên sát trần |
| Tủ điện có cầu dao | Tường | 0,5 × 0,7 × 0,2 | 0; đáy tủ cách sàn 1,0 m |
| Búa thoát hiểm | Tường | 0,3 × 0,2 × 0,06 | 0; giữa bảng treo ở 1,35 m |
| Chăn chữa cháy | Tường | 0,3 × 0,32 × 0,07 | Chiều cao treo, thường 1,25 m |
| Đầu báo cháy, đầu phun sprinkler | Trần | khoảng 0,1 | Chiều cao trần |
| Bình chữa cháy xách tay, bình gas, túi sơ cứu, khăn, đồ đạc, bồn rửa, giường… | Sàn hoặc mặt bàn | theo từng loại | Mặt đặt: 0 trên sàn, hoặc chiều cao mặt bàn |

Trình soạn (FE PR #269) dùng bảng này để: vẽ thêm một hộp đúng kích thước thật ở đúng độ cao, mặt trước có mũi tên; quay mặt trước ra khỏi tường khi bấm đặt lên tường; nút "Áp vào tường gần nhất" đưa thiết bị về mặt tường và đặt `y` đúng quy ước; cảnh báo khi thiết bị gắn tường cách tường hơn 0,3 m hoặc `y` sai với loại. Unity PR #165 có test khoá hai quy ước trên, để một phía đổi thì test đỏ. Kích thước của các mô hình nhập ngoài (bồn rửa, giường, bình xách tay) là số làm tròn.

Trước ngày này trình soạn vẽ mọi thiết bị bằng một khối vuông đối xứng với hướng 0 độ, nên tủ vòi và chăn chữa cháy đặt trên web hiện ra cắm vuông góc vào tường trong ứng dụng. Thiết bị đã đặt theo cách cũ cần được áp lại vào tường trong trình soạn; hạ tầng đã đạt thẩm định thì phải tạo phiên bản mới.

## 10. Kiểm thử và tiêu chí nghiệm thu

- Fixture: 25 file ở mục 2.1 giữ ở máy/CI riêng (không commit vì license chưa rõ). Mỗi file có kỳ vọng về số tầng, phòng, cửa, ứng viên vệ sinh/PCCC và issue.
- IFC worker: KIT phải dựng đủ 119 tường; Revit MEP phải tìm 6 sprinkler và 11 thiết bị vệ sinh; Revit ARC và S_Office phải phát `IFC_NO_SPACES`; S_Office phát `IFC_NO_BODY_GEOMETRY`.
- Blender worker: 100% mesh runtime có UV0; ≥ 90% vật liệu có tên ánh xạ được trên bộ fixture; số tam giác mỗi chunk ghi vào provenance.
- Unity: chơi bài trên hai công trình nghiệm thu (mục 10.1) bằng thiết bị ở mục 10.2. Số đã đo và số chưa đo ghi ở mục 10.2; phiên 15 phút liên tục (technology mục 1.2) chưa đo.
- Runtime tương tác: các ca ở mục 7 (bồn nước không hiện nút khi tay không; khăn khô không giảm khói; bẫy vẫn hiện nút; Assessment không làm nổi bật).

### 10.1. Hai công trình nghiệm thu

Hai tệp IFC dưới đây là bộ nghiệm thu ban đầu của nhóm. **Từ 18/11/2026 bộ nghiệm thu chỉ còn trường học:** trưởng nhóm loại tòa tháp vì tệp IFC lỗi, không dùng được (bản gốc không có phòng, bản sửa chỉ là phòng suy đoán; xem ghi chú dưới bảng). Cột tòa tháp giữ lại làm tư liệu. Cả hai lấy từ kho tệp thử công khai của ThatOpen (`engine_web-ifc/tests/ifcfiles/public`, xem mục 12). Kho nguồn không ghi giấy phép cho từng tệp; trưởng nhóm quyết định ngày 16/11/2026 không rà thêm vì đây là tệp thử nội bộ, dùng cho học tập, phi thương mại, không phát hành kèm sản phẩm (công trình thật do tổ chức tự tải tệp IFC của mình lên). Tệp IFC vẫn không nằm trong repo nào của nhóm; chúng chỉ ở máy của nhóm (`artifacts/FET3D_Demo/ifc/`, ngoài Git) và trong kho lưu trữ riêng của hệ thống sau khi tải lên.

Các con số bên dưới đọc từ `result.json` và `building_metadata.json` do IFC geometry worker sinh ra, lưu ở `Unity/Builds/SchoolInput` và `Unity/Builds/TowerInput` (thư mục dựng tại máy, không commit).

| | Trường học | Tòa tháp |
| :--- | :--- | :--- |
| Tên trên hệ thống | "Trường học NUS 5 tầng" | Bản thử nghiệm của "Tòa nhà lớn nhiều tầng" |
| Tệp nguồn | `ISSUE_068_ARK_NUS_skolebygg.ifc` | `ISSUE_098_R8_F1_MAB_AR_M3_XX_XXX_MO_7000.ifc` |
| Dung lượng tệp nguồn | 57 304 675 byte | 72 882 778 byte |
| sha256 tệp nguồn | `362f0f5e5ad35557014100a6c4de75ec166f6dbd9197933170dc1423f4af2a76` | `08ab44c7a0e68efe6c1722c54235b405c0d649195254d92f964eaa47438aa62e` |
| Tệp thực sự đưa vào xử lý | Chính tệp nguồn, không sửa | Bản sửa `ISSUE_098_co-phong-tu-sinh.ifc`, 86 502 319 byte, sha256 `f5041513b16114a852d3dbaa90227a0d24a10972bb7f73029c97429a36ca7df7` (xem ghi chú dưới bảng) |
| Phần mềm xuất, schema | Autodesk Revit 2019 (ENG), IFC2X3 | Autodesk Revit 2022 (ENG), IFC2X3 |
| Số tầng | 5 (`Plan 00U` 0,0 m; `Plan 01` 4,0 m; `Plan 02` 8,0 m; `Plan 03` 12,06 m; `Plan 04` 16,03 m) | 28 (hai tầng hầm `B02`, `B01`; mốc `L00 -40`; tầng trệt `L00`; các tầng trên từ `L01`) |
| Phần tử / tam giác | 4 456 / 1 416 633 | 11 246 / 1 588 316 |
| Phòng (`spaces`) | 307 | 1 916 (tự sinh, xem ghi chú) |
| Cửa và lối (`portals`) | 330: 310 cửa, 20 cầu thang; 26 cửa ra ngoài | 1 644: 1 458 cửa, 186 cầu thang; không cửa nào được đánh dấu ra ngoài |
| Thiết bị gợi ý (`interactables`) | 352: 211 cửa thường, 73 cửa chống cháy, 26 cửa thoát, 42 bồn rửa | 1 519: 1 458 cửa thường, 61 thang máy |
| Cảnh báo của bước kiểm tra | Vật liệu chưa có trong từ điển; 3 tầng vượt 150 000 tam giác (tầng `L2` có 642 486); không có thiết bị báo/chữa cháy; thiết bị nhận diện độ tin cậy thấp; phòng không có sàn bên dưới | Vật liệu chưa có trong từ điển; 1 tầng vượt 150 000 tam giác; chưa xác định cửa thoát; không có thiết bị báo/chữa cháy; không có nguồn nước; 7 phòng không có sàn bên dưới |
| sha256 `building.glb` tại máy | `0a81b00595fea999a737b36087259fd81aa84b02f8d78e0f6f7a28cc0bfc2094` (123 879 544 byte) | `8a8b5f1eb41cfae8cd50ad2cf99f9ad707ba9633174edbe14bdd257cdeeb4518` (122 431 464 byte) |
| sha256 `building_metadata.json` tại máy | `f39bba7f676f083435784ca9cdde284f8a33365ffee631465f06152fcc0f4888` | `f879783299d4ee9a4672b6f20e7b241adbbe408b97d53b1271cfcec2043c863f` |
| Gói dựng tại máy để thử trong Unity Editor | `Unity/Builds/SchoolPackage`: 5 gói tầng, bản Windows, runtime 2.4.0, mã lượt dựng `20261113052624`, sha256 `manifest.json` `b814d75adb6e81b6a8d31aa2a48a0afc78fa2cec830291972c72f3dc3a223f89` | `Unity/Builds/TowerPackage`: 28 gói tầng, bản Windows, runtime 2.3.0, mã lượt dựng `20261112071933`, sha256 `manifest.json` `31f00661e32d9ca1a712fe0fac4fc9ed7b68cfa0c7be08623f58d072e75da0f5` |

Ghi chú:

- **Tòa tháp dùng bản sửa, không dùng tệp gốc.** Tệp gốc không có phòng (`IfcSpace`) nên bước kiểm tra báo lỗi `IFC_NO_SPACES`. Bản sửa (tạo 06/11/2026, sửa tiếp 12/11/2026) thêm 1 916 phòng suy ra từ tường, thêm khối thang máy vào các giếng thang (còn 61 sau lần sửa 12/11), thêm sàn cho chiếu nghỉ và sảnh đệm cầu thang, bỏ 2 tấm sàn bãi xe không có hình 3D. Loại phòng là suy đoán từ hình dạng, không biết đâu là bếp hay nhà vệ sinh. Cách sửa ghi ở `artifacts/FET3D_Demo/ifc/thu-nghiem/GHI-CHU.md` (máy của nhóm).
- **Số liệu trường học tại máy là của lượt xử lý 12/11/2026.** Trên production, trường học được xử lý lại ngày 13/11/2026 với cùng tệp nguồn (cùng sha256) bằng bản worker mới hơn, nhận thêm vòi sen: 28 vòi sen và 106 bồn rửa. Số đó lấy từ ghi chú bàn giao của nhóm, chưa đối chiếu lại với production trong lần rà này.
- **Gói trên production khác gói tại máy.** Gói mà học viên tải là bản Android do Unity build worker trên máy ảo dựng. Hai thư mục gói ở bảng trên là bản Windows, không bake ánh sáng, chỉ để thử trong Unity Editor. Mã băm của gói Android đang phát hành trên production chưa được ghi lại trong Docs.
- Trạng thái phát hành: bài trên trường học đã phát hành cho học viên (bản 3, ngày 13/11/2026, theo ghi chú bàn giao). Tòa tháp đã được chơi trên điện thoại bằng bản thử; việc phát hành bài của tòa tháp cho học viên trên production chưa xác nhận trong lần rà này.

**Dựng lại một gói tại máy** (theo `Unity/Tools/GeometryWorker/README.md` và `Unity/README.md`):

1. Chuyển IFC thành mô hình và dữ liệu mô tả, trong `Unity/Tools/GeometryWorker`:
   `.\.venv\Scripts\python.exe run_converter.py convert --ifc <tệp.ifc> --out <thư mục đầu vào>`
   Kết quả: `building.glb`, `preview_metadata.json`, `building_metadata.json`, `result.json`.
2. Tạo một kịch bản thử tối thiểu (điểm xuất phát và cửa thoát):
   `python Test\make_scenario.py <thư mục đầu vào> --spawn-space <tên phòng> --exit-door <GlobalId của cửa>`
3. Dựng gói bằng Unity Editor 6000.6.6f1:
   `Unity.exe -batchmode -projectPath <dự án Unity> -executeMethod Fire3D.Unity.Editor.ContentPipeline.BuildWorker.Run -fet3dInput <thư mục đầu vào> -fet3dOutput <thư mục gói> [-fet3dTarget Android] [-fet3dNoBake]`
   Bản Windows không bake mất khoảng 24 phút với trường học và 27 phút với tòa tháp trên máy của nhóm.

Trên production không chạy tay các bước này: tài khoản tổ chức tải IFC lên ở web, worker trên máy ảo tự xử lý và dựng gói Android khi tạo bản phát hành ([workflows mục 3–5](fire-evacuation-training-workflows.md#3-workflow-building-và-ifc)).

### 10.2. Thiết bị nghiệm thu và số đo trên máy

Sản phẩm chỉ nhắm Android. Thiết bị nghiệm thu là một điện thoại tầm trung:

| Mục | Giá trị |
| :--- | :--- |
| Máy | Xiaomi Redmi Note 10S (mã máy `M2101K7BG`) |
| Chip / đồ họa | MediaTek Helio G95 / Mali-G76 |
| Hệ điều hành | Android 13 |

Số đã đo trên máy này:

| Ngày | Bài | Trước | Sau | Thay đổi |
| :--- | :--- | :--- | :--- | :--- |
| 04/11/2026 | Cháy bếp | Khoảng 2 khung hình/giây ở cửa bếp đang cháy; CPU 75 °C, vỏ máy 53 °C | 30 khung hình/giây ổn định; CPU 47–52 °C, vỏ máy 39–45 °C | Unity PR #87: chọn mức đồ họa theo máy (máy yếu: tỉ lệ vẽ 0,7, khử răng cưa 2x, tắt HDR, giới hạn 30 khung hình/giây) |
| 13/11/2026 | Trường học | Không vào được bài: máy mất thiết bị đồ họa (lỗi Vulkan −4) khoảng 1 giây sau khi dựng xong tòa nhà. Gói có khoảng 1,4 triệu tam giác, vẽ 5 194 trên 5 328 vật, 253 ms mỗi khung | 17–18 khung hình/giây (77 ms mỗi khung), không còn sập trong 10 phút chơi | Unity PR #114: ẩn vật nhỏ (ngang dưới 2,5 m, cao dưới 2,6 m) ở xa hơn 20 m |
| 15/11/2026 | Trường học, runtime 2.5.0 | — | 30 khung hình/giây đều (33 ms mỗi khung; khoảng 4 % số khung mất 50–66 ms); luồng chính dùng khoảng 38 % một nhân CPU | Bản phát hành 15/11/2026 |

Ghi nhận thêm ở lần thử 15/11/2026:

- Máy ấm lên khi chơi lâu. Trưởng nhóm chấp nhận mức này cho máy tầm trung; nhiệt độ lần này chưa đo.
- Lỗi Vulkan −4 lúc vào bài xuất hiện một lần, hai lần vào bài sau đó không lặp lại.

Số đo tòa tháp 28 tầng, ghi trong ghi chú bàn giao Unity đêm 10–11/11/2026 (bản thử runtime 2.3.0, bài "Cháy căn hộ tầng 3…", trước khi phát hành):

| Lúc | Khung hình/giây | Nhiệt độ | Thời gian vào bài |
| :--- | :--- | :--- | :--- |
| Trước khi sửa | 1–2 | CPU 77 °C | — |
| Sau khi chỉ bật 6 hộp phản chiếu gần người chơi (Unity PR #106) | 20–29, có lúc 14–19 | CPU 70–80 °C, vỏ máy 52–57 °C | khoảng 56–65 giây |

Tòa tháp chưa đo lại trên runtime 2.4.0/2.5.0; ngày 13/11/2026 chỉ ghi nhận là chạy bình thường.

#### Ngưỡng nghiệm thu (đề xuất 16/11/2026, trưởng nhóm duyệt 18/11/2026)

Trưởng nhóm duyệt bảng dưới ngày 18/11/2026 và cho đo ngay trên điện thoại; số đo ở "Biên bản phiên đo 15 phút". Cùng ngày, **tòa tháp bị loại khỏi bộ nghiệm thu** vì tệp IFC lỗi (mục 10.1), nên các ngưỡng chỉ dựa trên trường học; số đo cũ của tòa tháp giữ lại làm tư liệu.

| Mục | Ngưỡng | Cơ sở và kết quả 18/11/2026 |
| :--- | :--- | :--- |
| Khung hình/giây | Trung bình ≥ 29 trong cả phiên (game khóa 30); khung chậm hơn 50 ms ≤ 5 % số khung; không có giây nào dưới 20 khung hình/giây, trừ lúc đang tải | Mức 30 lấy theo yêu cầu (`fire_evacuation_requirements.md`, mục Performance). **18/11: đạt** — trung bình 29,1; khung chậm 2,7 % (781/29 151); phút thấp nhất 25,0 (trung bình từng phút, chưa đo từng giây) |
| Nhiệt độ sau 15 phút | Trạng thái nhiệt của máy (`dumpsys thermalservice`) chưa tới mức nặng (SEVERE); khung hình/giây vẫn đạt dòng trên ở phút thứ 15; vỏ máy không quá 57 °C | 57 °C là mức cao nhất đã ghi (tòa tháp 10–11/11). **18/11: đạt** — trạng thái nhiệt 0 suốt 17 phút, CPU tối đa 70 °C, vỏ máy tối đa 52 °C, phút 15 đạt 30,3 khung hình/giây |
| Thời gian vào bài (gói đã tải sẵn, từ lúc bấm bắt đầu tới lúc điều khiển được nhân vật) | Trường học **≤ 25 giây** (lần đo đầu 22 giây, làm tròn lên 5 giây) | **18/11: đo khi chạy thử (B9)** — nhật ký điện thoại: màn chơi mở 17:00:51, bài sẵn sàng 17:01:13 (khoảng 22 giây). Mức tòa tháp ≤ 65 giây bỏ theo tòa tháp |
| Tam giác mỗi gói | Tổng ≤ 1,6 triệu tam giác (đã chơi được với trường học 1,42 triệu và tòa tháp 1,59 triệu); vượt mức này phải đo lại trên máy trước khi phát hành. Cảnh báo 150 000 tam giác mỗi tầng của IFC worker giữ nguyên (cảnh báo, không chặn) | Mục 10.1 và các lần đo 13/11, 15/11 |
| Draw call | Không đặt ngưỡng chặn; ghi số draw call trong mỗi phiên đo để so giữa các bản. Tiêu chí chặn là khung hình/giây | Chưa từng đo trên điện thoại. Trong Unity Editor, trường học vẽ khoảng 2 580–2 893 vật sau Unity PR #114 |
| RAM | App không bị hệ thống đóng trong 15 phút; ngưỡng **1 944 MB PSS** (lần đo đầu 1 620 MB cộng 20 %) | **18/11: đạt** — cao nhất 1 620 MB PSS, app không bị đóng |
| Dung lượng gói bài Android | **≤ 300 MB** mỗi gói bài; gói lớn hơn phải đo lại trên máy trước khi phát hành | Theo trưởng nhóm (18/11/2026): gói bài Android từ khoảng 150 đến 300 MB tùy mô hình; trường học v5 nằm trong khoảng này và chơi đạt các dòng trên. Đây là con số ước lượng từ kho lưu trữ, chưa ghi dung lượng từng gói vào hệ thống (bản phát hành chỉ lưu đường dẫn; `packageSizeBytes` là dung lượng tệp mô tả gói, 3 895 byte) |
| Số người trong tòa nhà (NPC) | Không phải giới hạn của hệ thống: tác giả bài tự đặt số NPC, không có mức trần (quyết định 16/11/2026). Mức đã đo: **5 NPC** trên trường học (bài v5); bài vượt mức đã đo thì không bảo đảm đạt dòng khung hình/giây | **18/11: đạt** với bài trường học v5 (5 NPC). Bản gấp đôi số NPC chưa đo |
| Kết quả gửi lại (cùng một lượt chơi) | Giống hệt, dung sai 0: gửi lại cùng dữ liệu không đổi kết quả, dữ liệu khác bị từ chối | Backend đã làm theo cách này (FR-TRAINING-RECOVERY-01) |
| Mức phơi nhiễm khi chơi lại cùng bài, cùng đường đi | Không đặt ngưỡng (quyết định 18/11/2026); ghi vào giới hạn đã biết | Mô phỏng nguy hiểm xác định theo kịch bản, nhưng đường đi và thời điểm của người chơi khác nhau giữa các lượt nên hai lượt không so được từng số. Đo cần bản APK phát triển và người chơi tự động |

Còn phải đo: dung lượng chính xác từng gói Android (hiện theo ước lượng 150–300 MB), draw call trên điện thoại (cần bản APK phát triển), bản gấp đôi số NPC. Máy Android khác ngoài Redmi Note 10S chưa thử. Phiên 15 phút liên tục đã đo ngày 18/11/2026 (biên bản dưới).

#### Cách đo một phiên 15 phút

Máy nối USB, bật gỡ lỗi USB; trong Git Bash chạy lệnh `adb shell` có đường dẫn thì đặt `MSYS_NO_PATHCONV=1` trước lệnh.

1. Gói bài đã tải sẵn. Xóa số liệu khung hình cũ: `adb shell dumpsys SurfaceFlinger --timestats -clear -enable`.
2. Bấm "Bắt đầu" và bấm giờ tới lúc điều khiển được nhân vật (thời gian vào bài).
3. Chơi liên tục 15 phút. Mỗi phút ghi:
   - RAM: `adb shell dumpsys meminfo com.fet3d.app`, dòng `TOTAL PSS`; lấy mức cao nhất.
   - Nhiệt: `adb shell dumpsys thermalservice`, phần "Current temperatures from HAL" (CPU, vỏ máy) và "Thermal Status".
4. Hết 15 phút: `adb shell dumpsys SurfaceFlinger --timestats -dump`, tìm lớp `SurfaceView[com.fet3d.app/…UnityHostActivity](BLAST)`, dòng `averageFPS` nằm khoảng 20 dòng bên dưới. Khung hình thấp nhất và khung chậm đọc thêm từ dòng `[Fire3D perf]` trong `adb logcat`.
5. Draw call, tam giác đang vẽ: dùng bản APK phát triển và Unity Profiler (mục Rendering) hoặc người chơi tự động AutoPilot (bản phát triển, mở bằng `fet3dAutoplay`), không đo trên bản phát hành.
6. Dung lượng gói: ghi kích thước tệp gói Android của bản phát hành trong kho lưu trữ.
7. Máy nóng hoặc giật: lấy mẫu `simpleperf` trước khi đoán nguyên nhân (cách làm ở ghi chú Unity).

#### Biên bản phiên đo 15 phút

| Ngày | Bản (runtime, mã bản xuất) | Bài | Khung hình/giây thấp nhất / trung bình | Nhiệt CPU / vỏ máy cao nhất | RAM cao nhất (PSS) | Thời gian vào bài | Ghi chú |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 18/11/2026 | Runtime 2.5.0, bản xuất `2.5.0-202611170845`, app 1002900 (APK ký debug, cùng mã nguồn với AAB 1002950), Redmi Note 10S | Trường học v5 "Cháy bếp căng tin trường học — sơ tán từ lớp học tầng 1" (5 NPC), 17 phút liên tục | 25,0 (trung bình phút thấp nhất) / 29,1; khung chậm > 50 ms 2,7 % | 70 °C / 52 °C, trạng thái nhiệt 0 | 1 620 MB | Chưa bấm giờ | Trưởng nhóm chơi; số liệu thô ở ghi chú bàn giao (`perf-1002900-school/samples.csv`). Phút 4–5 và 16 xuống 25–26 khung hình/giây, người chơi thấy giật nhẹ, chấp nhận được |
| | | | | | | | |
| | | | | | | | |

## 11. Giới hạn và quyết định còn mở

- Nhiều IFC cho một revision (mục 4) chưa chốt và chưa làm; hiện mỗi revision một tệp IFC.
- Số đo trên thiết bị nghiệm thu và danh sách mục chưa đo nằm ở mục 10.2 (RAM, thời gian tải, dung lượng gói, số NPC, phiên 15 phút, draw call).
- Thư viện asset thay thế và decal cần người làm 3D tạo một lần; mô hình AI-generate (ví dụ Tripo) phải kiểm license và dọn lưới trước khi dùng.
- Texture CC0 từ ambientCG dùng được cho thương mại; vẫn ghi nguồn trong thư viện. Mô hình trên Sketchfab có license riêng từng mục, không tự đưa vào sản phẩm.
- Tác dụng của khăn ướt, chăn ướt, che mũi, chèn khe cửa và nơi trú tạm do PlatformAdmin duyệt (quyết định 16/11/2026), không có chuyên gia PCCC bên ngoài; game chỉ là mô phỏng tập huấn, không phải hướng dẫn khẩn cấp thực tế.
- Kết quả spike (mục 2) là bằng chứng kỹ thuật cục bộ, không phải bằng chứng worker production, package Android hay hiệu năng thiết bị; số đo trên thiết bị nằm ở mục 10.2.
- Hai tệp IFC nghiệm thu (mục 10.1) chỉ dùng thử nội bộ, không rà giấy phép (quyết định 16/11/2026); không đưa vào repo hay phát hành kèm sản phẩm.
- Không có gió và không có nét mặt hoảng loạn (bỏ ngày 15/11/2026); chỉ chạy trên Android.
- `ERD Logical Physical/` sinh từ schema production nên vẫn còn `revision_style_selections` và hai giá trị `StylePreset`/`ColorScheme` của `organization_library_items.kind` cho tới khi BE#194 lên production; sinh lại theo `ERD Logical Physical/_sinh-lai/README.md` sau đó, không sửa tay.

## 12. Nguồn tham khảo

- IfcOpenShell và Bonsai: https://ifcopenshell.org, https://bonsaibim.org
- Blender Lab MCP server: https://www.blender.org/lab/mcp-server/
- ambientCG (CC0 PBR): https://ambientcg.com
- buildingSMART Sample-Test-Files: https://github.com/buildingSMART/Sample-Test-Files
- ThatOpen web-ifc public test files: https://github.com/ThatOpen/engine_web-ifc/tree/main/tests/ifcfiles/public
- youshengCode IfcSampleFiles: https://github.com/youshengCode/IfcSampleFiles
