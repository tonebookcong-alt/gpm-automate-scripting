---
name: gpm-automate-scripting
description: >-
  Cẩm nang và quy chuẩn toàn diện để xây dựng kịch bản tự động hóa (script) trên GPM Automate (GPM Login).
  Bao gồm: từ điển chi tiết tất cả các Action (Browser & Phone), hệ thống biến mặc định ($profile, $inputExcel, $loopIndex),
  xử lý dữ liệu Excel/CSV tương thích, biến động giao diện (Runtime Variables), đăng bài Fanpage Facebook (Ảnh & Video Reel),
  tự động comment link điều hướng, xử lý phân nhánh If/Else, các XPath chống trượt và đóng gói mã hóa (.gpmlaunch).
---

# Cẩm Nang Xây Dựng Kịch Bản GPM Automate Toàn Diện (Official & Real-World Guide)

Tài liệu này là cẩm nang quy chuẩn tổng hợp từ tài liệu chính thức của **GPM Automate (docs.gpmautomate.com)** kết hợp cùng toàn bộ kinh nghiệm thực chiến, giải pháp xử lý lỗi và quy trình chuẩn hóa khi tự động hóa trên nền tảng **GPM Automate Editor & Runtime** (cho cả **Browser** và **Phone Android**).

---

## 1. Tổng Quan Kiến Trúc & Hệ Sinh Thái GPM Automate

### A. Hai Thành Phần Chính:
1. **GPM Automate Editor:** Môi trường thiết kế luồng kịch bản trực quan (No-code / Low-code). Cho phép kéo thả các Action, chia nhánh logic (`If/Else`, `For`, `While`), tạo biến Runtime và gỡ lỗi (Debug/Test action).
2. **GPM Automate Runtime:** Môi trường thực thi kịch bản (chạy độc lập hoặc nhúng trong GPMLogin). Cho phép nạp dữ liệu Excel động, phân bổ đa Profile chạy song song, hẹn giờ chạy kịch bản (Schedule) và theo dõi Log trực tiếp.

### B. Đóng Gói Phân Phối Thương Mại (`.gpmlaunch`):
- File **`.gpmlaunch`** là định dạng đóng gói độc quyền của GPM Automate:
  - Mã hóa nhị phân toàn bộ mã nguồn và logic kịch bản.
  - Người dùng cuối chỉ cần mở bằng **GPM Automate Runtime** để nhập dữ liệu và bấm Run.
  - Hoàn toàn chống xem trộm hoặc sửa đổi logic bên trong.

---

## 2. Hệ Thống Biến Mặc Định Của Hệ Thống (System Variables)

Trong GPM Automate, tất cả các biến (biến hệ thống và biến tự định nghĩa) **bắt buộc bắt đầu bằng ký tự `$`**.

### A. Nhóm Biến Thông Tin Profile (Browser):
- `🆔 $profileId`: Trả về ID định danh duy nhất của profile đang mở.
- `🏷️ $profileName`: Trả về tên hiển thị của profile đang chạy.
- `🌐 $profileProxy`: Trả về thông tin Proxy (IP/Port/User/Pass) của profile đang sử dụng.

### B. Nhóm Biến Vòng Lặp & Luồng:
- `🔄 $loopIndex`: Chỉ số (thứ tự đếm) hiện tại của vòng lặp `For`. Tự động tăng lên sau mỗi vòng lặp.

### C. Nhóm Biến Dữ Liệu Excel (`$inputExcel`):
- `📂 $inputExcel`: Đối tượng file Excel đầu vào đang được nạp tại Runtime.
- `📍 $inputExcelFileLocation`: Đường dẫn tuyệt đối của file Excel trên máy tính người dùng.
- `📊 $inputExcelTotalRows`: Tổng số dòng có dữ liệu trong file Excel.
- `🔢 $inputExcelCurrentRow`: Số thứ tự dòng hiện tại được gán riêng cho Profile đang chạy.

---

## 3. Từ Điển Chi Tiết Toàn Bộ Action Trong GPM Automate

### 🧱 Nhóm 1: `Block` (Điều Khiển Luồng & Khối Lệnh)

