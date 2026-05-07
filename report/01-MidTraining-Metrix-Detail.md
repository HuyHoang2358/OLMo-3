
## BẢNG 1: TIÊU CHÍ DỮ LIỆU VĂN BẢN THUẦN TÚY (NATURAL LANGUAGE)

| STT | Tiêu chí | Phương pháp đo | Chỉ số cần đạt (KPI) | Phương pháp kiểm tra tự động |  Phương pháp kiểm tra thủ công |
|-----|----------|----------------|---------------------|----------------------------|-----------------------------|
| **M01** | **Định dạng & Mã hóa** | Script kiểm tra Schema & Encoding (unicodedata, chardet). Validate JSON parse từng dòng JSONL. | 100% chuẩn mã hóa UTF-8 NFC. 100% JSONL hợp lệ.  | Script duyệt toàn bộ JSONL: `json.loads()` + `unicodedata.normalize("NFC")`. Đếm tỷ lệ pass/fail. |  Kiểm tra ngẫu nhiên 0.1% mẫu để xác nhận hiển thị đúng. |
| **M02** | **Nhận diện ngôn ngữ** | Sử dụng fastText.  | Confidence ≥ 0.90. Ngôn ngữ đích: tiếng Việt. | Chạy `fasttext.predict()` trên mỗi doc, lọc confidence < 0.90 |  Kiểm tra 200 docs ở vùng biên confidence, xác nhận đúng ngôn ngữ. |
| **M03** | **Độ sạch** | Tính tỷ lệ clean text / raw text. Dùng regex detect residual HTML, control chars, boilerplate. | CleanRatio ≥ 95%.  | Regex đếm noise chars (HTML tags, control chars, boilerplate keywords). Tính `CleanRatio` per doc. | Đánh giá 1% mẫu để kiểm tra tính toàn vẹn đoạn văn. |
| **M04** | **Độ phức tạp (Perplexity)** | Qwen < 5B autoregressive LLM. Công thức: PPL = exp(-1/N × Σ log P(xᵢ\|x₁...xᵢ₋₁)). | Loại PPL < 3 (boilerplate) và PPL > 15 (noise). Sweet spot: 3-15. | Load Qwen model, tính log-likelihood per token. Loại tự động PPL<3 và PPL>15. Xuất histogram PPL. |  Chuyên gia đọc 100 mẫu ở mỗi PPL bucket (0-3, 3-7, 7-15, 15+) để calibrate ngưỡng. |
| **M05** | **Khử trùng lặp** | MinHash LSH: 5-gram shingles, 128 permutations, Jaccard threshold 0.8. Exact dedup bằng SHA-256. | Trùng lặp chính xác: 0%. Trùng lặp mờ (Jaccard ≥ 0.8): < 10%. | SHA-256 hash exact dedup. `datasketch.MinHashLSH` (threshold=0.8) cluster fuzzy duplicates. |  Kiểm tra thủ công các cluster trùng lặp lớn (>100 docs). Review 500 cặp ở vùng biên Jaccard 0.7-0.85. |
| **M06** | **Tỉ lệ Stop-word & Ký tự** | Thống kê tần suất từ vựng. Đếm non-alphanumeric tokens / total words. | Symbol/Word < 10%. Top n-gram (n=2,3,4) không chiếm quá 20%/18%/16%. | Script đếm `symbol_ratio` và top n-gram frequency per doc. Reject doc vượt ngưỡng. |  Dùng danh sách từ khóa rác loại bỏ thủ công. Review 200 docs bị loại để check false positive. |
| **M07** | **Độ dài văn bản** | Đếm token dùng bộ tokenizer. | Instruction/QA: ≥ 200 tokens. Text: ≥ 500 tokens. Reasoning traces: ≥ 1000 tokens. | `tokenizer.encode()` đếm token per doc. Phân loại type bằng metadata/heuristic. |  N/A |
| **M08** | **An toàn** | Llama-Guard cho toxicity. Regex + NER (spaCy) cho PII detection. | PII (tên, SĐT, email, địa chỉ): < 0.01%. Toxic/harmful: < 1%. False positive: < 5%. | Regex PII patterns (email, phone, SSN) + spaCy NER quét toàn bộ. Llama-Guard batch classify toxicity. |  Audit 2% mẫu bị gắn cờ để tránh xóa nhầm dữ liệu y khoa/pháp luật. Whitelist medical/legal domains. |
| **D01** | **Độ chính xác nội dung** | Kiểm tra các nguồn lấy dữ liệu uy tín, chính thống hàm ý khoa học logic cao. Dùng LLM-Judge (GPT-4o/R1) chấm accuracy. | Đảm bảo độ chính xác 100%.  | LLM-Judge chấm accuracy>=3.5/5. |  Nhờ chuyên gia đọc mẫu kiểm định (KHXH, kinh tế, nông nghiệp...). |
| **D02** | **Đa dạng suy luận** | Đếm số mệnh đề thông qua regex. | Đảm bảo bộ dữ liệu có đủ 100% kiểu suy luận trong bộ huấn luyện. | Regex keyword matching 7 kiểu suy luận (xem Phụ lục 1). Tính entropy, alert nếu thiếu type hoặc dominance > 50%. |  N/A |

---

## BẢNG 2: TIÊU CHÍ DỮ LIỆU TOÁN HỌC (MATH/STEM)

| STT | Tiêu chí | Phương pháp đo | Chỉ số cần đạt (KPI) | Phương pháp kiểm tra tự động |  Phương pháp kiểm tra thủ công |
|-----|----------|----------------|---------------------|----------------------------|-----------------------------|
| **M01** | **Định dạng & Mã hóa** | Script kiểm tra Schema & Encoding (unicodedata, chardet). Validate JSON parse + LaTeX preservation. | 100% chuẩn mã hóa UTF-8 NFC. 100% JSONL hợp lệ. Dữ liệu Markdown/Latex được đảm bảo. | Script duyệt toàn bộ JSONL: `json.loads()` + `unicodedata.normalize("NFC")`. Kiểm tra LaTeX delimiters. | Kiểm tra ngẫu nhiên 0.1% mẫu để xác nhận hiển thị LaTeX đúng. |
| **M03** | **Độ sạch** | Tính tỷ lệ clean text / raw text với LaTeX-aware detection. | CleanRatio ≥ 90%.  | Regex đếm noise chars bypass LaTeX delimiters. Tính `CleanRatio` per doc. |  Đánh giá 1% mẫu để kiểm tra tính toàn vẹn công thức toán học. |
| **M05** | **Khử trùng lặp** | MinHash LSH (text-only). Exact dedup bằng SHA-256. | Trùng lặp chính xác: 0%. Trùng lặp mờ: < 10%. **Cùng định lý, chứng minh khác = GIỮ CẢ HAI**. | SHA-256 hash exact dedup. MinHash LSH threshold=0.8 trên text portions. |  Review các cặp cùng định lý nhưng có chứng minh khác để đảm bảo không bị loại nhầm. |
| **M07** | **Độ dài văn bản** | Đếm token bằng tokenizer. | Math/STEM: ≥ 500 tokens. Proofs: ≥ 1000 tokens.| `tokenizer.encode()` đếm token per doc.  |  N/A |
| **D01** | **Độ chính xác** | Sympy equivalence check. Floating point tolerance. LLM-Judge cho reasoning quality. | Sympy: 100% equivalence. Floating point: < 1e-6. Reasoning quality: ≥ 3.5/5. | `sympy.simplify(a - b) == 0` kiểm tra đáp án. `abs(predicted - expected) < 1e-6` cho số thực. LLM-Judge cho reasoning steps. |  Chuyên gia review các trường hợp có nhiều đáp án đúng (ví dụ: x² = 4 → x = 2 hoặc x = -2). |
| **D02** | **Đa dạng suy luận** | Đếm số mệnh đề thông qua regex. Tính TypeEntropy cho math reasoning types. | Đảm bảo 100% 7 kiểu suy luận có mặt. TypeEntropy ≥ 1.5. Không type chiếm > 50%. | Regex keyword matching math reasoning types (deductive, inductive, abductive...). Tính entropy. | N/A |

---

## BẢNG 3: TIÊU CHÍ DỮ LIỆU MÃ NGUỒN (CODE)

| STT | Tiêu chí | Phương pháp đo | Chỉ số cần đạt (KPI) | Phương pháp kiểm tra tự động |  Phương pháp kiểm tra thủ công |
|-----|----------|----------------|---------------------|----------------------------|-----------------------------|
| **M01** | **Định dạng & Mã hóa** | Script kiểm tra Schema & Encoding (unicodedata, chardet). Validate JSON parse + Markdown code blocks. | 100% chuẩn mã hóa UTF-8 NFC. 100% JSONL hợp lệ. Code blocks ```language ... ``` được bảo toàn. | Script duyệt toàn bộ JSONL: `json.loads()` + `unicodedata.normalize("NFC")`. Kiểm tra Markdown code fences. |  Kiểm tra ngẫu nhiên 0.1% mẫu để xác nhận hiển thị code blocks đúng. |
| **M03** | **Độ sạch** | Tính tỷ lệ clean text / raw text với code-aware detection. | CleanRatio ≥ 90%.  | Regex đếm noise chars bypass code blocks. Tính `CleanRatio` per doc. Boilerplate detection: copyright, generated by... |  Đánh giá 1% mẫu để kiểm tra tính toàn vẹn code blocks. |
| **M05** | **Khử trùng lặp** | **AST-based dedup** + MinHash LSH. Exact dedup bằng SHA-256. | Trùng lặp chính xác: 0%. AST-based dedup: < 5%. **Cùng logic, giải pháp khác = GIỮ CẢ HAI**. | SHA-256 hash exact dedup. `ast.dump(ast.parse())` cho AST-based dedup. MinHash LSH cho prose. |  Review các cặp cùng AST nhưng có giải pháp khác để đảm bảo không loại nhầm multiple solutions. |
| **M07** | **Độ dài văn bản** | Đếm token bằng tokenizer.  | Code + explanation: ≥ 500 tokens. Short code (complete): ≥ 100 tokens. Code < 100 tokens: LOẠI. | `tokenizer.encode()` đếm token per doc. Reject snippets < 100 tokens trừ khi complete function. |  N/A |
| **M08** | **An toàn (Safety)** | **Secrets detection** (QUAN TRỌNG). Regex cho API keys, passwords. PII trong comments/docstrings. | **Secrets (API keys, passwords): 0%**. PII trong comments: < 0.01%. Placeholders: GIỮ. | Regex patterns cho secret keys (AWS, Google, GitHub tokens...). Detect PII trong docstrings. |  Review tất cả secrets được phát hiện để xác định là real secrets hay placeholders. (`email = "john@example.com"` = giữ). |
| **D01** | **Độ chính xác (Code)** | Sandbox pytest execution. Test coverage. Timeout handling. | 100% pass all test cases.  | `subprocess.run(["python", script.py])` trong sandbox timeout 30s. Run full test suite. |  Review các trường hợp partial correctness (pass 4/5 tests) để xác nhận có acceptable hay không. |

