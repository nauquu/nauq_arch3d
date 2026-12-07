# NAUQ Arch3D

Chuyển đổi bản vẽ mặt bằng 2D CAD (DWG) thành mô hình kiến trúc 3D hoàn chỉnh trong SketchUp.

[![Version](https://img.shields.io/badge/Version-v1.11.0-2563eb?style=flat-square)](https://github.com/nauquu/nauq_arch3d/releases/latest)
[![SketchUp](https://img.shields.io/badge/SketchUp-2017--2026-0f766e?style=flat-square)](https://github.com/nauquu/nauq_arch3d/releases/latest)
[![Trimble](https://img.shields.io/badge/Trimble-Signed-d97706?style=flat-square)](https://github.com/nauquu/nauq_arch3d/releases/latest)
[![Platform](https://img.shields.io/badge/Windows-64--bit-334155?style=flat-square)](https://github.com/nauquu/nauq_arch3d/releases/latest)

[Tải bản mới nhất (.rbz)](https://github.com/nauquu/nauq_arch3d/releases/latest/download/nauq_arch3d_v1.11.0.rbz) · [Lịch sử cập nhật](CHANGELOG.md) · [Báo lỗi & Góp ý](https://github.com/nauquu/nauq_arch3d/issues) · [English](README.en.md)

![Thanh công cụ NAUQ Arch3D](assets/toolbar.png)

---

## Cài đặt nhanh

1. Tải bộ cài đặt mới nhất: **[nauq_arch3d_v1.11.0.rbz](https://github.com/nauquu/nauq_arch3d/releases/latest/download/nauq_arch3d_v1.11.0.rbz)**
2. Mở SketchUp, vào **Extensions > Extension Manager**.
3. Chọn **Install Extension** và trỏ tới tệp `nauq_arch3d_v1.11.0.rbz` vừa tải.

> **Cập nhật nhanh trong SketchUp:** Từ phiên bản `v1.10.0`, bạn chỉ cần cài đặt một lần đầu. Khi có bản mới, bấm vào biểu tượng **Thông tin (i)** trên thanh công cụ để kiểm tra và cập nhật trực tiếp.

---

## Bộ công cụ trên Toolbar

Theo thứ tự từ trái sang phải trên thanh công cụ:

| # | Công cụ | Chức năng chính |
| :---: | :--- | :--- |
| 1 | **Thông tin & Cập nhật** | Xem thông tin phiên bản, nhật ký thay đổi và cập nhật plugin trực tiếp. |
| 2 | **Dựng 3D từ CAD** | Quét layer/block từ bản vẽ DWG và dựng tường 3D, lỗ cửa tự động (hỗ trợ chế độ chỉ dựng tường không tạo cửa). |
| 3 | **Tạo Lanh-tô & Bậu cửa** | Bổ sung nhanh lanh-tô cửa đi và bậu tường cửa sổ khi click vào má tường đứng. |
| 4 | **Thêm Cửa đi / Cửa sổ** | Dựng cửa nhôm kính tham số sắc nét (mở quay, cửa lùa 2 ray, cửa hất, cửa vòm, vách kính) hoặc tạo hàng loạt theo vùng chọn. |
| 5 | **Ẩn Nét Trùng** | Tự động ẩn các nét thừa giao nhau giữa các khối tường, Group hoặc Component. |
| 6 | **Thay đổi kích thước Cửa** | Kéo giãn kích thước cửa, chọn cung Lỗ Ban và tự động đồng bộ lại hốc tường mà không làm méo bản rộng khung. |
| 7 | **Tạo Cầu Thang 3D** | Dựng thang thẳng, chữ L, chữ U (chiếu nghỉ phẳng hoặc chéo 2–3 bậc), tính bậc theo phong thủy và tách bậc dùng chung để đổi vật liệu nhanh. |
| 8 | **Chụp nhanh 3D (2K QHD)** | Cắt khung hình theo tỉ lệ chuẩn và xuất ảnh độ nét 2K thẳng vào Clipboard (Ctrl+V để dán ngay cho workflow AI / trình bày). |
| 9 | **Phản chiếu Gương & Kính** | Tạo hiệu ứng phản chiếu chân thực lên mặt gương hoặc vách kính, hỗ trợ chỉnh độ mờ đục 1–100%. |
| 10 | **Thêm Gờ Đá** | Hút vật liệu đá và đùn gờ đá đua, bậu cửa hoặc mũ tường theo biên dạng mặt phẳng. |
| 11 | **Đi bộ FPS** | Dạo bộ góc nhìn thứ nhất (`W/A/S/D`), tự bám sàn & cầu thang, hỗ trợ chế độ bay và chụp Scene nhanh. |

---

## Video minh họa

<table width="100%">
<tr>
<td colspan="2" align="center" valign="top">
<img src="assets/01_cad_to_3d_build.gif" width="100%" alt="1. Dựng 3D từ bản vẽ CAD">
<br>
<b>1. Dựng 3D tự động từ bản vẽ CAD</b>
</td>
</tr>
<tr>
<td width="50%" align="center" valign="top">
<img src="assets/02_wallfill.gif" width="100%" alt="2. Tạo Lanh-tô &amp; Bậu cửa">
<br>
<b>2. Tạo Lanh-tô &amp; Bậu cửa</b>
</td>
<td width="50%" align="center" valign="top">
<img src="assets/03_opening_door.gif" width="100%" alt="3. Thêm Cửa đi / Cửa sổ">
<br>
<b>3. Thêm Cửa đi / Cửa sổ tự động</b>
</td>
</tr>
<tr>
<td width="50%" align="center" valign="top">
<img src="assets/04_hide_overlap.gif" width="100%" alt="4. Ẩn nét trùng giữa các khối tường">
<br>
<b>4. Ẩn Nét Trùng giữa các khối tường</b>
</td>
<td width="50%" align="center" valign="top">
<img src="assets/05_mirror_reflection.gif" width="100%" alt="5. Phản chiếu Gương &amp; Kính">
<br>
<b>5. Phản chiếu Gương &amp; Kính</b>
</td>
</tr>
<tr>
<td width="50%" align="center" valign="top">
<img src="assets/06_fps_walkthrough.gif" width="100%" alt="6. Đi bộ góc nhìn thứ nhất (FPS)">
<br>
<b>6. Đi bộ góc nhìn thứ nhất (FPS)</b>
</td>
<td width="50%" align="center" valign="top">
<img src="assets/07_stone_ledge.gif" width="100%" alt="7. Thêm Gờ Đá tự động">
<br>
<b>7. Thêm Gờ Đá tự động</b>
</td>
</tr>
<tr>
<td width="50%" align="center" valign="top">
<img src="assets/08_resize_tool.gif" width="100%" alt="8. Co giãn Cửa không méo khung">
<br>
<b>8. Co giãn Cửa không méo khung</b>
</td>
<td width="50%" align="center" valign="top">
<img src="assets/09_stair_builder.gif" width="100%" alt="9. Tạo Cầu Thang 3D">
<br>
<b>9. Tạo Cầu Thang 3D</b>
</td>
</tr>
</table>

---

## Yêu cầu hệ thống & Hỗ trợ

- **Hệ điều hành:** Windows 10 / Windows 11 (64-bit)
- **Phiên bản SketchUp:** SketchUp 2017 – 2026
- **Góp ý & Báo lỗi:** Gửi trực tiếp tại [GitHub Issues](https://github.com/nauquu/nauq_arch3d/issues)
