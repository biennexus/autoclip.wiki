Welcome to the autoclip wiki!
AI tự động cắt video thành highlight bằng AI
Tự động tải video từ YouTube/Bilibili, AI phân tích nội dung, cắt lấy những đoạn hay nhất thành từng clip ngắn.
AutoClip là một hệ thống xử lý video thông minh dựa trên AI, giúp người dùng tự động tải video từ các nền tảng như YouTube, Bilibili, đồng thời sử dụng mô hình ngôn ngữ lớn (Qwen) để phân tích nội dung, trích xuất các đoạn phim hay và tạo ra các bộ sưu tập video thông minh. Dự án sử dụng kiến trúc hiện đại với FastAPI ở phía sau, React + TypeScript ở giao diện, kết hợp Celery và Redis để xử lý bất đồng bộ.
✨ Điểm nổi bật
- Đa nền tảng hỗ trợ tải: Hỗ trợ tải video từ YouTube, Bilibili và tải lên tệp cục bộ
- Phân tích nội dung AI: Sử dụng mô hình Qwen để hiểu và đánh giá nội dung video
- Tự động cắt video: Nhận diện thông minh các đoạn hay và cắt thành từng clip ngắn
- Tạo bộ sưu tập thông minh: AI đề xuất và người dùng tạo bộ sưu tập video theo chủ đề
- Xử lý thời gian thực: Hàng đợi bất đồng bộ, cập nhật tiến độ qua WebSocket
- Giao diện hiện đại: Xây dựng bằng React + TypeScript + Ant Design, hỗ trợ thiết bị di động
- Dễ dàng triển khai: Hỗ trợ Docker và cài đặt nhanh qua script
- Tích hợp Bilibili: Hỗ trợ đăng tải trực tiếp lên Bilibili (đang phát triển)
💡 Vì sao đáng chú ý
AutoClip khác biệt ở khả năng kết hợp toàn diện quy trình từ tải video, phân tích nội dung bằng AI đến cắt video và tạo bộ sưu tập — tất cả trong một giao diện duy nhất. Thay vì phải thực hiện thủ công từng bước, người dùng chỉ cần cung cấp liên kết video, hệ thống sẽ tự động xử lý và tạo ra các đoạn highlight chất lượng. Đặc biệt phù hợp cho những người tạo nội dung muốn nhanh chóng biến video dài thành nhiều đoạn ngắn hấp dẫn để chia sẻ trên mạng xã hội.