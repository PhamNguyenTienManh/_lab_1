# Ngày 1 — Bài Tập & Phản Ánh

## Nền Tảng LLM API | Phiếu Thực Hành

**Thời lượng:** 1:30 giờ  
**Cấu trúc:** Lập trình cốt lõi (60 phút) → Bài tập mở rộng (30 phút)

---

## Phần 1 — Lập Trình Cốt Lõi (0:00–1:00)

Chạy các ví dụ trong Google Colab tại: https://colab.research.google.com/drive/172zCiXpLr1FEXMRCAbmZoqTrKiSkUERm?usp=sharing

Triển khai tất cả TODO trong `template.py`. Chạy `pytest tests/` để kiểm tra tiến độ.

**Điểm kiểm tra:** Sau khi hoàn thành 4 nhiệm vụ, chạy:

```bash
python template.py
```

Bạn sẽ thấy output so sánh phản hồi của GPT-4o và GPT-4o-mini.

---

## Phần 2 — Bài Tập Mở Rộng (1:00–1:30)

### Bài tập 2.1 — Độ Nhạy Của Temperature

Gọi `call_openai` với các giá trị temperature 0.0, 0.5, 1.0 và 1.5 sử dụng prompt **"Hãy kể cho tôi một sự thật thú vị về Việt Nam."**

**Bạn nhận thấy quy luật gì qua bốn phản hồi?** (2–3 câu)

> Khi temperature tăng thì phản hồi sẽ trở nên đa dạng, sáng tạo và "đột biến" hơn. Giá trị thấp như 0 cho câu trả lời chắc chắn, nhất quán và ít bất ngờ, còn 1.5 thì có xu hướng tự do, có thể thêm chi tiết hoặc tự động mở rộng nội dung.

**Bạn sẽ đặt temperature bao nhiêu cho chatbot hỗ trợ khách hàng, và tại sao?**

> Em sẽ đặt temperature ở mức thấp, khoảng 0.2–0.5, để chatbot trả lời chính xác, đáng tin cậy và ít sinh nội dung không mong muốn. Với hỗ trợ khách hàng, ưu tiên sự ổn định và dễ hiểu hơn là sáng tạo quá mức.

---

### Bài tập 2.2 — Đánh Đổi Chi Phí

Xem xét kịch bản: 10.000 người dùng hoạt động mỗi ngày, mỗi người thực hiện 3 lần gọi API, mỗi lần trung bình ~350 token.

**Ước tính xem GPT-4o đắt hơn GPT-4o-mini bao nhiêu lần cho workload này:**

> Với công suất 10.000 người dùng × 3 lần gọi × 350 token = 10.500.000 token, GPT-4o tốn khoảng 105 USD và GPT-4o-mini tốn khoảng 6.3 USD. Vậy GPT-4o đắt hơn GPT-4o-mini khoảng 16.7 lần.

**Mô tả một trường hợp mà chi phí cao hơn của GPT-4o là xứng đáng, và một trường hợp GPT-4o-mini là lựa chọn tốt hơn:**

> GPT-4o xứng đáng khi cần chất lượng cao, phân tích ngữ cảnh sâu, tạo nội dung dài hoặc trả lời các câu hỏi phức tạp. GPT-4o-mini phù hợp cho các tác vụ tần suất cao, trả lời nhanh, phân loại hoặc chatbot đơn giản khi chi phí là ưu tiên hàng đầu.

---

### Bài tập 2.3 — Trải Nghiệm Người Dùng với Streaming

**Streaming quan trọng nhất trong trường hợp nào, và khi nào thì non-streaming lại phù hợp hơn?** (1 đoạn văn)

> Streaming quan trọng khi người dùng tương tác trực tiếp và cần thấy phản hồi ngay lập tức, đặc biệt với câu trả lời dài hoặc hội thoại thời gian thực. Non-streaming phù hợp hơn cho các tác vụ batch, báo cáo ngắn hoặc khi tính nhất quán và đơn giản quan trọng hơn trải nghiệm hiển thị dần dần.

## Danh Sách Kiểm Tra Nộp Bài

- [x] Tất cả tests pass: `pytest tests/ -v`
- [x] `call_openai` đã triển khai và kiểm thử
- [x] `call_openai_mini` đã triển khai và kiểm thử
- [x] `compare_models` đã triển khai và kiểm thử
- [x] `streaming_chatbot` đã triển khai và kiểm thử
- [x] `retry_with_backoff` đã triển khai và kiểm thử
- [x] `batch_compare` đã triển khai và kiểm thử
- [x] `format_comparison_table` đã triển khai và kiểm thử
- [x] `exercises.md` đã điền đầy đủ
- [x] Sao chép bài làm vào folder `solution` và đặt tên theo quy định
