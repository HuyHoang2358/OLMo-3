# Survey: Domain Taxonomy & Data Distribution trong Pretraining LLM

> Tài liệu khảo sát về cách các mô hình ngôn ngữ lớn nổi tiếng phân loại, gán nhãn domain và phân bổ dữ liệu qua từng giai đoạn huấn luyện.

---

## Mục lục

1. [Tổng quan](#1-tổng-quan)
2. [OLMo 3 / Dolma 3 (AI2)](#2-olmo-3--dolma-3-ai2)
3. [LLaMA 3 / 3.1 (Meta)](#3-llama-3--31-meta)
4. [DeepSeek-V3 (DeepSeek)](#4-deepseek-v3-deepseek)
5. [Qwen 2.5 (Alibaba)](#5-qwen-25-alibaba)
6. [GPT-4 (OpenAI)](#6-gpt-4-openai)
7. [Dolma 1.7 (AI2 - phiên bản trước)](#7-dolma-17-ai2---phiên-bản-trước)
8. [So sánh tổng hợp](#8-so-sánh-tổng-hợp)
9. [Chiến lược Data Mixing](#9-chiến-lược-data-mixing)
10. [Tài liệu tham khảo](#10-tài-liệu-tham-khảo)

---

## 1. Tổng quan

Việc lựa chọn và phân bổ dữ liệu theo domain là yếu tố then chốt quyết định chất lượng mô hình ngôn ngữ lớn. Các lab hàng đầu đều chia dữ liệu pretraining thành các nhóm domain chính và tối ưu tỷ lệ trộn (mixing ratio) qua từng giai đoạn huấn luyện.

### Các domain phổ biến trong pretraining LLM:

| Domain | Mô tả | Nguồn dữ liệu điển hình |
|--------|--------|--------------------------|
| **Web Text** | Văn bản crawl từ internet, đã lọc chất lượng | Common Crawl, C4, FineWeb, DCLM |
| **Code** | Mã nguồn từ nhiều ngôn ngữ lập trình | GitHub, StackOverflow, The Stack |
| **Math** | Dữ liệu toán học, bao gồm cả synthetic | GSM8K, MATH, OpenWebMath, synthetic |
| **Science/Academic** | Bài báo khoa học, tài liệu học thuật | arXiv, Semantic Scholar, PubMed, PDF crawl |
| **Books** | Sách điện tử | Project Gutenberg, Books3 |
| **Encyclopedia** | Bách khoa toàn thư | Wikipedia (đa ngôn ngữ) |
| **Conversational/QA** | Dữ liệu hội thoại, hỏi đáp | Reddit, StackExchange, FLAN |
| **Multilingual** | Dữ liệu đa ngôn ngữ ngoài tiếng Anh | CC-100, OPUS, CulturaX |
| **Instruction/Structured** | Dữ liệu có cấu trúc instruction-response | FLAN, instruction datasets |

### Các giai đoạn huấn luyện chính:

```mermaid
flowchart LR
    A["Pretraining (Bulk data)"] --> B["Midtraining (Targeted)"]
    B --> C["Context Extension (Long docs)"]
    C --> D["Post-training (SFT/RLHF)"]

    %% Color styling
    classDef pre fill:#E3F2FD,stroke:#1E88E5,color:#0D47A1
    classDef mid fill:#E8F5E9,stroke:#43A047,color:#1B5E20
    classDef ctx fill:#FFF3E0,stroke:#FB8C00,color:#E65100
    classDef post fill:#F3E5F5,stroke:#8E24AA,color:#4A148C

    class A pre
    class B mid
    class C ctx
    class D post
```

---

## 2. OLMo 3 / Dolma 3 (AI2)

**Nguồn:** OLMo 3 Technical Report (arXiv:2512.13961, Dec 2025) — Fully open, mọi dữ liệu và code đều công khai.

### 2.1 Dolma 3 Pool & Mix

- **Dolma 3 Pool**: ~9T tokens từ nhiều nguồn đa dạng (web, academic, code, v.v.)
- **Dolma 3 Mix**: ~5.9-6T tokens được chọn lọc từ pool cho pretraining, với tỷ lệ code và math cao hơn các phiên bản Dolma trước

### 2.2 Domain Taxonomy

Dolma 3 phân chia dữ liệu thành các nhóm theo type:

| Nhóm | Mô tả |
|------|--------|
| **Web** | Dữ liệu web đã lọc chất lượng (chiếm phần lớn) |
| **Code** | Mã nguồn từ nhiều ngôn ngữ lập trình (~25% tổng mix) |
| **Academic PDF** | 238M unique PDFs, knowledge cutoff Dec 2024, xử lý bằng OlmOCR |
| **Math** | Dữ liệu toán học (bao gồm synthetic) |
| **StackEdu** | Dữ liệu giáo dục từ StackExchange |
| **Wikipedia** | Bách khoa toàn thư đa ngôn ngữ |

### 2.3 Chiến lược Mixing

- Sử dụng **swarm optimization** để tìm tỷ lệ trộn tối ưu:
  1. Random sample nhiều mixtures (5× số data sources)
  2. Train proxy model 30M params trên 3B tokens mỗi mixture
  3. Evaluate trên Base Easy suite
  4. Fit generalized linear model dự đoán performance
  5. Search tối ưu dưới ràng buộc token budget
- **Conditional mixing**: khi data sources thay đổi, không cần re-run toàn bộ, chỉ tối ưu phần mới
- **Quality-aware upsampling**: dữ liệu chất lượng cao nhất được lặp lại ~7× trong training
- Code mix: tổng tỷ lệ code cố định ~25%, tối ưu mixture ngôn ngữ lập trình bên trong

### 2.4 Phân bổ theo giai đoạn

| Giai đoạn | Tokens | Đặc điểm dữ liệu |
|-----------|--------|-------------------|
| **Pretraining** | ~6T | Dolma 3 Mix: web + code (25%) + math + academic PDF + wiki. Không dùng structured data |
| **Midtraining** | 100B | Dolma 3 Dolmino Mix: targeted data, bao gồm instruction & thinking data (text format, không template). Có trộn pretraining data để tránh drift |
| **Long Context** | 50-100B | Dolma 3 Longmino Mix: 34% long context (PDF + synthetic) + 66% short context từ midtraining |
| **Post-training** | - | SFT: ~2.3M examples (Dolci Think SFT). DPO + RLVR |

### 2.5 Phát hiện quan trọng

- Tối ưu data mix tự nhiên học được up-weight STEM data và ưu tiên Python trong code
- Midtraining có trade-off rõ ràng giữa các domain: tăng math/code → giảm domain khác
- Instruction/thinking data trong midtraining có lợi gần như toàn diện trên benchmarks
- Structured data (QA pairs, chat template) được giữ riêng cho midtraining, không đưa vào pretraining

---

## 3. LLaMA 3 / 3.1 (Meta)

**Nguồn:** "The Llama 3 Herd of Models" (arXiv:2407.21783, Jul 2024) — Open weights, không công khai data.

### 3.1 Tổng quan dữ liệu

- **Tổng tokens pretraining**: ~15T tokens (gấp ~7× so với LLaMA 2)
- **Nguồn**: publicly available sources
- **Code**: gấp 4× so với LLaMA 2
- **Multilingual**: >5% dữ liệu là non-English, covering >30 ngôn ngữ

### 3.2 Domain Categories (ước tính từ thông tin công khai)

| Domain | Đặc điểm |
|--------|----------|
| **Web Text** | Chiếm phần lớn, lọc qua nhiều pipeline: heuristic filters, NSFW filters, semantic dedup, text classifiers |
| **Code** | Tăng đáng kể so với LLaMA 2 (4× more code) |
| **Multilingual** | >5% non-English, >30 languages |
| **Knowledge** | Wikipedia, books, academic sources |

### 3.3 Data Pipeline

- Heuristic filters
- NSFW filters
- Semantic deduplication
- Text classifiers để đánh giá chất lượng
- Experiments để chọn best data mix

### 3.4 Phân bổ theo giai đoạn

| Giai đoạn | Đặc điểm |
|-----------|----------|
| **Pretraining** | ~15T tokens, next-token prediction, context 8K |
| **Annealing** | Tăng tỷ lệ high-quality data trong giai đoạn cuối pretraining khi learning rate decay |
| **Long Context** | Mở rộng context lên 128K tokens |
| **Post-training** | SFT + RLHF, rejection sampling |

### 3.5 Lưu ý

Meta không công khai chi tiết tỷ lệ phân bổ domain cụ thể. Thông tin trên được tổng hợp từ technical report và các nguồn phân tích bên ngoài.

---

## 4. DeepSeek-V3 (DeepSeek)

**Nguồn:** DeepSeek-V3 Technical Report (arXiv:2412.19437, Dec 2024)

### 4.1 Tổng quan dữ liệu

- **Tổng tokens pretraining**: 14.8T tokens
- **Kiến trúc**: MoE (671B total, 37B activated)
- **Chi phí training**: chỉ $5.576M (2.788M H800 GPU hours)

### 4.2 Domain Composition

DeepSeek-V3 mô tả dữ liệu là "diverse and high-quality" nhưng không công khai chi tiết tỷ lệ domain. Từ technical report:

- So với DeepSeek-V2: **tăng tỷ lệ mathematical và programming samples**
- **Mở rộng multilingual coverage** ngoài English và Chinese
- Sử dụng **Fill-in-Middle (FIM)** strategy với tỷ lệ 0.1 cho code data
- Tokenizer: Byte-level BPE, 128K vocabulary, tối ưu multilingual compression

### 4.3 Data Processing

- Tối ưu pipeline giảm redundancy, duy trì diversity
- Document packing cho data integrity
- Không dùng cross-sample attention masking

### 4.4 Phân bổ theo giai đoạn

| Giai đoạn | Tokens/Chi phí | Đặc điểm |
|-----------|---------------|----------|
| **Pretraining** | 14.8T tokens, 2664K GPU hours | Diverse + high-quality, FIM cho code |
| **Context Extension** | 2 phases: 4K→32K→128K, 119K GPU hours | YaRN, 1000 steps mỗi phase |
| **Post-training** | SFT + RL, 5K GPU hours | Distill từ DeepSeek-R1 |

### 4.5 Learning Rate Schedule

```
Phase 1: Warmup 0 → 2.2e-4 (2K steps)
Phase 2: Constant 2.2e-4 (đến 10T tokens)
Phase 3: Cosine decay → 2.2e-5 (4.3T tokens)
Phase 4: Constant 2.2e-5 (333B tokens)
Phase 5: Constant 7.3e-6 (167B tokens cuối)
```

### 4.6 Đặc điểm nổi bật

- Expert specialization: MoE experts tự nhiên chuyên biệt hóa theo domain (web, code, math) khi dùng auxiliary-loss-free balancing
- Batch-wise load balance cho phép experts linh hoạt hơn trong việc specialize theo domain

---

## 5. Qwen 2.5 (Alibaba)

**Nguồn:** Qwen2.5 Technical Report (arXiv:2412.15115, Dec 2024)

### 5.1 Tổng quan dữ liệu

- **Tổng tokens pretraining**: 7T → 18T tokens (tùy model size)
- Lọc và scoring bằng previous Qwen model checkpoints
- Hỗ trợ đa ngôn ngữ mạnh

### 5.2 Domain Categories

| Domain | Đặc điểm |
|--------|----------|
| **General Knowledge** | Web text đã lọc chất lượng cao |
| **Code** | Tăng cường đáng kể, có Qwen2.5-Coder chuyên biệt |
| **Mathematics** | Tăng cường, có Qwen2.5-Math chuyên biệt |
| **Multilingual** | Hỗ trợ >29 ngôn ngữ |
| **Science** | Dữ liệu khoa học và kỹ thuật |

### 5.3 Data Processing

- **Meticulous data cleaning**: lọc chất lượng kỹ lưỡng
- **Scalable synthetic data generation**: tạo dữ liệu tổng hợp quy mô lớn cho code và math
- **Balanced data mixing**: cân bằng giữa các domain
- Sử dụng previous Qwen checkpoints để scoring và filtering

### 5.4 Phân bổ theo giai đoạn

| Giai đoạn | Đặc điểm |
|-----------|----------|
| **Pretraining** | 7-18T tokens, tối ưu cho general knowledge, code, math |
| **Post-training** | SFT + RLHF nâng cao |

### 5.5 Đặc điểm nổi bật

- Qwen2.5-Coder: tiếp tục pretrain thêm 5.5T tokens code trên nền Qwen2.5
- Synthetic data đóng vai trò quan trọng trong việc nâng cao khả năng code và math
- Alibaba không công khai chi tiết tỷ lệ domain cụ thể

---

## 6. GPT-4 (OpenAI)

**Nguồn:** GPT-4 Technical Report (arXiv:2303.08774, Mar 2023)

### 6.1 Tổng quan

- OpenAI **không công khai** bất kỳ thông tin chi tiết nào về dữ liệu training
- Technical report tập trung vào capabilities và safety, không mô tả data composition
- Được biết sử dụng mix of publicly available data và data licensed từ third-party providers

### 6.2 Ước tính từ nguồn bên ngoài

Dựa trên các phân tích và leak không chính thức:

| Domain | Ước tính |
|--------|----------|
| **Web Text** | Chiếm phần lớn (Common Crawl filtered) |
| **Code** | Đáng kể (GitHub, StackOverflow) |
| **Books** | Có sử dụng |
| **Academic** | Có sử dụng |
| **Wikipedia** | Có sử dụng |
| **Conversational** | Reddit, forums |

### 6.3 Lưu ý quan trọng

GPT-4 là mô hình closed-source điển hình — không có thông tin chính thức về data composition. Mọi ước tính đều dựa trên suy luận và không nên coi là chính xác.

---

## 7. Dolma 1.7 (AI2 - phiên bản trước)

**Nguồn:** "Dolma: an Open Corpus of Three Trillion Tokens" (arXiv:2402.00159, ACL 2024)

### 7.1 Domain Taxonomy chi tiết

Dolma 1.7 là một trong những bộ dữ liệu open đầu tiên có taxonomy rõ ràng:

| Domain | Tokens | Tỷ lệ | Nguồn |
|--------|--------|--------|-------|
| **Common Crawl** | ~2T | ~67% | Web text filtered |
| **The Stack** | ~210B | ~7% | Code (GitHub) |
| **C4** | ~190B | ~6.3% | Cleaned web text |
| **Reddit** | ~89B | ~3% | Conversations |
| **PeS2o** | ~70B | ~2.3% | Academic papers (Semantic Scholar) |
| **Project Gutenberg** | ~5B | ~0.2% | Books |
| **Wikipedia/Wikibooks** | ~4B | ~0.1% | Encyclopedia |

Tổng: ~3T tokens

### 7.2 So sánh Dolma 1.7 → Dolma 3

| Khía cạnh | Dolma 1.7 | Dolma 3 |
|-----------|-----------|---------|
| Tổng tokens (pool) | ~3T | ~9T |
| Tổng tokens (mix) | ~2.3T | ~6T |
| Code ratio | ~7% | ~25% |
| Academic PDF | PeS2o (~2.3%) | 238M PDFs (tăng đáng kể) |
| Math | Không tách riêng | Tách riêng, tăng cường |
| Quality filtering | Basic | Quality-aware upsampling |
| Mixing strategy | Manual | Swarm optimization |

---

## 8. So sánh tổng hợp

### 8.1 Quy mô dữ liệu

| Mô hình | Tổng Tokens | Năm | Open Data? |
|---------|-------------|-----|------------|
| **OLMo 3** | ~6T (mix) / 9T (pool) | 2025 | ✅ Fully open |
| **LLaMA 3.1** | ~15T | 2024 | ❌ Closed |
| **DeepSeek-V3** | 14.8T | 2024 | ❌ Closed |
| **Qwen 2.5** | 7-18T | 2024 | ❌ Closed |
| **GPT-4** | Không công khai | 2023 | ❌ Closed |
| **Dolma 1.7** | ~3T | 2024 | ✅ Fully open |

### 8.2 Domain Emphasis (xu hướng chung)

| Mô hình | Web | Code | Math | Science | Multilingual |
|---------|-----|------|------|---------|-------------|
| **OLMo 3** | Cao | ~25% | Tăng cường | 238M PDFs | Có |
| **LLaMA 3.1** | Cao | 4× LLaMA 2 | Có | Có | >5% non-EN |
| **DeepSeek-V3** | Cao | Tăng vs V2 | Tăng vs V2 | Có | EN+CN+ |
| **Qwen 2.5** | Cao | Rất mạnh | Rất mạnh | Có | >29 langs |
| **GPT-4** | Cao | Đáng kể | Có | Có | Đa ngôn ngữ |

### 8.3 Giai đoạn huấn luyện

| Mô hình | Pretraining | Midtraining/Annealing | Context Extension | Post-training |
|---------|-------------|----------------------|-------------------|---------------|
| **OLMo 3** | 6T tokens | 100B tokens (Dolmino) | 50-100B tokens | SFT→DPO→RLVR |
| **LLaMA 3.1** | 15T tokens | Annealing phase | 128K extension | SFT→RLHF |
| **DeepSeek-V3** | 14.8T tokens | - | 4K→32K→128K | SFT→RL (distill R1) |
| **Qwen 2.5** | 7-18T tokens | - | Có | SFT→RLHF |

---

## 9. Chiến lược Data Mixing

### 9.1 Các phương pháp tìm tỷ lệ trộn tối ưu

| Phương pháp | Mô tả | Sử dụng bởi |
|-------------|--------|-------------|
| **Swarm Optimization** | Random sample mixtures → train proxy models → fit GLM → optimize | OLMo 3 |
| **RegMix** | Train nhiều small models trên các mixtures khác nhau, dùng regression dự đoán | Nghiên cứu chung |
| **Scaling Laws** | Dự đoán performance ở scale lớn từ experiments nhỏ | LLaMA, DeepSeek |
| **BiMix** | Bivariate data mixing law mô hình joint scaling | Nghiên cứu chung |
| **Manual/Heuristic** | Dựa trên kinh nghiệm và ablation studies | Hầu hết các lab |
| **Microannealing** | Lightweight training runs để ablate từng data source | OLMo 3 (midtraining) |

### 9.2 Xu hướng chung trong data mixing

1. **Tăng code và math**: Tất cả các mô hình thế hệ mới đều tăng đáng kể tỷ lệ code và math
2. **Quality over quantity**: Chuyển từ "càng nhiều càng tốt" sang lọc chất lượng kỹ lưỡng
3. **Synthetic data**: Ngày càng quan trọng, đặc biệt cho math và code
4. **Multi-stage training**: Phân bổ dữ liệu khác nhau cho từng giai đoạn
5. **Domain-specific upsampling**: Dữ liệu chất lượng cao được lặp lại nhiều lần
6. **Scale-dependent mixing**: Tỷ lệ trộn tối ưu phụ thuộc vào quy mô mô hình

### 9.3 Bài học từ OLMo 3 (nguồn mở, có sở cứ rõ ràng)

- **Pretraining**: Chỉ dùng data sources đủ lớn để tạo impact. Structured data (QA, chat) giữ cho midtraining
- **Midtraining**: Distributed feedback loop — test song song nhiều data sources, tích hợp dần
- **Trade-offs**: Tăng math/code trong midtraining → giảm performance domain khác
- **Model merging**: Merge checkpoints cải thiện performance ở mọi giai đoạn
- **Instruction data trong midtraining**: Có lợi gần như toàn diện, ngay cả trước post-training

---

## 10. Tài liệu tham khảo

### Papers chính

1. **OLMo 3** — Team OLMo (2025). "OLMo 3." arXiv:2512.13961. https://arxiv.org/abs/2512.13961
2. **Dolma** — Soldaini et al. (2024). "Dolma: an Open Corpus of Three Trillion Tokens for Language Model Pretraining Research." ACL 2024. arXiv:2402.00159. https://arxiv.org/abs/2402.00159
3. **LLaMA 3** — AI@Meta (2024). "The Llama 3 Herd of Models." arXiv:2407.21783. https://arxiv.org/abs/2407.21783
4. **DeepSeek-V3** — DeepSeek-AI (2024). "DeepSeek-V3 Technical Report." arXiv:2412.19437. https://arxiv.org/abs/2412.19437
5. **Qwen 2.5** — Qwen Team (2024). "Qwen2.5 Technical Report." arXiv:2412.15115. https://arxiv.org/abs/2412.15115
6. **GPT-4** — OpenAI (2023). "GPT-4 Technical Report." arXiv:2303.08774. https://arxiv.org/abs/2303.08774

### Papers về Data Mixing

7. **RegMix** — Liu et al. (2024). "RegMix: Data Mixture as Regression for Language Model Pre-training." arXiv:2407.01492
8. **BiMix** — (2024). "Bivariate Data Mixing Law for Language Model Pretraining." arXiv:2405.14908
9. **Scaling Data Mixing** — (2025). "Scaling Data Mixing via Model Merging for Large Language Model Pre-training." arXiv:2602.00747
10. **Aioli** — (2024). "A unified optimization framework for language model data mixing." arXiv:2411.05735
11. **DataDecide** — AI2 (2025). "DataDecide: data recipes for pretraining." https://huggingface.co/datasets/allenai/DataDecide-data-recipes

### Blog posts & Analyses

12. Cameron R. Wolfe (2025). "OLMo 3 and the Open LLM Renaissance." https://cameronrwolfe.substack.com/p/olmo-3
13. Simon Willison (2025). "OLMo 3 is a fully open LLM." https://simonwillison.net/2025/Nov/22/olmo-3/
14. Emergent Mind. "Qwen2.5-Instruct Models Overview." https://api.emergentmind.com/topics/qwen2-5-instruct-models

### Datasets (Open)

15. **Dolma 3 Pool**: https://huggingface.co/datasets/allenai/dolma3_pool
16. **Dolma 3 Mix**: https://huggingface.co/datasets/allenai/dolma3_mix-6T-1025
17. **Dolma 3 Dolmino Mix** (midtraining): https://huggingface.co/datasets/allenai/dolma3_dolmino_mix-100B-1125
18. **Dolma 3 Longmino Pool** (long context): https://huggingface.co/datasets/allenai/dolma3_longmino_pool

---

> **Ghi chú**: Tài liệu này tổng hợp từ các technical reports chính thức và phân tích công khai. Đối với các mô hình closed-source (GPT-4, LLaMA, Qwen, DeepSeek), thông tin về data composition có thể không đầy đủ do không được công khai. OLMo 3 / Dolma 3 là nguồn tham khảo đáng tin cậy nhất do tính fully-open của dự án.
