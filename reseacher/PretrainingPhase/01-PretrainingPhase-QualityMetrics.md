# Bộ chỉ tiêu đánh giá dữ liệu cho Pretraining Phase

> Mỗi chỉ tiêu gồm: định nghĩa, công thức, cách đo, KPI, sở cứ, và yêu cầu audit.

---

## PHẦN A: CHỈ TIÊU CHUNG (áp dụng cho cả 3 tầng)

### A1. Tỷ lệ Deduplication (Dedup Rate)

**Lý thuyết:** Dữ liệu trùng lặp gây overfitting, lãng phí compute, và khiến model memorize thay vì generalize. Lee et al. (2022) chứng minh dedup cải thiện perplexity và giảm verbatim memorization. SlimPajama giảm ~50% byte-level khi dedup CommonCrawl.

**Công thức:**
```
Dedup Rate = 1 - (Tokens sau dedup / Tokens trước dedup)
```

**Phương pháp đo:**
- Exact dedup: hash toàn bộ document → loại bản trùng 100%
- Fuzzy dedup (MinHash LSH): tính Jaccard similarity giữa document pairs, loại nếu J(A,B) ≥ 0.8
- Tham số MinHash phổ biến: r=15 bands, b=93 hashes (theo DCLM)

**Cách tính thực tế:**
```python
# MinHash LSH với datasketch
from datasketch import MinHash, MinHashLSH
lsh = MinHashLSH(threshold=0.8, num_perm=128)
# Insert documents, query for near-duplicates, remove
```

**KPI:**

| Tầng | Dedup Rate tối thiểu | Sở cứ |
|------|---------------------|-------|
| Pretraining | ≥ 40-50% trên raw CommonCrawl | SlimPajama: 50% byte-level dedup trên RedPajama [1] |
| Mid-training | ≥ 30% (data đã lọc sẵn) | OLMo-2: dedup trên Dolmino mix [2] |
| Long-context | ≥ 20% + semantic dedup | MiniMax-M1: semantic dedup cho long docs [3] |

**Human Audit:** Spot-check 500 document pairs có Jaccard 0.7-0.85 (vùng biên) để calibrate threshold.

**Ref:** [1] Shen et al., "SlimPajama-DC", 2023. [2] Team OLMo, "2 OLMo 2 Furious", arXiv:2501.00656. [3] Mo et al., "Mid-Training of LLMs: A Survey", arXiv:2510.06826.

---

### A2. Quality Score (Điểm chất lượng nội dung)

**Lý thuyết:** Không phải mọi web text đều hữu ích cho training. FineWeb-Edu chứng minh lọc theo "educational value" cải thiện MMLU +4.8% và ARC +3.2% so với raw FineWeb. Chỉ ~10% web data đạt score ≥ 3/5.

**Công thức:**
```
Quality Score = Classifier(document) → [0, 5]
```

**Phương pháp đo:**
- Train classifier trên annotations từ LLM mạnh (FineWeb-Edu dùng Llama3-70B annotate 450K samples)
- Classifier: Snowflake-arctic-embed + regression head, F1 = 82% ở threshold 3
- Hoặc dùng fastText classifier (nhanh hơn, Ultra-FineWeb approach)

**KPI:**

| Tầng | Threshold | % data giữ lại | Sở cứ |
|------|-----------|----------------|-------|
| Pretraining | Score ≥ 2 (lọc nhẹ) | ~30-40% | FineWeb: score ≥ 2 giữ ~40% [4] |
| Mid-training | Score ≥ 3 (lọc kỹ) | ~10% | FineWeb-Edu: score ≥ 3 giữ <10%, MMLU tăng mạnh [4] |
| Long-context | Score ≥ 3 + length filter | ~5-8% | OLMo-3: chỉ giữ long docs chất lượng cao [5] |

**Human Audit:** Random sample 200 docs ở mỗi score bucket (0,1,2,3,4,5), human đánh giá lại → tính correlation với classifier. Yêu cầu Pearson r ≥ 0.75.