| Tên Action | Chức năng | Các thông số chính (Property) | Mẹo thực chiến |
|---|---|---|---|
| **`Normal block`** | Khối phân vùng: `Before browser opened`, `Main logic`, `After browser closed`. | Không có. | Đặt đọc Excel/khởi tạo biến vào `Before browser opened` để chạy trước khi bật trình duyệt. |
| **`For`** | Vòng lặp đếm từ `Start` đến `End - 1` với bước nhảy `Increase by`. | `Start`, `End`, `Increase by`. | **Không viết phép tính `+ 1`** vào ô `End`. Muốn chạy dòng 2 đến 5 thì điền `Start: 2, End: 6`. Khi dùng `$inputExcelCurrentRow`, đặt `Start: 2, End: 3` (chạy 1 lượt). |
| **`While`** | Lặp liên tục chừng nào `Condition` còn Đúng (`true`). | `Condition` (ví dụ: `$status != 'SUCCESS'`). | Dùng để chờ một trạng thái hoặc thử lại (retry) nhiều lần. |
| **`If`** | Rẽ nhánh khi điều kiện Đúng (`$post_type == 'Ảnh'`). | `Condition`. | So sánh chuỗi bằng `==` hoặc số bằng `>`, `<`, `!=`. |
| **`Else if`** | Điều kiện phụ khi `If` sai. | `Condition`. | Dùng khi có từ 3 nhánh lựa chọn trở lên. |
| **`Else`** | Nhánh mặc định cuối cùng khi tất cả điều kiện trên đều sai. | Không cần điền điều kiện. | Dùng làm nhánh dự phòng hoặc chế độ thứ 2 (Reel). |

---

### ⚙️ Nhóm 2: `Workflow` & `Variables`

| Tên Action | Chức năng | Các thông số chính (Property) | Mẹo thực chiến |
|---|---|---|---|
| **`Set variable`** | Gán giá trị cho biến hoặc tạo ô nhập ngoài Runtime. | `Variable Value`, `Allow user input from interface`, `Input type` (Text/File/ComboBox), `ComboBox list`, `Output Variable Name`, `Note`. | Điền `Note` để làm nhãn tiếng Việt hiển thị ngoài màn hình cấu hình Runtime cho người dùng chọn. |
| **`Increase / Decrease variable`** | Tăng / Giảm giá trị của biến một lượng số. | `Variable Name`, `Increase by` / `Decrease by`. | Dùng để đếm số bài đã đăng hoặc số lần lặp tùy chỉnh. |
| **`Count`** | Đếm độ dài chuỗi hoặc số phần tử trong mảng/danh sách. | `Input`, `Output Variable Name`. | Dùng kiểm tra dữ liệu đầu vào có rỗng không. |
| **`Delay`** | Tạm dừng chờ trong khoảng ngẫu nhiên (mili-giây). | `Min delay`, `Max delay` (ví dụ `3000,5000`). | Sử dụng giữa các thao tác để tạo độ trễ tự nhiên, chống checkpoint. |
| **`Exit loop` / `Next loop`** | Thoát hẳn vòng lặp (`break`) hoặc nhảy sang vòng lặp kế tiếp (`continue`). | Không có. | Dùng khi gặp bài viết lỗi hoặc bài đã đăng rồi. |
| **`Stop` / `Throw`** | Dừng toàn bộ kịch bản hoặc bắn ra một lỗi cảnh báo. | `Error message`. | Dùng khi phát hiện tài khoản bị khóa hoặc thiếu file dữ liệu quan trọng. |

---

### 📁 Nhóm 3: `File & Folder` & Xử Lý Excel

| Tên Action | Chức năng | Các thông số chính (Property) | Mẹo thực chiến |
|---|---|---|---|
| **`Read excel file`** | Đọc dữ liệu ô trong bảng tính vào biến. | `File Path` (`$inputExcelFileLocation`), `Sheet index` (`0`), `Column Name or Index` (`11`), `Row Index` (`$inputExcelCurrentRow`), `Output Variable Name`. | **Luôn dùng số thứ tự cột dạng số nguyên (11, 12, 13)** thay vì tên chữ tiếng Việt để tránh lỗi font. |
| **`Write excel file`** | Ghi giá trị vào ô xác định trong file Excel. | `File Path`, `Row`, `Col`, `Value`. | Dùng để ghi nhận trạng thái `DA_DANG` hoặc lưu ID bài viết. |
| **`Append excel file`** | Thêm 1 dòng mới vào cuối file Excel hiện tại. | `File Path`, `Data`. | Dùng cho các tool thu thập dữ liệu (cào data/crawl). |
| **`File read all text / lines`** | Đọc toàn bộ nội dung file text (`.txt`). | `File Path`, `Output Variable Name`. | Đọc danh sách comment, proxy hoặc user-agent. |
| **`File append line`** | Ghi nối thêm một dòng vào cuối file text. | `File Path`, `Text`. | Ghi log cục bộ hoặc lưu tài khoản đã chạy. |
| **`File / Folder exists`** | Kiểm tra file hoặc thư mục có tồn tại hay không. | `Path`, `Output Variable Name` (true/false). | Kiểm tra trước khi upload ảnh/video xem file có trên máy không. |

