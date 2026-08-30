# 🚀 GPM Automate - Facebook Multi-Post & Reel Automation Framework

> **Quy chuẩn tự động hóa đăng bài Facebook (Ảnh & Video Reels) và Từ điển Action toàn diện trên nền tảng GPM Automate (GPMLogin).**

[![Docs](https://img.shields.io/badge/Official_Docs-GPM_Automate-blue.svg)](https://docs.gpmautomate.com/)
[![Platform](https://img.shields.io/badge/Platform-Browser_%7C_Android-green.svg)]()
[![Format](https://img.shields.io/badge/Package-.gpmlaunch-orange.svg)]()

---

## 📖 Giới Thiệu

Repository này cung cấp bộ kịch bản tự động hóa, quy chuẩn cấu trúc dữ liệu và tài liệu hướng dẫn chuyên sâu cho nền tảng **GPM Automate**.

Kịch bản cho phép bạn tự động hóa hoàn toàn quy trình đăng bài lên **Fanpage Facebook**:
- 🖼️ **Đăng bài kèm Ảnh** chuẩn tỷ lệ và bố cục.
- 🎬 **Đăng Video Reels** tự động chờ nén video và điều hướng.
- 💬 **Tự động bình luận điều hướng link bài báo (`READ MORE: [Link]`)** ngay dưới bài viết hoặc video Reel để kéo traffic về website.
- 👥 **Phân phối dữ liệu đa Profile song song (`Each profile reads one row`)** từ file Excel.

---

## ✨ Tính Năng Nổi Bật

- 🔀 **Hệ Thống Phân Nhánh Dual-Mode (2 trong 1):** Người dùng tùy chọn chế độ `Ảnh` hoặc `Reel` ngay trên giao diện Runtime (`$post_type`).
- 📊 **Tương Thích Excel Tuyệt Đối:** Hướng dẫn định dạng file Excel bằng `xlsxwriter` hoặc CSV (`utf-8-sig`) giúp GPM Runtime đọc 100% không bao giờ lỗi path hay format.
- 🎯 **Bộ XPath Chống Trượt (Robust Selectors):** Định vị chuẩn xác nút Đăng, Icon bình luận 💬, Banner thông báo xuất bản Reel và ô gõ nội dung.
- 🛡️ **Vượt Cửa Sổ Windows `Open` File Dialog:** Kỹ thuật nạp trực tiếp qua DOM input giúp script chạy mượt mà trên VPS/máy ảo mà không lo bị kẹt cửa sổ hệ thống.
- 🔒 **Đóng Gói Thương Mại (.gpmlaunch):** Hướng dẫn build file mã hóa nhị phân để phân phối cho khách hàng hoặc nhân viên sử dụng mà không lộ mã nguồn.

---

## 📁 Cấu Trúc Bảng Dữ Liệu Excel Chuẩn

GPM Automate sử dụng chuẩn **1-Indexed** (Cột A = 1, Dòng 1 = Tiêu đề).

| Cột | Tên Cột | Mô tả chi tiết |
|:---:|---|---|
| **A (1)** | STT / Profile | Số thứ tự dòng hoặc tên Profile GPMLogin |
| **E (5)** | Nguồn | Link Fanpage Facebook cần đăng bài |
| **K (11)** | Caption mới | Toàn bộ văn bản nội dung bài viết cần đăng |
| **L (12)** | Link bài báo | Đường dẫn website để dán vào bình luận |
| **M (13)** | Đường dẫn ảnh | Đường dẫn tuyệt đối file ảnh trên máy (`.jpg`, `.png`) |
| **N (14)** | Đường dẫn reel | Đường dẫn tuyệt đối file video trên máy (`.mp4`) |
| **O (15)** | Status | Trạng thái bài viết (`HOAN_THANH` / `DA_DANG`) |

```python
# Mẹo xuất Excel chuẩn bằng Pandas trong Python
df.to_excel(r"C:\du_lieu\hoan_thanh.xlsx", index=False, engine="xlsxwriter")
```

---

## 🛠️ Hướng Dẫn Sử Dụng Nhanh

### 1. Khởi chạy với GPM Automate Runtime
1. Khởi động **GPM Automate Runtime** (hoặc bấm `▶ Run` trong Editor).
2. Tại màn hình **2. Configure**:
   - **Use input Excel:** Bấm `Browse...` chọn file Excel dữ liệu của bạn.
   - **Chế độ đăng bài:** Chọn **`Ảnh`** hoặc **`Reel`**.
   - **Map mode:** Chọn `🔘 Each profile reads one row` (để mỗi profile tự động đăng 1 dòng bài tương ứng).
3. Tại màn hình **3. Profile:** Tích chọn các Profile Facebook bạn muốn chạy.
4. Bấm **`Run`** để khởi chạy tự động!

### 2. Đóng gói phân phối (.gpmlaunch)
1. Trong **GPM Automate Editor**, chọn menu **`Build` ➔ `Build to .gpmlaunch`**.
2. Chia sẻ file `.gpmlaunch` cho người dùng khác chạy trên Runtime an toàn tuyệt đối.

---

## 📚 Tài Liệu & Từ Điển Action Chi Tiết

Toàn bộ từ điển chi tiết từng Action (Browser & Phone Android), hệ thống biến hệ thống (`$profile`, `$inputExcel`, `$loopIndex`), cùng bảng khắc phục lỗi thực chiến đều có trong file:

👉 **[Xem chi tiết tại SKILL.md](./SKILL.md)**

---

## 🔗 Tham Khảo
- Tài liệu chính thức: [docs.gpmautomate.com](https://docs.gpmautomate.com/)
- Trang chủ GPM Login: [gpmlogin.com](https://gpmlogin.com/)
