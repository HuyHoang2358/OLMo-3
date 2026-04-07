## Giải thích khái niệm
### 1. Đơn vị đo dữ liệu

#### Token là gì?
Token là đơn vị nhỏ nhất mà LLM xử lý. Một token có thể là:
- Một từ: `hello` → 1 token
- Một phần của từ: `understanding` → `under` + `standing` → 2 tokens
- Một ký tự đặc biệt: dấu câu, khoảng trắng

Quy ước ước lượng: **1 token ≈ 0.75 từ tiếng Anh** (hay ~4 ký tự).

#### Đơn vị viết tắt

| Viết tắt | Đầy đủ | Số lượng tokens |
|----------|--------|-----------------|
| **B** | Billion | 1,000,000,000 (10⁹) |
| **T** | Trillion | 1,000,000,000,000 (10¹²) |

→ 1T = 1,000B

#### Áp dụng vào các dataset của OLMo-3

| Dataset | Kích thước | Quy đổi | Ước lượng số từ |
|---------|-----------|---------|-----------------|
| Dolma 3 | ~9.3T tokens | 9,300B tokens | ~7T từ tiếng Anh |
| Dolma 3 Mix | 5.9T tokens | 5,900B tokens | ~4.4T từ |
| Dolmino | 100B tokens | 0.1T tokens | ~75B từ |
| Longmino | ~50B tokens | 0.05T tokens | ~37.5B từ |

Để hình dung: một cuốn sách trung bình ~80,000 từ ≈ 100K tokens. Vậy:
- Dolma 3 (~9.3T tokens) ≈ **93 triệu cuốn sách**
- Dolmino (100B tokens) ≈ **1 triệu cuốn sách**

### 2. Định luật quy mô (Scaling Laws)

Scaling Laws mô tả mối quan hệ giữa 3 yếu tố chính quyết định hiệu năng LLM:

#### Ba biến số cốt lõi

| Ký hiệu | Tên | Ý nghĩa | Đơn vị |
|----------|-----|---------|--------|
| **N** | Parameters | Số lượng tham số của model | B (billions) |
| **D** | Dataset size | Lượng dữ liệu huấn luyện | Tokens |
| **C** | Compute | Tổng năng lực tính toán | FLOPs |

#### Mối quan hệ

Công thức gần đúng:

```
C ≈ 6 × N × D
```

Nghĩa là: tổng compute ≈ 6 × (số tham số) × (số tokens train).

Ví dụ: Train model 7B trên 1T tokens:
```
C ≈ 6 × 7×10⁹ × 1×10¹² = 4.2×10²² FLOPs
```

#### Kaplan Scaling Laws (2020)

Loss giảm theo power law khi tăng bất kỳ biến nào:

```
L(N) ∝ N^(-0.076)    — tăng params → loss giảm
L(D) ∝ D^(-0.095)    — tăng data → loss giảm
L(C) ∝ C^(-0.050)    — tăng compute → loss giảm
```

Kết luận: tăng data hiệu quả hơn tăng params (mũ -0.095 > -0.076).

#### Chinchilla Scaling Laws (Hoffmann et al., 2022)

Cải tiến quan trọng: với budget compute cố định, **nên cân bằng N và D**.

Quy tắc Chinchilla: **D ≈ 20 × N** (số tokens nên gấp ~20 lần số params).

| Model | Params (N) | Tokens tối ưu (20×N) | Thực tế |
|-------|-----------|----------------------|---------|
| 7B | 7B | 140B | OLMo-3 train nhiều hơn rất nhiều |
| 32B | 32B | 640B | OLMo-3 train nhiều hơn rất nhiều |

→ OLMo-3 train **over-Chinchilla** (dùng nhiều data hơn tối ưu) vì mục tiêu là model nhỏ nhưng mạnh khi inference, chấp nhận tốn compute lúc train.

#### Tại sao Scaling Laws quan trọng?

- **Dự đoán trước hiệu năng** mà không cần train model lớn: train model nhỏ → ngoại suy
- **Phân bổ ngân sách tối ưu**: biết nên đổ tiền vào GPU, data, hay model size
- **Giải thích trend hiện tại**: các model mới (Llama 3, OLMo-3) đều train over-Chinchilla — ưu tiên inference efficiency hơn training efficiency