---

### 🔤 Nhóm 4: `Text & Number` & Tiện Ích

| Tên Action | Chức năng | Các thông số chính (Property) | Mẹo thực chiến |
|---|---|---|---|
| **`2FA code`** | **Tự động tạo mã OTP 6 số từ Secret Key 2FA.** | `2FA Secret Key`, `Output Variable Name`. | Cực kỳ tiện lợi cho kịch bản tự động đăng nhập Facebook, Gmail, Twitter không cần mở tool ngoài! |
| **`Split text`** | Tách chuỗi văn bản thành danh sách theo ký tự phân cách. | `Text`, `Separator` (`\|`, `,`, `\n`), `Output Variable Name`. | Dùng để bóc tách định dạng `UID\|PASS\|2FA\|COOKIE`. |
| **`Random text / number`** | Tạo chuỗi hoặc số ngẫu nhiên. | `Length`, `Min`, `Max`. | Thêm mã ngẫu nhiên vào cuối caption để chống trùng bài. |
| **`Regex`** | Trích xuất dữ liệu bằng biểu thức chính quy. | `Pattern`, `Input Text`, `Output Variable Name`. | Trích xuất link báo, mã token, UID từ mã nguồn HTML. |
| **`Read json`** | Đọc giá trị từ chuỗi JSON. | `JSON string`, `Json Path`, `Output Variable Name`. | Phân tích kết quả trả về từ các API. |

---

### 🌐 Nhóm 5: `Browser - Navigation` & `Element`

| Tên Action | Chức năng | Các thông số chính (Property) | Mẹo thực chiến |
|---|---|---|---|
| **`Go to URL`** | Mở một địa chỉ trang web bất kỳ. | `URL`, `Delay after completion` (`4000,6000`). | Luôn để delay 4-6s sau khi mở URL để web kịp load JS. |
| **`Wait element`** | Chờ một phần tử xuất hiện trên trang trước khi thực hiện tiếp. | `XPath`, `Timeout` (ms). | Tránh lỗi `no such element` khi mạng lag hoặc web load chậm. |
| **`Get element text / attribute`**| Lấy nội dung chữ hoặc thuộc tính (`href`, `src`, `value`) của phần tử. | `XPath`, `Attribute Name`, `Output Variable Name`. | Dùng để lấy link bài viết sau khi đăng xong. |
| **`Count element`** | Đếm số lượng phần tử khớp với XPath. | `XPath`, `Output Variable Name`. | Dùng kiểm tra xem nút hoặc thông báo có xuất hiện hay không. |

---

### 🖱️ Nhóm 6: `Browser - Mouse`, `Keyboard` & `Scroll`

| Tên Action | Chức năng | Các thông số chính (Property) | Mẹo thực chiến |
|---|---|---|---|
| **`Mouse click`** | Click chuột trái vào phần tử định vị bởi XPath. | `Click Type: Click by Xpath`, `XPath`, `Delay after completion`. | Dùng dấu `\|` để gộp nhiều biến thể XPath đề phòng giao diện đổi. |
| **`Mouse try to click`** | Thử click phần tử nếu có, bỏ qua nếu không tìm thấy (không báo lỗi). | `XPath`, `Timeout`. | Dùng để tự động tắt popup quảng cáo, thông báo bất ngờ. |
| **`Mouse scroll`** | Lăn chuột lên/xuống theo số nấc tự nhiên. | `Number of scrolls` (`2` hoặc `3`), `Direction: Down`, `Delay`. | **Chuẩn xác nhất** cho việc cuộn xem bài viết hoặc mở ô cmt. |
| **`Random scroll`** | Tự động cuộn ngẫu nhiên mô phỏng người dùng thật. | `Delay after completion`. | Rất tốt cho các script nuôi tài khoản tương tác. |
| **`Key press`** | Nhập văn bản hoặc phím điều khiển. | `Type: Text / Single key`, `Key`, `Delay each character: -1`, `Delay after`. | Đặt `-1` để dán văn bản tức thì, giữ nguyên dấu tiếng Việt và emoji. |
| **`File upload`** | Nạp đường dẫn file máy tính vào thẻ `<input type="file">`. | `XPath: //div[@role='dialog']//input[@type='file']`, `File Path`, `Delay`. | ⚠️ **KHÔNG CLICK** vào nút "Tải ảnh" trước khi gọi action này để tránh bật popup Windows `Open`. |

