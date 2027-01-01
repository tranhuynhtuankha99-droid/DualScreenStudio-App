# DualScreen Studio — Cài đặt và sử dụng
Phát triển bởi **Wise-is**
Ứng dụng hiển thị theme và thông số máy tính lên các màn LCD USB (TURZX 8.8″, LOVINGCOOL SC70, Jungle Leopard…) trên Windows 10/11 64-bit.

## Tải về
Vào mục **[Releases](../../releases)**, tải **DualScreenStudio_Setup.exe**.

## Cài đặt
1. **Tắt hẳn phần mềm gốc của màn** (TURZX, LOVINGCOOL, Jungle Leopard), kể cả biểu tượng cạnh đồng hồ.
2. Chạy `DualScreenStudio_Setup.exe` và bấm **Yes** khi Windows hỏi quyền.
3. Nếu Windows chặn bộ cài, xem mục **Khi Windows chặn cài đặt** bên dưới.
4. Làm theo các bước trên màn hình. Nên giữ các lựa chọn đo nhiệt độ CPU nếu muốn hiện nhiệt độ.
5. Mở **DualScreen Studio** từ menu Start.

## Khi Windows chặn cài đặt
App **chưa có chữ ký số** (loại "con dấu" xác nhận nhà phát hành và file không bị sửa), nên Windows coi là "nhà phát hành không rõ" và cảnh báo. **Chỉ làm các bước dưới đây với file tải từ mục [Releases](../../releases) của trang này.**

**Bảng xanh "Windows protected your PC"**
1. Bấm **More info** (Thông tin thêm).
2. Bấm **Run anyway** (Vẫn chạy).

**Không thấy nút Run anyway**
1. Chuột phải file cài → **Properties**.
2. Ở tab **General**, tick **Unblock** → **OK**.
3. Chạy lại file.

**Trình duyệt chặn lúc tải**
Bấm `Ctrl + J` → bấm **⋯** cạnh file → **Keep** (Giữ lại).

**Defender xoá mất file**
1. Mở **Windows Security** → **Virus & threat protection** → **Protection history**.
2. Mở mục vừa bị chặn, kiểm tra đúng là file của app.
3. Chọn **Actions** → **Restore** hoặc **Allow on device**.

Nếu tên file hay cảnh báo có gì lạ, đừng khôi phục, hãy hỏi người hỗ trợ trước.

**Báo "Smart App Control blocked…" (Windows 11)**
Smart App Control chặn app chưa ký và không cho qua riêng từng app. Muốn cài phải tắt nó: **Windows Security** → **App & browser control** → **Smart App Control settings** → **Off**. Tắt đi thì máy kém an toàn hơn, nên cân nhắc trước. Bản Windows 11 cập nhật gần đây cho bật lại mà không cần cài lại máy; máy chưa cập nhật có thể không bật lại được.

## Sử dụng
1. Mở **⋯ (More)** → **Application settings** để chọn **Tiếng Việt** và bật **Khởi động cùng Windows**.
2. Vào **Displays**, chọn màn của bạn rồi bật màn đó.
3. **Theme library** → chọn theme → **Apply to display**.
4. Thêm theme của bạn: bấm **Import theme**, chọn file `.dstheme`.
5. Hiện lời bài hát: bấm **♪ Lyrics** → bật **Show lyrics**.
6. Tự làm theme: mở **Theme Editor**, thêm chữ, thông số, ảnh hoặc video, rồi **Save**.

## Khi màn không lên
- Kiểm tra cáp USB nội bộ, và chắc chắn phần mềm gốc đã tắt.
- Chọn đúng loại màn trong **Displays**.
- Bấm **Screen not lighting up? Diagnose** → **Copy report**, gửi nội dung đó cho người hỗ trợ.
- Hình bị ngược: đổi góc xoay **0° / 90° / 180° / 270°**.

## Lưu ý
- Nhiều loại màn còn ở mức thử nghiệm. Jungle Leopard Pro Flow 240/360 chưa được thử trên máy thật.
- App không sửa firmware của màn.
- Giấy phép **GNU GPL v3 trở lên**. Mã nguồn của bản đang phát hành là file `DualScreenStudio_Source.zip` trong mục Releases. Ghi công: xem `NOTICE.md` trong đó.
- Không liên kết với các hãng sản xuất màn.
