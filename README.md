# Phím • Thu piano MIDI

Website tĩnh bằng tiếng Việt. **Chỉ cần đưa `index.html` lên GitHub Pages.** Mọi mã, giao diện, bản mẫu và bộ tạo tệp MIDI đều nằm trong đó. Không cần cài thư viện, không có máy chủ xử lý bản thu.

## Đưa lên GitHub Pages

1. Giải nén. Tạo một kho GitHub riêng cho trang thu để không ghi đè trang Piano 11 hoặc trang khác. Dùng **Add file → Upload files** đưa `index.html` vào thư mục gốc của nhánh `main` và commit. Có thể đưa kèm README này. Không tải nguyên ZIP.
2. Trong **Settings → Pages → Build and deployment → Source**, chọn **Deploy from a branch**, chọn **main** và **/ (root)**, rồi **Save**.
3. Đợi GitHub Pages triển khai. Mở URL **HTTPS** mà GitHub hiển thị, không mở trang xem mã nguồn. Chọn **Thử bản mẫu** rồi **Tải MIDI** để kiểm tra luồng xuất không cần cắm đàn.

## Kết nối và ghi

1. Bật piano, dùng cáp **truyền dữ liệu** ở cổng USB TO HOST hoặc USB MIDI. Với đàn chỉ có MIDI OUT 5 chân, cần giao diện MIDI–USB. Cáp âm thanh từ tai nghe và cáp chỉ sạc không chuyển được dữ liệu MIDI.
2. Trên Windows, thử Chrome hoặc Edge. Trên Android, dùng Chrome hỗ trợ Web MIDI và kết nối USB host/OTG nếu cần. Khả năng nhận đàn phụ thuộc thiết bị, trình duyệt, cáp và trình điều khiển. Nếu trình duyệt mở bên trong một ứng dụng, hãy chuyển sang trình duyệt chính.
3. Nhấn **Kết nối đàn** → cho phép MIDI → chọn đúng cổng vào. Thử chơi vài nốt nhẹ, mạnh; thử đạp pedal chậm. Nếu lực phím đứng yên, kiểm tra cài đặt Touch/Fixed Velocity trên đàn. Nếu CC64 chỉ hiện 0 và 127 thì đầu vào hiện chỉ báo bật/tắt. Nửa pedal cần cả bàn đạp lẫn đàn hỗ trợ gửi mức trung gian.
4. Bấm **Bắt đầu thu**, chơi đàn, rồi **Dừng thu**. Thời gian bắt đầu từ lúc bấm, kể cả khoảng chờ trước nốt đầu. Giữ màn hình sáng, để nguyên thẻ trong khi chơi. Khi mất cổng, trang cố dừng và giữ dữ liệu đã nhận.
5. Chọn **Nghe lại** hoặc **Tải MIDI** trong danh sách bản thu. Âm thanh phát lại chỉ là mô phỏng đơn giản. Để nghe âm sắc thực, nghe trực tiếp từ đàn khi đánh; để phối âm sau đó, mở tệp .mid bằng Piano 11 hoặc phần mềm âm nhạc khác.

## Dữ liệu và quyền riêng tư

- Trang nhận MIDI, không ghi micro hay âm thanh. Trang không xin quyền SysEx, không gửi lệnh ra đàn và không gửi bản thu lên mạng.
- Mỗi bản thu lưu cục bộ trong IndexedDB nếu trình duyệt cho phép. Nếu không, nó chỉ còn trong thẻ hiện tại. Bấm **Tải MIDI** để giữ bản sao; xóa dữ liệu trang, duyệt riêng tư hoặc đổi thiết bị có thể khiến danh sách không còn. Nút thùng rác chỉ xóa mục trong trình duyệt, không xóa tệp đã tải.
- Tệp chuẩn MIDI định dạng 0, một track, giữ 16 kênh MIDI. Lưu Note On, Note Off (bao gồm lực nhả nếu gửi), Note On lực 0, Control Change, Pitch Bend, Bank/Program Change và Aftertouch. Bao gồm CC64 (ngân), CC66 (sostenuto), CC67 (mềm) với giá trị nhận được 0–127. Không suy đoán thêm các mức mà đàn không gửi. Không thu SysEx, MIDI Clock hay các bản tin hệ thống.
- Nếu trang đã nhận thấy phím hoặc pedal đang giữ khi bắt đầu, nó ghi trạng thái đó tại mốc 0. Khi dừng, bộ xuất bổ sung nhả phím/pedal còn giữ ở cuối tệp để tránh treo nốt. Không có chức năng ép nhịp hoặc thay đổi lực đánh.
- Mốc kỹ thuật 120 BPM, 1.000 tick/phách (0,5 ms/tick) giữ khoảng cách thời gian của các sự kiện. Đây không phải nhịp độ được suy đoán từ bài. Độ chính xác cuối cùng còn phụ thuộc dấu thời gian do thiết bị và trình duyệt cung cấp.
- Nếu bị chặn quyền MIDI, mở quyền của trang trong trình duyệt rồi cấp lại. Đảm bảo đã bật MIDI OUT trên đàn. Nếu không thấy thiết bị, thử đổi cáp/cổng, đóng ứng dụng khác đang chiếm cổng, rồi **Quét lại**.

## Tài liệu

- [Cấu hình GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
- [Web MIDI trên MDN](https://developer.mozilla.org/en-US/docs/Web/API/Web_MIDI_API)
- [Quyền MIDI trên Chrome](https://developer.chrome.com/blog/web-midi-permission-prompt)

