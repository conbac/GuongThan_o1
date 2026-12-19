# Gương Thần — Web Prototype 0.1

## Chạy thử nhanh
1. Giải nén thư mục.
2. Mở `index.html` bằng Chrome hoặc Edge để thử giao diện, nhập câu hỏi và đọc lời phán.
3. Để dùng camera/micro ổn định, hãy chạy qua localhost:
   - Cài Python 3 nếu máy đã có; hoặc dùng tiện ích Live Server trong VS Code.
   - Mở terminal tại thư mục chứa `index.html`, chạy: `python -m http.server 8000`
   - Mở trình duyệt tại `http://localhost:8000`
4. Nhấn “Đánh thức gương / Mở camera” và cấp quyền camera.
5. Nhấn “Hỏi bằng giọng nói” và cấp quyền micro nếu trình duyệt yêu cầu.

## Tính năng
- Giao diện gương huyền bí, responsive cho desktop và điện thoại.
- Camera trước qua getUserMedia.
- Hỏi đáp bằng văn bản với bộ trả lời ngoại tuyến theo từ khóa.
- Nhận giọng nói bằng Web Speech API (phụ thuộc trình duyệt/thiết bị).
- Đọc lời phán bằng SpeechSynthesis (giọng tùy thiết bị).

## Giới hạn bản 0.1
- Chưa tích hợp AI tạo sinh, MediaPipe hoặc nhận diện khuôn mặt.
- Camera chỉ hiển thị hình ảnh; không phân tích khuôn mặt.
- Speech Recognition có thể cần dịch vụ mạng của trình duyệt và không đảm bảo hoạt động offline.
- TTS dùng giọng cài sẵn trên thiết bị; không đảm bảo giọng nam trầm.
- Dữ liệu hội thoại không được gửi lên máy chủ và không được lưu sau khi đóng/trang tải lại.

## Lưu ý
Đây là prototype để kiểm thử trải nghiệm, không phải ứng dụng hoàn chỉnh. Các lời luận giải chỉ mang tính giải trí và suy ngẫm, không phải dự đoán khoa học hay tư vấn chuyên môn.
