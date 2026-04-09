# MTEB - Massive Text Embedding Benchmark

## 1. MTEB là gì?

MTEB (Massive Text Embedding Benchmark) là bộ benchmark chuẩn hóa để đánh giá và so sánh các mô hình text embedding. Text embedding là kỹ thuật chuyển đổi văn bản (câu, đoạn) thành vector số để máy tính có thể xử lý và so sánh ngữ nghĩa.

Leaderboard công khai tại: https://huggingface.co/spaces/mteb/leaderboard

## 2. MTEB đánh giá những gì?

MTEB đánh giá mô hình trên **8 loại task**:

| Task | Mô tả | Ứng dụng thực tế |
|------|--------|-------------------|
| **Classification** | Phân loại văn bản vào danh mục | Phân tích sentiment, phát hiện spam |
| **Clustering** | Nhóm các văn bản tương tự | Phân nhóm khách hàng, loại bỏ trùng lặp |
| **Pair Classification** | Xác định quan hệ giữa 2 văn bản | Phát hiện duplicate, NLI |
| **Reranking** | Sắp xếp lại kết quả theo độ liên quan | Pipeline tìm kiếm |
| **Retrieval** | Tìm tài liệu liên quan cho query | RAG, semantic search, QA |
| **STS** | Đo độ tương đồng ngữ nghĩa 2 câu | Phát hiện paraphrase |
| **Summarization** | Đánh giá chất lượng tóm tắt | Tóm tắt tài liệu |
| **Bitext Mining** | Tìm câu tương ứng giữa 2 ngôn ngữ | Dịch thuật, dữ liệu song ngữ |

Metrics chính: Accuracy, Spearman correlation, nDCG@10, Pearson correlation (tùy task).

## 3. Cách đọc Leaderboard

- Điểm **overall** là trung bình của tất cả task → có thể gây hiểu lầm
- Một model mạnh ở retrieval nhưng yếu ở clustering sẽ bị kéo điểm trung bình xuống
- **Nên xem điểm theo task cụ thể** phù hợp với use case của mình
- Ví dụ: nếu làm RAG/search → ưu tiên xem điểm **Retrieval** và **STS**

## 4. Các model nổi bật (2025-2026)

| Model | Kích thước | License | Điểm mạnh |
|-------|-----------|---------|------------|
| Qwen3-Embedding-8B | 8B | Apache 2.0 | Đa ngôn ngữ, retrieval mạnh |
| bge-m3 (BAAI) | ~560M | MIT | Đa ngôn ngữ, hỗ trợ dense/sparse/multi-vector |
| stella_en_1.5B_v5 | 1.5B | MIT | Nhẹ, tốt cho English, hỗ trợ Matryoshka |
| embeddinggemma-300m | 300M | Apache 2.0 | Rất nhẹ, 100+ ngôn ngữ |
| llama-embed-nemotron-8b | 8B | Non-commercial | Đa ngôn ngữ, mạnh nhưng không dùng thương mại |

## 5. Quy trình nghiên cứu

### Bước 1: Xác định use case
- Mục đích: RAG, search, classification, clustering?
- Ngôn ngữ: English, Vietnamese, multilingual?
- Giới hạn tài nguyên: GPU, CPU-only, edge device?

### Bước 2: Lọc model trên leaderboard
- Lọc theo task phù hợp (ví dụ: Retrieval nếu làm RAG)
- Lọc theo ngôn ngữ nếu cần
- Xem xét kích thước model và license

### Bước 3: Chạy benchmark trên dữ liệu của bạn

```bash
pip install mteb sentence-transformers
```

```python
from sentence_transformers import SentenceTransformer
from mteb import MTEB

model = SentenceTransformer("BAAI/bge-m3")
evaluation = MTEB(tasks=["STSBenchmark"])
evaluation.run(model, output_folder="results/bge-m3")
```

### Bước 4: So sánh kết quả
- Chạy nhiều model trên cùng dataset
- So sánh metrics: MRR, nDCG, Spearman
- Đánh giá trên chính dữ liệu domain của bạn