#### FLOPs là gì?

**FLOP** = Floating Point Operation — một phép tính số thực (cộng, nhân, chia...).

**FLOPs** (số nhiều) = tổng số phép tính cần thực hiện cho một tác vụ.

**FLOPS** (viết hoa S = per Second) = số phép tính mỗi giây — đo sức mạnh GPU.

| Đơn vị | Giá trị | Ví dụ |
|--------|---------|-------|
| TFLOPS | 10¹² FLOPS | Hiệu năng GPU |
| PetaFLOPs | 10¹⁵ FLOPs | Tổng compute nhỏ |
| ExaFLOPs | 10¹⁸ FLOPs | Tổng compute train LLM |

#### Liên hệ với NVIDIA B200

Thông số B200 (Blackwell architecture):

| Precision | Hiệu năng (dense) |
|-----------|--------------------|
| BF16/FP16 | 2,250 TFLOPS |
| FP8 | 4,500 TFLOPS |
| FP4 | 9,000 TFLOPS |

Training LLM thường dùng BF16 → lấy **2,250 TFLOPS** làm cơ sở.

#### Ví dụ: Train OLMo-3 7B cần bao nhiêu GPU-giờ?

```
Tổng compute: C ≈ 6 × N × D
             = 6 × 7×10⁹ × 5.9×10¹² 
             = 2.48×10²³ FLOPs

B200 BF16:   2,250 TFLOPS = 2.25×10¹⁵ FLOPS

Giả sử GPU utilization ~50% (MFU thực tế):
  Effective = 2.25×10¹⁵ × 0.5 = 1.125×10¹⁵ FLOPS

Thời gian = 2.48×10²³ / 1.125×10¹⁵ = 2.2×10⁸ giây
          = ~2,546 ngày trên 1 GPU
          = ~10.6 ngày trên 256 GPU B200
          = ~5.3 ngày trên 512 GPU B200
```

#### So sánh nhanh B200 vs H100

| | B200 | H100 SXM |
|--|------|----------|
| BF16 | 2,250 TFLOPS | ~989 TFLOPS |
| FP8 | 4,500 TFLOPS | ~1,979 TFLOPS |
| VRAM | 192 GB HBM3e | 80 GB HBM3 |
| TDP | 1,000W | 700W |

→ B200 mạnh gấp ~2.3x H100 ở BF16. Cùng bài toán train OLMo-3 7B, dùng H100 sẽ cần ~2.3x nhiều GPU hơn hoặc train lâu hơn 2.3x.

### 3. Post-training: SFT, DPO, RLVR

Sau khi pretraining xong, model chỉ biết "dự đoán token tiếp theo" — nó chưa biết trả lời câu hỏi, tuân theo chỉ dẫn, hay suy luận. Post-training là giai đoạn dạy model những kỹ năng đó, gồm 3 bước chính:

```
Base Model ──→ SFT ──→ DPO ──→ RLVR ──→ Final Model
(biết ngôn ngữ)  (biết trả lời) (biết chọn câu tốt) (biết suy luận)
```

#### 3.1 SFT — Supervised Fine-Tuning (Tinh chỉnh có giám sát)

**Mục đích**: Dạy model cách trả lời theo format mong muốn.

**Cách hoạt động**: Cho model xem hàng triệu cặp (câu hỏi, câu trả lời mẫu) và train nó bắt chước.

```
Input:  "Giải phương trình x² - 5x + 6 = 0"
Output: "Ta có: x² - 5x + 6 = (x-2)(x-3) = 0
         Vậy x = 2 hoặc x = 3"
```

**Ví dụ thực tế trong OLMo 3**:
- Dataset: Dolci Think SFT — ~2.3M examples
- Domains: math, code, science, chat, instruction following
- Completions được generate bởi DeepSeek-R1 hoặc QwQ-32B, rồi lọc chất lượng

**Ưu điểm**: Đơn giản, hiệu quả, model nhanh chóng học được format output.

