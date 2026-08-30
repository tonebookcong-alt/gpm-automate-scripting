---
name: gpm-automate-scripting
description: >-
  Cẩm nang và quy chuẩn toàn diện để xây dựng kịch bản tự động hóa (script) trên GPM Automate (GPM Login).
  Bao gồm: từ điển chi tiết tất cả các Action trong GPM, xử lý dữ liệu Excel/CSV tương thích, biến động giao diện (Runtime Variables),
  đăng bài Fanpage Facebook (Ảnh & Video Reel), tự động comment link điều hướng, xử lý phân nhánh If/Else, các XPath chống trượt và đóng gói mã hóa (.gpmlaunch).
---

# Cẩm Nang Xây Dựng Kịch Bản GPM Automate Chuyên Nghiệp

Tài liệu này tổng hợp toàn bộ quy chuẩn, kinh nghiệm thực chiến, từ điển chi tiết từng Action, cấu trúc logic và các kỹ thuật xử lý lỗi quan trọng nhất khi thiết kế kịch bản tự động hóa trên **GPM Automate (GPMLogin Automation Editor & Runtime)**.

---

## 1. Từ Điển Chi Tiết Toàn Bộ Action Trong GPM Automate

### 🧱 Nhóm 1: `Block` (Điều Khiển Luồng & Khối Lệnh)

| Tên Action | Chức năng chi tiết | Các thông số quan trọng (Property) | Mẹo thực chiến |
|---|---|---|---|
| **`Normal block`** | Khối phân vùng kịch bản: `Before browser opened` (chạy trước khi mở trình duyệt), `Main logic` (chạy khi trình duyệt đang mở), `After browser closed` (chạy sau khi tắt trình duyệt). | Không có thông số đặc biệt. | Luôn đặt các lệnh đọc Excel hoặc khởi tạo biến vào `Before browser opened` để tiết kiệm tài nguyên. |
| **`For`** | Vòng lặp đếm số lần chạy từ `Start` đến `End - 1`. | - `Start`: Giá trị bắt đầu.<br>- `End`: Giá trị kết thúc.<br>- `Increase by`: Bước nhảy (thường là 1). | **Không viết phép tính** như `+ 1` vào ô `End` vì GPM sẽ lỗi thành 0. Muốn chạy từ dòng 2 đến 5 thì điền `Start: 2, End: 6`. |
| **`While`** | Vòng lặp lặp đi lặp lại chừng nào điều kiện logic còn đúng. | - `Condition`: Biểu thức logic (ví dụ: `$status != 'SUCCESS'`). | Thích hợp cho các tác vụ chờ tải trang hoặc thử lại cho đến khi thành công. |
| **`If`** | Rẽ nhánh điều kiện. Chỉ thực hiện các lệnh bên trong nếu điều kiện đúng. | - `Condition`: Biểu thức so sánh (ví dụ: `$post_type == 'Ảnh'`). | Có thể so sánh chuỗi bằng `==` hoặc so sánh số bằng `>`, `<`, `!=`. |
| **`Else if`** | Nhánh điều kiện phụ khi khối `If` ở trên sai. | - `Condition`: Biểu thức điều kiện phụ. | Dùng khi có từ 3 lựa chọn trở lên (ví dụ: Ảnh, Reel, Story). |
| **`Else`** | Nhánh mặc định cuối cùng khi tất cả các điều kiện `If`/`Else if` đều sai. | Không cần điền điều kiện. | Dùng làm nhánh dự phòng hoặc lựa chọn thứ 2 (ví dụ: Nếu không phải Ảnh thì mặc định là Reel). |

---

### 📦 Nhóm 2: `Variables` (Biến & Nhập Liệu Người Dùng)

