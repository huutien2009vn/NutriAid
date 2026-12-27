# NutriAid

Trợ lý dinh dưỡng cá nhân sử dụng AI, được giới thiệu trong hồ sơ dự án **Vietnam AI Contest 2025**.

## Giới thiệu

NutriAid hướng tới việc đơn giản hóa theo dõi sức khỏe và chế độ ăn hằng ngày. Ứng dụng hỗ trợ lựa chọn món ăn, lập kế hoạch bữa ăn và theo dõi tiến trình dựa trên thông tin và mục tiêu cá nhân.

Thông tin dưới đây được tóm tắt từ tài liệu đề xuất dự án tháng 11/2025. Các tính năng và công nghệ phản ánh mô tả trong tài liệu, chưa được kiểm chứng từ mã nguồn trong repository này.

## Tính năng được mô tả

- **Hồ sơ sức khỏe** — lưu thông tin cá nhân, mục tiêu, tiền sử sức khỏe và dị ứng, hỗ trợ tính BMI và BMR.
- **Nhật ký hằng ngày** — ghi nhận thức ăn, nước uống, cân nặng, giấc ngủ, số bước, hoạt động và tâm trạng.
- **Gợi ý công thức** — tạo công thức từ nguyên liệu nhập bằng văn bản hoặc hình ảnh, kết hợp bộ lọc như loại bữa ăn, chế độ ăn, thời gian nấu và lượng calo.
- **Phân tích thực phẩm** — dùng AI phân tích hình ảnh để ước tính calo và các chất dinh dưỡng đa lượng.
- **Trợ lý nấu ăn bằng giọng nói** — hướng dẫn từng bước và trả lời câu hỏi liên quan đến công thức.
- **Lập kế hoạch bữa ăn** — lưu công thức yêu thích, xây dựng thực đơn tuần và tạo danh sách mua sắm theo nguyên liệu.
- **Báo cáo và biểu đồ** — tổng hợp dữ liệu hằng ngày và hằng tuần, hiển thị biểu đồ và đưa ra gợi ý cá nhân hóa.

Các kết quả phân tích và gợi ý từ AI chỉ mang tính tham khảo. Người dùng nên tham khảo chuyên gia y tế hoặc dinh dưỡng khi cần tư vấn phù hợp với tình trạng sức khỏe.

## Công nghệ theo tài liệu đề xuất

- HTML, CSS và TypeScript cho giao diện và xử lý ứng dụng web.
- Capacitor để đóng gói ứng dụng web thành ứng dụng di động và truy cập camera.
- Google Gemini API cho các chức năng AI. Tài liệu nêu Gemini 2.5 Pro và Gemini TTS.
- Web Speech API cho nhập liệu bằng giọng nói, Chart.js cho biểu đồ.
- `localStorage` để lưu dữ liệu như hồ sơ, nhật ký, công thức và kế hoạch bữa ăn trên thiết bị.

## Tình trạng repository và cài đặt

Nhánh `main` hiện có README và chưa có mã nguồn ứng dụng. Vì vậy, repository này chưa cung cấp các bước cài đặt, cấu hình API hoặc chạy ứng dụng. Thông tin trong tài liệu đề xuất chưa xác nhận được tình trạng triển khai hiện tại.

## Hướng phát triển được đề xuất

Tài liệu đề cập khả năng kết nối thiết bị đeo, tích hợp dịch vụ y tế, mở rộng hỗ trợ dinh dưỡng, xây dựng cộng đồng và cải thiện khả năng tiếp cận.

## Nhóm thực hiện

- Phạm Hữu Tiến
- Phan Thiên Bảo

Theo tài liệu đề xuất, nhóm thuộc Trường THPT Chuyên Thoại Ngọc Hầu và tham gia Vietnam AI Contest 2025.
