# Bảng Tổng Hợp Tiêu Chí Đánh Giá Chất Lượng Dữ Liệu

---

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