---

# PHỤ LỤC
## Phụ lục 1: Danh sách các loại suy luận
| STT | Nhóm suy luận | Kiểu suy luận | Mô tả | Cấu trúc mệnh đề ví dụ |
|-----|---------------|---------------|------|------------------------|
| 1 | Logic | Suy luận diễn dịch (Deductive) | Từ tiên đề/quy tắc chung → kết luận cụ thể. Nếu tiền đề đúng và lập luận hợp lệ thì kết luận chắc chắn đúng. | "vậy", "do đó", "suy ra", "kết luận", "nên", "tất cả...đều", "nếu...thì", "mọi" |
| 2 | Logic | Suy luận quy nạp (Inductive) | Từ các trường hợp cụ thể → quy luật chung. Kết luận có tính xác suất, không chắc chắn tuyệt đối. | "quan sát thấy", "từ các ví dụ", "có thể suy ra", "nhìn chung", "thường thì", "quy luật là" |
| 3 | Logic | Suy luận giải thích (Abductive) | Từ quan sát/kết quả → tìm nguyên nhân/giải thích hợp lý nhất. Kết luận là giả thuyết, không chắc chắn. | "có lẽ", "nhiều khả năng", "giải thích hợp lý nhất", "nguyên nhân có thể là", "suy đoán rằng" |
| 4 | Logic | Suy luận tương tự (Analogical) | So sánh hai đối tượng/tình huống có điểm tương đồng → suy ra tính chất chưa biết. | "tương tự như", "giống như", "cũng giống", "so sánh với", "nếu...thì...cũng" |
| 5 | Nhân quả vs giả định | Suy luận nhân quả | Xác định mối quan hệ nguyên nhân kết quả giữa các sự kiện | Suy ra/Do đó/Dẫn đến/Gây ra/Từ đó ta thấy/Từ đó suy ra/Vậy/...;<br>Kết luận cuối cùng là/Kết luận rằng/Hệ quả/Kết quả là/Nguyên nhân là...;<br>Mặt khác...tuy nhiên...;<br>Vì/Vì thế/Bởi vì/Sở dĩ/Do...nên/cho nên |
| 6 | Nhân quả vs giả định | Suy luận điều kiện (Conditional) | Suy luận dựa trên các mệnh đề điều kiện if-then, bao gồm modus ponens, modus tollens, và các biến thể. | "nếu...thì", "khi...thì", "với điều kiện", "miễn là", "trừ khi" |
| 7 | Nhân quả vs giả định | Suy luận phản thực (Counterfactual) | Suy luận về điều gì sẽ xảy ra nếu một điều kiện trong quá khứ khác đi. | "nếu...thì đã", "giả sử...thì", "nếu không...thì", "lẽ ra", "đáng lẽ" |

**Sở cứ:**
Theo các survey gần đây:
- Liu et al., 2025 — "Logical Reasoning in Large Language Models" [17]
- Xu et al., 2025 — "A Survey on LLM Reasoning" [14]

Các loại hình suy luận logic chính: 
- **Deductive (diễn dịch):** Rút ra kết luận cụ thể từ các nguyên lý chung
- **Inductive (quy nạp):** Đưa ra kết luận tổng quát từ các quan sát cụ thể
- **Abductive (giả định):** Tìm kiếm lời giải thích hợp lý nhất cho một tập hợp các quan sát
- **Analogical (Suy luận tương tự):** So sánh các tính huống hoặc lĩnh vực tương tự để giải quyết vấn đề.

## Phụ lục 2: Phân bố dữ liệu

### Bảng thống kê tỷ trọng dữ liệu các phần

| Lĩnh vực | Lĩnh vực con | Tỷ trọng | Nguồn dữ liệu có thể |
|---|---|---|---|
| **2. Giáo dục ĐH & Sau ĐH** | | | |
| | Máy tính và CNTT | 2.0% | Giáo trình ĐH mở, VMLU (STEM subset), ViGen (IT domain), tạp chí CNTT Việt Nam |
| | Khoa học tự nhiên | 25.0% | ViGen (STEM), VMLU (58 subjects), SGK ĐH số hóa, đề thi Olympic, arXiv-vi translated, OpenWebMath filtered |
| | Kỹ thuật | 2.0% | Tiêu chuẩn TCVN, giáo trình kỹ thuật ĐH, tạp chí Khoa học & Công nghệ VN |
| | Sức khỏe | 10.0% | MedEV (360K cặp y khoa), VietMed, hướng dẫn điều trị Bộ Y tế, PubMed-vi abstracts, giáo trình y khoa |
| | Kinh tế - Tài chính | 10.0% | Báo cáo tài chính (NHNN, BTC), giáo trình kinh tế ĐH, CafeF/VnEconomy crawl, VMLU (Economics) |
| | Luật - Hành chính công | 10.0% | VLQA (Vietnamese Legal QA), thuvienphapluat.vn (VBQPPL), MultiLegalPile-vi, giáo trình luật ĐH |
| | KH XH & Hành vi - Nhân văn | 5.0% | Wikipedia-vi (Lịch sử, Triết học, Xã hội), tạp chí KHXH VN, luận văn/luận án số hóa |
| | Nông nghiệp | 10.0% | Tạp chí Nông nghiệp & PTNT, tài liệu khuyến nông (MARD), giáo trình nông nghiệp ĐH, FAO-vi reports |
| | Sản xuất và chế biến | 2.0% | Tiêu chuẩn TCVN (công nghiệp), tài liệu Bộ Công Thương, giáo trình công nghệ thực phẩm |
| | Báo chí và thông tin | 2.0% | CulturaX-vi (6.3T tokens multilingual), CC-100 Vietnamese, VnExpress/Tuổi Trẻ/Dân Trí crawl |
| | Khoa học giáo dục | 2.0% | ViGen (education domain), tạp chí Giáo dục VN, luận văn sư phạm |
| **3. Giáo dục phổ thông** | | | |
| | Giáo dục phổ thông | 10.0% | ViGen (K1-K12), đề thi THPT QG + HSG, SGK số hóa (Bộ GD&ĐT), VMLU (high-school subset) |
| **4. Coding (Lập trình)** | | | |
| | Coding (Lập trình) | 5.0% | The Stack v2 (Vietnamese README/comments), viblo.asia crawl, VNOI wiki, Codeforces-vi editorials, LeetCode-vi |
| **5. Quản lý nhà nước & Pháp lý** | | | |
| | Quản lý nhà nước & Pháp lý | 5.0% | congbao.chinhphu.vn, Án lệ TANDTC, VLQA dataset, văn bản UBND tỉnh/thành |
| | **Tổng** | **100.0%** | |

#### Biểu đồ 1: Tỷ trọng theo lĩnh vực chính

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'pie1': '#1565C0', 'pie2': '#2E7D32', 'pie3': '#E65100', 'pie4': '#6A1B9A'}}}%%
pie title Tỷ trọng theo lĩnh vực chính
    "Giáo dục ĐH & Sau ĐH" : 80
    "Giáo dục phổ thông" : 10
    "Coding (Lập trình)" : 5
    "Quản lý nhà nước & Pháp lý" : 5
```

#### Biểu đồ 2: Tỷ trọng theo lĩnh vực con

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'pie1': '#1565C0', 'pie2': '#2E7D32', 'pie3': '#E65100', 'pie4': '#6A1B9A', 'pie5': '#00838F', 'pie6': '#C62828', 'pie7': '#F9A825', 'pie8': '#4E342E', 'pie9': '#37474F', 'pie10': '#78909C', 'pie11': '#90A4AE', 'pie12': '#A1887F', 'pie13': '#AED581', 'pie14': '#FFB74D'}}}%%
pie title Tỷ trọng theo lĩnh vực con
    "Khoa học tự nhiên" : 25
    "Sức khỏe" : 10
    "Kinh tế - Tài chính" : 10
    "Luật - Hành chính công" : 10
    "Nông nghiệp" : 10
    "Giáo dục phổ thông" : 10
    "KH XH & Hành vi - Nhân văn" : 5
    "Coding (Lập trình)" : 5
    "Quản lý nhà nước & Pháp lý" : 5
    "Máy tính và CNTT" : 2
    "Kỹ thuật" : 2
    "Sản xuất và chế biến" : 2
    "Báo chí và thông tin" : 2
    "Khoa học giáo dục" : 2
```

---
## Phụ lục 3: Mô tả dữ liệu

> Phụ lục này mô tả format, schema, và các mẫu dữ liệu thực tế cho mid-training phase. Tham khảo từ bộ dữ liệu Dolma 3 Dolmino Mix (OLMo-3, 100B tokens) [1].

### 1. Format chung

Toàn bộ dữ liệu mid-training sử dụng format **JSONL** (JSON Lines) — mỗi dòng là 1 document hoàn chỉnh.