**Hạn chế**: Model chỉ học bắt chước — nếu data mẫu có lỗi, model cũng học lỗi. Không phân biệt được câu trả lời "tốt" vs "tạm được".

---

#### 3.2 DPO — Direct Preference Optimization (Tối ưu trực tiếp theo sở thích)

**Mục đích**: Dạy model phân biệt câu trả lời tốt vs xấu, ưu tiên sinh ra câu tốt hơn.

**Cách hoạt động**: Cho model xem các cặp so sánh (chosen vs rejected) cho cùng một câu hỏi:

```
Câu hỏi: "Viết hàm sort trong Python"

✅ Chosen (tốt):
def sort_list(arr):
    return sorted(arr)

❌ Rejected (xấu):
def sort_list(arr):
    # TODO: implement later
    pass
```

Model được train để tăng xác suất sinh ra chosen và giảm xác suất sinh ra rejected.

**Công thức trực giác**:
```
Loss = -log(P(chosen) / P(rejected))
→ Muốn loss nhỏ → P(chosen) phải >> P(rejected)
→ Model học ưu tiên câu trả lời tốt hơn
```

**Kỹ thuật Delta Learning trong OLMo 3**:
- Chosen: sinh bởi model mạnh (Qwen-3-32B)
- Rejected: sinh bởi model yếu (Qwen-3-0.6B)
- Chênh lệch chất lượng lớn → model học phân biệt dễ hơn

**So sánh SFT vs DPO**:

| | SFT | DPO |
|--|-----|-----|
| Data | (input, output) | (input, chosen, rejected) |
| Học gì | Bắt chước câu trả lời mẫu | Phân biệt tốt vs xấu |
| Tín hiệu | Tuyệt đối (đây là đáp án đúng) | Tương đối (cái này tốt hơn cái kia) |

---

#### 3.3 RLVR — Reinforcement Learning with Verifiable Rewards (Học tăng cường với phần thưởng kiểm chứng được)

**Mục đích**: Dạy model tự cải thiện khả năng suy luận bằng cách thử-sai và nhận phản hồi.

**Cách hoạt động**:

```
1. Cho model một bài toán
2. Model tự sinh ra nhiều lời giải (rollouts)
3. Kiểm tra từng lời giải: đúng → reward = 1, sai → reward = 0
4. Cập nhật model: tăng xác suất sinh lời giải đúng, giảm xác suất sinh lời giải sai
5. Lặp lại hàng nghìn lần
```

**Ví dụ cụ thể**:
```
Bài toán: "2 + 3 × 4 = ?"

Rollout 1: "2 + 3 × 4 = 2 + 12 = 14" → ✅ reward = 1
Rollout 2: "2 + 3 × 4 = 5 × 4 = 20" → ❌ reward = 0
Rollout 3: "2 + 3 × 4 = 14"          → ✅ reward = 1

→ Model học: cách giải 1 và 3 tốt, tránh cách giải 2
```

**"Verifiable" nghĩa là gì?**

Reward phải kiểm chứng được bằng rule, không cần con người đánh giá:

| Domain | Cách verify |
|--------|------------|
| Math | So sánh đáp số với đáp án đúng |
| Code | Chạy test cases, đếm số test pass |
| Instruction following | Kiểm tra ràng buộc cụ thể (độ dài, format...) |
| Chat (không verifiable) | Dùng LLM judge thay thế |

**Thuật toán GRPO (Group Relative Policy Optimization)**:

OLMo 3 dùng GRPO — một biến thể của PPO đơn giản hơn:

```
Với mỗi câu hỏi q:
  1. Sinh G câu trả lời {o₁, o₂, ..., oG}
  2. Tính reward cho mỗi câu: {r₁, r₂, ..., rG}
  3. Tính advantage: Aᵢ = (rᵢ - mean(r)) / std(r)
     → Câu trả lời tốt hơn trung bình nhóm → advantage > 0
     → Câu trả lời kém hơn trung bình nhóm → advantage < 0
  4. Cập nhật model: tăng xác suất câu có advantage > 0
```