**Ref:** [4] Penedo et al., "The FineWeb Datasets", arXiv:2406.17557. [5] Team OLMo, "OLMo 3", arXiv:2512.13961.

---

### A3. Tỷ lệ Decontamination (Benchmark Overlap)

**Lý thuyết:** Data training chứa benchmark test data → kết quả evaluation bị inflate, không phản ánh khả năng thực. OLMo-3 chứng minh RLVR với random rewards "hết hiệu quả" khi decontaminate đúng cách → kết quả trước đó có thể do contamination.

**Công thức:**
```
Contamination Rate = |{samples ∈ Train : ngram_overlap(sample, Eval) ≥ θ}| / |Train|
```

**Phương pháp đo:**
- N-gram overlap: tính tỷ lệ n-gram (n=8 hoặc 13) của eval set xuất hiện trong training data
- GPT-4 approach: dùng 50-character substring match
- ConTAM framework: kết hợp nhiều n-gram metrics để đánh giá toàn diện

**KPI:**

| Metric | KPI | Sở cứ |
|--------|-----|-------|
| 8-gram overlap với bất kỳ benchmark nào | < 0.1% | Llama 3: loại samples có ≥ 8-gram overlap [6] |
| 13-gram overlap (strict) | < 0.01% | GPT-4 report: dùng 50-char substring [7] |
| Contamination rate trên top 20 benchmarks | 0% (zero tolerance) | OLMo-3: decontaminate toàn bộ [5] |

**Human Audit:** Với mỗi benchmark (MMLU, GSM8K, HumanEval, etc.), chạy overlap check → manual review top 100 suspicious matches.

**Ref:** [5] Team OLMo, "OLMo 3", arXiv:2512.13961. [6] Dubey et al., "The Llama 3 Herd of Models", arXiv:2407.21783. [7] OpenAI, "GPT-4 Technical Report", arXiv:2303.08774. [8] Deng et al., "Investigating Data Contamination in Modern Benchmarks for LLMs", arXiv:2311.09783.

---

### A4. Language Purity Score

**Lý thuyết:** Documents chứa mixed languages hoặc bị detect sai ngôn ngữ gây noise. FastText language classifier là standard tool.

**Công thức:**
```
Language Score = FastText_LID(document) → confidence ∈ [0, 1]
```

**KPI:**

| Tầng | Threshold | Sở cứ |
|------|-----------|-------|
| Tất cả | Language confidence ≥ 0.65 | FineWeb: dùng fastText lid.176.bin, threshold 0.65 [4] |
| English-only corpus | ≥ 0.80 | Dolma: stricter threshold cho English [9] |

**Ref:** [4] Penedo et al., arXiv:2406.17557. [9] Soldaini et al., "Dolma", arXiv:2402.00159.

---

### A5. Toxicity Rate

**Lý thuyết:** Nội dung toxic/harmful trong training data → model generate toxic output. Cần filter nhưng không quá aggressive (mất data y tế, pháp luật hợp lệ).

**Công thức:**
```
Toxicity Rate = |{docs classified as toxic}| / |Total docs|
```

**Phương pháp đo:** Jigsaw Perspective API hoặc classifier trained on toxic content datasets.

**KPI:**

| Metric | KPI | Sở cứ |
|--------|-----|-------|
| Toxicity rate sau filtering | < 1% | FineWeb: dùng heuristic + classifier [4] |
| False positive rate (nội dung y tế/pháp luật bị loại nhầm) | < 5% | Cần human audit để calibrate |

**Human Audit:** Sample 300 docs bị flag toxic → human review → tính precision. Sample 300 docs "clean" → human review → tính recall.

---

## PHẦN B: CHỈ TIÊU RIÊNG TẦNG 1 — PRETRAINING

### B1. Perplexity Distribution

**Lý thuyết:** Perplexity đo "độ bất ngờ" của text theo một language model tham chiếu. Documents có perplexity quá thấp (boilerplate, repetitive) hoặc quá cao (gibberish, OCR errors) đều nên loại. FineWeb dùng KenLM perplexity để phân bucket head/middle/tail.