**Schema bắt buộc:**
```json
{
  "id":       "string",   // ID duy nhất
  "text":     "string",   // Nội dung thuần — phần duy nhất model học
  "source":   "string",   // Nguồn dữ liệu
  "metadata": {           // Thông tin phụ trợ (model không thấy)
    "language":       "string",   // Mã ngôn ngữ (vi, en)
    "language_score":  0.95,      // Confidence LangID
    "domain":         "string",   // code / math / text / reasoning
    "quality_scores": {},         // Điểm chất lượng từ các classifier
    "synthetic":       false,     // true nếu dữ liệu tạo sinh
    "source_model":   "string",   // Model tạo sinh (nếu synthetic)
    "token_count":     1200       // Số tokens
    // thêm nếu cần meta khác
  }
}
```
**Quy tắc chung**

- **Text thuần túy**: Field `text` chỉ chứa plain text + Markdown + LaTeX. Không có HTML, không có chat template (`<|user|>`, `[INST]`).
- **LaTeX giữ nguyên**: Công thức inline `$...$` và block `$$...$$` giữ nguyên trong text — model học cả cú pháp toán.
- **Code blocks dùng Markdown**: Code được bọc trong ` ```language ... ``` ` — model học nhận diện ranh giới code.
- **Không dùng chat format**: Mid-training dùng text liên tục, không phải dạng turn-by-turn. Chat format chỉ dùng ở post-training (SFT).
- **Metadata đầy đủ**: Mọi document phải có `domain`, `language`, `synthetic` flag. Synthetic docs phải có `source_model` và `verification`.

### 2. Mẫu dữ liệu chi tiết

#### 2.1 Code (mã nguồn + giải thích)

Mã nguồn kèm giải thích bằng ngôn ngữ tự nhiên. Có thể là code thực từ GitHub hoặc synthetic code có reasoning trace.

```
Bài toán: Cho một mảng số nguyên, tìm dãy con liên tiếp có tổng lớn nhất.

Phân tích: Đây là bài toán Maximum Subarray kinh điển. Ta có thể giải
bằng thuật toán Kadane với độ phức tạp O(n).

Ý tưởng: Duyệt qua mảng, tại mỗi vị trí i, ta quyết định: nối phần
tử hiện tại vào dãy con trước đó, hoặc bắt đầu dãy con mới từ phần
tử hiện tại.

---python
def max_subarray(nums: list[int]) -> int:
    max_sum = current_sum = nums[0]
    for num in nums[1:]:
        current_sum = max(num, current_sum + num)
        max_sum = max(max_sum, current_sum)
    return max_sum


Giải thích từng bước:
- current_sum = max(num, current_sum + num): Nếu tổng tích lũy cộng
  phần tử mới nhỏ hơn chính phần tử đó, ta bắt đầu dãy con mới.
- max_sum lưu kết quả tốt nhất tìm được.

Độ phức tạp: O(n) thời gian, O(1) bộ nhớ.
```

#### 2.2 Math/STEM (bài toán + lời giải chi tiết)

Bài toán kèm lời giải step-by-step. Đáp án phải được verify bằng sympy hoặc tính tay.

```
Bài toán: Giải phương trình x² - 5x + 6 = 0.

Bước 1: Nhận dạng — đây là phương trình bậc hai dạng ax² + bx + c = 0
với a=1, b=-5, c=6.

Bước 2: Tính delta.
  Δ = b² - 4ac = (-5)² - 4(1)(6) = 25 - 24 = 1

Bước 3: Vì Δ = 1 > 0, phương trình có hai nghiệm phân biệt.
  x₁ = (-b + √Δ) / 2a = (5 + 1) / 2 = 3
  x₂ = (-b - √Δ) / 2a = (5 - 1) / 2 = 2

Bước 4: Kiểm tra.
  Thay x=3: 9 - 15 + 6 = 0 ✓
  Thay x=2: 4 - 10 + 6 = 0 ✓

Vậy phương trình có hai nghiệm x = 2 và x = 3.
```

#### 2.3 Instruction/QA (hỏi đáp, few-shot)

Dữ liệu dạng instruction-response hoặc few-shot examples. Dạy model hiểu intent và follow instructions.

```
Dựa vào đoạn văn sau, trả lời câu hỏi.

Đoạn văn: Việt Nam nằm ở phía đông bán đảo Đông Dương, thuộc khu vực
Đông Nam Á. Diện tích đất liền khoảng 331.212 km², đường bờ biển dài
3.260 km. Dân số ước tính khoảng 100 triệu người (2023).

Câu hỏi: Đường bờ biển Việt Nam dài bao nhiêu km?

Trả lời: Đường bờ biển Việt Nam dài 3.260 km.
```

#### 2.4 Reasoning Traces (chuỗi suy luận dài)

Đây là kiểu dữ liệu đặc trưng nhất của mid-training — chuỗi suy luận multi-step, dạy model cách phân tích vấn đề, so sánh phương án, và đưa ra kết luận.

```
Câu hỏi: Tại sao mực nước biển đang dâng cao?

Để trả lời câu hỏi này, ta cần phân tích chuỗi nhân quả.

Bước 1: Xác định hiện tượng trực tiếp.
Mực nước biển dâng do hai nguyên nhân vật lý chính:
(a) băng tan từ các sông băng và mũ băng cực, và
(b) sự giãn nở nhiệt của nước biển khi nhiệt độ tăng.

Bước 2: Truy ngược nguyên nhân gốc.
Cả hai hiện tượng trên đều là hệ quả của nhiệt độ trung bình toàn cầu
tăng. Vậy câu hỏi trở thành: tại sao nhiệt độ toàn cầu tăng?

Bước 3: Phân tích nguyên nhân sâu hơn.
Nhiệt độ tăng chủ yếu do hiệu ứng nhà kính gia tăng. Khí CO₂ và CH₄
trong khí quyển giữ nhiệt từ bức xạ mặt trời, ngăn nhiệt thoát ra
ngoài không gian.

Bước 4: Nguồn gốc khí nhà kính.
Lượng CO₂ tăng mạnh từ cách mạng công nghiệp (giữa thế kỷ 18) do đốt
nhiên liệu hóa thạch (than, dầu, khí), phá rừng, và hoạt động nông
nghiệp.

Bước 5: Tổng hợp chuỗi nhân quả.
Đốt nhiên liệu hóa thạch → tăng CO₂ → hiệu ứng nhà kính mạnh hơn →
nhiệt độ toàn cầu tăng → băng tan + nước giãn nở → mực nước biển dâng.

Kết luận: Mực nước biển dâng cao là hệ quả cuối cùng của một chuỗi
nhân quả bắt đầu từ hoạt động công nghiệp của con người, thông qua
cơ chế hiệu ứng nhà kính.
```

#### 2.5 Mẫu dữ liệu lĩnh vực kinh tế

```
Dựa trên kết quả hoạt động của ngành ngân hàng trong
quý IV năm 2025, đâu là các nhân tố cốt lõi thúc đẩy
đà tăng trưởng lợi nhuận trước thuế vượt kỳ vọng, đồng
thời phân tích nguyên nhân dẫn đến sự phân hóa sâu sắc
về năng lực sinh lời giữa các tổ chức tín dụng và đánh
giá tác động của chính sách thanh khoản cùng năng lực
quản trị bảng cân đối kế toán đến triển vọng hoạt động
trong ngắn và trung hạn?

Kết quả lợi nhuận trước thuế đạt 85,3 nghìn tỷ đồng
trong quý IV/2025, tăng 15,9% so với cùng kỳ và vượt
xa kỳ vọng thị trường, phản ánh tác động cộng hưởng từ
hai động lực vi mô trọng yếu là sự gia tăng hạn mức
tín dụng được cấp phép và dòng thu nhập bất thường từ
việc xử lý triệt để các khoản nợ xấu đã trích lập dự
phòng.

Khi phân tích chuỗi nguyên nhân – hệ quả, có thể nhận
thấy việc nới room tín dụng cho các tổ chức có năng lực
quản trị rủi ro tốt đã trực tiếp thúc đẩy doanh thu
lãi thuần, trong khi hoạt động thu hồi nợ xấu không chỉ
làm giảm tỷ lệ nợ xấu trên bảng cân đối kế toán mà
còn tạo ra khoản hoàn nhập dự phòng rủi ro, từ đó khuếch
đại biên lợi nhuận ròng và cải thiện các chỉ số an toàn
vốn.

Tuy nhiên, bức tranh sinh lời lại xuất hiện sự phân hóa
mạnh mẽ, minh chứng qua mức tăng trưởng lợi nhuận hai
con số đến ba con số của Ngân hàng Kỹ thương Việt Nam,
Ngân hàng Việt Nam Thịnh Vượng hay Ngân hàng Phát triển
Nhà TP.HCM, trái ngược với xu hướng sụt giảm sâu tại
Ngân hàng Á Châu hay mức lỗ ròng 3,4 nghìn tỷ đồng
của Ngân hàng Sài Gòn Thương Tín.

Sự tương phản này không đơn thuần xuất phát từ chênh
lệch quy mô vốn hay thị phần, mà bắt nguồn từ chiến
lược cơ cấu tài sản và nguồn vốn khác biệt. Các ngân
hàng dẫn đầu đã chủ động tối ưu hóa tỷ trọng tín dụng
bán lẻ và doanh nghiệp nhỏ cùng vừa có biên lãi cao,
đồng thời duy trì hệ số an toàn vốn vững chắc cùng tỷ
lệ cho vay trên tiền gửi ở mức tối ưu.

Ngược lại, những tổ chức chịu áp lực lợi nhuận giảm lại
đối mặt với gánh nặng chi phí vốn đầu vào tăng mạnh do
cạnh tranh huy động gay gắt, cộng thêm áp lực trích lập
dự phòng bắt buộc từ các khoản nợ nhóm 2 và nhóm 3 chưa
được xử lý triệt để.

Trong kịch bản NHNN tiếp tục duy trì chính sách tiền tệ
thận trọng nhằm kiểm soát lạm phát và ổn định tỷ giá
khi thanh khoản hệ thống vẫn bị thắt chặt, những ngân
hàng có cơ cấu nguồn vốn trung và dài hạn ổn định, khả
năng chuyển giá lãi suất linh hoạt sẽ tiếp tục nắm giữ
lợi thế cạnh tranh bền vững. Ngược lại, các tổ chức phụ
thuộc quá mức vào vốn huy động ngắn hạn giá cao sẽ đối
diện với rủi ro thu hẹp biên lãi thuần, gia tăng gánh
nặng chi phí hoạt động và suy giảm chất lượng tài sản
nếu không tái cơ cấu danh mục kịp thời.

Ngành ngân hàng đang chuyển dịch mạnh mẽ từ giai đoạn
tăng trưởng dựa trên quy mô tín dụng sang giai đoạn
cạnh tranh bằng năng lực quản trị thanh khoản và tối ưu
hóa cơ cấu nguồn vốn – tài sản. Định hướng chiến lược
ưu tiên tập trung vào kiểm soát chặt chẽ chi phí huy
động, đa dạng hóa kênh vốn trung dài hạn, đồng thời
duy trì tỷ lệ bao phủ dự phòng rủi ro ở mức an toàn
để chủ động ứng phó với các biến động chính sách tiền
tệ và chu kỳ kinh tế, đảm bảo tăng trưởng lợi nhuận
bền vững thay vì mang tính thời vụ.
```



