# Đăng video TikTok + gắn giỏ hàng

## Cài đặt
| Máy | Tải về |
|---|---|
| Windows | [DangVideoTikTok-Windows.exe](https://github.com/oopwrong/dang-video-tiktok-app/releases/latest/download/DangVideoTikTok-Windows.exe) |
| Mac chip Apple (M1 trở lên) | [DangVideoTikTok-Mac-AppleSilicon.zip](https://github.com/oopwrong/dang-video-tiktok-app/releases/latest/download/DangVideoTikTok-Mac-AppleSilicon.zip) |
| Mac Intel | [DangVideoTikTok-Mac-Intel.zip](https://github.com/oopwrong/dang-video-tiktok-app/releases/latest/download/DangVideoTikTok-Mac-Intel.zip) |

- **Windows:** `DangVideoTikTok-Windows.exe`, bấm đúp là chạy, không cần cài Python.
  Windows cảnh báo ứng dụng lạ thì chọn More info > Run anyway.
- **Mac chip Apple (M1 trở lên):** `DangVideoTikTok-Mac-AppleSilicon.zip`. **Mac Intel:** `DangVideoTikTok-Mac-Intel.zip`.
  Giải nén, kéo app vào Applications rồi mở. Bị chặn thì vào System Settings > Privacy & Security > Open Anyway.

Cài đặt, lịch sử đăng và ảnh lỗi nằm trong thư mục `DangVideoTikTok` của người dùng.


## Lần đầu với một điện thoại
1. Điện thoại và máy tính dùng chung Wi-Fi.
2. Trong app bấm **Ghép nối máy** để hiện mã QR.
3. Trên điện thoại vào Tùy chọn nhà phát triển > Gỡ lỗi không dây > Ghép nối thiết bị bằng mã QR rồi quét. Mỗi máy chỉ làm 1 lần.
   Không quét được thì dùng tab **Nhập mã 6 số**: app tự điền địa chỉ, chỉ cần gõ 6 số.
4. Nếu "Liên kết" (có máy ghi "Thêm liên kết") bị mờ: trên điện thoại vào Hồ sơ > tab giỏ hàng > TikTok Shop cho nhà sáng tạo > Tạo ngay,
   thêm thử 1 sản phẩm (không cần đăng).

## Mỗi lần chạy
1. Mở khóa điện thoại, mở đúng tài khoản TikTok.
2. Bấm Chọn folder để lấy cả folder, hoặc Chọn video để lấy từng file. Điền tài khoản @.
3. Điền Caption, Sản phẩm, Tên giỏ hàng, mỗi dòng 1 mục. Tool lấy ngẫu nhiên, dùng hết danh sách mới lặp lại.
   Nhiều sản phẩm khác loại thì ghi tên giỏ riêng ngay ở tab Sản phẩm để không bị lệch:
   `1234567890123456789 | Áo tay dài xinh | Áo thun tôn dáng`
4. Bấm **Chạy thử**, xem màn đăng trên điện thoại.
5. Đúng rồi thì bấm **Đăng thật**. Không dùng điện thoại trong lúc tool chạy.

## Quy tắc của TikTok
- Sản phẩm: nên nhập ID (Seller Center > Sản phẩm, dãy số dưới tên) hoặc link có chứa ID, vì shop đổi tên thì ID vẫn đúng.
  Nhập tên cũng được: gõ đúng phần đầu của tên trên TikTok, combo thì gõ cả `[COMBO 2]`.
  Nhãn khuyến mãi như `[DEAL MỞ BÁN]` thì bỏ qua được. Hai sản phẩm trùng 30 ký tự đầu thì tool không phân biệt được.
- Caption: tối đa 5 hashtag, nhiều hơn thì tool giữ 5 cái đầu.
- Tên giỏ hàng: tối đa 30 ký tự, không emoji (tool tự bỏ). Dưới 20 ký tự hiển thị đẹp hơn.
- Nhạc: video có gắn giỏ mà dùng nhạc chưa cấp phép thương mại thì TikTok cảnh báo, có thể bị tắt tiếng.
  Tool mặc định bỏ qua video đó; muốn đăng luôn thì tick "Bỏ qua cảnh báo nhạc".
- Tài khoản marketing của shop chỉ gắn được sản phẩm của chính shop đó.

## Tool tự lo
- Giữ màn hình sáng và tạm tắt thông báo nổi khi chạy, xong trả lại cài đặt cũ. Máy đang khóa thì chờ m mở, tool không vượt khóa.
- Chọn "Chỉ mình tôi" để đăng thử; các video này không tính là đã đăng, vẫn đăng công khai lại được.
- Sai tài khoản, không thấy sản phẩm, hoặc không gắn được giỏ thì không đăng.
- Video đã bấm Đăng công khai được ghi vào sổ `da_dang.json` và không đăng lại lên cùng tài khoản. `lich_su.csv` chỉ để xem.
  Video "Cần kiểm tra" mà chắc chắn chưa lên, muốn đăng lại thì đổi tên file rồi chạy.
- 3 video liền bị lỗi thì tool dừng cả lượt.
- Bị lỗi thì lưu ảnh màn hình vào `debug/`.
