# Pretraining Phase: Phân tích chi tiết từng tầng

## Tổng quan Pipeline

```
Pretraining (6T tokens) → Mid-training (100B tokens) → Long-context (100B tokens) → Base Model
```

Mỗi tầng có mục tiêu, tiêu chí dữ liệu và lý do riêng. Tài liệu này phân tích dựa trên các technical report của OLMo-3, Llama 3, DeepSeek-V3, Qwen 3, SmolLM2, và survey "Mid-Training of Large Language Models" (Mo et al., 2025).

> Quy ước trích dẫn: `[N]` tương ứng với mục N trong bảng Tài liệu tham khảo cuối file.

---

## Tầng 1: Pretraining (General Pretraining)

### Mục tiêu
Xây dựng nền tảng ngôn ngữ rộng: model học đoán từ tiếp theo (next-token prediction) từ hàng nghìn tỷ tokens, hấp thụ kiến thức tổng quát về ngôn ngữ, thế giới, logic cơ bản. [1][3][4][5]

### Dữ liệu

**Quy mô:** Hàng nghìn tỷ tokens (T-scale).

| Model | Tokens Pretraining | Nguồn chính | Ref |
|-------|-------------------|-------------|-----|
| OLMo-3 | 5.9T (Dolma 3 Mix) | Web, code, PDF academic, math | [1] |
| Llama 3 405B | 15T | Web, code, multilingual | [3] |
| DeepSeek-V3 | 14.8T | Web, code, math, multilingual | [4] |
| Qwen 3 | 30T | Web, code, 119 ngôn ngữ | [5] |
| SmolLM2 | 10T (3 stages) | Web (FineWeb-Edu, DCLM), code | [6] |

**Thành phần dữ liệu và tỷ lệ:**

| Loại dữ liệu | Tỷ lệ phổ biến | Mô tả | Ref |
|--------------|----------------|-------|-----|
| Web text (filtered) | 50-75% | CommonCrawl đã lọc, FineWeb-Edu, DCLM, RefinedWeb | [6][9][11] |
| Code | 15-25% | GitHub, StackV2, nhiều ngôn ngữ lập trình | [3][6][12] |
| Math/STEM | 5-15% | OpenWebMath, AutoMathText, academic papers | [6][13] |
| Academic PDF | 5-10% | arXiv, PeS2o, PDF crawled | [1][14] |
| Multilingual | 5-15% | Tùy model, Llama 3 >5%, Qwen 3 rất cao | [3][5] |
| Books/Wikipedia | 3-5% | Wikipedia, sách public domain | [2] |

**Ví dụ cụ thể - SmolLM2 (có công bố chi tiết nhất) [6]:**
- Stage 1 (6T tokens): 90% web, 10% code. Web chia thành 60% FineWeb-Edu + 40% DCLM.
- Stage 2 (2T tokens): 75% web, 20% code, 5% math.
- Stage 3 (2T tokens): 74% web, 16% code, 10% math.

→ Xu hướng: tỷ lệ code và math tăng dần qua các stage. [2][6]

### Tiêu chí chất lượng dữ liệu