| Tên Action | Chức năng chi tiết | Các thông số quan trọng (Property) | Mẹo thực chiến |
|---|---|---|---|
| **`Set variable`** | Gán giá trị cho một biến hoặc tạo ô nhập liệu ngoài giao diện Runtime. | - `Variable Value`: Giá trị mặc định.<br>- `Allow user input from the interface`: Tích chọn để hiện ra ngoài Runtime.<br>- `Input type`: `Text`, `File`, `ComboBox` (Menu chọn).<br>- `ComboBox list`: Danh sách lựa chọn cách nhau bởi dấu phẩy (ví dụ: `Ảnh, Reel`).<br>- `Output Variable Name`: Tên biến.<br>- `Note`: Nhãn hiển thị cho người dùng ngoài giao diện. | Đây là cách tốt nhất để biến script thành công cụ thương mại có menu chọn thân thiện cho khách hàng. |

---

### 📁 Nhóm 3: `File & Folder` (Xử Lý Excel & Tệp Tin)

| Tên Action | Chức năng chi tiết | Các thông số quan trọng (Property) | Mẹo thực chiến |
|---|---|---|---|
| **`Read excel file`** | Đọc dữ liệu từ file `.xlsx` hoặc `.csv` vào biến. | - `File Path`: Đường dẫn file (dùng `$inputExcelFileLocation`).<br>- `Sheet index`: Số thứ tự sheet (bắt đầu từ `0`).<br>- `Column Name or Index`: Số thứ tự cột (1-indexed: 11 = Caption, 13 = Ảnh, 14 = Reel).<br>- `Row Index`: Dòng cần đọc (`$inputExcelCurrentRow` hoặc `$loopIndex`).<br>- `Output Variable Name`: Tên biến lưu kết quả (`caption`, `image_path`). | **Luôn dùng số thứ tự cột** thay vì tên tiếng Việt để tránh lỗi font hoặc ký tự đặc biệt. |
| **`Write excel file`** | Ghi kết quả hoặc cập nhật trạng thái (`DA_DANG`) vào file Excel. | - `File Path`: Đường dẫn file.<br>- `Row / Column`: Tọa độ ô cần ghi.<br>- `Value`: Nội dung cần ghi. | Dùng để đánh dấu những bài đã đăng xong, tránh đăng trùng lần sau. |

---

### 🌐 Nhóm 4: `Browser - Navigation` (Điều Hướng Trình Duyệt)

| Tên Action | Chức năng chi tiết | Các thông số quan trọng (Property) | Mẹo thực chiến |
|---|---|---|---|
| **`Go to URL`** | Mở một địa chỉ website bất kỳ trên trình duyệt. | - `URL`: Địa chỉ web (có thể dùng biến như `$page_url`).<br>- `Delay after completion`: Thời gian chờ web load (thường `4000,6000` ms). | Luôn đặt Delay từ 4-6 giây sau khi mở URL để trang web kịp nạp JavaScript. |
| **`Refresh page`** | Tải lại trang web hiện tại (tương đương phím F5). | `Delay after completion`. | Dùng khi mạng chập chờn hoặc trang bị kẹt cần load lại. |
| **`Close tab` / `Close browser`** | Đóng tab hiện tại hoặc tắt hẳn trình duyệt. | Không bắt buộc cấu hình. | GPM sẽ **tự động đóng trình duyệt** khi hết kịch bản, không nhất thiết phải thêm lệnh này ở cuối. |

---

### 🖱️ Nhóm 5: `Browser - Mouse` (Thao Tác Chuột)

| Tên Action | Chức năng chi tiết | Các thông số quan trọng (Property) | Mẹo thực chiến |
|---|---|---|---|
| **`Mouse click`** | Click chuột trái vào một phần tử trên trang web theo XPath. | - `Click Type`: `Click by Xpath`.<br>- `XPath`: Đoạn mã định vị phần tử.<br>- `Delay after completion`: Thời gian nghỉ sau khi click. | Dùng toán tử `\|` trong XPath để gộp nhiều trường hợp (ví dụ: `//span[text()='Đăng'] \| //div[@aria-label='Đăng']`). |
| **`Mouse try to click`** | Thử click vào phần tử nếu nó xuất hiện, nếu không có thì bỏ qua (không báo lỗi). | - `XPath`: Phần tử cần thử click.<br>- `Timeout`: Thời gian tối đa để tìm. | Cực kỳ hữu ích để tự động tắt các popup quảng cáo hoặc banner thông báo bất ngờ. |
| **`Mouse scroll`** | Lăn con lăn chuột lên hoặc xuống theo số nấc tự nhiên như người thật. | - `Number of scrolls`: Số nấc lăn (ví dụ: `2` hoặc `3`).<br>- `Direction`: `Down` (cuộn xuống) hoặc `Up` (cuộn lên).<br>- `Delay after completion`: Thường để `2000,3000` ms. | **Khuyên dùng nhất** để cuộn bài viết, tránh được lỗi không tìm thấy thẻ của `Scroll to element`. |

