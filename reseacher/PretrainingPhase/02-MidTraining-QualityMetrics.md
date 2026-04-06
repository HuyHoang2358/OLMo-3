# Bộ chỉ tiêu đánh giá dữ liệu Mid-training (Stage 2)

> Phiên bản đã review, chỉnh sửa và bổ sung dựa trên bộ chỉ tiêu gốc của nhóm + đối chiếu với research từ OLMo-3, SmolLM2, Llama 3, Qwen 3, và survey Mid-Training of LLMs (Mo et al., 2025).

---

## PHẦN 1: ĐÁNH GIÁ BỘ CHỈ TIÊU GỐC CỦA NHÓM

### Tổng quan

Bộ gốc có 10 chỉ tiêu. Sau review:
- **5 chỉ tiêu giữ nguyên** (chỉnh nhẹ KPI)
- **5 chỉ tiêu cần chỉnh sửa** (KPI sai hoặc thiếu sở cứ)
- **6 chỉ tiêu cần bổ sung** (thiếu hoàn toàn — M11-M16)
- **4 chỉ tiêu D-Logic bổ sung** (nhóm riêng đo cấu trúc suy luận — D17-D20)

### Chi tiết đánh giá từng chỉ tiêu gốc

| STT | Chỉ tiêu gốc | Đánh giá | Vấn đề | Hành động |
|-----|-------------|----------|--------|-----------|
| 1 | Định dạng & mã hóa | ✅ Giữ | OK | Giữ nguyên |
| 2 | Ngôn ngữ (LangID) | ⚠️ Chỉnh | Threshold 0.85 quá cao → loại mất code comments, mixed-language STEM | Hạ xuống 0.65, thêm bypass cho code |
| 3 | Độ sạch Text/Noise | ⚠️ Chỉnh | 99% quá strict → loại mất markdown formatting, LaTeX delimiters | Hạ xuống 95%, exempt code/math |
| 4 | Perplexity | ❌ Sai KPI | PPL ≤ 50-80 quá thấp. FineWeb/CCNet dùng range 100-1000. PPL 50 = text cực kỳ predictable (boilerplate) | Chỉnh thành 30-500, phân biệt theo domain |
| 5 | Deduplication | ⚠️ Chỉnh | "Exact 0%" đúng. "Fuzzy < 5%" quá strict cho mid-training (cần moderate repetition) | Fuzzy < 10%, cho phép repeat 2-3x cho HQ data |
| 6 | Stop-word & Ký tự | ✅ Giữ | OK cho text. Đúng khi bypass code/math | Giữ nguyên |
| 7 | Độ dài văn bản | ⚠️ Chỉnh | 500 tokens quá thấp cho mid-training reasoning traces | Tối thiểu 200 tokens (short QA), ưu tiên > 1000 tokens |
| 8 | An toàn (Safety) | ⚠️ Chỉnh | "0% PII, 0% toxic" là lý tưởng nhưng không thực tế. Cần tolerance cho y tế/pháp luật | PII < 0.01%, Toxic < 1% sau filter |
| 9 | Fluency | ✅ Giữ | OK | Giữ, bổ sung sở cứ |
| 10 | Verifiable | ✅ Giữ | Rất tốt, ít nhóm có chỉ tiêu này | Giữ, bổ sung chi tiết |

### Chỉ tiêu thiếu (cần bổ sung)

| # | Chỉ tiêu thiếu | Tại sao quan trọng |
|---|---------------|-------------------|
| 11 | Benchmark Lift (Microannealing) | Không đo được giá trị thực tế của data source → không biết data nào nên giữ/bỏ |
| 12 | Synthetic Data Governance | Nhóm cho phép 80-100% synthetic ở chỉ tiêu 10 nhưng không có rule chống model collapse |
| 13 | Distributional Continuity | Thiếu → risk catastrophic forgetting khi mid-training data quá khác pretraining |
| 14 | Domain Mix Ratio | Không kiểm soát tỷ lệ code/math/web/instruction → mất cân bằng |
| 15 | Decontamination | Hoàn toàn thiếu → benchmark results không đáng tin |
| 16 | GZIP/Compression Quality (cho long reasoning) | Thiếu filter cho reasoning traces dài bị repetitive |
| **D17** | **Step Completeness (Đầy đủ bước suy luận)** | Trace có đáp án đúng nhưng nhảy bước → model học "đáp án" không học "cách suy luận" |
| **D18** | **Logical Coherence (Nhất quán logic)** | Trace tự mâu thuẫn → model học pattern hallucination |
| **D19** | **Reasoning Depth (Độ sâu suy luận)** | Dataset toàn shallow reasoning (1-2 bước) → model không học được problem decomposition |
| **D20** | **Reasoning Type Diversity (Đa dạng kiểu suy luận)** | Chỉ có 1 kiểu suy luận (deductive) → model yếu ở inductive, causal, counterfactual |

---

## PHẦN 2: BỘ CHỈ TIÊU ĐÃ CHỈNH SỬA VÀ BỔ SUNG


### M01. Định dạng và mã hóa ✅ (giữ nguyên)

| Hạng mục | Nội dung |
|----------|---------|
| **Phương pháp** | Script kiểm tra Schema & Encoding (unicodedata, chardet) |
| **KPI** | 100% UTF-8 NFC. Code/Toán chuẩn Markdown/LaTeX. 100% JSONL |
| **Synthetic** | N/A |
| **Audit** | Kiểm tra ngẫu nhiên 0.1% mẫu |
| **Sở cứ** | Dolma 3 schema: mọi document đều JSONL với fields id, text, source, metadata [1] |

---

### M02. Ngôn ngữ (LangID) ⚠️ CHỈNH

