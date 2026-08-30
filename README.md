# 🚀 GPM Automate - Facebook Fanpage Multi-Post & Reel Automation

Bộ kịch bản và tài liệu chuẩn tự động hóa đăng bài Fanpage Facebook (hỗ trợ cả **Bài viết kèm Ảnh** và **Video Reels**), tự động bình luận link bài báo điều hướng và phân phối dữ liệu đa Profile từ file Excel trên nền tảng **GPM Automate (GPMLogin)**.

---

## ✨ Tính Năng Nổi Bật

- 🎯 **2 trong 1 (Ảnh & Reels):** Người dùng tự chọn chế độ đăng Ảnh hoặc video Reel ngay trên giao diện Runtime (`$post_type`).
- 📊 **Tương Thích Excel Linh Hoạt:** Cho phép chọn bất kỳ file Excel nào khi chạy tool (`$inputExcelFileLocation`), tự động đọc Caption, Link bài báo, Đường dẫn ảnh và Video Reel.
- 👥 **Đa Profile Tự Động:** Hỗ trợ chạy hàng loạt Profile song song (`Each profile reads one row`), mỗi Profile tự động lấy đúng 1 bài tương ứng (`$inputExcelCurrentRow`).
- 💬 **Tự Động Bình Luận Điều Hướng:** Tự động mở bài viết/Reel vừa đăng và bình luận `READ MORE: [Link bài báo]` để kéo traffic về website.
- 🛡️ **Chống Checkpoint & Lỗi Giao Diện:** Áp dụng bộ XPath chống trượt, upload file ngầm không bật popup Windows `Open`, và thiết lập Delay ngẫu nhiên tự nhiên như người dùng thật.
- 🔒 **Đóng Gói Thương Mại (.gpmlaunch):** Dễ dàng build mã hóa toàn bộ mã nguồn để phân phối cho người khác sử dụng mà không sợ lộ logic.

---

## 📁 Cấu Trúc File Excel Chuẩn (xlsxwriter / CSV)

| Cột | Tên Cột | Mô tả |
|:---:|---|---|
| **A (1)** | STT / Tên Profile | Số thứ tự hoặc tên Profile GPMLogin chỉ định |
| **E (5)** | Nguồn | Đường link Fanpage Facebook cần đăng |
| **K (11)** | Caption mới | Toàn bộ nội dung bài viết cần đăng |
| **L (12)** | Link bài báo | Đường dẫn website để dán vào bình luận |
| **M (13)** | Đường dẫn ảnh | Đường dẫn tuyệt đối file ảnh trên máy (`.jpg`, `.png`) |
| **N (14)** | Đường dẫn reel | Đường dẫn tuyệt đối file video trên máy (`.mp4`) |
| **O (15)** | Status | Trạng thái bài viết (`HOAN_THANH` / `DA_DANG`) |

> 💡 **Lưu ý:** Khi xuất file `.xlsx` từ Python/Pandas, sử dụng `engine='xlsxwriter'` hoặc xuất `.csv` với `encoding='utf-8-sig'` để GPM Runtime đọc dữ liệu mượt mà 100%.

---

## 🛠️ Hướng Dẫn Cài Đặt & Sử Dụng

### 1. Mở Kịch Bản Trong GPM Automate
1. Khởi động **GPM Automate Editor**.
2. Mở kịch bản `Tool đăng bài page` (hoặc import file script).

### 2. Khởi Chạy (Runtime)
1. Bấm nút **`▶ Run`** màu xanh trên thanh công cụ.
2. Tại màn hình **2. Configure**:
   - Chọn file Excel dữ liệu qua nút `Browse...`.
   - Chọn chế độ: **`Ảnh`** hoặc **`Reel`**.
   - Chọn Map mode: `Each profile reads one row` (khi chạy nhiều nick) hoặc `Each profile reads all rows`.
3. Tại màn hình **3. Profile**: Tích chọn các Profile Facebook muốn chạy.
4. Bấm **`Run`** để bắt đầu quy trình tự động!

### 3. Đóng Gói Thành Phẩm (.gpmlaunch)
- Vào menu **`Build` ➔ `Build to .gpmlaunch`** để xuất file mã hóa phân phối cho khách hàng.

---

## 📖 Tài Liệu Chi Tiết

Xem tài liệu hướng dẫn kỹ thuật và từ điển tất cả các Action tại:  
👉 **[SKILL.md](./SKILL.md)**

---

## 📄 License
Phát triển cho hệ sinh thái tự động hóa GPM Automate / GPMLogin.