---

### 🤖 Nhóm 7: `AI`, `Mail`, `HTTP`, `Cookie` & `JavaScript`

| Tên Action | Chức năng | Mẹo thực chiến |
|---|---|---|
| **`ChatGPT` / `DeepSeek`** | Gọi trực tiếp mô hình AI để sinh bài viết, viết lại caption, dịch thuật, tóm tắt nội dung. | Tự động hóa sáng tạo nội dung không giới hạn ngay trong kịch bản. |
| **`Read mail code` / `Read outlook`** | Kết nối qua giao thức IMAP/OAuth2 để đọc mã OTP kích hoạt gửi về Email. | Tự động giải quyết xác minh email, unlock tài khoản. |
| **`HTTP Request / Download`** | Gửi yêu cầu GET/POST tới Web API hoặc tải file về máy. | Tích hợp dịch vụ giải captcha bên thứ 3 hoặc gửi tin nhắn Telegram báo cáo. |
| **`Import / Export cookie`** | Nạp hoặc trích xuất Cookie của trình duyệt. | Đăng nhập tài khoản siêu tốc qua cookie không cần tài khoản/mật khẩu. |
| **`Execute JS code`** | Chạy đoạn mã JavaScript trực tiếp trên console trình duyệt. | Thao tác DOM chuyên sâu, xóa phần tử che khuất màn hình. |

---

### 📱 Nhóm 8: `Phone Automation` (Tự Động Hóa Điện Thoại Android)

| Module | Các Action Chính | Công dụng |
|---|---|---|
| **`Phone - App`** | `Install app`, `Uninstall app`, `Start app`, `Stop app`, `Clean app data`. | Quản lý vòng đời ứng dụng trên điện thoại (cài đặt, mở, tắt, xóa dữ liệu app). |
| **`Phone - Device`** | `Lock / Unlock device`, `Toggle service` (Bật/tắt 4G/Wifi/Máy bay), `Check network`, `Reconnect`. | Điều khiển phần cứng và kết nối mạng ADB của điện thoại. |
| **`Phone - Navigation`**| `Press back`, `Press home`, `Press menu`. | Điều hướng phím cứng ảo trên Android. |
| **`Phone - File & Clipboard`** | `Push file`, `Pull file`, `Copy / Set / Paste clipboard`. | Trao đổi dữ liệu ảnh/video và văn bản giữa máy tính và điện thoại. |
| **`Phone - Action & Element`** | `Touch` (chạm theo XPath/tọa độ), `Scroll` (vuốt màn hình), `Type text`, `Press key`, `Get element data`, `Has element`. | Thao tác chạm vuốt và tương tác UI với độ chính xác cao qua GPM UI Automator. |
| **`Phone - Shell`** | `Execute ADB`, `Execute CMD`. | Chạy trực tiếp câu lệnh Linux/Android Shell trong thiết bị. |

---

## 4. Quy Chuẩn Xử Lý Dữ Liệu Excel / CSV

### A. Định dạng tương thích 100%:
- **Lỗi `Cannot read the input excel file`:** Do file Excel được tạo bởi thư viện `openpyxl` thiếu một số schema XML mà bộ parser của GPM yêu cầu.
- **Khắc phục:**
  1. Khi xuất bằng Python/Pandas, bắt buộc dùng **`engine='xlsxwriter'`**:
     ```python
     df.to_excel(
         r"C:\du_lieu\hoan_thanh.xlsx", index=False, engine="xlsxwriter"
     )
     ```
  2. Hoặc xuất file **`.csv` với encoding `utf-8-sig`**:
     ```python
     df.to_csv(
         r"C:\du_lieu\hoan_thanh.csv", index=False, encoding="utf-8-sig"
     )
     ```

