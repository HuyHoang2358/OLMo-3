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
