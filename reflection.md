# 1. Role cụ thể trong nhóm (không viết chung chung "thành viên")
Phụ trách làm sản phẩm demo, thiết kế UI, thiết kế tính năng và trình bày bản demo sản phẩm.

# 2. Phần phụ trách cụ thể (liệt kê 2-3 đóng góp có output rõ)
Làm UI, thiết kế architecture và UX, tìm nguồn data, viết system prompt, làm prototype demo; đề xuất bổ sung tool viết lại query dựa trên memory; quản lý UX và thiết kế test case cho sản phẩm. Output: `bot/handlers/`, `app.py`, `.chainlit/config.toml`, `public/theme.json`

# 3. SPEC phần nào mạnh nhất, phần nào yếu nhất? Vì sao?
SPEC mạnh nhất ở pain point: UI trên web quá phức tạp và nhiều ngách, không thể hiện được thông tin quan trọng, không tập trung một chỗ. Yếu nhất ở chỗ crawl data trên Facebook về (tri thức cộng đồng) mà không có use case thực tế, chất lượng khá kém, không thực sự hữu dụng.

# 4. Đóng góp cụ thể khác với mục 2 (ví dụ: test prompt, debug, support)
Debug các lỗi liên quan đến chainlit, sửa câu chào ban đầu khi vào chat, đề xuất tool viết lại câu hỏi dựa trên memory.

# 5. 1 điều học được trong hackathon mà trước đó chưa biết
Có thể dễ dàng làm speech-to-text qua API bằng wit.ai; chainlit có hỗ trợ gửi feedback; LLM có thể tự reasoning để hỏi multiturn mà không cần prompt hướng dẫn.

# 6. Nếu làm lại, đổi gì? (phải cụ thể, không viết "cố gắng hơn")
Tự vibe coding UI xịn hơn, prompt kỹ hơn logic gọi tool đăng ký làm tài xế, giảm top_p để tránh gọi tool khi không cần thiết, thiết kế luồng cho phép thoát ra khi đang điền form.

# 7. AI giúp gì? AI sai/mislead ở đâu? (bắt buộc nêu cả hai mặt)
AI rất tốt khi giúp khám phá các tính năng mình chưa từng biết của chainlit, nhưng đã sai khi chỉ mình set avatar cho agent - mình chỉ có thể làm được phần đó nhờ đọc doc của nhà phát triển và tham khảo dự án của mình trước đây.