---

### ⌨️ Nhóm 6: `Browser - Keyboard` (Bàn Phím & Upload Tệp)

| Tên Action | Chức năng chi tiết | Các thông số quan trọng (Property) | Mẹo thực chiến |
|---|---|---|---|
| **`Key press`** | Nhập văn bản hoặc gõ phím chức năng (Enter, Tab, Esc...). | - `Type`: `Text` (nhập văn bản), `Single key` (phím đơn), `Combo key` (tổ hợp phím).<br>- `Key`: Nội dung chữ (dùng `$caption`, `READ MORE: $article_link`) hoặc tên phím (`Enter`).<br>- `Delay each character`: Đặt **`-1`** để dán nhanh toàn bộ văn bản một lần, không lỗi emoji. | Khi gõ `READ MORE: $article_link`, GPM sẽ tự động thay biến thành đường link thực tế. |
| **`File upload`** | Nạp trực tiếp đường dẫn file từ máy tính vào thẻ `<input type="file">` của web. | - `XPath`: `//div[@role='dialog']//input[@type='file']` hoặc `//input[@type='file']`.<br>- `File Path`: Biến chứa đường dẫn file (`$image_path`, `$reel_path`).<br>- `Delay after completion`: `6000,8000` (cho ảnh), `15000,20000` (cho video). | ⚠️ **TUYỆT ĐỐI KHÔNG CLICK** vào nút "Tải ảnh" trước khi gọi action này (tránh làm bật cửa sổ Windows `Open` gây khóa trình duyệt). |

---

### 📜 Nhóm 7: `Browser - Scroll` (Các Dạng Cuộn Trang)

| Tên Action | Chức năng chi tiết | Các thông số quan trọng (Property) | Mẹo thực chiến |
|---|---|---|---|
| **`Random scroll`** | Tự động cuộn trang lên xuống ngẫu nhiên mô phỏng hành vi lướt xem của con người. | - `Delay after completion`: Thời gian dừng sau khi cuộn. | Thích hợp cho các kịch bản nuôi tài khoản (nuôi nick, tương tác newsfeed). |
| **`Scroll to element`** | Cuộn trang tới đúng vị trí của phần tử theo XPath. | - `XPath`: Đoạn mã định vị phần tử cần cuộn tới. | Nếu phần tử chưa xuất hiện trên DOM (ví dụ ô comment chưa mở) thì sẽ báo lỗi `no such element`. Nên dùng `Mouse scroll` an toàn hơn. |
| **`Scroll to top / bottom`** | Cuộn một mạch lên đầu trang hoặc xuống đáy trang. | `Delay after completion`. | Cẩn thận khi dùng với trang có infinite scroll (cuộn vô tận như Facebook/Tiktok). |

---

### ⏳ Nhóm 8: `Workflow / Utilities` (Tiện Ích & Thời Gian)

| Tên Action | Chức năng chi tiết | Các thông số quan trọng (Property) | Mẹo thực chiến |
|---|---|---|---|
| **`Delay`** | Tạm dừng kịch bản trong khoảng thời gian ngẫu nhiên (mili-giây). | - `Min delay`, `Max delay`: Ví dụ `3000,5000` (tạm dừng 3-5 giây). | Sử dụng delay ngẫu nhiên giữa các thao tác quan trọng giúp giảm 99% tỷ lệ bị checkpoint hoặc khóa tài khoản. |

---

## 2. Cấu Trúc Dữ Liệu & Quy Chuẩn File Excel / CSV