Điểm khác biệt so với RLHF truyền thống: GRPO **không cần train một reward model riêng** — nó so sánh các câu trả lời trong cùng nhóm với nhau.

---

#### So sánh tổng hợp 3 phương pháp

| | SFT | DPO | RLVR |
|--|-----|-----|------|
| **Ẩn dụ** | Học sinh chép bài mẫu | Học sinh so sánh 2 bài, chọn bài tốt hơn | Học sinh tự làm bài, được chấm điểm, tự cải thiện |
| **Tín hiệu học** | Đáp án mẫu | Cặp so sánh (tốt/xấu) | Reward (đúng/sai) |
| **Khám phá** | Không (chỉ bắt chước) | Hạn chế (chọn từ 2 có sẵn) | Cao (tự sinh nhiều cách giải) |
| **Chi phí** | Thấp | Trung bình | Cao (cần nhiều inference) |
| **Hiệu quả cho** | Format, kiến thức cơ bản | Alignment, chất lượng output | Suy luận, giải quyết vấn đề |

#### Pipeline trong OLMo 3

```
Base Model
    │
    ▼
SFT (2.3M examples, 2 epochs)
    │  → Model biết format, biết output reasoning trace
    ▼
DPO (150-200K preference pairs)
    │  → Model biết chọn câu trả lời chất lượng hơn
    ▼
RLVR/GRPO (~100K prompts, math + code + IF + chat)
    │  → Model tự cải thiện suy luận qua thử-sai
    ▼
OLMo 3 Think (reasoning model)
```

### 4. Fully Open Models vs Open-Weight Models

Hai khái niệm này thường bị nhầm lẫn. Sự khác biệt nằm ở **mức độ công khai** của các thành phần tạo nên model.

#### 4.1 Open-Weight Models (Mô hình mở trọng số)

**Chỉ công khai weights** (file trọng số đã train xong) — đủ để chạy inference và fine-tune, nhưng **không thể tái tạo lại quá trình training**.

Giống như được tặng một chiếc bánh thành phẩm: bạn ăn được, cắt được, nhưng không biết công thức, nguyên liệu, hay nhiệt độ lò nướng.

**Những gì ĐƯỢC công khai:**
- ✅ Model weights (file `.safetensors`, `.bin`)
- ✅ Tokenizer
- ✅ Technical report (mô tả kiến trúc, kết quả benchmark)
- ✅ Inference code

**Những gì KHÔNG công khai:**
- ❌ Training data (dùng data gì, tỷ lệ bao nhiêu)
- ❌ Training code (cách train cụ thể)
- ❌ Training recipe (hyperparameters, learning rate schedule chi tiết)
- ❌ Intermediate checkpoints (các bước giữa chừng)
- ❌ Data processing pipeline (cách lọc, trộn data)

**Ví dụ điển hình:**

| Model | Tổ chức | Công khai | Không công khai |
|-------|---------|-----------|-----------------|
| **LLaMA 3.1** | Meta | Weights, tokenizer, report | Training data, code, recipe |
| **Qwen 2.5** | Alibaba | Weights, tokenizer, report | Training data, mixing ratio |
| **DeepSeek-V3** | DeepSeek | Weights, report chi tiết | Training data cụ thể |
| **Gemma 3** | Google | Weights, report | Training data, code |
| **Mistral** | Mistral AI | Weights | Hầu hết mọi thứ khác |

**Hệ quả thực tế:**
- Bạn có thể dùng LLaMA 3.1 để build sản phẩm → ✅
- Bạn muốn hiểu tại sao LLaMA 3.1 giỏi math → khó, vì không biết data mix
- Bạn muốn train lại LLaMA 3.1 từ đầu → không thể, thiếu data và recipe
- Bạn muốn kiểm tra data contamination (data train bị trùng data test) → không thể

---

#### 4.2 Fully Open Models (Mô hình mở hoàn toàn)

**Công khai toàn bộ**: weights, data, code, recipe, checkpoints — đủ để **bất kỳ ai cũng có thể tái tạo chính xác** quá trình training từ đầu đến cuối.