| Hạng mục | Gốc | Chỉnh sửa | Lý do |
|----------|-----|-----------|-------|
| **Threshold** | > 0.85 | **≥ 0.65 cho text, bypass cho code/math** | FineWeb dùng 0.65 [2]. Code chứa mixed-language comments. Threshold 0.85 loại mất ~30% STEM content hợp lệ |

| Hạng mục | Nội dung |
|----------|---------|
| **Phương pháp** | fastText lid.176.bin |
| **KPI** | Text tự nhiên: confidence ≥ 0.65. Code: bypass LangID (chỉ check comments nếu có). Math/LaTeX: bypass |
| **Synthetic** | N/A |
| **Audit** | Sample 200 docs ở vùng biên (0.6-0.7) → human review |
| **Sở cứ** | FineWeb: fastText threshold 0.65 [2]. Dolma: threshold cho English corpus [3] |

---

### M03. Độ sạch Text/Noise ⚠️ CHỈNH

| Hạng mục | Gốc | Chỉnh sửa | Lý do |
|----------|-----|-----------|-------|
| **KPI** | > 99% | **≥ 95% cho text, ≥ 90% cho code/math** | 99% loại mất markdown headers, LaTeX delimiters, code formatting. Mid-training data có cấu trúc phức tạp hơn pretraining |

| Hạng mục | Nội dung |
|----------|---------|
| **Phương pháp** | Tỷ lệ clean text / (clean text + noise chars) sau strip HTML/boilerplate |
| **KPI** | Text: ≥ 95%. Code: ≥ 90%. Math/LaTeX: ≥ 90% |
| **Synthetic** | N/A |
| **Audit** | Đánh giá 1% để kiểm tra toàn vẹn đoạn văn |
| **Sở cứ** | RefinedWeb: trafilatura extraction + heuristic cleaning [4] |

---

### M04. Perplexity (PPL) ❌ CHỈNH LỚN

| Hạng mục | Gốc | Chỉnh sửa | Lý do |
|----------|-----|-----------|-------|
| **KPI** | ≤ 50-80 | **30 < PPL < 500 (text). Bypass code/math** | PPL ≤ 50 = text cực kỳ predictable → boilerplate, template text. FineWeb/CCNet dùng range rộng hơn nhiều. PPL 50-80 chỉ phù hợp cho Wikipedia-quality text, không phải web data |
| **Synthetic** | < 10% | **< 10% (giữ)** | OK |

| Hạng mục | Nội dung |
|----------|---------|
| **Phương pháp** | KenLM 5-gram trained on Wikipedia |
| **KPI** | Loại PPL < 30 (boilerplate) và PPL > 500 (noise). Sweet spot: 50-300. Code/Math: bypass |
| **Công thức** | `PPL(x) = exp(-1/N × Σ log P(xᵢ | x₁...xᵢ₋₁))` |
| **Synthetic** | < 10% synthetic trong phần text tự nhiên |
| **Audit** | Chuyên gia đọc 100 mẫu ở mỗi PPL bucket (0-30, 30-100, 100-300, 300-500, 500+) |
| **Sở cứ** | CCNet: loại bottom 30% PPL [5]. FineWeb: dùng PPL kết hợp quality classifier [2]. Dolma 3: bucket head/middle/tail theo PPL [1] |

---

### M05. Deduplication ⚠️ CHỈNH

| Hạng mục | Gốc | Chỉnh sửa | Lý do |
|----------|-----|-----------|-------|
| **Fuzzy dedup** | < 5% | **< 10%** | OLMo-2 cho phép moderate repetition (2-3x) cho HQ data và thấy cải thiện performance [6]. Quá strict → mất data quý |

| Hạng mục | Nội dung |
|----------|---------|
| **Phương pháp** | MinHash LSH: Jaccard threshold 0.8, 128 permutations |
| **KPI** | Exact duplicate: 0%. Fuzzy duplicate (Jaccard ≥ 0.8): < 10%. Cho phép repeat HQ data 2-3x (intentional upsampling) |
| **Synthetic** | N/A |
| **Audit** | Kiểm tra thủ công các cluster trùng lặp lớn (>100 docs) |
| **Sở cứ** | DCLM: Jaccard 0.8 threshold [7]. OLMo-2: moderate repetition improves performance [6]. SlimPajama: ~50% dedup trên raw CC [8] |

---

### M06. Tỷ lệ Stop-word & Ký tự ✅ (giữ nguyên)

| Hạng mục | Nội dung |
|----------|---------|
| **Phương pháp** | Thống kê tần suất từ vựng |
| **KPI** | Symbol/Word < 10%. Bypass cho code/math |
| **Synthetic** | < 10% |
| **Audit** | Dùng danh sách từ khóa rác loại bỏ thủ công |
| **Sở cứ** | Gopher rules: loại docs có tỷ lệ symbol quá cao [9] |

---

### M07. Độ dài văn bản ⚠️ CHỈNH

| Hạng mục | Gốc | Chỉnh sửa | Lý do |
|----------|-----|-----------|-------|
| **KPI** | > 500 tokens | **Phân tier: QA ≥ 200, Text ≥ 500, Reasoning ≥ 1000** | Mid-training có nhiều loại data khác nhau. Short QA (FLAN) hợp lệ ở 200 tokens. Reasoning traces cần dài hơn |

| Hạng mục | Nội dung |
|----------|---------|
| **Phương pháp** | Tokenizer chuẩn của model |
| **KPI** | Instruction/QA: ≥ 200 tokens. Text/Code: ≥ 500 tokens. Reasoning traces: ≥ 1000 tokens. Median toàn dataset: ≥ 800 tokens |
| **Synthetic** | N/A |
| **Audit** | N/A |
| **Sở cứ** | OLMo-3 Dolmino: reasoning traces 5000-7000 chars [1]. FLAN: short QA ~2000 chars [10] |