| Tiêu chí | Phương pháp | Tại sao | Ref |
|----------|-------------|---------|-----|
| Deduplication | MinHash, exact dedup, semantic dedup | Dữ liệu trùng lặp gây overfitting, lãng phí compute. Dolma 3 dùng [duplodocus](https://github.com/allenai/duplodocus) để dedup | [1][15] |
| Quality filtering | Classifier-based scoring, heuristic rules | Loại bỏ spam, nội dung chất lượng thấp. FineWeb-Edu dùng classifier đánh giá "educational value" | [9][11] |
| Toxicity filtering | Keyword + classifier | Giảm nội dung độc hại, bias | [1][3] |
| Decontamination | N-gram overlap check | Tránh data evaluation bị lẫn vào training → kết quả benchmark không đáng tin | [1][10] |
| Language filtering | FastText classifier | Đảm bảo tỷ lệ ngôn ngữ đúng mục tiêu | [9] |

### Tại sao tiêu chí này quan trọng?

- **Dedup**: Kaplan Scaling Laws cho thấy mỗi token mới mang thông tin mới → token trùng lặp = lãng phí compute [16]. Lee et al. (2022) chứng minh dedup cải thiện perplexity đáng kể [15].
- **Quality filtering**: Không phải mọi web text đều hữu ích. FineWeb-Edu chứng minh rằng lọc theo "educational value" cải thiện MMLU và ARC so với dùng raw web data [9]. DCLM cho kết quả tốt hơn trên commonsense và reasoning tasks [11].
- **Decontamination**: OLMo-3 đặc biệt nhấn mạnh điều này vì là fully-open model. Họ chứng minh rằng RLVR với random rewards không còn hiệu quả khi data đã decontaminate đúng cách → các kết quả trước đó có thể do data contamination [1][8].

### Data Mixing - Cách tìm tỷ lệ tối ưu

OLMo-3 dùng **swarm optimization** (tương tự RegMix [17]):
1. Random sample nhiều tỷ lệ mix khác nhau (5× số data sources)
2. Train proxy model 30M params trên 3B tokens mỗi mix
3. Evaluate trên benchmark suite
4. Dùng generalized linear model dự đoán performance → tìm mix tối ưu

Khi data sources thay đổi, dùng **conditional mixing**: giữ nguyên mix cũ như "virtual domain", chỉ optimize phần mới. [1][8]

OLMo-3 còn dùng **quality-aware upsampling**: data chất lượng cao nhất được lặp lại ~7x, data trung bình lặp ít hơn. Không phải binary filter mà là upsampling curve liên tục. [1]

---

## Tầng 2: Mid-training (Annealing)

### Mục tiêu
Chuyển model từ "biết rộng" sang "giỏi sâu" ở các lĩnh vực quan trọng: code, math, reasoning, instruction following. Đây là giai đoạn chuyển tiếp giữa pretraining thô và post-training tinh. [2]

Lý thuyết đằng sau (theo survey Mo et al., 2025) [2]:
- **Gradient Noise Scale**: data chất lượng cao tạo gradient variance lớn hơn → thoát khỏi sharp minima [18]
- **Information Bottleneck**: model nén bớt features nhiễu, giữ lại features có ý nghĩa [19]
- **Curriculum Learning**: dữ liệu được tinh chỉnh dần từ dễ → khó [20]

### Dữ liệu

**Quy mô:** Nhỏ hơn nhiều so với pretraining, nhưng chất lượng cao hơn rất nhiều.

| Model | Tokens Mid-training | Ghi chú | Ref |
|-------|-------------------|---------|-----|
| OLMo-3 | 100B (Dolmino Mix) | Iterative microannealing + integration tests | [1] |
| OLMo-2 | ~600B | 3 runs × 50B (7B), 3×100B + 1×300B (13B) | [10] |
| Llama 3 405B | 40M (annealing cuối) | Rất ít tokens nhưng upsampling data tốt nhất | [3] |
| SmolLM2 | 1T | 58% web, 24% code, 14% math, 4% synthetic | [6] |
| Qwen 3 | 5T | STEM, code, reasoning, synthetic tăng mạnh | [5] |
| MiMo-7B | 4T | Math + code chiếm ~70% | [2][21] |

**Thành phần dữ liệu:**

| Loại | Vai trò | Ví dụ |
|------|---------|-------|
| HQ Web (filtered) | Duy trì kiến thức tổng quát, tránh catastrophic forgetting | DCLM-Baseline, FineWeb-Edu |
| Code | Tăng khả năng symbolic reasoning, code generation | StackV2, CodeSearchNet, EvolInstructCode |
| Math/STEM | Tăng mathematical reasoning | MetaMath, GSM8K, FineMath, OpenWebMath |
| Instruction & QA | Dạy model hiểu intent, chuẩn bị cho post-training | FLAN, StackExchange QA, OpenOrca |
| Synthetic data | Bổ sung domain thiếu, tăng diversity | Cosmopedia, TuluMath, Dolmino SynthMath |
| Reasoning/CoT | Dạy decompose vấn đề phức tạp | Synthetic CoT, step-by-step solutions |

### Tiêu chí dữ liệu mid-training

| Tiêu chí | Chi tiết | Cơ sở | Ref |
|----------|---------|-------|-----|
| Chất lượng > Số lượng | Ít tokens nhưng mỗi token phải có giá trị cao | OLMo-2: chỉ 50-100B tokens mid-training nhưng cải thiện 10+ điểm trung bình | [10] |
| Giữ distributional continuity | Giữ lại 60-84% data từ pretraining distribution | OpenCoder giữ 84% pretraining data → tránh catastrophic forgetting | [22] |
| Domain-specific data dù ít vẫn hiệu quả | Thêm ít math/code data cũng tạo gain lớn | OLMo-2: "even a small fraction of domain-specific data can produce disproportionate performance gains" | [10] |
| Synthetic data bổ sung | Dùng LLM mạnh hơn generate data cho domain thiếu | Hunyuan-Large: 1.5T synthetic tokens trong 7T pretraining | [23] |
| Moderate repetition OK | Lặp data chất lượng cao 2-3 lần vẫn có lợi | OLMo-2 và Charton et al.: models trained on smaller repeated datasets outperform larger unrepeated ones | [10][2] |
| Không overtrain | Train quá nhiều tokens mid-training → giảm khả năng fine-tune sau | Springer et al. (2025): "overtrained models are harder to fine-tune" | [24] |

### So sánh tỷ lệ mid-training data giữa các model

| Model | Web | Code | Math | Instruction | Synthetic | Reasoning | Ref |
|-------|-----|------|------|-------------|-----------|-----------|-----|
| SmolLM2 | 58% | 24% | 14% | — | 4% | — | [6] |
| Llama 3 | 50% | 17% | 25% | — | — | 8% multilingual | [3] |
| MiMo-7B | ~30% | ~35% | ~35% | — | — | — | [21] |
| Granite 3.0 | 5% | 10% | 10% | 10% | — | — | [25] |
| Pangu Pro MoE (annealing) | — | — | 18% STEM | 20% instruction | — | CoT | [26] |

→ Xu hướng chung: code + math chiếm 30-70% mid-training data, tăng rất mạnh so với pretraining.

### Cách OLMo-3 tìm mid-training mix

Quy trình iterative 2 bước:
1. **Parallel feedback**: Nhiều data sources được test song song qua microannealing experiments (train nhỏ 10B tokens: 5B web + 5B target data)
2. **Integration tests**: Sources tốt được gộp vào centralized run 100B tokens

5 rounds integration tests được thực hiện. Kết quả: instruction và reasoning data có lợi gần như universal trên mọi benchmark. [1][8]

### Kết quả mid-training đáng chú ý

| Model | Metric Uplift | Ref |
|-------|--------------|-----|
| OLMo-2 7B | +10.6 điểm trung bình, GSM8K +43.4, DROP +20.1 | [10] |
| OLMo-2 13B | +10.3 điểm trung bình, GSM8K +37.8, DROP +21.1 | [10] |
| Llama 3 8B | GSM8K +24.0%, MATH +6.4% (nhưng 405B gần như không tăng) | [3] |
| SmolLM2 | Đạt performance tương đương Qwen3 chỉ với 22% tokens (8T vs 36T) | [2][6] |

---

## Tầng 3: Long-context Training

### Mục tiêu
Mở rộng context window từ ngắn (4K-8K tokens) lên dài (32K-128K+) để model xử lý được tài liệu dài, multi-turn chat, tool use phức tạp.

Tại sao không train long-context từ đầu? Vì chi phí tính toán tăng theo O(n²) với sequence length trong attention → train 128K từ đầu sẽ cực kỳ đắt. [7]

### Dữ liệu

**Quy mô:**

| Model | Tokens Long-context | Context mục tiêu | Ref |
|-------|-------------------|------------------|-----|
| OLMo-3 32B | 100B | 8K → ~65K | [1] |
| OLMo-3 7B | 50B | 8K → ~65K | [1] |
| Llama 3 405B | 800B | → 128K (6 stages) | [3] |
| DeepSeek-V3 | 120B (2 stages) | 4K → 32K → 128K | [4] |
| Qwen 3 | ~500B | → 128K | [5] |
| SmolLM2 | 75B | 2K → 8K | [6] |

**Thành phần dữ liệu:**

| Loại | Tỷ lệ | Mô tả |
|------|--------|-------|
| Long documents (tự nhiên) | 30-40% | Academic PDFs, books, code repositories |
| Short-context data (từ mid-training) | 60-70% | Giữ performance trên input ngắn |
| Synthetic long-context | 5-15% | Information extraction tasks, long QA |

**Ví dụ cụ thể:**
- OLMo-3: 34% long-context + 66% short-context (Dolma 3 Longmino Mix) [1]
- SmolLM2: 40% long documents + 60% Stage 4 mixture [6]
- Hunyuan-Large: 25% natural long data (books, code) + 75% normal length [23]
- Qwen 3: 75% long data (16K-32K), 25% short (4K-16K) [5]

### Tiêu chí dữ liệu long-context

| Tiêu chí | Chi tiết | Cơ sở | Ref |
|----------|---------|-------|-----|
| Phải mix long + short | Chỉ train long data → performance ngắn giảm | ProLong-8B và Phi-4: "training solely on long data can hurt performance" | [7][27] |
| Long data phải tự nhiên | Nối nhiều doc ngắn thành doc dài kém hơn doc dài tự nhiên | Phi-4: "naturally long-form content outperforms artificially concatenated data" | [27] |
| GZIP filtering | Loại bỏ top/bottom 20% compressibility | OLMo-3: loại doc quá redundant hoặc quá random. Hiệu quả hơn perplexity-based methods | [1] |
| Books + code là nguồn tốt nhất | Tự nhiên dài, có cấu trúc logic xuyên suốt | ProLong-8B, Phi-4 đều highlight books và code repos | [7][27] |
| Synthetic long-context tasks | Tạo tasks yêu cầu tổng hợp thông tin từ doc dài | OLMo-3 dùng CLIPPER: chia doc dài → extract noun phrases → LLM tạo aggregation tasks | [1][28] |
| Progressive extension | Tăng dần context: 4K→32K→128K thay vì nhảy thẳng | DeepSeek-V3, Qwen 3, MiMo-7B đều dùng staged extension | [4][5][21] |

### Kỹ thuật Context Extension

| Kỹ thuật | Model sử dụng | Ý tưởng | Ref |
|----------|--------------|---------|-----|
| ABF (Adjusted Base Frequency) | OLMo-3, Phi-4, SmolLM2, Hunyuan | Tăng RoPE base frequency (10K→250K+) | [2][23] |
| YaRN | OLMo-3, DeepSeek-V3, Qwen 3 | NTK-by-parts + temperature scaling | [29] |
| Position Interpolation (PI) | Gemma 3 | Nén vị trí đều vào range đã train | [30] |
| LongRoPE | Phi-3, MiniCPM-4 | Học per-dimension scale factors | [31] |

OLMo-3 dùng YaRN chỉ trên full attention layers (không áp dụng cho SWA layers) → kết quả tốt nhất trên Needle-in-a-Haystack tests. [1][8]

---

## Tầng 4: Base Model (Kết quả)

### Mục tiêu
Tạo ra model "thô" hoàn chỉnh: biết nhiều, suy luận được, xử lý context dài — nhưng chưa biết cách trả lời người dùng. Base model là nền tảng cho mọi variant sau đó (Instruct, Think, RL-Zero).

### Đặc điểm Base Model tốt

| Tiêu chí | Giải thích |
|----------|-----------|
| Broad knowledge | Trả lời được MMLU, ARC, HellaSwag ở mức cao |
| Math/Code capability | GSM8K, MATH, HumanEval có signal rõ ràng |
| Long-context | RULER, Needle-in-a-Haystack pass |
| Post-trainability | Dễ fine-tune thành Instruct/Think. Overtrained model khó fine-tune hơn [24] |

### So sánh Base Models

| Model | MMLU | GSM8K | HumanEval | Context | Ref |
|-------|------|-------|-----------|---------|-----|
| OLMo-3 7B | Competitive | Strong gains from mid-training | Competitive | ~65K | [1] |
| OLMo-3 32B | Near Qwen-2.5 | Near Qwen-2.5 | Near Qwen-2.5 | ~65K | [1] |
| Llama 3 8B | Strong | +24% from annealing | Strong | 128K | [3] |
| Qwen 3 | SOTA open-weight | SOTA | SOTA | 128K | [5] |

OLMo-3 là fully-open model mạnh nhất (weights + data + code + checkpoints), nhưng vẫn thua open-weight models như Qwen 3 do phải loại bỏ một số data sources để giữ commercial license. [1][8]

---

## Tổng kết: So sánh 4 tầng

| | Pretraining | Mid-training | Long-context | Base Model |
|--|-------------|-------------|-------------|------------|
| **Mục tiêu** | Kiến thức rộng | Kỹ năng sâu | Context dài | Nền tảng hoàn chỉnh |
| **Tokens** | 5-30T | 40M-5T | 50B-800B | — |
| **Data quality** | Lọc cơ bản | Lọc kỹ, curated | Mix long+short | — |
| **Tỷ lệ code+math** | 20-35% | 30-70% | Giữ từ mid-training | — |
| **Synthetic data** | Ít/không | Có, quan trọng | Có (long QA) | — |
| **Learning rate** | Warmup → decay | Tiếp tục decay/annealing | Decay thấp | — |
| **Compute** | >90% tổng | ~5-8% | ~2-5% | — |

---

## Tài liệu tham khảo

| # | Tài liệu | Link |
|---|---------|------|
| 1 | OLMo 3 Technical Report (Team OLMo, 2025) | https://arxiv.org/abs/2512.13961 |
| 2 | Mid-Training of LLMs: A Survey (Mo et al., 2025) | https://arxiv.org/abs/2510.06826 |
| 3 | The Llama 3 Herd of Models (Dubey et al., 2024) | https://arxiv.org/abs/2407.21783 |
| 4 | DeepSeek-V3 Technical Report (2024) | https://arxiv.org/abs/2412.19437 |
| 5 | Qwen3 Technical Report (Yang et al., 2025) | https://arxiv.org/abs/2505.09388 |
| 6 | SmolLM2: Data-Centric Training of a Small LM (Allal et al., 2025) | https://arxiv.org/abs/2502.02737 |
| 7 | How to Train Long-Context LMs Effectively (Gao et al., 2024) | https://arxiv.org/abs/2410.02660 |
| 8 | OLMo 3 Deep Dive (Cameron R. Wolfe, 2025) | https://cameronrwolfe.substack.com/p/olmo-3 |
| 9 | The FineWeb Datasets (Penedo et al., 2024) | https://arxiv.org/abs/2406.17557 |
| 10 | 2 OLMo 2 Furious (Team OLMo, 2024) | https://arxiv.org/abs/2501.00656 |
| 11 | DataComp-LM: In Search of the Next Generation of Training Sets (Li et al., 2024) | https://arxiv.org/abs/2406.11794 |
| 12 | StarCoder 2 and The Stack v2 (Lozhkov et al., 2024) | https://arxiv.org/abs/2402.19173 |
| 13 | OpenWebMath: An Open Dataset of High-Quality Math Web Text (Paster et al., 2023) | https://arxiv.org/abs/2310.06786 |
| 14 | peS2o: Pretraining Efficiently on S2ORC (Soldaini & Lo, 2023) | https://github.com/allenai/pes2o |
| 15 | Deduplicating Training Data Makes LMs Better (Lee et al., 2022) | https://arxiv.org/abs/2107.06499 |
| 16 | Scaling Laws for Neural Language Models (Kaplan et al., 2020) | https://arxiv.org/abs/2001.08361 |
| 17 | RegMix: Data Mixture as Regression for LM Pre-training (Liu et al., 2024) | https://arxiv.org/abs/2407.01492 |
| 18 | An Empirical Model of Large-Batch Training (McCandlish et al., 2018) | https://arxiv.org/abs/1812.06162 |
| 19 | On Feature Learning in the Presence of Spurious Correlations (Izmailov et al., 2022) | https://arxiv.org/abs/2210.11369 |
| 20 | Curriculum Learning for Small Code LMs (Naïr et al., 2024) | https://arxiv.org/abs/2407.10194 |
| 21 | MiMo-7B Technical Report (Xiaomi, 2025) | https://github.com/XiaomiMiMo/MiMo |
| 22 | OpenCoder: The Open Cookbook for Top-Tier Code LLMs (Huang et al., 2024) | https://arxiv.org/abs/2411.04905 |
| 23 | Hunyuan-Large: An Open-Source MoE Model (Sun et al., 2024) | https://arxiv.org/abs/2411.02265 |
| 24 | Overtrained LMs Are Harder to Fine-Tune (Springer et al., 2025) | https://arxiv.org/abs/2503.19206 |
| 25 | Granite 3.0 Language Models (IBM Granite Team, 2024) | https://github.com/ibm-granite/granite-3.0-language-models |
| 26 | Pangu Pro MoE: Mixture of Grouped Experts (Li et al., 2025) | https://arxiv.org/abs/2505.21411 |
| 27 | Phi-4 Technical Report (Abdin et al., 2024) | https://arxiv.org/abs/2412.08905 |
| 28 | CLIPPER: Compression Enables Long-Context Synthetic Data (Pham et al., 2025) | https://arxiv.org/abs/2502.14854 |
| 29 | YaRN: Efficient Context Window Extension of LLMs (Peng et al., 2023) | https://arxiv.org/abs/2309.00071 |
| 30 | Extending Context Window of LLMs via Position Interpolation (Chen et al., 2023) | https://arxiv.org/abs/2306.15595 |
| 31 | LongRoPE: Extending LLM Context Window Beyond 2M Tokens (Ding et al., 2024) | https://arxiv.org/abs/2402.13753 |
