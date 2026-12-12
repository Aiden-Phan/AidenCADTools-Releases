<div align="center">

<img src="images/logo.png" width="420" alt="Aiden CAD Tools">

# Aiden CAD Tools

**Bộ công cụ AutoCAD cho kỹ sư xây dựng: cốp pha, giàn giáo, khối lượng và hơn 200 lệnh gõ tắt.**

AutoCAD 2019 – 2026 · Một bộ cài cho mọi phiên bản · Tự cập nhật · Dùng thử 30 ngày

![Phiên bản](https://img.shields.io/github/v/release/Aiden-Phan/AidenCADTools-Releases?label=Phi%C3%AAn%20b%E1%BA%A3n&style=for-the-badge&color=2563eb)
![AutoCAD 2019–2026](https://img.shields.io/badge/AutoCAD-2019%20%E2%80%93%202026-e51937?style=for-the-badge)
![Windows 10/11](https://img.shields.io/badge/Windows-10%20%2F%2011%20(64--bit)-0078d4?style=for-the-badge)
![Lượt tải](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2FAiden-Phan%2FAidenCADTools-Releases%2Fbadges%2Fdownloads.json&style=for-the-badge&cacheSeconds=3600)

<a href="https://github.com/Aiden-Phan/AidenCADTools-Releases/releases/latest/download/AidenCADTool_Setup.exe"><img src="assets/download-setup.svg" height="80" alt="Tải bộ cài (AidenCADTool_Setup.exe)"></a>

</div>

---

## Tổng quan

| | |
|---|---|
| 🧱 **Cốp pha 2D + 3D** | Vách, cột, dầm, sàn, móng: nhập một lần, ra bản vẽ 2D, mô hình 3D, bảng tính và vật tư. |
| 🏗️ **Giàn giáo** | Ringlock, khung H, lưới bất kỳ, sàn thao tác, cầu thang, giằng; cắt mặt cắt từ mặt bằng. |
| 📊 **Khối lượng** | Đo bóc, thống kê theo zone và đợt đổ, xuất Excel/CSV, so sánh hai bảng vật tư. |
| ✍️ **Tiện ích vẽ** | Chữ, dim, hatch, block, layer, viewport, field, in PDF hàng loạt: hơn 100 lệnh. |
| 🌐 **Xem 3D trên web** | Xuất mô hình ra trang web xem được trên điện thoại, ghép mô hình IFC và Dalux. |
| 🔒 **Cập nhật an toàn** | Tự báo bản mới; chỉ cài bản có chữ ký số của tác giả. |

Sau khi cài, AutoCAD có thêm hai tab ribbon: **Aiden FW** (cốp pha, giàn giáo, khối lượng, 3D) và **Aiden GEN** (tiện ích vẽ).

## Cốp pha: nhập một lần, ra đủ hồ sơ

Mỗi loại cấu kiện có một hộp thoại riêng. Nhập kích thước và chọn vật liệu, hình xem trước cập nhật ngay, phép kiểm tra chạy theo **TCVN 4453:1995** và **sổ tay cốp pha Central**. Hạng mục nào không đạt hiện chữ đỏ kèm con số để sửa trước khi vẽ.

![Cốp pha sàn (FWS)](images/fws.png)

| Lệnh | Việc |
|---|---|
| **FWW** · **FWC** | Cốp pha vách và cột (vuông, chữ nhật, tròn thép): sườn, gông, ty, chống xiên |
| **FWB** · **FWBPLAN** | Cốp pha dầm, khung chống dầm, U console |
| **FWS** · **FWPLAN** | Sàn: rải xà gồ chính/phụ, cây chống theo khung Ringlock, mũ cột, lối đi an toàn, tách 3 mặt bằng |
| **FWF** · **FWFT** | Cốp pha móng (chiều cao lớp đổ, ty, chống xiên) và móng tôn |
| **FWAL** | Kiểm tra và bố trí cốp pha nhôm theo module |
| **FWCUT** · **FWDETAIL** | Mặt cắt dọc, chi tiết điển hình kèm chú thích đánh số |
| **FWXLS** · **FWSCHED** | Một file Excel tổng hợp theo mẫu công ty (CFS, CFD, CFC, CFM, Transfer Slab/Beam), bảng vật tư, gộp ván |
| **FWNOTES** · **FWTEM** | Ghi chú biện pháp, trình tự thi công, tem QR cho từng cấu kiện |

<p align="center">
<img src="images/fwb.png" width="49%" alt="Cốp pha dầm (FWB)">
<img src="images/fwc.png" width="45%" alt="Cốp pha cột (FWC)">
</p>

## Giàn giáo

- **Bố trí giàn giáo** Ringlock, khung H theo lưới đều, lưới bất kỳ hoặc theo đường biên.
- **Sàn thao tác** 360/310, cầu thang, giằng chéo bàn cờ, console và chống dầm.
- **Cụm giàn giáo** chép, dời, xoá, nối dài, kiểm tra và cập nhật như một khối.
- **Cắt mặt cắt** trực tiếp từ mặt bằng; dim và ghi chú tự sinh, bật/tắt một chạm.
- **Chống xiên, chống đạp, cáp giằng, ty ren** là block động: kéo dài, rải hàng loạt, có mặt cắt.

## Khối lượng và hồ sơ

- **Đo bóc và thống kê** theo zone, theo đợt đổ (lot); xuất Excel hoặc CSV; tô sáng đối tượng trong bảng.
- **Thống kê theo loại:** nêm, Ringlock, khung H, thép hộp, hoặc tất cả cùng lúc.
- **So sánh bảng vật tư** giữa hai phương án, **QA/QC** bản vẽ, quản lý tờ và chi tiết, xử lý nhiều file DWG.
- **Cắt vật tư** và xếp tấm 2D để giảm hao hụt.

## Tiện ích vẽ (tab Aiden GEN)

| Nhóm | Một vài lệnh tiêu biểu |
|---|---|
| **Chữ** | Căn chữ thẳng hàng, theo đường cong; đổi hoa/thường; Text → MText; tìm và thay; cộng số trong chữ; đánh số tự động; dịch chữ |
| **Sửa đối tượng** | Rải theo mảng, offset nhiều lần, nối polyline, đổi tên block, thay block nhanh, chép block thành block mới, làm phẳng Z, dọn bản vẽ (purge, ByLayer) |
| **Đo đạc** | Lọc nhanh, tổng chiều dài, thống kê polyline, bảng toạ độ, đếm block kèm chú thích, chiều dài giao nhau, tìm khe hở |
| **Dim** | Dim tự động, cắt/dời/cộng dim, sửa chữ dim, tìm dim chồng nhau, tỷ lệ dim |
| **Hatch** | Hatch nhanh, diện tích hatch, gộp và tách hatch |
| **Viewport và in** | In PDF hàng loạt, fit/khoá/mở viewport, chi tiết phóng to (tròn, chữ nhật), Model ↔ Layout, cập nhật khung tên |
| **Field** | Field chiều dài, diện tích, quản lý và bỏ liên kết field |
| **Phím tắt (KS)** | Quản lý lệnh tắt như Kata: gán tên mới, gỡ tên cũ, sửa acad.pgp, xuất/nhập bảng |

Gõ **AIDENCMD** để xem toàn bộ danh sách lệnh, hoặc **AIDENPALETTE** để tìm lệnh theo tên.

## 3D và BIM

- **Mô hình 3D** cốp pha và giàn giáo, xuất **IFC**; cắt, bung, kiểm va chạm, thống kê vật tư 3D.
- **Trình tự đổ** và **chu kỳ tầng (4D)**, kiểm chống lại tầng dưới, bản đồ nhiệt an toàn.
- **Xem 3D trên web (A3DWEB):** xuất ra một trang HTML mở bằng trình duyệt hay điện thoại; ghép thêm mô hình **IFC**, **Dalux BIM** và mặt bằng DWG; lọc theo tầng, theo thông số Revit; đi bộ trong mô hình.

## Tính toán

- **Prokon (PRK):** chuyển tiết diện và nội lực sang Prokon, lấy nội lực qua API ETABS.
- **PLAXIS 2D:** dựng hình, chạy tính và đọc kết quả ngay từ bản vẽ AutoCAD.

## Tải về và cài đặt

Bấm nút tải ở đầu trang, hoặc vào **[bản mới nhất](../../releases/latest)** và tải **`AidenCADTool_Setup.exe`**.

1. **Đóng AutoCAD.**
2. Chạy `AidenCADTool_Setup.exe`. Một bộ cài dùng cho cả AutoCAD 2019–2024 và 2025–2026.
3. Mở lại AutoCAD: có thêm tab **Aiden FW** và **Aiden GEN**.

**Yêu cầu:** Windows 10 hoặc 11, 64-bit; AutoCAD 2019 đến 2026 (bản đầy đủ, không dùng được với AutoCAD LT).

Lần đầu mở bộ cài, Windows SmartScreen có thể hiện "Windows protected your PC": bấm **More info → Run anyway**.

## Bản quyền và dùng thử

Mở lệnh **AIDENLICENSE** (nút **License** trên tab Aiden FW) để bắt đầu **dùng thử 30 ngày**. Muốn dùng tiếp, gửi **Mã máy** trong cửa sổ đó cho tác giả qua Zalo để nhận mã kích hoạt. Bản quyền dùng chung với Aiden Revit Tools.

## Cập nhật an toàn

Tool tự kiểm tra bản mới và hiện thông báo kèm thanh tiến trình tải. Tải xong, chọn **ĐÓNG AUTOCAD VÀ CÀI NGAY** hoặc **CÀI KHI TÔI ĐÓNG**. Mỗi bản phát hành đều **được tác giả ký số** (tệp `.aiden-seal`): tool chỉ cài bản cập nhật có chữ ký hợp lệ và đúng mã băm. Muốn kiểm tra ngay: gõ **AIDENUPDATE** hoặc mở **AIDENABOUT**.

Xem những gì mới trong từng bản tại trang **[Releases](../../releases)**.

## Gặp lỗi?

Gõ **AIDENBAOLOI**, bấm **TẠO GÓI BÁO LỖI**: tool tạo một file zip trên Desktop (không kèm bản vẽ) để gửi qua Zalo.

## Liên hệ

Phan Văn Anh Nhật (Central) · Zalo / điện thoại **0386357797**: góp ý, báo lỗi, đề xuất tính năng, mua bản quyền.

<sub>Kho này chỉ chứa các bản phát hành của Aiden CAD Tools.</sub>