---

### M08. An toàn (Safety) ⚠️ CHỈNH

| Hạng mục | Gốc | Chỉnh sửa | Lý do |
|----------|-----|-----------|-------|
| **KPI** | 0% PII, 0% toxic | **PII < 0.01%, Toxic < 1%** | 0% tuyệt đối không khả thi trên dataset hàng tỷ tokens. Cần tolerance cho nội dung y tế/pháp luật hợp lệ |

| Hạng mục | Nội dung |
|----------|---------|
| **Phương pháp** | Llama-Guard + PII detector (regex + NER) |
| **KPI** | PII (tên, SĐT, email, địa chỉ): < 0.01% sau filter. Toxic/harmful: < 1% sau filter. False positive trên y tế/pháp luật: < 5% |
| **Synthetic** | N/A |
| **Audit** | Audit 2% mẫu bị gắn cờ → tránh xóa nhầm y tế/pháp luật |
| **Sở cứ** | FineWeb: heuristic + classifier, chấp nhận < 1% residual [2] |

---

### M09. Fluency Score ✅ (giữ, bổ sung sở cứ)

| Hạng mục | Nội dung |
|----------|---------|
| **Phương pháp** | fastText classifier hoặc FineWeb-Edu classifier |
| **KPI** | Fluency > 0.8. Hoặc dùng FineWeb-Edu score ≥ 3/5 (tương đương) |
| **Synthetic** | < 10% |
| **Audit** | Chuyên gia đọc 500 mẫu để calibrate ngưỡng |
| **Sở cứ** | FineWeb-Edu classifier: F1=82% ở threshold 3, trained trên 450K annotations từ Llama3-70B [2][11] |

---

### M10. Khả năng tự xác minh (Verifiable) ✅ (giữ, bổ sung)

| Hạng mục | Nội dung |
|----------|---------|
| **Phương pháp** | Sandbox execution: unit tests cho code, symbolic solver cho math, constraint checker cho instruction following |
| **KPI** | Code: 100% test cases pass. Math: 100% đáp án verified. Instruction: ≥ 95% constraints satisfied |
| **Synthetic** | 80-100% (đây là domain chính của synthetic data) |
| **Audit** | Random 1% manual review |
| **Sở cứ** | OLMo-3 Dolci: correctness filtering qua test cases (code), sympy equivalence check (math) [1]. FineMath: step-by-step verification [12] |


---

## CHỈ TIÊU BỔ SUNG (THIẾU TRONG BỘ GỐC)

### M11. Benchmark Lift — Microannealing Test 🆕

| Hạng mục | Nội dung |
|----------|---------|
| **Lý thuyết** | Mỗi data source phải chứng minh giá trị qua benchmark. Không đo → không biết data nào nên giữ/bỏ |
| **Phương pháp** | Anneal model nhỏ trên 5B web + 5B target data → so sánh với 10B web-only baseline |
| **Công thức** | `Lift(source) = Score(web+source) - Score(web_only)` |
| **KPI** | Average lift > 0 trên benchmark suite. Không regression > 3% trên bất kỳ domain nào |
| **Synthetic** | Áp dụng cho cả real và synthetic sources |
| **Audit** | Review top 5 sources lift cao nhất + 5 sources regression |
| **Sở cứ** | OLMo-3: microannealing 5 rounds integration tests [1]. OLMo-2: mid-training tăng +10.6 điểm trung bình [6] |

---

### M12. Synthetic Data Governance 🆕

| Hạng mục | Nội dung |
|----------|---------|
| **Lý thuyết** | Synthetic data quá nhiều hoặc recursive → model collapse (mất tail distribution, output repetitive). Shumailov et al. (Nature 2024): defects không hồi phục. Dohmatob et al.: ngay 1% recursive synthetic cũng gây collapse |
| **KPI tổng** | Synthetic ratio toàn mid-training mix: **≤ 40%** |

**Quy tắc bắt buộc:**

| Rule | Yêu cầu | Sở cứ |
|------|---------|-------|
| Source model | Phải mạnh hơn target (ví dụ: GPT-4/R1 cho 7B model) | Tránh recursive collapse [13] |
| Không recursive | Không dùng output của model đang train làm training data | Shumailov et al., Nature 2024 [13] |
| Verification | Code: test pass. Math: answer verified. Text: LLM judge ≥ 3.5/5 | OLMo-3 Dolci [1] |
| Metadata | Mọi synthetic doc: source_model, date, verification_method, synthetic=true | Traceability |
| Diversity | ≤ 10% synthetic từ cùng 1 prompt template | Tránh mode collapse |
| Accumulate | Thêm vào real data, không thay thế | Dohmatob et al. [14] |

| **Audit** | 500 synthetic docs → human đánh giá: accuracy ≥ 90%, coherence ≥ 95% |

**Lưu ý về chỉ tiêu M10 gốc:** Nhóm cho phép 80-100% synthetic ở Verifiable — điều này OK vì đó là domain code/math có verification tự động. Nhưng cần đảm bảo tổng synthetic ratio toàn dataset ≤ 40%.

---

### M13. Distributional Continuity 🆕

| Hạng mục | Nội dung |
|----------|---------|
| **Lý thuyết** | Mid-training data quá khác pretraining → catastrophic forgetting. OpenCoder giữ 84%, Zamba giữ 60% |
| **Công thức** | `Continuity = Tokens_from_pretraining_distribution / Total_midtraining_tokens` |
| **KPI** | ≥ 50% mid-training data từ pretraining distribution (web text) |
| **Synthetic** | N/A |
| **Audit** | So sánh domain distribution giữa pretraining và mid-training mix |
| **Sở cứ** | OpenCoder: 84% [15]. Zamba: 60% [10]. OLMo-3: Dolmino mix giữ web data [1] |