### A. Tương thích định dạng (Engine Compatibility)
- **Lỗi thường gặp:** GPM Automate Runtime báo lỗi `Cannot read the input excel file — check the path and format` khi đọc file `.xlsx` được tạo bởi thư viện Python `openpyxl`.
- **Giải pháp chuẩn:**
  1. Khi xuất file `.xlsx` từ Python/Pandas, bắt buộc dùng engine **`xlsxwriter`**:
     ```python
     df.to_excel(
         r"C:\du_lieu\hoan_thanh.xlsx", index=False, engine="xlsxwriter"
     )
     ```
  2. Hoặc xuất định dạng **`.csv` (UTF-8-SIG)** để hỗ trợ tiếng Việt có dấu:
     ```python
     df.to_csv(
         r"C:\du_lieu\hoan_thanh.csv", index=False, encoding="utf-8-sig"
     )
     ```

### B. Quy tắc chỉ số Cột và Dòng (1-Indexed)
GPM Automate truy xuất Excel theo chuẩn **1-Indexed**:
- **Dòng 1:** Luôn là dòng Tiêu đề (Header).
- **Dòng 2 trở đi:** Là các dòng dữ liệu thật.
- **Cột:** Đếm từ 1 (Cột A = 1, B = 2, C = 3,... K = 11, L = 12, M = 13, N = 14).

---

## 3. Vòng Lặp `For` & Cơ Chế Phân Phối Đa Profile

### A. Chế độ Chạy Đơn lẻ / Test (`Each profile reads all rows`):
- **Khối `For`:**
  - `Start`: `2` (bắt đầu từ dòng dữ liệu 1).
  - `End`: `3` (chạy 1 bài test) hoặc `Số_dòng_cuối + 1` (ví dụ `6` để chạy 4 bài).

### B. Chế độ Chạy Đa Profile Song Song (`Each profile reads one row`):
- **Màn hình Runtime:** Chọn `🔘 Each profile reads one row`.
- **Khối `For`:** Đặt `Start: 2, End: 3` (mỗi profile chỉ chạy 1 lượt).
- **Các khối `Read excel file`:** Ở ô **`Row Index`**, điền biến:
  ```text
  $inputExcelCurrentRow
  ```
  *(GPM Runtime sẽ tự động chia: Profile 1 nhận dòng 2, Profile 2 nhận dòng 3,... hoàn toàn tự động và độc lập).*

---

## 4. Quy Trình & Bộ XPath Đăng Bài Fanpage (Ảnh & Reel)

### 🌿 A. Nhánh ĐĂNG ẢNH (`$post_type == 'Ảnh'`)

1. **Vào Fanpage:** `Go to URL` (`$page_url`), Delay `4000,6000`.
2. **Mở khung tạo bài viết:** `Mouse click` (XPath: `//span[contains(text(),'bạn đang nghĩ gì') or contains(text(),'bạn đang nghĩ gì thế')]`), Delay `2000,3000`.
3. **Gõ Caption:** `Key press` (Type: `Text`, Key: `$caption`, Delay each char: `-1`, Delay after: `1500,2000`).
4. **Tải File Ảnh lên:** `File upload` (XPath: `//div[@role='dialog']//input[@type='file']`, File Path: `$image_path`, Delay: `6000,8000`).
5. **Bấm nút Đăng bài:** `Mouse click` (XPath: `//div[@aria-label='Đăng'] | //span[text()='Đăng']`, Delay: `10000,15000`).
6. **Cuộn xuống mở ô bình luận:** `Mouse scroll` (Number of scrolls: `2`, Delay: `2000,3000`).
7. **Bấm icon 💬 Bình luận:** `Mouse click` (XPath: `(//*[contains(@aria-label,'bình luận') or contains(@aria-label,'Bình luận') or contains(@aria-label,'Comment')])[1] | ((//div[@role='article'])[1]//div[@role='button'])[2]`, Delay: `2000,3000`).
8. **Gõ link bài báo & Gửi:**
   - `Key press`: Type `Text`, Key: `READ MORE: $article_link`, Delay each char: `-1`, Delay after: `1500,2000`.
   - `Key press`: Type `Single key`, Key: `Enter`, Delay after: `5000,8000`.