### Bước 5: Cân nhắc thêm
- **Domain-specific models** nếu làm trong lĩnh vực chuyên biệt (y tế, tài chính, luật, code)
- **Matryoshka embeddings** nếu cần linh hoạt về kích thước vector
- **License** phù hợp nếu dùng thương mại

## 6. Tài liệu tham khảo

- Paper gốc MTEB: https://arxiv.org/html/2406.01607v1
- MMTEB (mở rộng đa ngôn ngữ): https://huggingface.co/papers/2502.13595
- Hướng dẫn chọn model: https://modal.com/blog/mteb-leaderboard-article
- Hướng dẫn thực hành: https://www.geeksforgeeks.org/artificial-intelligence/mteb-leaderboard/

## Phụ lục: Chi tiết các Task trong MTEB

| Task | Input | Output | Metric chính | Giải thích chi tiết |
|------|-------|--------|-------------|---------------------|
| **Classification** | Một đoạn văn bản | Nhãn phân loại (label) | Accuracy | Model tạo embedding cho văn bản, sau đó dùng classifier (thường là logistic regression) để gán nhãn. Đánh giá khả năng embedding giữ được đặc trưng phân biệt giữa các lớp. |
| **Clustering** | Tập hợp văn bản không có nhãn | Các cụm (clusters) | V-measure | Embedding được dùng để nhóm văn bản bằng thuật toán clustering (k-means). V-measure đo mức độ các cụm tạo ra khớp với nhóm thực tế. Không cần nhãn khi chạy, chỉ cần nhãn để đánh giá. |
| **Pair Classification** | Cặp 2 văn bản | Nhãn quan hệ (giống/khác, entailment/contradiction) | AP (Average Precision) | Tính cosine similarity giữa 2 embedding, dùng ngưỡng (threshold) để phân loại cặp. Đánh giá khả năng phân biệt quan hệ ngữ nghĩa giữa 2 câu. |
| **Reranking** | Query + danh sách tài liệu ứng viên | Danh sách được sắp xếp lại | MAP (Mean Average Precision) | Cho trước 1 query và N tài liệu, model tính similarity để sắp xếp lại thứ tự. Khác với Retrieval ở chỗ tập ứng viên đã được cho sẵn, chỉ cần xếp hạng lại. |
| **Retrieval** | Query | Top-K tài liệu liên quan từ corpus lớn | nDCG@10 | Task quan trọng nhất cho RAG/search. Model phải tìm đúng tài liệu từ corpus hàng nghìn-triệu documents. nDCG@10 đo chất lượng top 10 kết quả, có tính trọng số vị trí (kết quả đúng ở vị trí cao được thưởng nhiều hơn). |
| **STS (Semantic Textual Similarity)** | Cặp 2 câu | Điểm tương đồng (0-5) | Spearman correlation | Tính cosine similarity giữa 2 embedding, so sánh với điểm do con người đánh giá. Spearman đo tương quan thứ hạng — model không cần cho điểm chính xác, chỉ cần xếp hạng đúng thứ tự. |
| **Summarization** | Văn bản gốc + bản tóm tắt máy | Điểm chất lượng tóm tắt | Spearman correlation | So sánh embedding của bản tóm tắt máy với embedding của bản tóm tắt người. Đánh giá khả năng embedding nắm bắt nội dung chính của văn bản dài. |
| **Bitext Mining** | 2 tập văn bản ở 2 ngôn ngữ khác nhau | Các cặp câu tương ứng | F1 | Tìm câu có cùng nghĩa giữa 2 ngôn ngữ bằng cách so sánh embedding cross-lingual. Đánh giá khả năng đa ngôn ngữ — embedding của "Hello" (EN) phải gần với "Xin chào" (VI). |

### Ghi chú quan trọng

- **Retrieval** và **STS** là 2 task quan trọng nhất nếu bạn xây dựng hệ thống RAG hoặc semantic search.
- **Classification** và **Clustering** quan trọng nếu bạn cần phân loại hoặc tổ chức dữ liệu tự động.
- **Bitext Mining** chỉ relevant nếu bạn làm việc với dữ liệu đa ngôn ngữ.
- Một model có thể mạnh ở task này nhưng yếu ở task khác — không có model "tốt nhất cho mọi thứ".