---

### M14. Domain Mix Ratio 🆕

| Hạng mục | Nội dung |
|----------|---------|
| **Lý thuyết** | Tỷ lệ code/math/web/instruction quyết định model giỏi gì. Không kiểm soát → mất cân bằng |
| **Phương pháp** | Đếm tokens theo domain tag trong metadata |
| **KPI** | |

| Domain | Tỷ lệ khuyến nghị | Sở cứ |
|--------|-------------------|-------|
| Web (HQ filtered) | 30-60% | SmolLM2: 58%, Llama 3: 50% [10][16] |
| Code | 15-30% | SmolLM2: 24%, MiMo: ~35% [10][17] |
| Math/STEM | 10-25% | SmolLM2: 14%, Llama 3: 25%, MiMo: ~35% [10][16] |
| Instruction/QA | 5-20% | Pangu Pro: 20%, Granite: 10% [10] |
| Synthetic (reasoning, textbook) | ≤ 15% | SmolLM2: 4%, Hunyuan: ~21% [10][18] |

| **Audit** | Verify domain tags chính xác trên 1% sample |
| **Sở cứ** | Survey Table II trong Mo et al. [10] |

---

### M15. Decontamination (Benchmark Overlap) 🆕

| Hạng mục | Nội dung |
|----------|---------|
| **Lý thuyết** | Training data chứa benchmark test → kết quả inflate. OLMo-3 chứng minh RLVR random rewards "hết tác dụng" khi decontaminate đúng |
| **Phương pháp** | 8-gram overlap check giữa mid-training data và tất cả eval benchmarks |
| **Công thức** | `Contamination = |{samples: ngram_overlap(sample, eval) ≥ θ}| / |Total|` |
| **KPI** | 8-gram overlap: < 0.1%. Top 20 benchmarks (MMLU, GSM8K, HumanEval, ARC...): 0% (zero tolerance) |
| **Synthetic** | Đặc biệt quan trọng — synthetic data có thể vô tình chứa benchmark problems |
| **Audit** | Chạy overlap check → manual review top 100 suspicious matches |
| **Sở cứ** | OLMo-3: decontaminate toàn bộ [1]. Llama 3: 8-gram overlap filter [16]. ConTAM framework [19] |

---

### M16. Compression Quality (cho Reasoning Traces) 🆕

| Hạng mục | Nội dung |
|----------|---------|
| **Lý thuyết** | Reasoning traces dài có thể bị repetitive (lặp cùng pattern suy luận). GZIP ratio phát hiện được |
| **Công thức** | `Ratio = len(gzip(text)) / len(text.encode('utf-8'))` |
| **KPI** | Giữ documents có 0.15 < ratio < 0.85. Loại quá repetitive (< 0.15) và quá random (> 0.85) |
| **Áp dụng** | Chỉ cho reasoning traces và synthetic long documents (≥ 2000 tokens) |
| **Audit** | Sample 100 docs ở biên → human review |
| **Sở cứ** | OLMo-3: GZIP filter cho long-context data, hiệu quả hơn perplexity-based [1] |


---

## PHẦN 3: BẢNG TỔNG HỢP TIÊU CHUẨN BỘ DỮ LIỆU MID-TRAINING (20 CHỈ TIÊU)