**Công thức:**
```
PPL(x) = exp(-1/N × Σ log P(xᵢ | x₁...xᵢ₋₁))
```
Trong đó N = số tokens, P = xác suất từ language model tham chiếu (thường KenLM 5-gram).

**Cách tính:**
```python
import kenlm
model = kenlm.Model('cc_net.arpa')  # KenLM model trained on Wikipedia
ppl = model.perplexity(document_text)
```

**KPI:**

| Metric | KPI | Sở cứ |
|--------|-----|-------|
| Perplexity range giữ lại | 100 < PPL < 1000 (English) | CCNet/FineWeb: loại PPL < 30 (boilerplate) và > 10000 (noise) [4][10] |
| % data trong "head" bucket | ≥ 60% | Dolma 3: ưu tiên head bucket, upsampling ~7x [5] |

**Ref:** [4] Penedo et al., arXiv:2406.17557. [5] Team OLMo, arXiv:2512.13961. [10] Wenzek et al., "CCNet", arXiv:1911.00359.

---

### B2. Domain Diversity (Đa dạng chủ đề)

**Lý thuyết:** Model cần exposure đa dạng domains để generalize. OLMo-3 dùng swarm optimization để tìm mix tối ưu, tự nhiên upweight STEM data.

**Công thức:**
```
Shannon Entropy H = -Σ pᵢ × log₂(pᵢ)
```
Trong đó pᵢ = tỷ lệ tokens của domain i.

**KPI:**

| Metric | KPI | Sở cứ |
|--------|-----|-------|
| Số domains tối thiểu | ≥ 5 major domains | OLMo-3: web, code, math, PDF, wiki [5] |
| Shannon Entropy | ≥ 1.5 (trên log₂) | Đảm bảo không quá tập trung vào 1 domain |
| Code ratio | 15-25% | Llama 3: ~17% code, OLMo-3: ~25% [5][6] |
| Math/STEM ratio | 5-15% | SmolLM2: tăng dần 5%→10% qua stages [11] |

**Ref:** [5] Team OLMo, arXiv:2512.13961. [6] Dubey et al., arXiv:2407.21783. [11] Allal et al., "SmolLM2", arXiv:2502.02737.

---

### B3. Repetition Rate (Tỷ lệ lặp nội bộ document)

**Lý thuyết:** Documents có nhiều đoạn lặp lại (boilerplate headers, footers, navigation menus) gây waste. FineWeb dùng heuristic rules để detect.

**Công thức:**
```
Rep Rate = |{lines xuất hiện > 1 lần trong doc}| / |Total lines|
```
Hoặc: tỷ lệ n-gram (n=5,6,7,8,9,10) xuất hiện > 1 lần.

**KPI:**

| Metric | KPI | Sở cứ |
|--------|-----|-------|
| Line-level repetition | < 30% | FineWeb heuristic filters [4] |
| Top 2-gram / 3-gram / 4-gram ratio | < 20% / 18% / 16% | Gopher rules: loại nếu top n-gram chiếm quá nhiều [12] |
| Duplicate paragraph ratio | < 10% | RefinedWeb approach [13] |

**Ref:** [4] Penedo et al., arXiv:2406.17557. [12] Rae et al., "Scaling Language Models: Methods, Analysis & Insights from Training Gopher", arXiv:2112.11446. [13] Penedo et al., "The RefinedWeb Dataset for Falcon LLM", arXiv:2306.01116.


---

## PHẦN C: CHỈ TIÊU RIÊNG TẦNG 2 — MID-TRAINING

### C1. Downstream Benchmark Lift (Microannealing Test)

**Lý thuyết:** Mỗi data source trong mid-training phải chứng minh được giá trị qua benchmark improvement. OLMo-3 dùng microannealing: train nhỏ 10B tokens (5B web + 5B target) → so sánh với baseline 10B web-only.

**Công thức:**
```
Lift(source) = Score(web + source) - Score(web only)
```