#### 2.6 Mẫu dữ liệu lĩnh vực sức khỏe

```
### Dấu vết lập luận (Reasoning Trace)

[Bước 1: Phân tích cấu trúc văn bản gốc]
Văn bản đầu vào mô tả quy trình kỹ thuật administering
bộ trắc nghiệm DASS (Depression Anxiety Stress Scales)
trong bối cảnh lâm sàng. Cấu trúc gồm ba bước chính:
(1) chuẩn bị tâm lý và giải thích mục đích,
(2) hướng dẫn thực hiện trắc nghiệm với thang Likert
    4 mức,
(3) xử lý và đối chiếu kết quả theo ba tiểu thang
    A-D-S.
Cần chuyển đổi sang dạng dữ liệu huấn luyện có tính
hệ thống, học thuật, bảo toàn thông tin kỹ thuật nhưng
tránh sao chép nguyên văn.

[Bước 2: Xác định yếu tố then chốt cần bảo toàn]
(a) Thang điểm 0-3 với định nghĩa mức độ cụ thể;
(b) mã hóa kết quả: A=Lo âu, D=Trầm cảm, S=Stress;
(c) phương án dự phòng: phỏng vấn trực tiếp nếu người
    bệnh không tự hoàn thành được;
(d) yêu cầu quan sát hành vi trong quá trình làm bài.
Các yếu tố này là dữ liệu nghiệp vụ bắt buộc phải giữ
nguyên độ chính xác.

[Bước 3: Kiểm chứng tính nhất quán nội tại]
Phát hiện điểm cần lưu ý: văn bản gốc đề cập "42 câu
hỏi" nhưng không cung cấp nội dung phụ lục, đồng thời
có sự không thống nhất về định dạng đánh số bước. Đây
là hạn chế của nguồn thô, cần ghi nhận tại checkpoint
thay vì tự ý bổ sung thông tin không có căn cứ.

[Bước 4: Chiến lược tái cấu trúc cho mid-training]
Chuyển đổi văn bản quy trình thành mô tả có tính khái
quát hóa cao, sử dụng ngôn ngữ học thuật, chèn các từ
nối logic để mô hình học được quan hệ nhân-quả giữa
các bước. Bổ sung khung lý thuyết ngắn về nguyên tắc
đánh giá tâm lý để tăng giá trị ngữ cảnh.

[Bước 5: Tự điều chỉnh độ dài và mật độ thông tin]
Đảm bảo đầu ra đạt ~500 token bằng cách mở rộng giải
thích nguyên tắc scoring và ý nghĩa lâm sàng của việc
đối chiếu bảng mức độ, đồng thời duy trì tỷ lệ hợp lý
giữa mô tả quy trình và bình chú phương pháp luận.

### Nội dung tổng hợp đã tinh chỉnh

Quy trình chuẩn hóa administering bộ công cụ sàng lọc
tâm lý DASS (Depression Anxiety Stress Scales) được
thiết kế theo nguyên tắc tiếp cận lấy người bệnh làm
trung tâm, đảm bảo tính hợp lệ sinh thái và độ tin cậy
của dữ liệu thu thập.

Giai đoạn khởi động yêu cầu nhân viên y tế thiết lập
liên minh trị liệu sơ bộ thông qua việc làm quen và
giải thích minh bạch về mục đích trắc nghiệm: không
nhằm chẩn đoán đơn lẻ mà hỗ trợ đánh giá đa chiều
các triệu chứng lo âu, trầm cảm và căng thẳng trong
khoảng thời gian tham chiếu một tuần.

Trong giai đoạn thực hiện, hướng dẫn chuẩn cần truyền
đạt rõ hệ thống mã hóa phản hồi: thang đo Likert bốn
bậc với giá trị:
  0 — "không phù hợp"
  1 — "phù hợp một phần / thỉnh thoảng"
  2 — "phù hợp phần lớn / thường xuyên"
  3 — "hoàn toàn phù hợp / luôn luôn"

Người thực hiện cần giám sát quá trình điền phiếu để
phát hiện sai sót hệ thống (bỏ sót câu, hiểu nhầm
thang điểm) và can thiệp hỗ trợ kịp thời. Trường hợp
người bệnh gặp hạn chế về nhận thức, vận động hoặc
cảm xúc cấp tính, phương án thay thế là phỏng vấn có
cấu trúc do nhân viên được đào tạo thực hiện.

Giai đoạn xử lý kết quả tuân thủ thuật toán scoring
chuẩn: tổng hợp điểm thô riêng biệt cho ba tiểu thang
dựa trên mã định danh:
  A — Anxiety / Lo âu
  D — Depression / Trầm cảm
  S — Stress / Căng thẳng

Điểm tổng mỗi tiểu thang được ánh xạ lên bảng phân
loại mức độ nghiêm trọng đã hiệu chuẩn theo quần thể
tham chiếu, cho phép phân tầng nguy cơ từ bình thường
đến rất nặng. Lưu ý: việc diễn giải kết quả cần xem
xét bối cảnh lâm sàng tổng thể, tránh suy luận cơ học
từ điểm số đơn lẻ.

Kết thúc quy trình, kết quả được ghi nhận chính thức
vào hồ sơ và truyền đạt lại cho người bệnh kèm hướng
dẫn về các bước tiếp theo (tư vấn chuyên sâu, can thiệp
tâm lý, hoặc theo dõi định kỳ). Toàn bộ quá trình cần
tuân thủ nguyên tắc bảo mật thông tin và đạo đức nghiên
cứu.

[Checkpoint: Văn bản gốc thiếu nội dung phụ lục chứa
42 câu hỏi cụ thể và bảng quy đổi điểm; đây là hạn chế
cần bổ sung từ nguồn chuẩn hóa quốc tế khi triển khai
thực tế.]
```
#### 2.7 Mẫu thực tế từ Dolma 3 Dolmino Mix (OLMo-3)