Giống như được cho cả công thức, nguyên liệu, video quay từng bước, và nhiệt độ lò chính xác. Bạn có thể nướng lại chiếc bánh y hệt.

**Những gì ĐƯỢC công khai:**
- ✅ Tất cả những gì open-weight có
- ✅ **Training data** (toàn bộ dataset, có thể download)
- ✅ **Training code** (reproduce được)
- ✅ **Training recipe** (hyperparameters, schedule, mixing ratios)
- ✅ **Intermediate checkpoints** (model ở từng giai đoạn)
- ✅ **Data processing pipeline** (code lọc, trộn, đánh giá data)
- ✅ **Evaluation code** (benchmark suite)

**Ví dụ điển hình:**

| Model | Tổ chức | Đặc biệt |
|-------|---------|-----------|
| **OLMo 3** | AI2 | Mọi thứ trên HuggingFace + GitHub, kể cả data Dolma 3 (9T tokens) |
| **OLMo 2** | AI2 | Phiên bản trước, cũng fully open |
| **Pythia** | EleutherAI | 154 checkpoints công khai cho mỗi model size |
| **BLOOM** | BigScience | Dataset ROOTS công khai |

**OLMo 3 công khai những gì cụ thể:**

```
OLMo 3 Artifacts
├── Weights:        allenai/Olmo-3-1125-32B (HuggingFace)
├── Training data:
│   ├── Dolma 3 Pool:     allenai/dolma3_pool (9T tokens)
│   ├── Dolma 3 Mix:      allenai/dolma3_mix-6T-1025
│   ├── Dolmino Mix:      allenai/dolma3_dolmino_mix-100B-1125
│   └── Longmino Pool:    allenai/dolma3_longmino_pool
├── Post-training data:
│   ├── Dolci Think SFT:  allenai/Dolci-Think-SFT-7B
│   ├── Dolci Think DPO:  allenai/Dolci-Think-DPO-32B
│   └── Dolci Think RL:   allenai/Dolci-Think-RL-32B
├── Training code:     github.com/allenai/OLMo-core
├── Eval code:         github.com/allenai/olmes
└── Checkpoints:       Mọi giai đoạn (pretrain, midtrain, SFT, DPO, RL)
```

---

#### 4.3 So sánh trực quan

```
                    Closed    Open-Weight    Fully Open
                    (GPT-4)   (LLaMA 3.1)    (OLMo 3)
                    ───────   ───────────    ──────────
Dùng model          ✅ API     ✅ Local        ✅ Local
Fine-tune           ❌         ✅              ✅
Biết kiến trúc      ❌         ✅              ✅
Biết data gì        ❌         ❌              ✅
Train lại từ đầu    ❌         ❌              ✅
Nghiên cứu data     ❌         ❌              ✅
Kiểm tra contamination ❌      ❌              ✅
```

#### 4.4 Tại sao Fully Open quan trọng cho nghiên cứu?

**Ví dụ thực tế**: Có nghiên cứu phát hiện rằng RLVR với random rewards vẫn cải thiện performance trên Qwen 2.5. Điều này rất kỳ lạ — reward ngẫu nhiên sao lại giúp model tốt hơn?

- Với Qwen 2.5 (open-weight): **không thể kiểm tra** liệu data test đã bị lẫn vào data train hay chưa → không kết luận được
- Với OLMo 3 (fully open): **kiểm tra được** → phát hiện khi dùng data đã decontaminate, hiện tượng này **biến mất** → nguyên nhân có thể là data contamination

→ Không có fully open models, nhiều kết luận nghiên cứu có thể sai mà không ai biết.

#### 4.5 Trade-off

| | Open-Weight | Fully Open |
|--|-------------|------------|
| **Performance** | Thường cao hơn | Thường thấp hơn một chút |
| **Lý do** | Có thể dùng data bất kỳ (kể cả data có bản quyền) | Phải loại bỏ data không có license rõ ràng |
| **Giá trị nghiên cứu** | Hạn chế (black box) | Rất cao (reproducible) |
| **Giá trị thương mại** | Cao (dùng ngay) | Cao (dùng ngay + customize sâu) |