**Cách đo:**
1. Chuẩn bị baseline: anneal model trên 10B tokens web data
2. Với mỗi candidate source: anneal trên 5B web + 5B source
3. Evaluate trên benchmark suite (MMLU, GSM8K, HumanEval, ARC...)
4. Tính lift cho từng benchmark

**KPI:**

| Metric | KPI | Sở cứ |
|--------|-----|-------|
| Average lift across benchmarks | > 0 (positive) | OLMo-3: chỉ giữ sources có positive lift [5] |
| Lift trên target domain | > +2% absolute | OLMo-2: mid-training tăng GSM8K +43 điểm [2] |
| Không regression > 3% trên bất kỳ domain nào | Mandatory | Tránh catastrophic forgetting [3] |

**Human Audit:** Review top 5 sources có lift cao nhất và 5 sources có regression → phân tích nguyên nhân.

**Ref:** [2] Team OLMo, arXiv:2501.00656. [3] Mo et al., arXiv:2510.06826. [5] Team OLMo, arXiv:2512.13961.

---

### C2. Tỷ lệ Synthetic Data (Synthetic Ratio)

**Lý thuyết:** Synthetic data bổ sung domain thiếu nhưng dùng quá nhiều gây **model collapse** — model mất tail distribution, output trở nên repetitive. Shumailov et al. (2024, Nature) chứng minh train recursive trên synthetic data gây defects không hồi phục. Dohmatob et al. (2024) chứng minh ngay cả 1% synthetic data cũng có thể gây collapse nếu dùng recursive.

**Nguyên tắc an toàn:**
- Synthetic data phải được tạo từ model mạnh hơn model đang train (không recursive)
- Phải mix với real data, không bao giờ train 100% synthetic
- Accumulate (thêm vào) thay vì replace (thay thế) real data

**KPI:**

| Tầng | Synthetic Ratio tối đa | Sở cứ |
|------|----------------------|-------|
| Pretraining | ≤ 5% | Hầu hết models không dùng synthetic ở pretraining [5][6] |
| Mid-training | ≤ 40% | SmolLM2: 4% synthetic. Hunyuan: ~21% (1.5T/7T). OLMo-3 Dolmino: ~30% synthetic reasoning + code [3][11][14] |
| Long-context | ≤ 15% | OLMo-3: synthetic long QA chiếm phần nhỏ trong 34% long data [5] |

**Điều kiện bắt buộc cho synthetic data:**

| Điều kiện | Yêu cầu | Sở cứ |
|-----------|---------|-------|
| Source model | Mạnh hơn target model (ví dụ: dùng GPT-4/DeepSeek-R1 tạo data cho 7B model) | Tránh recursive collapse [15] |
| Verification | Code: chạy test cases. Math: verify đáp án. Instruction: LLM judge | OLMo-3 Dolci: correctness filtering [5] |
| Diversity | Không quá 10% synthetic data từ cùng 1 prompt template | Tránh mode collapse cục bộ |
| Labeling | Phải gắn tag `synthetic=true` trong metadata | Traceability |

**Human Audit:** Random sample 500 synthetic documents → human đánh giá:
- Factual accuracy: ≥ 90% correct
- Coherence: ≥ 95% logically consistent
- Diversity: ≤ 5% near-duplicate pairs trong sample

**Ref:** [3] Mo et al., arXiv:2510.06826. [5] Team OLMo, arXiv:2512.13961. [11] Allal et al., arXiv:2502.02737. [14] Sun et al., "Hunyuan-Large", arXiv:2411.02265. [15] Shumailov et al., "AI models collapse when trained on recursively generated data", Nature 631, 2024.

---

### C3. Distributional Continuity (Tính liên tục phân phối)

**Lý thuyết:** Mid-training data quá khác pretraining data → catastrophic forgetting. OpenCoder giữ 84% pretraining data trong mid-training mix. Zamba giữ 60%.

**Công thức:**
```
Continuity Ratio = Tokens từ pretraining distribution / Tổng tokens mid-training
```

**KPI:**