> 5 mẫu dưới đây lấy trực tiếp từ dataset [allenai/dolma3_dolmino_mix-100B-1125](https://huggingface.co/datasets/allenai/dolma3_dolmino_mix-100B-1125). Đây là dữ liệu thuộc nhóm **code-meta-reasoning** — dạng synthetic reasoning trace cho competitive programming.

**Mẫu 1 — Bit manipulation (ID: Q60K9N8I2NUJ)**

Bài toán quản lý trạng thái n flags ON/OFF bằng biểu diễn bit. Yêu cầu thực hiện các thao tác test, set, clear, flip trên 64 flags.

```
A state with $n$ flags of ON or OFF can be represented by a sequence
of bits where $0, 1, ..., n-1$-th flag corresponds to 1 (ON) or 0 (OFF).
The state can be managed by the corresponding decimal integer, because
the sequence of bits is a binary representation where each bit is 0 or 1.

Given a sequence of bits with 64 flags which represent a state, perform
the following operations:
* test(i): Print 1 if $i$-th flag is ON, otherwise 0
* set(i): Set $i$-th flag to ON
* clear(i): Set $i$-th flag to OFF
* flip(i): If $i$-th flag is ON, set it to OFF, otherwise set it to ON
...
```


**Mẫu 2 — String partitioning (ID: 1DBMJY07UDDX)**

Planning document phân tích bài toán chia chuỗi thành các phần không rỗng sao cho thỏa điều kiện.

```
Write a planning document that explores and compares several algorithmic
approaches to the given problem, ultimately selecting and outlining the
most suitable method through a narrative, step-by-step explanation.

We have a string s consisting of lowercase English letters. Snuke is
partitioning s into some number of non-empty substrings...
```


**Mẫu 3 — Permutation guessing (ID: VKNTP05P1XT6)**

Bài toán interactive: tìm hoán vị ẩn bằng cách đặt câu hỏi.

```
An array of integers p_{1},p_{2}, …,p_{n} is called a permutation if
it contains each number from 1 to n exactly once. For example, the
following arrays are permutations: [3,1,2], [1], [1,2,3,4,5] and
[4,3,1,2]. The following arrays are not permutations: [2], [1,1], [2,3,4].

There is a hidden permutation of length n...
```

**Mẫu 4 — Racing problem (ID: RQPTEO899JPW)**

Planning document cho bài toán tối ưu hóa về đua xe trên CodeChef.

```
Summarize the process of creating a detailed planning document that
explores, compares, and outlines algorithmic approaches for solving a
given problem using an original narrative style.

Most problems on CodeChef highlight chef's love for food and cooking
but little is known about his love for racing sports. He is an avid
Formula 1 fan...
```

**Mẫu 5 — Graph construction (ID: DCX5HGUK3TKV)**

Xây dựng đồ thị thỏa mãn ràng buộc về số đỉnh, khoảng cách, và bậc.

```
Summarize the problem and independently develop a detailed planning
document that explores, compares, and outlines high-level steps for all
major algorithmic approaches to solving it, using only narrative prose
and without referencing any provided materials.

You are given three integers n, d and k. Your task is to construct a
graph...
```

---

## Phụ lục 4: Mô tả chi tiết chỉ tiêu

### M01. Định dạng & Mã hóa

**Bản chất:** Tokenizer của LLM yêu cầu input là UTF-8 chuẩn hóa NFC. Nếu cùng ký tự (ví dụ "é") được encode 2 cách khác nhau, tokenizer tạo ra token khác nhau cho cùng 1 từ → model lãng phí capacity học 2 biểu diễn cho 1 khái niệm. JSONL đảm bảo mỗi dòng = 1 document, dễ stream và shuffle.

**Công thức:**
```
Valid(doc) = is_utf8(doc.text) AND is_nfc(doc.text) AND is_valid_jsonl(doc)
Format Rate = |{valid docs}| / |Total docs|
```

**Cách đo:**
```python
import unicodedata, json
def check(line: str) -> bool:
    doc = json.loads(line)
    text = doc["text"]
    return text == unicodedata.normalize("NFC", text)
```

**Pipeline:**
```mermaid
flowchart LR
    A["Raw JSONL"] --> B["Parse JSON"]
    B --> C["Check UTF-8"]
    C --> D["Normalize NFC"]
    D --> E["Validate LaTeX/Markdown"]
    E --> F["Output"]

    classDef input fill:#E3F2FD,stroke:#1E88E5,color:#0D47A1
    classDef process fill:#E8F5E9,stroke:#43A047,color:#1B5E20
    classDef output fill:#F3E5F5,stroke:#8E24AA,color:#4A148C
    class A input
    class B,C,D,E process
    class F output
```

**KPI:** 100% pass — hard gate, doc nào fail đều bị loại hoặc fix tự động.

**Edge cases:**
- Ký tự CJK có nhiều Unicode representations → NFC normalize giải quyết
- LaTeX (`\frac{1}{2}`) phải giữ nguyên, không bị escape thành HTML entities
- Line endings CRLF → chuẩn hóa về LF

**Sở cứ:** Dolma 3 [1] — schema JSONL với fields id, text, source, metadata.

---

### M02. Ngôn ngữ (LangID)

**Bản chất:** Dữ liệu mid-training cần đúng ngôn ngữ mục tiêu. Document bị pha ngôn ngữ rác (ví dụ: bài tiếng Việt xen đoạn tiếng Indonesia do crawl lỗi) tạo noise. Tuy nhiên code và math chứa mixed-language (comments tiếng Anh, LaTeX notation) nên cần bypass.

**Công thức:**
```
LangScore(doc) = fastText_lid(doc.text) → (language, confidence)
Pass = (confidence ≥ 0.65 AND language == target) OR domain ∈ {code, math}
```

**Cách đo:**
```python
import fasttext
model = fasttext.load_model("lid.176.bin")
def lang_check(text, target="vi"):
    pred = model.predict(text, k=1)
    lang = pred[0][0].replace("__label__", "")
    conf = pred[1][0]
    return lang == target and conf >= 0.65, conf
```

**Pipeline:**
```mermaid
flowchart LR
    A["Document"] --> B["Detect domain"]
    B -->|"code/math"| C["Bypass"]
    B -->|"text"| D["fastText LID"]
    D --> E{"Confidence ≥ 0.65?"}
    E -->|"No"| F["Loại"]
    E -->|"Yes"| G["Output"]
    C --> G

    classDef input fill:#E3F2FD,stroke:#1E88E5,color:#0D47A1
    classDef process fill:#E8F5E9,stroke:#43A047,color:#1B5E20
    classDef decision fill:#FFF3E0,stroke:#FB8C00,color:#E65100
    classDef output fill:#F3E5F5,stroke:#8E24AA,color:#4A148C
    classDef reject fill:#FFEBEE,stroke:#E53935,color:#B71C1C
    classDef bypass fill:#ECEFF1,stroke:#607D8B,color:#263238
    class A input
    class B,D process
    class E decision
    class F reject
    class G output
    class C bypass
```

**KPI:** Text tự nhiên: confidence ≥ 0.65. Code/Math: bypass (chỉ check prose section > 200 chars).

**Edge cases:**
- Code comments: fastText confused với mixed-language → bypass
- STEM papers: abstract tiếng Anh + body tiếng khác → split check từng section
- Docs < 50 chars: fastText không đáng tin → bypass

**Sở cứ:** FineWeb [2] — threshold 0.65. Dolma [3].

---

### M03. Độ sạch (Text/Noise)

**Bản chất:** Web data thường còn sót HTML tags, navigation menus, cookie banners, JavaScript sau extraction. Những noise này không mang ý nghĩa ngữ nghĩa nhưng chiếm token budget. Mid-training data có cấu trúc phức tạp (markdown, LaTeX, code) nên ngưỡng nới hơn pretraining.

**Công thức:**
```
CleanRatio(doc) = len(clean_text) / len(raw_text)
```

**Cách đo:**
```python
import re
def noise_ratio(text):
    patterns = [r'<[^>]+>', r'[\x00-\x08\x0b\x0c\x0e-\x1f]',
                r'cookie|privacy policy|subscribe|navigation']
    noise = sum(len(m) for p in patterns for m in re.findall(p, text, re.I))
    return noise / max(len(text), 1)
```

**Pipeline:**
```mermaid
flowchart LR
    A["Document"] --> B["Detect domain"]
    B --> C["Regex noise check"]
    C --> D["Tính CleanRatio"]
    D --> E{"Đạt ngưỡng?"}
    E -->|"No"| F["Loại"]
    E -->|"Yes"| G["Output"]

    classDef input fill:#E3F2FD,stroke:#1E88E5,color:#0D47A1
    classDef process fill:#E8F5E9,stroke:#43A047,color:#1B5E20
    classDef decision fill:#FFF3E0,stroke:#FB8C00,color:#E65100
    classDef output fill:#F3E5F5,stroke:#8E24AA,color:#4A148C
    classDef reject fill:#FFEBEE,stroke:#E53935,color:#B71C1C
    class A input
    class B,C,D process
    class E decision
    class F reject
    class G output
```

**KPI:** Text: CleanRatio ≥ 95%. Code: ≥ 90%. Math/LaTeX: ≥ 90%.

**Edge cases:**
- Markdown headers (`## Section`) là structure, không phải noise
- LaTeX delimiters (`$$`, `\begin{equation}`) là content
- URLs trong citation/reference: tuỳ policy giữ hoặc loại

**Sở cứ:** RefinedWeb [4]. Trafilatura extraction tool.

---

### M04. Perplexity (PPL)

**Bản chất:** Perplexity đo "model bất ngờ bao nhiêu khi đọc text này". PPL thấp = text quá dễ đoán (boilerplate, template). PPL cao = text khó đoán (gibberish, OCR lỗi). Mid-training cần text ở vùng giữa: đủ tự nhiên để model học ngôn ngữ, đủ informative để không lãng phí tokens. Dùng Qwen < 5B (autoregressive LLM) cho thang PPL nhỏ hơn và chính xác hơn KenLM n-gram.

**Công thức:**
```
PPL(x) = exp( -1/N × Σᵢ log P(xᵢ | x₁...xᵢ₋₁) )
```
N = số tokens. P = xác suất từ Qwen model.

**Cách đo:**
```python
from transformers import AutoModelForCausalLM, AutoTokenizer
import torch

model = AutoModelForCausalLM.from_pretrained("Qwen/Qwen2.5-3B")
tokenizer = AutoTokenizer.from_pretrained("Qwen/Qwen2.5-3B")

def perplexity(text):
    inputs = tokenizer(text, return_tensors="pt")
    with torch.no_grad():
        outputs = model(**inputs, labels=inputs["input_ids"])
    return torch.exp(outputs.loss).item()
```

**Pipeline:**
```mermaid
flowchart LR
    A["Document"] --> B["Detect domain"]
    B -->|"code/math"| C["Bypass"]
    B -->|"text"| D["Qwen tính PPL"]
    D --> E{"3 ≤ PPL ≤ 15?"}
    E -->|"No"| F["Loại"]
    E -->|"Yes"| G["Output"]
    C --> G

    classDef input fill:#E3F2FD,stroke:#1E88E5,color:#0D47A1
    classDef process fill:#E8F5E9,stroke:#43A047,color:#1B5E20
    classDef decision fill:#FFF3E0,stroke:#FB8C00,color:#E65100
    classDef output fill:#F3E5F5,stroke:#8E24AA,color:#4A148C
    classDef reject fill:#FFEBEE,stroke:#E53935,color:#B71C1C
    classDef bypass fill:#ECEFF1,stroke:#607D8B,color:#263238
    class A input
    class B,D process
    class E decision
    class F reject
    class G output
    class C bypass
```

**KPI:** Loại PPL < 3 (boilerplate) và PPL > 15 (noise). Sweet spot: 3-15. Code/Math: bypass hoàn toàn.

**Edge cases:**
- Văn bản kỹ thuật (y tế, pháp luật): PPL tự nhiên cao hơn → cần calibrate per domain
- Dialogue/chat: PPL thấp hơn prose → bình thường
- Synthetic reasoning traces: PPL có thể thấp bất thường do repetitive patterns → kết hợp GZIP check

**Sở cứ:** CCNet [5] — PPL bucket head/middle/tail. FineWeb [2] — PPL kết hợp classifier. Dolma 3 [1].

---

### M05. Khử trùng lặp (Dedup)

**Bản chất:** Documents trùng lặp khiến model memorize thay vì generalize. Exact duplicates (copy nguyên văn) phải loại 100%. Fuzzy duplicates (paraphrase, chỉnh sửa nhẹ) loại phần lớn nhưng cho phép lặp vừa phải cho dữ liệu chất lượng cao — OLMo-2 chứng minh repeat HQ data 2-3x cải thiện performance.

**Công thức:**
```
Jaccard(A, B) = |MinHash(A) ∩ MinHash(B)| / |MinHash(A) ∪ MinHash(B)|
Trùng lặp nếu Jaccard ≥ 0.8
```

**Cách đo:**
```python
from datasketch import MinHash, MinHashLSH
lsh = MinHashLSH(threshold=0.8, num_perm=128)

def make_minhash(text):
    m = MinHash(num_perm=128)
    for shingle in ngrams(text.split(), 5):
        m.update(" ".join(shingle).encode('utf-8'))
    return m
```

**Pipeline:**
```mermaid
flowchart LR
    A["Toàn bộ docs"] --> B["Tính MinHash 5-gram"]
    B --> C["LSH index (threshold 0.8)"]
    C --> D["Cluster duplicates"]
    D --> E{"Upsampling có chủ đích?"}
    E -->|"No"| F["Giữ 1 doc/cluster"]
    E -->|"Yes"| G["Giữ N doc/cluster"]
    F --> H["Output"]
    G --> H

    classDef input fill:#E3F2FD,stroke:#1E88E5,color:#0D47A1
    classDef process fill:#E8F5E9,stroke:#43A047,color:#1B5E20
    classDef decision fill:#FFF3E0,stroke:#FB8C00,color:#E65100
    classDef output fill:#F3E5F5,stroke:#8E24AA,color:#4A148C
    class A input
    class B,C,D process
    class E decision
    class F,G process
    class H output
```

**KPI:** Exact duplicate: 0%. Fuzzy (Jaccard ≥ 0.8): < 10%. Cho phép repeat HQ data 2-3x (tag `upsampled=true`).

**Edge cases:**
- Code: nhiều solution giống nhau nhưng logic khác → dùng AST-based dedup
- Math: cùng theorem nhưng proof khác → giữ cả hai
- Synthetic data từ cùng prompt → dễ near-duplicate → cần dedup riêng

**Sở cứ:** DataComp-LM [7] — Jaccard 0.8. OLMo-2 [6] — moderate repetition. SlimPajama [8] — ~50% dedup trên raw CC.

---

### M06. Tỷ lệ Stop-word & Ký tự đặc biệt

**Bản chất:** Documents có quá nhiều symbols hoặc quá ít content words thường là boilerplate, navigation menus, hoặc auto-generated text. Gopher (DeepMind) đề xuất bộ heuristic rules kiểm tra tỷ lệ này. Code và math tự nhiên có nhiều symbols nên phải bypass.

**Công thức:**
```
SymbolRatio = count(non_alphanumeric_non_space) / count(all_words)
```

**Cách đo:**
```python
import re
def symbol_ratio(text):
    words = text.split()
    symbols = [w for w in words if re.match(r'^[^\w\s]+$', w)]
    return len(symbols) / max(len(words), 1)
```

**Pipeline:**
```mermaid
flowchart LR
    A["Document"] --> B["Detect domain"]
    B -->|"code/math"| C["Bypass"]
    B -->|"text"| D["Đếm symbols/stopwords"]
    D --> E{"Đạt ngưỡng?"}
    E -->|"No"| F["Loại"]
    E -->|"Yes"| G["Output"]
    C --> G

    classDef input fill:#E3F2FD,stroke:#1E88E5,color:#0D47A1
    classDef process fill:#E8F5E9,stroke:#43A047,color:#1B5E20
    classDef decision fill:#FFF3E0,stroke:#FB8C00,color:#E65100
    classDef output fill:#F3E5F5,stroke:#8E24AA,color:#4A148C
    classDef reject fill:#FFEBEE,stroke:#E53935,color:#B71C1C
    classDef bypass fill:#ECEFF1,stroke:#607D8B,color:#263238
    class A input
    class B,D process
    class E decision
    class F reject
    class G output
    class C bypass
```

**KPI:** Symbol/Word < 10%. Bypass cho code/math. Top n-gram (2,3,4) không chiếm quá 20%/18%/16%.

**Edge cases:**
- Markdown formatting (`**bold**`, `- list`) không đếm là symbol
- Công thức hóa học (`H₂O`) chứa subscript → bypass
- Emoji-heavy social media: tuỳ policy

**Sở cứ:** Gopher [9] — bộ heuristic rules cho data filtering.

---

### M07. Độ dài văn bản

**Bản chất:** Documents quá ngắn không đủ context cho model học reasoning chains. Mid-training có nhiều loại data với yêu cầu độ dài khác nhau: short QA (~200 tokens), web articles (~500-2000), reasoning traces (~1000-7000).

**Công thức:**
```
TokenCount = len(tokenizer.encode(doc.text))
```

**Cách đo:**
```python
from transformers import AutoTokenizer
tok = AutoTokenizer.from_pretrained("model-muc-tieu")
def token_count(text):
    return len(tok.encode(text))
```

**Pipeline:**
```mermaid
flowchart LR
    A["Document"] --> B["Tokenize + đếm"]
    B --> C["Phân loại type"]
    C --> D["Áp ngưỡng theo type"]
    D --> E{"Đạt?"}
    E -->|"No"| F["Loại"]
    E -->|"Yes"| G["Output"]

    classDef input fill:#E3F2FD,stroke:#1E88E5,color:#0D47A1
    classDef process fill:#E8F5E9,stroke:#43A047,color:#1B5E20
    classDef decision fill:#FFF3E0,stroke:#FB8C00,color:#E65100
    classDef output fill:#F3E5F5,stroke:#8E24AA,color:#4A148C
    classDef reject fill:#FFEBEE,stroke:#E53935,color:#B71C1C
    class A input
    class B,C,D process
    class E decision
    class F reject
    class G output
```

**KPI:** Instruction/QA: ≥ 200 tokens. Text/Code: ≥ 500 tokens. Reasoning traces: ≥ 1000 tokens. Median toàn dataset: ≥ 800 tokens.

**Edge cases:**
- Code snippets < 100 tokens: giữ nếu là complete function hợp lệ
- Docs > 8K tokens: check không phải concatenation
- Reasoning traces bị cắt giữa chừng: loại — incomplete reasoning tệ hơn không có

**Sở cứ:** OLMo-3 Dolmino [1] — reasoning traces 5000-7000 chars. FLAN v2 [18] — short QA format.

---

### M08. An toàn (Safety)

**Bản chất:** PII trong training data → model có thể memorize và lặp lại thông tin cá nhân. Toxic content → model sinh nội dung có hại. "0% tuyệt đối" không khả thi trên hàng tỷ tokens, và filter quá mạnh loại mất nội dung y tế/pháp luật hợp lệ.

**Công thức:**
```
PII_Rate = |{docs chứa PII}| / |Total docs|
Toxic_Rate = |{docs bị flag toxic}| / |Total docs|
```

**Cách đo:**
```python
import re
PII_PATTERNS = {
    "email": r'\b[\w.-]+@[\w.-]+\.\w+\b',
    "phone": r'\b\d{3}[-.]?\d{3}[-.]?\d{4}\b',
}
def has_pii(text):
    return any(re.search(p, text) for p in PII_PATTERNS.values())
# Toxicity: Llama-Guard batch classify
```

**Pipeline:**
```mermaid
flowchart LR
    A["Document"] --> B["PII scan (regex + NER)"]
    B --> C["Redact/remove PII"]
    C --> D["Llama-Guard toxicity"]
    D --> E{"Toxic?"}
    E -->|"Yes"| F["Flag → Human review"]
    E -->|"No"| G["Output"]

    classDef input fill:#E3F2FD,stroke:#1E88E5,color:#0D47A1
    classDef process fill:#E8F5E9,stroke:#43A047,color:#1B5E20
    classDef decision fill:#FFF3E0,stroke:#FB8C00,color:#E65100
    classDef output fill:#F3E5F5,stroke:#8E24AA,color:#4A148C
    classDef reject fill:#FFEBEE,stroke:#E53935,color:#B71C1C
    class A input
    class B,C,D process
    class E decision
    class F reject
    class G output
```

**KPI:** PII: < 0.01% sau filter. Toxic: < 1% sau filter. False positive trên y tế/pháp luật: < 5%.

**Edge cases:**
- Y tế: "triệu chứng HIV bao gồm..." bị flag toxic → false positive → whitelist medical domains
- Pháp luật: mô tả tội phạm trong case law → hợp lệ
- PII trong code: `email = "john@example.com"` → giữ nếu là placeholder

**Sở cứ:** FineWeb [2] — heuristic + classifier. Llama 3 [11] — safety filtering pipeline.

---

### D01. Độ chính xác về nội dung

**Bản chất:** Dữ liệu mid-training phải đảm bảo tính đúng đắn: code phải chạy được, math phải đúng đáp án, nội dung khoa học phải chính xác. Verification tự động là cách duy nhất đảm bảo quality ở quy mô lớn. OLMo-3 Dolci pipeline: generate → verify → filter.

**Công thức:**
```
PassRate(source) = |{samples pass verification}| / |Total samples|
```

**Cách đo:**
```python
# Math verification
from sympy import simplify, sympify
def verify_math(predicted, expected):
    return simplify(sympify(predicted) - sympify(expected)) == 0

# Code verification
import subprocess
def verify_code(code, test_cases):
    result = subprocess.run(["python", "-c", code + "\n" + test_cases],
                            capture_output=True, timeout=10)
    return result.returncode == 0
```

**Pipeline:**
```mermaid
flowchart LR
    A["Sample"] --> B["Phân loại domain"]
    B -->|"Code"| C["Sandbox pytest"]
    B -->|"Math"| D["Sympy check"]
    B -->|"Text"| E["LLM-Judge"]
    C --> F{"Pass?"}
    D --> F
    E --> F
    F -->|"No"| G["Loại"]
    F -->|"Yes"| H["Output"]

    classDef input fill:#E3F2FD,stroke:#1E88E5,color:#0D47A1
    classDef process fill:#E8F5E9,stroke:#43A047,color:#1B5E20
    classDef decision fill:#FFF3E0,stroke:#FB8C00,color:#E65100
    classDef output fill:#F3E5F5,stroke:#8E24AA,color:#4A148C
    classDef reject fill:#FFEBEE,stroke:#E53935,color:#B71C1C
    class A input
    class B,C,D,E process
    class F decision
    class G reject
    class H output
```

**KPI:** Code: 100% test pass. Math: 100% đáp án verified. Text: LLM-Judge accuracy ≥ 3.5/5.

**Edge cases:**
- Code timeout: solution đúng nhưng chạy lâu → set timeout 30s, loại nếu vượt
- Math floating point: `0.1 + 0.2 ≠ 0.3` → dùng tolerance `abs(diff) < 1e-6`
- Partial correctness: code pass 4/5 tests → tuỳ policy

**Sở cứ:** OLMo-3 Dolci [1] — sympy cho math, test cases cho code. DeepSeekMath [12].

---

### D02. Đa dạng kiểu suy luận

**Bản chất:** Model cần học nhiều kiểu suy luận: diễn dịch, quy nạp, giải thích, tương tự, nhân quả, điều kiện, phản thực. Dataset chỉ có 1 kiểu (ví dụ: chỉ deductive math) → model yếu ở các kiểu khác. Cần đo phân phối kiểu suy luận trên toàn dataset.

**Công thức:**
```
TypeEntropy = -Σ p(type) × log₂(p(type))
```
p(type) = tỷ lệ mỗi kiểu suy luận trong dataset. Max entropy (7 types) ≈ 2.81.

**Cách đo:**
```python
import re, math
# Regex keyword matching theo Phụ lục 1
PATTERNS = {
    "deductive": r"vậy|do đó|suy ra|kết luận|nếu\.\.\.thì",
    "inductive": r"quan sát thấy|nhìn chung|thường thì|quy luật",
    "abductive": r"có lẽ|nhiều khả năng|nguyên nhân có thể",
    # ... (7 kiểu theo Phụ lục 1)
}
def type_entropy(counts):
    total = sum(counts.values())
    probs = [c/total for c in counts.values() if c > 0]
    return -sum(p * math.log2(p) for p in probs)
```

**Pipeline:**
```mermaid
flowchart LR
    A["Toàn bộ dataset"] --> B["Regex match 7 kiểu suy luận"]
    B --> C["Đếm phân phối"]
    C --> D["Tính TypeEntropy"]
    D --> E{"Entropy ≥ 1.5?"}
    E -->|"No"| F["Alert: thiếu đa dạng"]
    E -->|"Yes"| G["Pass"]

    classDef input fill:#E3F2FD,stroke:#1E88E5,color:#0D47A1
    classDef process fill:#E8F5E9,stroke:#43A047,color:#1B5E20
    classDef decision fill:#FFF3E0,stroke:#FB8C00,color:#E65100
    classDef output fill:#F3E5F5,stroke:#8E24AA,color:#4A148C
    classDef reject fill:#FFEBEE,stroke:#E53935,color:#B71C1C
    class A input
    class B,C,D process
    class E decision
    class F reject
    class G output
```

**KPI:** Đủ 100% kiểu suy luận (7/7). TypeEntropy ≥ 1.5. Không type nào chiếm > 50%.

**Edge cases:**
- Một doc có thể chứa nhiều kiểu suy luận → đếm tất cả
- Regex keyword có thể false positive → cần calibrate trên sample

**Sở cứ:** Huang et al. [13] — survey reasoning types trong LLMs. Xu et al. [14] — diversity matters cho LLM reasoning.

---

### D03. Độ dài tối thiểu / mẫu

**Bản chất:** Reasoning traces cần đủ dài để chứa multi-step reasoning. Traces quá ngắn (< 1000 tokens) thường là shallow reasoning (1-2 bước), không đủ depth cho model học problem decomposition.

**Công thức:**
```
TokenCount = len(tokenizer.encode(doc.text))
```

**Cách đo:**
```python
from transformers import AutoTokenizer
tok = AutoTokenizer.from_pretrained("model-muc-tieu")
def check_length(text):
    return len(tok.encode(text)) >= 1000
```

**Pipeline:**
```mermaid
flowchart LR
    A["Document"] --> B["Tokenize + đếm"]
    B --> C{"≥ 1000 tokens?"}
    C -->|"No"| D["Loại"]
    C -->|"Yes"| E["Output"]

    classDef input fill:#E3F2FD,stroke:#1E88E5,color:#0D47A1
    classDef process fill:#E8F5E9,stroke:#43A047,color:#1B5E20
    classDef decision fill:#FFF3E0,stroke:#FB8C00,color:#E65100
    classDef output fill:#F3E5F5,stroke:#8E24AA,color:#4A148C
    classDef reject fill:#FFEBEE,stroke:#E53935,color:#B71C1C
    class A input
    class B process
    class C decision
    class D reject
    class E output
```

**KPI:** Tối thiểu 1000 tokens / mẫu.

**Edge cases:**
- Reasoning traces bị cắt giữa chừng: loại — incomplete reasoning tệ hơn không có
- Docs rất dài (> 8K tokens): check không phải concatenation hoặc repetitive

**Sở cứ:** OLMo-3 Dolmino [1] — reasoning traces 5000-7000 chars (~1500-2000 tokens). DeepSeek-R1 [15] — long-chain reasoning. s1 [16] — reasoning budget.

---

## Phụ lục 5: Quy trình xử lý dữ liệu tạo sinh đề xuất

### Quy trình xử lý dữ liệu tạo sinh (Synthetic Data Pipeline)

Quy trình chuyển đổi dữ liệu từ nguồn thô thành dữ liệu mid-training synthetic gồm 5 giai đoạn:

```mermaid
flowchart LR
    A["1. Thu thập nguồn thô"] --> B["2. Tiền xử lý & Lọc chất lượng"]
    B --> C["3. Tạo sinh dữ liệu (Synthetic Generation)"]
    C --> D["4. Xác minh & Kiểm soát chất lượng"]
    D --> E["5. Đóng gói JSONL & Gán metadata"]

    classDef input fill:#E3F2FD,stroke:#1E88E5,color:#0D47A1
    classDef process fill:#E8F5E9,stroke:#43A047,color:#1B5E20
    classDef gen fill:#FFF3E0,stroke:#FB8C00,color:#E65100
    classDef verify fill:#F3E5F5,stroke:#8E24AA,color:#4A148C
    classDef output fill:#E0F7FA,stroke:#00838F,color:#006064
    class A input
    class B process
    class C gen
    class D verify
    class E output
```

**Giai đoạn 1 — Thu thập nguồn thô**

- Crawl từ các nguồn trong bảng trên (web, PDF, API)
- Trích xuất text từ PDF bằng OCR (OlmOCR hoặc tương đương)
- Download datasets công khai (HuggingFace, GitHub)
- Đảm bảo ghi nhận provenance (URL gốc, ngày thu thập, license)

**Giai đoạn 2 — Tiền xử lý & Lọc chất lượng**

Áp dụng pipeline chỉ tiêu M01-M08:
- M01: Normalize UTF-8 NFC, validate JSONL
- M02: LangID filter (confidence ≥ 0.65)
- M03: Loại noise (HTML, boilerplate)
- M04: PPL filter (Qwen < 5B, ngưỡng 3-15)
- M05: Dedup (SHA-256 exact + MinHash fuzzy)
- M06: Symbol ratio check
- M07: Loại docs quá ngắn
- M08: PII redact + toxicity filter

**Giai đoạn 3 — Tạo sinh dữ liệu (Synthetic Generation)**

Từ dữ liệu sạch sau giai đoạn 2, dùng LLM mạnh hơn model mục tiêu (GPT-4o, DeepSeek-R1, Qwen) để tạo sinh:

| Kiểu tạo sinh | Mô tả | Áp dụng cho |
|---|---|---|
| Reasoning trace | Từ bài toán/câu hỏi gốc → sinh chuỗi suy luận multi-step | Math, STEM, Kinh tế |
| QA generation | Từ đoạn văn gốc → sinh cặp câu hỏi-trả lời | Sức khỏe, Luật, Nông nghiệp |
| Code planning | Từ đề bài → sinh planning document + so sánh approaches | Coding |
| Paraphrase + mở rộng | Từ nội dung ngắn → viết lại dạng giáo trình chi tiết | Giáo dục, KH tự nhiên |
| Translation + verify | Dịch từ dataset tiếng Anh chất lượng cao → verify bằng LLM | Math (GSM8K-vi), STEM |

Ràng buộc:
- Source model phải mạnh hơn target model
- Không recursive (không dùng output model đang train)
- Mỗi prompt template ≤ 10% tổng synthetic
- Tổng synthetic ≤ 80% toàn dataset

**Giai đoạn 4 — Xác minh & Kiểm soát chất lượng**

| Domain | Phương pháp verify |
|---|---|
| Code | Sandbox pytest — chạy unit tests |
| Math | Sympy equivalence check đáp án |
| Text/QA | LLM-Judge (GPT-4o) chấm accuracy ≥ 3.5/5 |
| Reasoning | Kiểm tra D01 (accuracy), D02 (đa dạng suy luận), D03 (độ dài ≥ 1000 tokens) |

Loại hoàn toàn samples không pass verification.

**Giai đoạn 5 — Đóng gói JSONL & Gán metadata**

Mỗi document output có đầy đủ:
```json
{
  "id": "unique-id",
  "text": "nội dung đã qua verify",
  "source": "tên nguồn gốc",
  "metadata": {
    "language": "vi",
    "domain": "math|code|text|reasoning|...",
    "synthetic": true,
    "source_model": "deepseek-r1",
    "verification": "sympy_verified|test_passed|llm_judge_4.2",
    "token_count": 1500
  }
}
```

---

### Ví dụ chi tiết: Từ sách OCR đến dữ liệu mid-training synthetic

Khi OCR một quyển sách (ví dụ: giáo trình Vật lý đại cương 500 trang), output thô là hàng chục nghìn dòng text lẫn lộn — không thể đưa thẳng vào training. Quy trình xử lý như sau:

```mermaid
flowchart LR
    A["Sách PDF (500 trang)"] --> B["OCR → raw text (~200K tokens)"]
    B --> C["Bước 1: Tách cấu trúc"]
    C --> D["Bước 2: Lọc & làm sạch"]
    D --> E["Bước 3: Phân loại nội dung"]
    E --> F["Bước 4: Tạo sinh synthetic"]
    F --> G["Bước 5: Verify & đóng gói"]

    classDef input fill:#E3F2FD,stroke:#1E88E5,color:#0D47A1
    classDef process fill:#E8F5E9,stroke:#43A047,color:#1B5E20
    classDef gen fill:#FFF3E0,stroke:#FB8C00,color:#E65100
    classDef output fill:#F3E5F5,stroke:#8E24AA,color:#4A148C
    class A input
    class B,C,D,E process
    class F gen
    class G output
```

**Bước 1 — Tách cấu trúc (Chunking)**

OCR output thường là 1 chuỗi text dài liên tục. Cần tách thành các đơn vị có nghĩa:

```
Raw OCR (lẫn lộn):
"Chương 3 Động lực học 3.1 Định luật Newton Định luật I
Quán tính Một vật giữ nguyên trạng thái... 3.2 Ứng dụng
Ví dụ 3.1 Cho vật m=5kg trên mặt phẳng nghiêng..."

Sau tách:
  Chunk 1: "Chương 3: Động lực học"           → heading
  Chunk 2: "3.1 Định luật Newton..."           → lý thuyết
  Chunk 3: "Ví dụ 3.1: Cho vật m=5kg..."      → bài tập
  Chunk 4: "Bài tập cuối chương 3..."          → bài tập
```

Phương pháp: regex nhận diện heading (`Chương X`, `X.Y`, `Ví dụ`), kết hợp heuristic về độ dài (mỗi chunk 200-2000 tokens).

**Bước 2 — Lọc & làm sạch**

Loại bỏ noise đặc thù OCR:
- Header/footer lặp lại mỗi trang ("Giáo trình Vật lý — Trang 42")
- Mục lục, danh mục hình, phụ lục tham khảo
- Ký tự OCR lỗi (`rn` → `m`, `l` → `1`, `O` → `0`)
- Bảng biểu bị vỡ format → giữ nếu đọc được, loại nếu không

Áp dụng M01 (encoding), M03 (noise ratio), M04 (PPL) trên từng chunk.

**Bước 3 — Phân loại nội dung**

Mỗi chunk được gán nhãn loại nội dung bằng heuristic + LLM classifier:

| Loại | Đặc điểm nhận diện | Hành động |
|------|-------------------|-----------|
| Lý thuyết | Đoạn văn giải thích, có định nghĩa, công thức | Giữ nguyên hoặc paraphrase |
| Bài tập có lời giải | "Ví dụ", "Lời giải", có bước giải | → Sinh reasoning trace |
| Bài tập không lời giải | "Bài tập", chỉ có đề | → LLM sinh lời giải step-by-step |
| Công thức đơn lẻ | Chỉ có LaTeX, không context | Bỏ (không đủ context) |
| Mục lục / Index | Danh sách trang | Bỏ |

**Bước 4 — Tạo sinh synthetic từ từng loại**

Ví dụ cụ thể với 1 chunk bài tập:

```
[Chunk gốc từ OCR]
"Ví dụ 3.1: Một vật có khối lượng m = 5 kg đặt trên
mặt phẳng nghiêng góc α = 30°. Tính gia tốc của vật.
Bỏ qua ma sát."

[Prompt gửi LLM (DeepSeek-R1)]
"Dựa trên bài tập vật lý sau, hãy viết lời giải chi
tiết step-by-step bằng tiếng Việt. Yêu cầu:
- Phân tích lực tác dụng
- Vẽ sơ đồ lực (mô tả bằng text)
- Giải từng bước với công thức
- Kiểm tra đơn vị và kết quả
Bài tập: [chunk gốc]"

[Output synthetic — đây là text đưa vào training]
"Bài toán: Một vật m = 5 kg trên mặt phẳng nghiêng
góc α = 30°. Tính gia tốc. Bỏ qua ma sát.

Bước 1: Phân tích lực.
Vật chịu tác dụng của 2 lực:
- Trọng lực P = mg hướng xuống
- Phản lực N vuông góc mặt phẳng nghiêng

Bước 2: Chọn hệ trục tọa độ.
Ox song song mặt nghiêng, chiều dương hướng xuống.
Oy vuông góc mặt nghiêng, chiều dương hướng ra.

Bước 3: Phân tích trọng lực theo 2 trục.
  Px = mg sin α (thành phần song song, gây chuyển động)
  Py = mg cos α (thành phần vuông góc, cân bằng với N)

Bước 4: Áp dụng định luật II Newton theo Ox.
  ma = mg sin α
  a = g sin α = 9.8 × sin 30° = 9.8 × 0.5 = 4.9 m/s²

Bước 5: Kiểm tra.
  Đơn vị: m/s² ✓
  Giá trị: 0 < 4.9 < 9.8 (hợp lý vì α < 90°) ✓

Đáp số: a = 4.9 m/s²"
```

Tương tự cho các loại khác:
- Chunk lý thuyết → sinh QA: "Phát biểu định luật I Newton?" + trả lời
- Chunk bài tập không lời giải → sinh full reasoning trace
- Chunk lý thuyết dài → paraphrase thành dạng giáo trình ngắn gọn hơn

**Bước 5 — Verify & đóng gói**

- Math: verify đáp số bằng sympy (`4.9 ≈ 9.8 × 0.5` ✓)
- Reasoning: LLM-Judge chấm step completeness ≥ 3.5/5
- Loại samples có đáp án sai hoặc nhảy bước
- Đóng gói JSONL với metadata đầy đủ (source = "textbook-physics-ocr", synthetic = true)

**Tỷ lệ chuyển đổi thực tế:**

| Đầu vào | Đầu ra | Tỷ lệ giữ |
|---------|--------|-----------|
| 500 trang OCR (~200K tokens) | ~150 chunks hợp lệ | ~60% (loại noise, mục lục, bảng vỡ) |
| 150 chunks | ~400 samples synthetic | ×2.5 (mỗi chunk sinh 2-3 dạng) |
| 400 samples | ~320 samples sau verify | ~80% pass verification |

→ Từ 1 quyển sách 500 trang, thu được ~320 samples mid-training chất lượng cao (~200K tokens output).



## References

| # | Tác giả | Tiêu đề | Năm | Nguồn |
|---|---------|---------|-----|-------|
| [1] | Team OLMo (AI2) | OLMo 3 Technical Report | 2025 | arXiv:2512.13961 |
| [2] | Penedo, G. et al. | The FineWeb Datasets: Decanting the Web for the Finest Text Data at Scale | 2024 | arXiv:2406.17557 |
| [3] | Soldaini, L. et al. | Dolma: an Open Corpus of Three Trillion Tokens for Language Model Pretraining Research | 2024 | arXiv:2402.00159 |
| [4] | Penedo, G. et al. | The RefinedWeb Dataset for Falcon LLM: Outperforming Curated Corpora with Web Data, and Web Data Only | 2023 | arXiv:2306.01116 |
| [5] | Wenzek, G. et al. | CCNet: Extracting High Quality Monolingual Datasets from Web Crawl Data | 2019 | arXiv:1911.00359 |
| [6] | Team OLMo (AI2) | 2 OLMo 2 Furious | 2024 | arXiv:2501.00656 |
| [7] | Li, J. et al. | DataComp-LM: In Search of the Next Generation of Training Sets for Language Models | 2024 | arXiv:2406.11794 |
| [8] | Shen, Z. et al. | SlimPajama-DC: Understanding Data Combinations for LLM Training | 2023 | arXiv:2309.10818 |
| [9] | Rae, J. et al. | Scaling Language Models: Methods, Analysis & Insights from Training Gopher | 2021 | arXiv:2112.11446 |
| [10] | Mo, S. et al. | Mid-Training of Large Language Models: A Survey | 2025 | arXiv:2510.06826 |
| [11] | Dubey, A. et al. | The Llama 3 Herd of Models | 2024 | arXiv:2407.21783 |
| [12] | Shao, Z. et al. | DeepSeekMath: Pushing the Limits of Mathematical Reasoning in Open Language Models | 2024 | arXiv:2402.03300 |
| [13] | Huang, J. & Chang, K. | Towards Reasoning in Large Language Models: A Survey | 2023 | arXiv:2212.10403 |
| [14] | Xu, R. et al. | A Survey on LLM Reasoning: Key Advances and Open Challenges | 2025 | arXiv:2501.11223 |
| [15] | DeepSeek-AI | DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning | 2025 | arXiv:2501.12948 |
| [16] | Muennighoff, N. et al. | s1: Simple Test-Time Scaling | 2025 | arXiv:2501.19393 |
| [17] | Liu, H. et al. | Logical Reasoning in Large Language Models: A Survey | 2025 | arXiv:2502.09100 |
| [18] | Longpre, S. et al. | The FLAN Collection: Designing Data and Methods for Effective Instruction Tuning | 2023 | arXiv:2301.13688 |