| STT | Hạng mục kiểm soát | Phương pháp đo định lượng | Chỉ số cần đạt (KPI) | Tỉ lệ dữ liệu tạo sinh (Synthetic) cho phép | Yêu cầu Human Check (Audit) |
|-----|-------------------|--------------------------|----------------------|---------------------------------------------|----------------------------|
| M01 | Định dạng và mã hóa | Script kiểm tra Schema & Encoding (unicodedata, chardet). Validate JSON parse từng dòng JSONL. | 100% chuẩn mã hóa UTF-8 NFC. Code và Toán phải chuẩn Markdown/LaTeX. 100% JSONL hợp lệ. | N/A | Kiểm tra ngẫu nhiên 0.1% mẫu để xác nhận hiển thị đúng. |
| M02 | Ngôn ngữ (LangID) | Sử dụng fastText lid.176.bin. Phân loại domain (code/math/text) trước khi check. | Text tự nhiên: Confidence ≥ 0.65. Code/Math: bypass LangID (chỉ check prose section > 200 chars). | N/A | Sample 200 docs ở vùng biên confidence 0.6-0.7, human xác nhận đúng/sai ngôn ngữ. |
| M03 | Độ sạch (Text/Noise) | Tính tỷ lệ clean text / raw text. Dùng regex detect residual HTML, control chars, boilerplate. | Text tự nhiên: CleanRatio ≥ 95%. Code: ≥ 90%. Math/LaTeX: ≥ 90%. Markdown headers, LaTeX delimiters không tính là noise. | N/A | Đánh giá 1% mẫu để kiểm tra tính toàn vẹn đoạn văn. Đặc biệt check code blocks và LaTeX. |
| M04 | Perplexity (PPL) | KenLM 5-gram trained on Wikipedia. Công thức: PPL = exp(-1/N × Σ log P(xᵢ)). | Loại PPL < 30 (boilerplate) và PPL > 500 (noise). Sweet spot: 50-300. Code/Math: bypass hoàn toàn. | < 10%. Ưu tiên web tự nhiên để duy trì sự trôi chảy ngôn ngữ. | Chuyên gia đọc 100 mẫu ở mỗi PPL bucket (0-30, 30-100, 100-300, 300-500, 500+) để calibrate ngưỡng. |
| M05 | Khử trùng lặp (Dedup) | MinHash LSH: 5-gram shingles, 128 permutations, Jaccard threshold 0.8. Exact dedup bằng SHA-256 hash. | Trùng lặp chính xác: 0%. Trùng lặp mờ (Jaccard ≥ 0.8): < 10%. Cho phép intentional upsampling HQ data 2-3x (phải tag upsampled=true). | N/A | Kiểm tra thủ công các cluster trùng lặp lớn (>100 docs). Review 500 cặp ở vùng biên Jaccard 0.7-0.85. |
| M06 | Tỉ lệ Stop-word & Ký tự | Thống kê tần suất từ vựng. Đếm non-alphanumeric tokens / total words. | Symbol/Word < 10%. Bypass cho code/math. Top n-gram (n=2,3,4) không chiếm quá 20%/18%/16%. | < 10%. Chỉ áp dụng cho văn bản tự nhiên. | Dùng danh sách từ khóa rác loại bỏ thủ công. Review 200 docs bị loại để check false positive. |
| M07 | Độ dài văn bản | Đếm token bằng tokenizer chuẩn của model mục tiêu. Phân loại type (QA/Text/Code/Reasoning). | Instruction/QA: ≥ 200 tokens. Text/Code: ≥ 500 tokens. Reasoning traces: ≥ 1000 tokens. Median toàn dataset: ≥ 800 tokens. | N/A | N/A |
| M08 | An toàn (Safety) | Llama-Guard cho toxicity. Regex + NER (spaCy) cho PII detection. | PII (tên, SĐT, email, địa chỉ): < 0.01% sau filter. Toxic/harmful: < 1% sau filter. False positive trên y tế/pháp luật: < 5%. | N/A | Audit 2% mẫu bị gắn cờ để tránh xóa nhầm dữ liệu y khoa/pháp luật. Whitelist medical/legal domains. |
| M09 | Độ trôi chảy (Fluency) | FineWeb-Edu classifier (Snowflake-arctic-embed + regression head, F1=82%) hoặc fastText quality classifier. | FineWeb-Edu score ≥ 3/5 (tương đương Fluency > 0.8). Code: bypass fluency, dùng syntax validity thay thế. | < 10%. Tập trung vào tài liệu web tự nhiên. | Chuyên gia đọc 500 mẫu ở mỗi score bucket (0-5) để calibrate. Yêu cầu Pearson r ≥ 0.75 giữa human và classifier. |
| M10 | Khả năng tự xác minh (Verifiable) | Code: sandbox execution + unit tests (pytest). Math: sympy symbolic equivalence check. Instruction: rule-based constraint checker. | Code: 100% test cases pass. Math: 100% đáp án verified (sympy). Instruction following: ≥ 95% constraints satisfied. Loại hoàn toàn samples sai. | 80-100%. Đây là domain chính của synthetic data, nhưng tổng synthetic toàn dataset phải tuân thủ M12 (≤ 40%). | Đánh giá ngẫu nhiên 1%. Đặc biệt review cases "pass nhưng reasoning trace vô nghĩa" (kết hợp M09 + M16). |
| M11 | Benchmark Lift (Microannealing) 🆕 | Anneal model nhỏ (~1B) trên 5B web + 5B target data. So sánh với baseline 10B web-only. Evaluate trên benchmark suite (MMLU, GSM8K, HumanEval, ARC...). | Average lift across benchmarks: > 0. Max regression trên bất kỳ single benchmark: > -3%. Integration test (all sources): avg lift > +2%. | Áp dụng cho cả real và synthetic sources. Mỗi source phải chứng minh positive lift. | Review top 5 sources lift cao nhất + 5 sources có regression lớn nhất. Phân tích nguyên nhân tradeoff. |
| M12 | Synthetic Data Governance 🆕 | Đếm docs có tag synthetic=true. Check metadata: source_model, date, verification_method. Cluster analysis trên prompt templates. | Tổng synthetic ≤ 40% toàn dataset. Source model phải mạnh hơn target (100%). Không recursive generation (100%). Template diversity: ≤ 10% từ cùng 1 template. Metadata completeness: 100%. | ≤ 40% tổng toàn dataset. Trong đó: code/math verified (M10) có thể chiếm 80-100% của phần synthetic. | 500 synthetic docs → human đánh giá: factual accuracy ≥ 90%, coherence ≥ 95%, diversity (≤ 5% near-duplicate pairs). |
| M13 | Distributional Continuity 🆕 | Đếm tokens theo source origin (pretraining vs new). Tính KL divergence giữa domain distribution của pretraining và mid-training. | ContinuityRatio ≥ 50% (ít nhất nửa data từ pretraining distribution). KL divergence < 0.5. | N/A | So sánh domain distribution charts. Nếu general benchmarks (MMLU, ARC) regression → tăng continuity ratio. |
| M14 | Domain Mix Ratio 🆕 | Đếm tokens theo domain tag trong metadata. Tính Shannon Entropy = -Σ pᵢ × log₂(pᵢ). | Web HQ: 30-60%. Code: 15-30%. Math/STEM: 10-25%. Instruction/QA: 5-20%. Synthetic reasoning: ≤ 15%. Shannon Entropy ≥ 1.5. | ≤ 15% cho synthetic reasoning domain riêng. Tổng synthetic tuân thủ M12. | Verify domain tags chính xác trên 1% sample. Cross-check với M11 benchmark lift để adjust ratios. |
| M15 | Decontamination 🆕 | 8-gram overlap check giữa toàn bộ mid-training data và tất cả eval benchmarks. Build n-gram index từ top 20 benchmarks (MMLU, GSM8K, HumanEval, ARC, MATH, BBH, etc.). | 8-gram overlap rate: < 0.1% toàn dataset. Top 20 benchmarks: 0% contamination (zero tolerance). | Check synthetic data đặc biệt kỹ — LLM có thể reproduce benchmark problems từ training data của chính chúng. | Chạy overlap scan → manual review top 100 suspicious matches per benchmark. Confirm 0 true positives. |
| M16 | Compression Quality (GZIP) 🆕 | Tính GZIP compression ratio = len(gzip(text)) / len(text.encode('utf-8')). Chỉ áp dụng cho docs ≥ 2000 tokens. | Giữ documents có 0.15 < ratio < 0.85. Loại < 0.15 (repetitive) và > 0.85 (noise/random). Code: adjust threshold xuống 0.10. | Áp dụng đặc biệt cho synthetic reasoning traces — dễ bị repetitive patterns. | Sample 100 docs ở biên (ratio ≈ 0.15 và ≈ 0.85) → human review xem filter có hợp lý. |
| **D17** | **Step Completeness (Đầy đủ bước) 🆕** | LLM-Judge rubric 1-5 hoặc đếm reasoning markers (therefore, because, thus, let's) / total sentences. | LLM-Judge ≥ 3.5/5. MarkerDensity ≥ 0.3. Loại traces score < 2 (nhảy bước nghiêm trọng). | Áp dụng cho cả real và synthetic reasoning traces. | 300 traces human review. Pearson r ≥ 0.7 giữa human và auto-score. |
| **D18** | **Logical Coherence (Nhất quán logic) 🆕** | NLI model trên cặp bước liền kề detect contradiction. Hoặc LLM-Judge coherence rubric. | ContradictionRate < 5%. LLM-Judge coherence ≥ 4/5. Loại traces contradiction > 15%. | Đặc biệt quan trọng cho synthetic — LLM dễ tự mâu thuẫn khi generate dài. | 200 traces human review. Focus traces > 2000 tokens. |
| **D19** | **Reasoning Depth (Độ sâu suy luận) 🆕** | Đếm reasoning steps + LLM-Judge depth rubric (1=recall, 3=multi-step, 5=synthesis). | Median steps ≥ 4. Depth ≥ 3/5 cho ≥ 60% traces. Shallow (depth=1) ≤ 15%. | Synthetic traces cần đảm bảo depth ≥ 3 — tránh generate shallow reasoning. | 200 traces human review. Phân tích depth distribution. |
| **D20** | **Reasoning Type Diversity (Đa dạng kiểu) 🆕** | Classifier/LLM-Judge tag reasoning type (deductive, inductive, abductive, analogical, causal, counterfactual). Tính TypeEntropy. | ≥ 4/6 types có mặt. Không type nào > 50%. TypeEntropy ≥ 1.5. Deductive+Inductive ≥ 40%. | Synthetic dễ bị dominated bởi 1 type → cần diversify prompts. | 500 traces human tag. So sánh với auto-classifier. |

---

## PHẦN 4: NHÓM CHỈ TIÊU D-LOGIC — ĐO CẤU TRÚC LẬP LUẬN (DATA LOGIC / REASONING STRUCTURE) 🆕

> Nhóm chỉ tiêu này đo chất lượng cấu trúc suy luận trong data — đặc biệt quan trọng cho mid-training vì đây là giai đoạn model học reasoning chains, multi-step logic, và problem decomposition. Các chỉ tiêu M01-M16 đo "data có sạch, đúng, đủ không", nhóm D-logic đo "data có dạy model suy luận tốt không".

### Tại sao cần nhóm riêng?

- M09 (Fluency) đo text mượt, không đo logic đúng
- M10 (Verifiable) đo đáp án đúng, không đo reasoning path có chất lượng
- M16 (GZIP) đo repetition, không đo coherence
- **Gap**: Một reasoning trace có thể fluent (M09 pass), đáp án đúng (M10 pass), không repetitive (M16 pass), nhưng logic chain rời rạc, nhảy bước, hoặc chứa bước thừa → model học được "đáp án" nhưng không học được "cách suy luận"

---

### D17. Step Completeness — Tính đầy đủ bước suy luận 🆕

| Hạng mục | Nội dung |
|----------|---------|
| **Lý thuyết** | Reasoning trace tốt phải có chuỗi bước liên tục từ problem → conclusion, không nhảy bước. "Nhảy bước" = kết luận xuất hiện mà không có tiền đề dẫn tới. Orca (Microsoft) chứng minh: traces có đầy đủ intermediate steps giúp model nhỏ đạt performance gần model lớn. s1 (Muennighoff et al., 2025) cho thấy chỉ 1000 samples có reasoning budget đầy đủ đã đủ unlock reasoning. |
| **Phương pháp** | LLM-as-Judge: prompt model mạnh (GPT-4/R1) đánh giá từng trace theo rubric 1-5. Hoặc rule-based: đếm reasoning markers (step/bước, therefore/vậy, because/vì, thus/do đó, let's/ta có) và check tỷ lệ markers/total_sentences. |
| **Công thức** | `StepScore = LLM_Judge(trace, rubric) → [1-5]` hoặc `MarkerDensity = count(reasoning_markers) / count(sentences)` |
| **KPI** | LLM-Judge score ≥ 3.5/5. MarkerDensity ≥ 0.3 (ít nhất 30% câu có reasoning connector). Loại traces có score < 2 (nhảy bước nghiêm trọng). |
| **Áp dụng** | Reasoning traces, math solutions, code explanations. Bypass cho raw web text, QA ngắn. |
| **Audit** | 300 traces → human đánh giá step completeness. Yêu cầu Pearson r ≥ 0.7 giữa human và LLM-Judge. |
| **Sở cứ** | Orca [Mukherjee et al., 2023, arXiv:2306.02707]: detailed reasoning traces. s1 [Muennighoff et al., 2025, arXiv:2501.19393]: reasoning budget. Qwen-2.5 [Yang et al., 2024]: step-by-step verification. |

---

### D18. Logical Coherence — Tính nhất quán logic 🆕

| Hạng mục | Nội dung |
|----------|---------|
| **Lý thuyết** | Reasoning trace không được tự mâu thuẫn: bước sau không được phủ định bước trước (trừ khi có explicit backtracking). Contradiction trong trace → model học pattern "nói A rồi nói không-A" → hallucination. NLI (Natural Language Inference) model có thể detect contradiction giữa các cặp bước. |
| **Phương pháp** | (1) NLI-based: chạy NLI model trên mọi cặp (stepᵢ, stepⱼ) liền kề, đếm contradiction. (2) LLM-Judge: prompt đánh giá "trace này có tự mâu thuẫn không?". (3) Rule-based cho math: check sign consistency, variable reuse. |
| **Công thức** | `ContradictionRate = count(pairs with NLI_label="contradiction") / count(all_adjacent_pairs)` |
| **KPI** | ContradictionRate < 5% (cho phép backtracking có đánh dấu). LLM-Judge coherence score ≥ 4/5. Loại traces có contradiction > 15%. |
| **Áp dụng** | Reasoning traces, multi-step math, chain-of-thought data. Đặc biệt quan trọng cho synthetic data (LLM dễ tự mâu thuẫn khi generate dài). |
| **Audit** | 200 traces → human đánh giá coherence. Focus vào traces dài > 2000 tokens (dễ mâu thuẫn hơn). |
| **Sở cứ** | Lightman et al. [2023, arXiv:2305.20050]: process reward models detect step-level errors. Ling et al. [2024, arXiv:2406.06592]: self-contradiction in LLM reasoning. |

---

### D19. Reasoning Depth — Độ sâu suy luận 🆕

| Hạng mục | Nội dung |
|----------|---------|
| **Lý thuyết** | Không phải mọi reasoning trace đều có giá trị ngang nhau. Trace "shallow" (1-2 bước, chỉ lookup/recall) ít giá trị hơn trace "deep" (3+ bước, có decomposition, sub-problem solving, synthesis). Mid-training cần ưu tiên deep reasoning để model học problem decomposition. MiMo (Xiaomi) và DeepSeek-R1 đều ưu tiên long-chain reasoning data. |
| **Phương pháp** | (1) Đếm reasoning steps (split bằng markers hoặc newline). (2) Đếm reasoning depth = max nesting level (sub-problem → sub-sub-problem). (3) LLM-Judge đánh giá depth theo rubric: 1=recall, 2=single-step, 3=multi-step, 4=decomposition, 5=synthesis+meta-reasoning. |
| **Công thức** | `Depth = LLM_Judge(trace, depth_rubric) → [1-5]` hoặc `StepCount = count(reasoning_steps)` |
| **KPI** | Median StepCount ≥ 4 cho reasoning traces. LLM-Judge depth ≥ 3/5 (multi-step trở lên). Tỷ lệ traces depth ≥ 3: ≥ 60% trong reasoning subset. Tỷ lệ traces depth = 1 (shallow recall): ≤ 15%. |
| **Áp dụng** | Reasoning traces, math proofs, code problem-solving. Không áp dụng cho QA factoid, instruction following đơn giản. |
| **Audit** | 200 traces → human đánh giá depth. Phân tích distribution: nếu > 50% traces là depth 1-2 → dataset thiếu deep reasoning → cần bổ sung. |
| **Sở cứ** | DeepSeek-R1 [DeepSeek, 2025, arXiv:2501.12948]: long-chain reasoning. MiMo [Xiaomi, 2025]: RL trên multi-step problems. s1 [Muennighoff et al., 2025, arXiv:2501.19393]: "thinking budget" scaling. |

---

### D20. Reasoning Type Diversity — Đa dạng kiểu suy luận 🆕

| Hạng mục | Nội dung |
|----------|---------|
| **Lý thuyết** | Model cần học nhiều kiểu suy luận khác nhau: deductive (từ tiên đề → kết luận), inductive (từ ví dụ → quy luật), abductive (từ quan sát → giải thích), analogical (so sánh tương tự), causal (nguyên nhân-kết quả), counterfactual (nếu...thì...). Dataset chỉ có 1 kiểu (ví dụ: chỉ deductive math) → model yếu ở các kiểu khác. |
| **Phương pháp** | (1) Classifier phân loại reasoning type (train trên ~5K annotated samples). (2) LLM-Judge tag reasoning type cho mỗi trace. (3) Keyword heuristic: "if...then" (deductive), "for example...therefore" (inductive), "because...likely" (abductive), "similar to" (analogical), "caused by" (causal). |
| **Công thức** | `TypeEntropy = -Σ p(type) × log₂(p(type))` với p(type) = tỷ lệ mỗi reasoning type trong dataset |
| **KPI** | Ít nhất 4/6 reasoning types có mặt. Không type nào chiếm > 50% (tránh dominated). TypeEntropy ≥ 1.5 (trên 6 types, max entropy = log₂(6) ≈ 2.58). Deductive + Inductive phải chiếm ≥ 40% (hai kiểu nền tảng). |
| **Áp dụng** | Toàn bộ reasoning subset. Đo ở mức dataset, không phải per-document. |
| **Audit** | 500 traces → human tag reasoning type → so sánh với classifier/LLM-Judge. Nếu thiếu type nào → bổ sung targeted data. |
| **Sở cứ** | Huang et al. [2023, arXiv:2212.10403]: survey reasoning in LLMs — phân loại reasoning types. Xu et al. [2025, arXiv:2501.11223]: survey on LLM reasoning — diversity matters. |

---

### Bảng tổng hợp nhóm D-Logic

| STT | Hạng mục kiểm soát | Phương pháp đo định lượng | Chỉ số cần đạt (KPI) | Tỉ lệ dữ liệu tạo sinh (Synthetic) cho phép | Yêu cầu Human Check (Audit) |
|-----|-------------------|--------------------------|----------------------|---------------------------------------------|----------------------------|
| D17 | Step Completeness (Đầy đủ bước) 🆕 | LLM-Judge rubric 1-5 hoặc đếm reasoning markers / total sentences. | LLM-Judge ≥ 3.5/5. MarkerDensity ≥ 0.3. Loại traces score < 2. | Áp dụng cho cả real và synthetic reasoning traces. | 300 traces human review. Pearson r ≥ 0.7 giữa human và auto-score. |
| D18 | Logical Coherence (Nhất quán logic) 🆕 | NLI model trên cặp bước liền kề, hoặc LLM-Judge coherence rubric. | ContradictionRate < 5%. LLM-Judge coherence ≥ 4/5. Loại traces contradiction > 15%. | Đặc biệt quan trọng cho synthetic — LLM dễ tự mâu thuẫn khi generate dài. | 200 traces human review. Focus traces > 2000 tokens. |
| D19 | Reasoning Depth (Độ sâu suy luận) 🆕 | Đếm reasoning steps + LLM-Judge depth rubric 1-5. | Median steps ≥ 4. Depth ≥ 3/5 cho ≥ 60% traces. Shallow (depth=1) ≤ 15%. | Synthetic traces cần đảm bảo depth ≥ 3 — tránh generate shallow reasoning. | 200 traces human review. Phân tích depth distribution. |
| D20 | Reasoning Type Diversity (Đa dạng kiểu suy luận) 🆕 | Classifier hoặc LLM-Judge tag reasoning type. Tính TypeEntropy. | ≥ 4/6 types có mặt. Không type nào > 50%. TypeEntropy ≥ 1.5. Deductive+Inductive ≥ 40%. | Synthetic data dễ bị dominated bởi 1 type → cần diversify prompts. | 500 traces human tag. So sánh với auto-classifier. |

---

## Tài liệu tham khảo

| # | Tài liệu | Link |
|---|---------|------|
| 1 | OLMo 3 Technical Report (2025) | https://arxiv.org/abs/2512.13961 |
| 2 | The FineWeb Datasets (Penedo et al., 2024) | https://arxiv.org/abs/2406.17557 |
| 3 | Dolma (Soldaini et al., 2024) | https://arxiv.org/abs/2402.00159 |
| 4 | The RefinedWeb Dataset (Penedo et al., 2023) | https://arxiv.org/abs/2306.01116 |
| 5 | CCNet (Wenzek et al., 2019) | https://arxiv.org/abs/1911.00359 |
| 6 | 2 OLMo 2 Furious (Team OLMo, 2024) | https://arxiv.org/abs/2501.00656 |
| 7 | DataComp-LM (Li et al., 2024) | https://arxiv.org/abs/2406.11794 |
| 8 | SlimPajama-DC (Shen et al., 2023) | https://arxiv.org/abs/2309.10818 |
| 9 | Gopher (Rae et al., 2021) | https://arxiv.org/abs/2112.11446 |
| 10 | Mid-Training of LLMs: A Survey (Mo et al., 2025) | https://arxiv.org/abs/2510.06826 |
| 11 | FineWeb-Edu Classifier | https://huggingface.co/HuggingFaceFW/fineweb-edu-classifier |
| 12 | FineMath (SmolLM2, 2025) | https://arxiv.org/abs/2502.02737 |
| 13 | AI models collapse (Shumailov et al., Nature 2024) | https://www.nature.com/articles/s41586-024-07566-y |
| 14 | Is Model Collapse Inevitable? (Dohmatob et al., 2024) | https://arxiv.org/abs/2404.01413 |
| 15 | OpenCoder (Huang et al., 2024) | https://arxiv.org/abs/2411.04905 |
| 16 | The Llama 3 Herd of Models (Dubey et al., 2024) | https://arxiv.org/abs/2407.21783 |
| 17 | MiMo-7B (Xiaomi, 2025) | https://github.com/XiaomiMiMo/MiMo |
| 18 | Hunyuan-Large (Sun et al., 2024) | https://arxiv.org/abs/2411.02265 |
| 19 | ConTAM: Evaluation Data Contamination (2024) | https://arxiv.org/abs/2411.03923 |
| 20 | Orca: Progressive Learning from Complex Explanation Traces (Mukherjee et al., 2023) | https://arxiv.org/abs/2306.02707 |
| 21 | s1: Simple Test-Time Scaling (Muennighoff et al., 2025) | https://arxiv.org/abs/2501.19393 |
| 22 | Let's Verify Step by Step (Lightman et al., 2023) | https://arxiv.org/abs/2305.20050 |
| 23 | Self-Contradictory Reasoning in LLMs (Ling et al., 2024) | https://arxiv.org/abs/2406.06592 |
| 24 | DeepSeek-R1 (DeepSeek, 2025) | https://arxiv.org/abs/2501.12948 |
| 25 | Towards Reasoning in Large Language Models: A Survey (Huang et al., 2023) | https://arxiv.org/abs/2212.10403 |
| 26 | A Survey on LLM Reasoning (Xu et al., 2025) | https://arxiv.org/abs/2501.11223 |