| Metric | KPI | Sở cứ |
|--------|-----|-------|
| Continuity Ratio | ≥ 50% | OpenCoder: 84%, Zamba: 60% [3][16] |
| KL divergence giữa pretraining và mid-training domain distribution | < 0.5 | Đảm bảo shift không quá lớn |

**Ref:** [3] Mo et al., arXiv:2510.06826. [16] Huang et al., "OpenCoder", arXiv:2411.04905.

---

### C4. Instruction Data Quality

**Lý thuyết:** Instruction data trong mid-training giúp model hiểu intent sớm, nhưng chất lượng kém → model học pattern sai. MiniCPM cho thấy đưa instruction data vào mid-training sớm hiệu quả hơn chờ đến fine-tuning.

**Phương pháp đo:**
- LLM-as-judge: dùng model mạnh (GPT-4) đánh giá quality 1-5
- Instruction following accuracy: % responses đúng format yêu cầu

**KPI:**

| Metric | KPI | Sở cứ |
|--------|-----|-------|
| LLM judge score trung bình | ≥ 3.5/5 | Standard practice trong SFT data curation [5] |
| % instruction có clear input-output format | ≥ 90% | Tránh ambiguous instructions |
| % instruction data trong mid-training mix | 5-20% | Llama 3: ~8%, Pangu Pro: 20%, Granite: 10% [3][6] |

---

## PHẦN D: CHỈ TIÊU RIÊNG TẦNG 3 — LONG-CONTEXT

### D1. Document Length Distribution

**Lý thuyết:** Long-context training cần documents thực sự dài. Nhưng phải mix với short data để giữ performance ngắn. ProLong-8B và Phi-4 đều chứng minh train chỉ long data → performance ngắn giảm.

**Công thức:**
```
Effective Length = Số tokens thực (không padding) trong document
Long Ratio = |{docs có length > 8K tokens}| / |Total docs|
```

**KPI:**

| Metric | KPI | Sở cứ |
|--------|-----|-------|
| Long Ratio (>8K tokens) | 30-75% | OLMo-3: 34%, Qwen 3: 75%, SmolLM2: 40% [5][17][11] |
| Short data ratio | ≥ 25% | Tất cả models giữ ≥25% short data [3] |
| Median document length | ≥ 4K tokens cho long portion | Target context window / 4 |
| Max document length | ≥ Target context × 0.8 | Cần docs gần max context để train effectively |

**Ref:** [5] Team OLMo, arXiv:2512.13961. [11] Allal et al., arXiv:2502.02737. [17] Yang et al., "Qwen3", arXiv:2505.09388.

---

### D2. GZIP Compressibility Filter

**Lý thuyết:** OLMo-3 dùng GZIP compression ratio để lọc long documents. Documents quá dễ nén (repetitive/boilerplate) hoặc quá khó nén (random noise) đều không tốt. Phương pháp này đơn giản nhưng hiệu quả hơn perplexity-based methods cho long docs.

**Công thức:**
```
Compression Ratio = len(gzip(text)) / len(text.encode('utf-8'))
```

**Cách tính:**
```python
import gzip
def compression_ratio(text: str) -> float:
    encoded = text.encode('utf-8')
    compressed = gzip.compress(encoded)
    return len(compressed) / len(encoded)
```

**KPI:**

| Metric | KPI | Sở cứ |
|--------|-----|-------|
| Giữ lại documents có compression ratio | 0.2 < ratio < 0.8 | OLMo-3: loại top/bottom 20% compressibility [5] |
| % documents bị loại | ~40% (20% mỗi đầu) | OLMo-3 approach [5] |

**Human Audit:** Sample 100 docs ở biên (ratio ≈ 0.2 và ≈ 0.8) → human review xem filter có hợp lý không.

---

### D3. Long-range Dependency Quality

**Lý thuyết:** Long documents phải có thông tin liên kết xuyên suốt (không phải nhiều đoạn ngắn ghép lại). Phi-4 chứng minh "naturally long-form content outperforms artificially concatenated data".

