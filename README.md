# Gương Thần — Web Prototype 0.2

## Chạy thử trên Windows 11
1. Giải nén ZIP, ví dụ vào `D:\GuongThanWeb02`.
2. Mở PowerShell/Terminal tại thư mục đó.
3. Chạy `python -m http.server 8000` (nếu không được, thử `py -m http.server 8000`).
4. Mở Chrome hoặc Edge tại `http://localhost:8000`.
5. Chờ trạng thái mô hình báo sẵn sàng, nhấn **Mở gương** và cấp quyền camera.
6. Đưa toàn bộ mặt vào khung, nhìn thẳng, đủ sáng; nhấn **Luận giải**.
7. Chọn Trán/Mắt/Mũi/Miệng/Đường hàm để đèn soi tập trung vùng đó.
8. Nhấn **Thử giọng** để kiểm tra âm thanh; sau đó nhấn **Phát lời phán**.

## Những gì có trong 0.2
- MediaPipe Face Landmarker nhận diện mốc khuôn mặt trong trình duyệt.
- Luồng sáng quét toàn mặt; chọn vùng để khoanh sáng bộ phận tương ứng.
- Mô tả vùng mặt đã định vị và hiển thị một số tỷ lệ hình học tham khảo.
- Lời giải thích nhân tướng học được trình bày như quan niệm dân gian/biểu tượng, không phải kết luận khoa học.
- Bản tổng kết tích cực.
- TTS có nút thử, ưu tiên giọng tiếng Việt và thông báo khi không tìm thấy giọng phù hợp.

## Quyền riêng tư và giới hạn
- Camera chỉ bật sau khi người dùng cấp quyền.
- Ảnh camera được xử lý trong trình duyệt; prototype không gửi ảnh lên API AI và không lưu ảnh.
- Thư viện MediaPipe và model được tải từ CDN/Google Storage nên cần internet.
- Web Speech Recognition có thể cần dịch vụ trình duyệt/mạng và không được mọi trình duyệt hỗ trợ.
- TTS phụ thuộc giọng cài trong Windows/trình duyệt. Pitch thấp không bảo đảm tạo được giọng nam trầm.
- Mô hình tìm mốc hình học, không đánh giá tính cách, đạo đức, trí tuệ, sức khỏe, tài chính hoặc vận mệnh.
- Tỷ lệ hình học thay đổi theo góc, ánh sáng, khoảng cách và biểu cảm; không phải thước đo nhân tướng học.

Đây là prototype trải nghiệm, chưa phải ứng dụng hoàn chỉnh hoặc AI hội thoại tổng quát.