### B. Quy chuẩn 1-Indexed:
- Dòng 1: Tiêu đề.
- Dòng 2 trở đi: Dữ liệu.
- Cột: 1-indexed (A=1, B=2,... K=11, L=12, M=13, N=14, O=15).

---

## 5. Quy Trình Chuẩn Đăng Bài Fanpage (Ảnh & Video Reels)

```
[Before browser opened]
 ├── Set variable ($post_type = 'Ảnh' | ComboBox: 'Ảnh, Reel')
 └── Read excel file ($inputExcelFileLocation)

[Main logic]
 └── For ($loopIndex từ 2 đến 3)
      ├── Go to URL ($page_url)
      ├── Mouse click (Mở khung tạo bài: //span[contains(text(),'bạn đang nghĩ gì')])
      ├── Read excel file (Cột 11 ➔ $caption)
      ├── Key press (Gõ $caption, Delay each char: -1)
      ├── Read excel file (Cột 12 ➔ $article_link)
      │
      ├── 🔀 If ($post_type == 'Ảnh')
      │    ├── Read excel file (Cột 13 ➔ $image_path)
      │    ├── File upload (//div[@role='dialog']//input[@type='file'], $image_path, Delay: 6-8s)
      │    ├── Mouse click (Nút Đăng: //div[@aria-label='Đăng'] | //span[text()='Đăng'], Delay: 10-15s)
      │    ├── Mouse scroll (Number of scrolls: 2, Delay: 2-3s)
      │    ├── Mouse click (Icon 💬: (//*[contains(@aria-label,'bình luận')])[1] | ((//div[@role='article'])[1]//div[@role='button'])[2])
      │    ├── Key press (Text: READ MORE: $article_link, Delay: -1)
      │    └── Key press (Single key: Enter, Delay: 5-8s)
      │
      └── 🔀 Else (Chế độ Reel)
           ├── Read excel file (Cột 14 ➔ $reel_path)
           ├── File upload (//div[@role='dialog']//input[@type='file'], $reel_path, Delay: 12-15s)
           ├── Mouse click (Nút Đăng: //div[@aria-label='Đăng'] | //span[text()='Đăng'], Delay: 25-30s)
           ├── Mouse click (Banner popup nổi góc trái: //div[@role='alert']//*[contains(text(),'Đã đăng thước phim')] | //div[contains(.,'Thông báo mới')]//*[contains(text(),'Đã đăng thước phim')])
           ├── Mouse click (Ô bình luận bên phải trang Reel: //div[@role='textbox'], Delay: 1.5-2s)
           ├── Key press (Text: READ MORE: $article_link, Delay: -1)
           └── Key press (Single key: Enter, Delay: 5-8s)
```

---

## 6. Bảng Tổng Hợp Lỗi Thực Chiến & Giải Pháp (Troubleshooting)

| Vấn đề | Nguyên nhân | Cách khắc phục triệt để |
|---|---|---|
| **Chạy 2 giây báo Succeeded luôn** | Ô `End` của khối `For` để `+ 1` hoặc `Start >= End` | Đặt số nguyên cố định `Start: 2, End: 3`. Tuyệt đối không viết biểu thức tính toán trong ô `End`. |
| **Gõ ra chữ "Cv" hoặc "{"** | Dùng sai `Combo key` hoặc cú pháp `{{...}}` | Dùng `Key press` kiểu `Text`, truyền `$tên_biến` và để `Delay each character: -1`. |
| **Báo lỗi `invalid argument: 'text' is empty`** | Action đọc Excel bị rỗng do dùng tên cột tiếng Việt | Đổi `Column Name or Index` sang số thứ tự cột dạng số nguyên (11, 13). |
| **Bật cửa sổ Windows `Open` đen xì chặn tool** | Click chuột vào nút "Thêm ảnh/video" trước khi upload | Xóa lệnh click đó đi. Chỉ dùng duy nhất action `File upload`. |
| **Bấm nhầm nút menu "Thước phim" bên trái** | XPath `contains(text(),'thước phim')` quá rộng | Dùng: `//div[@role='alert']//*[contains(text(),'Đã đăng thước phim')]` và tăng delay chờ render video lên 25-30s. |
| **Không tìm thấy ô bình luận trên Fanpage** | Ô bình luận chưa mở sẵn, chỉ có icon 💬 | Dùng `Mouse scroll` cuộn nhẹ ➔ Bấm vào icon 💬 bằng XPath vạn năng rồi mới gõ cmt. |