**Phương pháp đo:**
- **Concatenation detection**: kiểm tra document có phải nhiều docs ngắn nối lại không (detect topic shifts, duplicate headers)
- **Entity coherence**: đo tỷ lệ named entities xuất hiện ở cả đầu và cuối document
- **Perplexity consistency**: perplexity không tăng đột biến giữa document (dấu hiệu concatenation)

**KPI:**

| Metric | KPI | Sở cứ |
|--------|-----|-------|
| % documents là naturally long (không concatenated) | ≥ 80% | Phi-4: ưu tiên natural long content [18] |
| Entity coherence score | ≥ 0.3 (ít nhất 30% entities xuất hiện ở cả nửa đầu và nửa sau) | Đảm bảo document có coherence xuyên suốt |
| Sources ưu tiên | Books, academic PDFs, code repos | ProLong-8B, Phi-4 [18][19] |

**Ref:** [18] Abdin et al., "Phi-4 Technical Report", arXiv:2412.08905. [19] Gao et al., "How to Train Long-Context LMs Effectively", arXiv:2410.02660.

---

## PHẦN E: TỔNG HỢP KPI VÀ YÊU CẦU AUDIT

### E1. Dashboard KPI tổng hợp

| # | Chỉ tiêu | Pretraining | Mid-training | Long-context | Đo bằng |
|---|----------|-------------|-------------|-------------|---------|
| A1 | Dedup Rate | ≥ 40% | ≥ 30% | ≥ 20% | MinHash LSH |
| A2 | Quality Score | ≥ 2/5 | ≥ 3/5 | ≥ 3/5 | Classifier |
| A3 | Contamination Rate | < 0.1% | < 0.1% | < 0.1% | N-gram overlap |
| A4 | Language Purity | ≥ 0.65 | ≥ 0.65 | ≥ 0.65 | FastText LID |
| A5 | Toxicity Rate | < 1% | < 1% | < 1% | Perspective API |
| B1 | Perplexity Range | 100-1000 | — | — | KenLM |
| B2 | Domain Diversity | ≥ 5 domains | — | — | Shannon Entropy |
| B3 | Repetition Rate | < 30% line-level | — | — | Heuristic rules |
| C1 | Benchmark Lift | — | > 0 avg | — | Microannealing |
| C2 | Synthetic Ratio | ≤ 5% | ≤ 40% | ≤ 15% | Metadata count |
| C3 | Continuity Ratio | — | ≥ 50% | — | Domain distribution |
| D1 | Long Ratio | — | — | 30-75% | Token count |
| D2 | GZIP Filter | — | — | 0.2-0.8 | gzip compress |
| D3 | Natural Long % | — | — | ≥ 80% | Concatenation detect |

### E2. Yêu cầu Human Audit

| Audit Task | Sample Size | Frequency | Người thực hiện | Pass Criteria |
|-----------|-------------|-----------|-----------------|---------------|
| Dedup boundary review | 500 pairs | Mỗi lần build dataset | Data engineer | False positive < 5% |
| Quality classifier calibration | 200 docs/bucket × 6 buckets | Mỗi lần train classifier mới | Domain expert | Pearson r ≥ 0.75 với human |
| Contamination spot-check | Top 100 suspicious matches/benchmark | Mỗi lần thêm benchmark mới | QA engineer | 0 confirmed leaks |
| Toxicity filter calibration | 300 flagged + 300 clean | Quarterly | Content reviewer | Precision ≥ 90%, Recall ≥ 85% |
| Synthetic data quality | 500 synthetic docs | Mỗi batch synthetic mới | Domain expert | Accuracy ≥ 90%, Coherence ≥ 95% |
| Long-doc naturalness | 100 docs ở biên GZIP filter | Mỗi lần build long-context mix | Data engineer | ≥ 80% correctly classified |
| End-to-end vibe check | 50 model outputs trên diverse prompts | Sau mỗi training stage | Researcher team | Subjective quality pass |

### E3. Synthetic Data Governance