---

### 🎥 B. Nhánh ĐĂNG VIDEO REEL (`$post_type == 'Reel'`)

1. **Mở khung tạo bài viết & Gõ Caption:** (Tương tự như trên).
2. **Tải File Video Reel lên:** `File upload` (XPath: `//div[@role='dialog']//input[@type='file']`, File Path: `$reel_path`, Delay: `12000,15000`).
3. **Bấm nút Đăng Reel:** `Mouse click` (XPath: `//div[@aria-label='Đăng'] | //span[text()='Đăng']`, Delay: **`25000,30000`** - *chờ 25-30 giây cho xuất bản video xong và hiện popup thông báo*).
4. **Bấm vào Banner thông báo nổi ở góc trái:**
   - `Mouse click` (XPath: `//div[@role='alert']//*[contains(text(),'Đã đăng thước phim')] | //div[contains(.,'Thông báo mới')]//*[contains(text(),'Đã đăng thước phim')]`, Delay: `3000,4000`).
5. **Click vào ô bình luận trên trang Reel:** `Mouse click` (XPath: `//div[@role='textbox']`, Delay: `1500,2000`).
6. **Gõ link bài báo & Gửi:**
   - `Key press`: Type `Text`, Key: `READ MORE: $article_link`, Delay each char: `-1`.
   - `Key press`: Type `Single key`, Key: `Enter`, Delay: `5000,8000`.

---

## 5. Tổng Hợp Các Lỗi Thường Gặp & Giải Pháp (Troubleshooting)

| Vấn đề gặp phải | Nguyên nhân | Cách khắc phục triệt để |
|---|---|---|
| **Bấm Run báo Completed sau 2 giây** | `Start >= End` trong khối `For` (hoặc điền `+ 1` khiến End = 0) | Đặt `Start: 2, End: 3` (hoặc `End: 6`). Không dùng phép tính trong ô End. |
| **Gõ ra chữ "Cv" hoặc "{"** | Dùng sai `Combo key` hoặc cú pháp `{{...}}` | Dùng `Key press` kiểu `Text`, truyền `$tên_biến` và để `Delay each character: -1`. |
| **Báo `invalid argument: 'text' is empty`** | Action đọc Excel trả về chuỗi rỗng do dùng tên cột tiếng Việt | Đổi `Column Name or Index` sang số thứ tự cột dạng số nguyên (ví dụ: 11, 13). |
| **Bật cửa sổ Windows `Open` đen xì chặn tool** | Click chuột vào chữ "Thêm ảnh/video" trước khi upload | Xóa lệnh click đó đi. Chỉ dùng duy nhất `File upload` vào `//div[@role='dialog']//input[@type='file']`. |
| **Đăng xong bị tắt tab hỏi "Rời khỏi trang?"** | Chưa kịp bấm Đăng hoặc mạng chưa load xong mà script đã kết thúc | Tăng Delay sau `File upload` (6-8s) và sau nút `Đăng` (10-15s). |
| **Reel bị click nhầm vào menu "Thước phim"** | XPath chứa `contains(text(),'thước phim')` bắt nhầm menu bên trái | Đổi XPath thành `//div[@role='alert']//*[contains(text(),'Đã đăng thước phim')]` và tăng delay chờ xuất bản lên 25s. |

---

## 6. Đóng Gói Thương Mại & Bảo Mật Code (.gpmlaunch)

1. Trong **GPM Automate Editor** ➔ Bấm menu **`Build`** (trên cùng).
2. Chọn **`Build to .gpmlaunch`**.
3. File `.gpmlaunch` xuất ra đã được **mã hóa nhị phân 100%**:
   - Khách hàng/đối tác chỉ cần mở bằng **GPM Automate Runtime**.
   - Họ chỉ thấy giao diện chọn file Excel, chọn Profile và bấm Run.
   - Hoàn toàn chống dịch ngược và không xem được cấu trúc logic bên trong.
