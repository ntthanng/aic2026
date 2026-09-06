# AIC 2026 - Preliminary Round 1 (Sơ tuyển 1) Context

## Nhiệm vụ
- Có 15 câu truy vấn: 12 KIS và 3 Q&A.
- Đặc biệt chú ý: `query-p1-8-kis` và `query-p1-14-kis` có nội dung gần như giống hệt nhau (Đầu bếp đặt nguyên liệu dạng thanh + hình hoa vào đĩa hấp). Cần xử lý cẩn thận trường hợp duplicate video hoặc 2 video khác nhau nhưng cảnh giống nhau.
- Các câu Q&A (3, 9, 15) yêu cầu đọc số từ hình ảnh (cân, biển báo, điểm trên bản đồ).

## Chiến lược giải quyết
- Đã bổ sung toàn bộ Pipeline vào file `code.ipynb`.
- **Retrieval Pipeline**: 
  - Dịch Query tiếng Việt -> tiếng Anh bằng `deep-translator`.
  - Encode câu truy vấn bằng CLIP `ViT-B/32`.
  - Build `Faiss IndexFlatIP` (Cosine similarity) để search embeddings tốc độ cao trên toàn bộ dữ liệu.
- **Mapping**:
  - Dùng `map-keyframes-aic25-b1` để ánh xạ chính xác `keyframe_id` (VD: `0001.jpg`) sang `frame_id` thực tế trong video gốc để đảm bảo $R-Score$ không bị mất điểm do sai frame.
- **Q&A Handling**:
  - Đã tích hợp pipeline gọi `Gemini 1.5 Flash` (qua `google-generativeai`) để trả lời tự động các câu hỏi cần VQA.
- **Submission**:
  - Code đã xử lý để output ra định dạng đúng: `<video_id>, <frame_id>` (KIS) và `<video_id>, <frame_id>, <answer>` (Q&A).

## Bài học / Ghi chú (Lessons Learned)
- Không dùng API nbformat trên local do có thể không cài sẵn thư viện, ưu tiên chỉnh sửa trực tiếp qua file `.ipynb` (JSON) khi thay đổi mã nguồn sổ tay.
- Khi search FAISS, cần đảm bảo thứ tự của file `.npy` vector khớp hoàn toàn với thứ tự của các keyframe trong `map-keyframes`.