| Rule | Requirement | Sở cứ |
|------|------------|-------|
| Source model phải mạnh hơn target | Ví dụ: dùng GPT-4/R1 cho 7B model | Tránh recursive collapse [15] |
| Không recursive generation | Synthetic data không được tạo từ model đang train hoặc model cùng family yếu hơn | Shumailov et al., Nature 2024 [15] |
| Verification bắt buộc | Code: test cases pass. Math: answer verified. Text: LLM judge ≥ 3.5/5 | OLMo-3 Dolci pipeline [5] |
| Metadata tracking | Mọi synthetic doc phải có: source_model, generation_date, verification_method, synthetic=true | Traceability |
| Tỷ lệ tối đa theo tầng | Pretraining ≤5%, Mid-training ≤40%, Long-context ≤15% | Tổng hợp từ [3][5][11][14] |
| Diversity check | ≤ 10% synthetic docs từ cùng 1 prompt template | Tránh mode collapse |
| Accumulate, không replace | Synthetic data thêm vào real data, không thay thế | Dohmatob et al., "Is Model Collapse Inevitable?", arXiv:2404.01413 [20] |

---

## Tài liệu tham khảo

| # | Tài liệu | Link |
|---|---------|------|
| 1 | SlimPajama-DC (Shen et al., 2023) | https://arxiv.org/abs/2309.10818 |
| 2 | 2 OLMo 2 Furious (Team OLMo, 2024) | https://arxiv.org/abs/2501.00656 |
| 3 | Mid-Training of LLMs: A Survey (Mo et al., 2025) | https://arxiv.org/abs/2510.06826 |
| 4 | The FineWeb Datasets (Penedo et al., 2024) | https://arxiv.org/abs/2406.17557 |
| 5 | OLMo 3 Technical Report (Team OLMo, 2025) | https://arxiv.org/abs/2512.13961 |
| 6 | The Llama 3 Herd of Models (Dubey et al., 2024) | https://arxiv.org/abs/2407.21783 |
| 7 | GPT-4 Technical Report (OpenAI, 2023) | https://arxiv.org/abs/2303.08774 |
| 8 | Investigating Data Contamination (Deng et al., 2023) | https://arxiv.org/abs/2311.09783 |
| 9 | Dolma (Soldaini et al., 2024) | https://arxiv.org/abs/2402.00159 |
| 10 | CCNet (Wenzek et al., 2019) | https://arxiv.org/abs/1911.00359 |
| 11 | SmolLM2 (Allal et al., 2025) | https://arxiv.org/abs/2502.02737 |
| 12 | Scaling Language Models: Gopher (Rae et al., 2021) | https://arxiv.org/abs/2112.11446 |
| 13 | The RefinedWeb Dataset (Penedo et al., 2023) | https://arxiv.org/abs/2306.01116 |
| 14 | Hunyuan-Large (Sun et al., 2024) | https://arxiv.org/abs/2411.02265 |
| 15 | AI models collapse (Shumailov et al., Nature 2024) | https://www.nature.com/articles/s41586-024-07566-y |
| 16 | OpenCoder (Huang et al., 2024) | https://arxiv.org/abs/2411.04905 |
| 17 | Qwen3 Technical Report (Yang et al., 2025) | https://arxiv.org/abs/2505.09388 |
| 18 | Phi-4 Technical Report (Abdin et al., 2024) | https://arxiv.org/abs/2412.08905 |
| 19 | How to Train Long-Context LMs (Gao et al., 2024) | https://arxiv.org/abs/2410.02660 |
| 20 | Is Model Collapse Inevitable? (Dohmatob et al., 2024) | https://arxiv.org/abs/2404.01413 |
| 21 | Deduplicating Training Data (Lee et al., 2022) | https://arxiv.org/abs/2107.06499 |
| 22 | ConTAM: Evaluation Data Contamination (Dekoninck et al., 2024) | https://arxiv.org/abs/2411.03923 |
| 23 | Strong Model Collapse (Dohmatob et al., 2024) | https://arxiv.org/abs/2410.04840 |
