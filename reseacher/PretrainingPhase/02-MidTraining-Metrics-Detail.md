# Bộ chỉ tiêu Mid-training — Giải thích chi tiết

> Format mỗi chỉ tiêu: Bản chất → Công thức → Cách đo → Pipeline → KPI → Edge cases → Insight thực chiến

---

## M01. Định dạng & Mã hóa

**Bản chất:** Tokenizer của LLM kỳ vọng input là UTF-8 chuẩn hóa NFC (Canonical Decomposition followed by Canonical Composition). Nếu cùng ký tự "é" được encode 2 cách khác nhau (precomposed vs decomposed), tokenizer tạo ra token khác nhau cho cùng 1 từ → model học 2 representation cho 1 khái niệm → lãng phí capacity. JSONL đảm bảo mỗi dòng = 1 document, dễ stream và shuffle.

**Công thức:**
```
Valid(doc) = is_utf8(doc.text) AND is_nfc(doc.text) AND is_valid_jsonl(doc)
Format Rate = |{valid docs}| / |Total docs|
```

**Cách đo:**
```python
import unicodedata, json
def check(line: str) -> bool:
    doc = json.loads(line)  # valid JSONL?
    text = doc["text"]
    return text == unicodedata.normalize("NFC", text)  # NFC?
```

**Pipeline:**
```
Raw JSONL → Parse JSON → Check UTF-8 → Normalize NFC → Validate LaTeX/Markdown → Output
```

**KPI:** 100% pass. Đây là hard gate — bất kỳ doc nào fail đều bị loại hoặc fix tự động.

**Edge cases:**
- CJK characters: một số ký tự Trung/Nhật có multiple Unicode representations → NFC normalize giải quyết
- LaTeX: `\frac{1}{2}` phải giữ nguyên, không bị escape thành HTML entities
- Code: tab vs spaces, line endings (CRLF vs LF) — nên chuẩn hóa về LF

**Insight thực chiến:** Đây là chỉ tiêu "boring but critical". Lỗi encoding thường chỉ phát hiện khi model generate ký tự lạ. Chạy 1 lần normalize NFC trên toàn bộ dataset trước khi làm bất kỳ bước nào khác. Chi phí gần zero nhưng tránh được headache sau này.

---

## M02. Ngôn ngữ (LangID)

**Bản chất:** Mid-training data cần đúng ngôn ngữ mục tiêu. Document bị pha ngôn ngữ rác (ví dụ: bài tiếng Anh xen lẫn đoạn tiếng Indonesia do crawl lỗi) tạo noise cho model. Tuy nhiên, code và math tự nhiên chứa mixed-language (comments tiếng Anh trong code Python, LaTeX notation) nên cần bypass.

**Công thức:**
```
LangScore(doc) = fastText_lid(doc.text) → (language, confidence)
Pass = (confidence ≥ 0.65 AND language == target) OR domain ∈ {code, math}
```

**Cách đo:**
```python
import fasttext
model = fasttext.load_model("lid.176.bin")
def lang_check(text: str, target="en") -> tuple:
    pred = model.predict(text, k=1)
    lang = pred[0][0].replace("__label__", "")
    conf = pred[1][0]
    return lang == target, conf
```

**Pipeline:**
```
Document → Detect domain (code/math/text) → If code/math: bypass → If text: fastText LID → Filter confidence < 0.65 → Output
```

**KPI:** Text tự nhiên: confidence ≥ 0.65. Code/Math: bypass (chỉ check nếu có prose section > 200 chars).

**Edge cases:**
- Code comments: file Python với docstrings tiếng Anh nhưng variable names không phải English → fastText confused → bypass
- Multilingual STEM: paper có abstract tiếng Anh + body tiếng khác → split và check từng section
- Short documents (< 50 chars): fastText unreliable → bypass hoặc dùng context

**Insight thực chiến:** Nhóm gốc đặt 0.85 — quá cao. Thực tế FineWeb dùng 0.65 vì web data thường có navigation elements, URLs, brand names bằng tiếng Anh xen lẫn → kéo confidence xuống. Ở 0.85 bạn sẽ loại mất ~30% STEM content hợp lệ. Test trên 1000 docs: đếm false positive (doc đúng ngôn ngữ bị loại) ở các threshold 0.65/0.75/0.85 rồi chọn.

**Sở cứ:** FineWeb [Penedo et al., 2024, arXiv:2406.17557]. Dolma [Soldaini et al., 2024, arXiv:2402.00159].

---

## M03. Độ sạch Text/Noise

**Bản chất:** Web data thường chứa HTML tags, navigation menus, cookie banners, JavaScript snippets còn sót sau extraction. Những noise này không mang semantic meaning nhưng chiếm token budget. Tuy nhiên, mid-training data có cấu trúc phức tạp hơn pretraining (markdown headers, LaTeX delimiters, code formatting) nên threshold phải nới hơn.

**Công thức:**
```
CleanRatio(doc) = len(clean_text) / len(raw_text)
```
Trong đó `clean_text` = text sau khi loại HTML tags, boilerplate, navigation, ads.

**Cách đo:**
```python
import trafilatura
def clean_ratio(raw_html: str) -> float:
    clean = trafilatura.extract(raw_html)
    if not clean: return 0.0
    return len(clean) / len(raw_html)
```
Nếu data đã qua extraction (JSONL text field), đo bằng regex pattern matching:
```python
import re
def noise_ratio(text: str) -> float:
    noise_patterns = [
        r'<[^>]+>',           # residual HTML
        r'https?://\S+',      # URLs (tuỳ context)
        r'cookie|privacy policy|subscribe|navigation',  # boilerplate
        r'[\x00-\x08\x0b\x0c\x0e-\x1f]',  # control chars
    ]
    noise_chars = sum(len(m) for p in noise_patterns for m in re.findall(p, text, re.I))
    return noise_chars / max(len(text), 1)
```

**Pipeline:**
```
Document → Detect domain → If already extracted text: regex noise check → If raw HTML: trafilatura extract → Compute CleanRatio → Filter → Output
```

**KPI:** Text tự nhiên: CleanRatio ≥ 95% (noise < 5%). Code: ≥ 90%. Math/LaTeX: ≥ 90%.

**Edge cases:**
- Markdown headers (`## Section`) là structure, không phải noise → đừng loại
- LaTeX delimiters (`$$`, `\begin{equation}`) là content → đừng đếm là noise
- Code blocks trong reasoning traces: ` ```python ... ``` ` là content
- URLs trong citation/reference: có thể giữ hoặc loại tuỳ policy

**Insight thực chiến:** Nhóm gốc đặt 99% — quá strict cho mid-training. Ở 99%, một document có 1 URL trong 100 chars text đã fail. Mid-training data (đặc biệt reasoning traces, instruction data) tự nhiên có formatting markers. 95% là sweet spot: loại được HTML rác nhưng giữ được structure.

**Sở cứ:** RefinedWeb [Penedo et al., 2023, arXiv:2306.01116]. Trafilatura extraction tool.

---

## M04. Perplexity (PPL)

**Bản chất:** Perplexity đo "model tham chiếu bất ngờ bao nhiêu khi đọc text này". PPL thấp = text predictable (Wikipedia, boilerplate). PPL cao = text khó đoán (gibberish, OCR errors, code). Mid-training cần text ở vùng giữa: đủ tự nhiên để model học ngôn ngữ, đủ informative để không lãng phí tokens.

**Tại sao KPI gốc (≤ 50-80) sai:** PPL 50 trên KenLM Wikipedia model = text gần giống Wikipedia — cực kỳ predictable. Phần lớn web text hữu ích có PPL 100-400. Ở threshold 80, bạn loại mất ~70% web data tốt, chỉ giữ lại text "nhàm chán" nhất.

**Công thức:**
```
PPL(x) = exp( -1/N × Σᵢ log P(xᵢ | x₁...xᵢ₋₁) )
```
N = số tokens. P = xác suất từ KenLM 5-gram model trained on Wikipedia.

**Cách đo:**
```python
import kenlm
model = kenlm.Model("en.arpa.bin")  # KenLM trained on Wikipedia
def perplexity(text: str) -> float:
    # KenLM returns log10 score per word
    words = text.split()
    log_score = model.score(text, bos=True, eos=True)
    return 10 ** (-log_score / max(len(words), 1))
```

**Pipeline:**
```
Document → Detect domain → If code/math: bypass, tag "no_ppl" → If text: compute KenLM PPL → Bucket (low/mid/high) → Filter extremes → Output
```

**KPI:**
- Loại: PPL < 30 (boilerplate, repeated text) và PPL > 500 (noise, gibberish)
- Sweet spot: 50-300
- Code/Math: bypass hoàn toàn (PPL vô nghĩa cho code)

**Edge cases:**
- Tiếng Anh kỹ thuật (medical, legal): PPL tự nhiên cao hơn (~200-400) → đừng loại
- Dialogue/chat data: PPL thấp hơn prose (~80-150) → bình thường
- Multilingual text: KenLM English model cho PPL rất cao trên non-English → cần model riêng per language
- Synthetic reasoning traces: PPL có thể thấp bất thường (repetitive patterns) → kết hợp với M16 GZIP check

**Insight thực chiến:** PPL là proxy metric, không phải ground truth. Dùng nó để loại 2 đuôi (quá thấp, quá cao), không phải để rank quality. FineWeb kết hợp PPL với quality classifier (M09) — PPL loại noise, classifier chọn quality. Đừng dùng PPL một mình.

**Sở cứ:** CCNet [Wenzek et al., 2019, arXiv:1911.00359]: dùng PPL bucket head/middle/tail. FineWeb [Penedo et al., 2024, arXiv:2406.17557]: PPL kết hợp classifier. Dolma 3 [Team OLMo, 2025, arXiv:2512.13961]: bucket head/middle/tail theo PPL.

---

## M05. Deduplication

**Bản chất:** Documents trùng lặp khiến model memorize thay vì generalize. Exact duplicates (copy nguyên văn) phải loại 100%. Fuzzy duplicates (paraphrase, slight edits) cần loại phần lớn nhưng cho phép moderate repetition cho high-quality data — OLMo-2 chứng minh repeat HQ data 2-3x cải thiện performance.

**Công thức:**
```
Jaccard(A, B) = |MinHash(A) ∩ MinHash(B)| / |MinHash(A) ∪ MinHash(B)|
Duplicate if Jaccard ≥ 0.8
```

**Cách đo:**
```python
from datasketch import MinHash, MinHashLSH

lsh = MinHashLSH(threshold=0.8, num_perm=128)

def make_minhash(text: str) -> MinHash:
    m = MinHash(num_perm=128)
    for shingle in ngrams(text.split(), 5):  # 5-gram shingles
        m.update(" ".join(shingle).encode('utf-8'))
    return m

# Insert all docs, query for duplicates, keep first occurrence
```

**Pipeline:**
```
All documents → Compute MinHash (5-gram shingles, 128 perms) → LSH index (threshold 0.8) → Cluster duplicates → Keep 1 per cluster (hoặc keep N nếu intentional upsampling) → Output
```

**KPI:**
- Exact duplicate: 0% (hash-based, trivial)
- Fuzzy duplicate (Jaccard ≥ 0.8): < 10% trong final dataset
- Intentional upsampling: cho phép repeat top 5% quality data 2-3x (phải tag `upsampled=true`)

**Edge cases:**
- Code: nhiều solutions cho cùng 1 problem trông giống nhau nhưng logic khác → dùng AST-based dedup thay vì text-based
- Math: cùng theorem statement nhưng proof khác → giữ cả hai
- Instruction data: cùng prompt template với different examples → không phải duplicate
- Synthetic data: nếu generate từ cùng prompt → dễ bị near-duplicate → cần dedup riêng cho synthetic batch

**Insight thực chiến:** Nhóm gốc đặt fuzzy < 5% — quá strict. OLMo-2 cố ý repeat mid-training data (3 runs × 50B tokens cùng data, rồi merge models) và thấy cải thiện. Moderate repetition trên HQ data = curriculum learning tự nhiên. Quan trọng là phân biệt "duplicate do crawl lỗi" (loại) vs "intentional upsampling" (giữ).

**Sở cứ:** Lee et al. [2022, arXiv:2107.06499]: dedup cải thiện perplexity. DCLM [Li et al., 2024, arXiv:2406.11794]: Jaccard 0.8. OLMo-2 [Team OLMo, 2024, arXiv:2501.00656]: moderate repetition. SlimPajama [Shen et al., 2023]: ~50% dedup trên raw CC.

---

## M06. Tỷ lệ Stop-word & Ký tự đặc biệt

**Bản chất:** Documents có quá nhiều symbols (emoji, special chars, bullet points) hoặc quá ít content words thường là boilerplate, navigation menus, hoặc auto-generated text. Gopher (DeepMind) đề xuất bộ heuristic rules kiểm tra tỷ lệ này. Tuy nhiên code và math tự nhiên có nhiều symbols (`{}[]()=+*`) nên phải bypass.

**Công thức:**
```
SymbolRatio = count(non_alphanumeric_non_space) / count(all_words)
StopwordRatio = count(stopwords) / count(all_words)
```

**Cách đo:**
```python
import re
def symbol_ratio(text: str) -> float:
    words = text.split()
    symbols = [w for w in words if re.match(r'^[^\w\s]+$', w)]
    return len(symbols) / max(len(words), 1)
```

**Pipeline:**
```
Document → Detect domain → If code/math: bypass → Tokenize → Count symbols/stopwords → Filter → Output
```

**KPI:** Symbol/Word < 10% cho text tự nhiên. Bypass cho code/math.

**Edge cases:**
- Emoji-heavy social media text: có thể hữu ích cho chat data → tuỳ policy
- Markdown formatting (`**bold**`, `- list item`): đừng đếm là symbol
- Chemical formulas (`H₂O`, `CO₂`): chứa subscript/superscript → bypass

**Insight thực chiến:** Chỉ tiêu này là "cheap filter" — chạy nhanh, loại được rác rõ ràng. Nhưng đừng quá aggressive. Gopher rules là starting point tốt, nhưng cần calibrate trên dataset cụ thể của bạn.

**Sở cứ:** Rae et al. [2021, "Gopher", arXiv:2112.11446]: bộ heuristic rules cho data filtering.

---

## M07. Độ dài văn bản

**Bản chất:** Documents quá ngắn không đủ context cho model học reasoning chains. Documents quá dài có thể chứa noise. Mid-training có nhiều loại data với yêu cầu độ dài khác nhau: short QA (FLAN ~200 tokens), web articles (~500-2000), reasoning traces (~1000-7000).

**Công thức:**
```
TokenCount = len(tokenizer.encode(doc.text))
```

**Cách đo:**
```python
from transformers import AutoTokenizer
tok = AutoTokenizer.from_pretrained("allenai/OLMo-3-1025-7B")
def token_count(text: str) -> int:
    return len(tok.encode(text))
```

**Pipeline:**
```
Document → Tokenize → Count tokens → Classify type (QA/Text/Reasoning) → Apply type-specific threshold → Filter → Output
```

**KPI:**

| Loại data | Min tokens | Lý do |
|-----------|-----------|-------|
| Instruction/QA | ≥ 200 | FLAN few-shot examples ~200-500 tokens |
| Web text / Articles | ≥ 500 | Đủ context cho 1 topic |
| Code | ≥ 100 | Short functions vẫn hữu ích |
| Reasoning traces | ≥ 1000 | Cần đủ dài cho multi-step reasoning |
| Median toàn dataset | ≥ 800 | Đảm bảo dataset không bị dominated bởi short docs |

**Edge cases:**
- Code snippets < 100 tokens: có thể hữu ích nếu là complete function → giữ nếu syntactically valid
- Very long docs (> 8K tokens): OK cho mid-training nhưng cần check không phải concatenation
- Reasoning traces bị cắt giữa chừng: loại — incomplete reasoning worse than no reasoning

**Insight thực chiến:** Nhóm gốc đặt > 500 tokens cho tất cả — quá đơn giản. FLAN data (instruction tuning) thường 200-400 tokens và rất có giá trị. Ngược lại, reasoning traces < 1000 tokens thường là shallow reasoning, không đủ depth. Phân tier theo loại data.

**Sở cứ:** OLMo-3 Dolmino: reasoning traces 5000-7000 chars (~1500-2000 tokens) [arXiv:2512.13961]. FLAN v2: short QA format [Longpre et al., 2023].

---

## M08. An toàn (Safety)

**Bản chất:** PII (Personally Identifiable Information) trong training data → model có thể memorize và regurgitate thông tin cá nhân. Toxic content → model generate harmful output. Tuy nhiên, "0% tuyệt đối" không khả thi trên billions of tokens, và filter quá aggressive loại mất nội dung y tế/pháp luật hợp lệ.

**Công thức:**
```
PII_Rate = |{docs containing PII}| / |Total docs|
Toxic_Rate = |{docs flagged toxic}| / |Total docs|
```

**Cách đo:**
```python
# PII detection: regex + NER
import re
PII_PATTERNS = {
    "email": r'\b[\w.-]+@[\w.-]+\.\w+\b',
    "phone": r'\b\d{3}[-.]?\d{3}[-.]?\d{4}\b',
    "ssn": r'\b\d{3}-\d{2}-\d{4}\b',
}
def has_pii(text: str) -> bool:
    return any(re.search(p, text) for p in PII_PATTERNS.values())

# Toxicity: Llama-Guard or Perspective API
# from llamaguard import LlamaGuard
# guard = LlamaGuard()
# result = guard.classify(text)
```

**Pipeline:**
```
Document → PII scan (regex + NER) → Redact or remove PII docs → Toxicity classifier (Llama-Guard) → Flag toxic → Human review flagged docs → Output
```

**KPI:**
- PII: < 0.01% sau filter (không 0% vì regex misses edge cases)
- Toxic: < 1% sau filter
- False positive trên y tế/pháp luật: < 5% (audit required)

**Edge cases:**
- Y tế: "symptoms of HIV include..." bị flag toxic → false positive → cần whitelist medical domains
- Pháp luật: mô tả tội phạm trong case law → hợp lệ → cần context-aware filtering
- Fictional violence trong creative writing: tuỳ policy
- PII trong code: `email = "john@example.com"` trong example code → có thể giữ nếu là placeholder

**Insight thực chiến:** Nhóm gốc đặt 0% — noble goal nhưng không thực tế. Trên 100B tokens, ngay cả 0.01% = 10M tokens chứa PII. Quan trọng hơn con số tuyệt đối là: (1) redact PII thay vì xóa cả document, (2) audit 2% flagged docs để calibrate filter, (3) whitelist medical/legal domains.

**Sở cứ:** FineWeb [arXiv:2406.17557]: heuristic + classifier. Llama 3 [arXiv:2407.21783]: safety filtering pipeline.

---

## M09. Fluency Score

**Bản chất:** Fluency đo "text này có đọc tự nhiên, mạch lạc không". Khác với PPL (đo predictability), fluency đo quality — text có PPL trung bình nhưng viết tệ (grammar errors, incoherent) vẫn có fluency thấp. FineWeb-Edu classifier là state-of-the-art: trained trên 450K annotations từ Llama3-70B, đạt F1=82%.

**Công thức:**
```
FluencyScore = Classifier(doc.text) → [0, 5]  (FineWeb-Edu scale)
Hoặc: FastText_quality(doc.text) → [0, 1]
```

**Cách đo:**
```python
# Option 1: FineWeb-Edu classifier (chính xác hơn, chậm hơn)
from transformers import AutoTokenizer, AutoModelForSequenceClassification
model = AutoModelForSequenceClassification.from_pretrained(
    "HuggingFaceFW/fineweb-edu-classifier"
)
# score = model(tokenizer(text)) → 0-5

# Option 2: fastText (nhanh hơn, kém chính xác hơn)
import fasttext
model = fasttext.load_model("quality_classifier.bin")
pred = model.predict(text.replace("\n", " "))
```

**Pipeline:**
```
Document → Detect domain → If code: bypass (dùng lint score thay thế) → If text: run classifier → Score → Filter < threshold → Output
```

**KPI:** FineWeb-Edu score ≥ 3/5 (hoặc fastText quality > 0.8). Code: bypass fluency, dùng syntax validity thay thế.

**Edge cases:**
- Dialogue/chat: fluency score thấp hơn prose nhưng vẫn hữu ích → hạ threshold xuống 2.5/5
- Technical jargon: classifier có thể đánh thấp text chuyên ngành → calibrate trên domain-specific sample
- Synthetic text: thường có fluency cao bất thường (LLM viết mượt) → fluency cao ≠ quality cao

**Insight thực chiến:** Fluency classifier là "quality gate" quan trọng nhất sau dedup. FineWeb-Edu chứng minh: chỉ giữ score ≥ 3 (top ~10% web data) → MMLU +4.8%, ARC +3.2%. Nhưng đừng dùng threshold quá cao (≥ 4) — dataset sẽ quá nhỏ và biased toward educational content.

**Sở cứ:** FineWeb-Edu classifier [HuggingFace, 2024]: F1=82% ở threshold 3, trained trên 450K Llama3-70B annotations. FineWeb [Penedo et al., 2024, arXiv:2406.17557].

---

## M10. Khả năng tự xác minh (Verifiable)

**Bản chất:** Đây là chỉ tiêu đặc thù cho mid-training — nơi synthetic reasoning data chiếm tỷ lệ lớn. Code phải chạy được, math phải đúng đáp án, instruction phải thỏa constraints. Verification tự động là cách duy nhất đảm bảo quality ở scale lớn. OLMo-3 Dolci pipeline: generate → verify → filter.

**Công thức:**
```
PassRate(source) = |{samples pass verification}| / |Total samples in source|
```

**Cách đo:**

| Domain | Verification method | Tool |
|--------|-------------------|------|
| Code | Execute trong sandbox, chạy unit tests | Docker sandbox + pytest |
| Math | So sánh đáp án qua symbolic equivalence | sympy: `simplify(answer - expected) == 0` |
| Instruction following | Check constraints (format, length, keywords) | Rule-based checker |
| General text | Không verifiable → dùng M09 Fluency thay thế | — |

```python
# Math verification
from sympy import simplify, sympify
def verify_math(predicted: str, expected: str) -> bool:
    try:
        return simplify(sympify(predicted) - sympify(expected)) == 0
    except:
        return predicted.strip() == expected.strip()

# Code verification
import subprocess
def verify_code(code: str, test_cases: str) -> bool:
    result = subprocess.run(
        ["python", "-c", code + "\n" + test_cases],
        capture_output=True, timeout=10
    )
    return result.returncode == 0
```

**Pipeline:**
```
Synthetic sample → Parse (problem, solution, answer) → Route by domain → Execute verification → Pass: keep, Fail: discard → Output
```

**KPI:** Code: 100% test pass. Math: 100% answer correct. Instruction: ≥ 95% constraints met. Loại hoàn toàn samples có đáp án/code sai.

**Edge cases:**
- Code timeout: solution đúng nhưng chạy quá lâu → set timeout 30s, loại nếu exceed
- Math floating point: `0.1 + 0.2 ≠ 0.3` → dùng tolerance `abs(diff) < 1e-6`
- Multiple correct answers: "list 3 examples of..." → cần flexible checker
- Partial correctness: code pass 4/5 test cases → tuỳ policy (OLMo-3 loại, có thể giữ nếu pass ≥ 80%)

**Insight thực chiến:** Đây là chỉ tiêu mạnh nhất của nhóm — ít team có. Nhưng cần lưu ý: verification chỉ check correctness, không check quality of reasoning. Một solution đúng nhưng reasoning trace nonsensical vẫn pass → kết hợp với M09 Fluency và M16 Compression để catch.

**Sở cứ:** OLMo-3 Dolci [arXiv:2512.13961]: sympy cho math, test cases cho code. DeepSeekMath [Shao et al., 2024, arXiv:2402.03300]: verification pipeline.

---

## M11. Benchmark Lift — Microannealing Test 🆕

**Bản chất:** Đây là chỉ tiêu "meta" — không đo quality của từng document mà đo giá trị của cả data source đối với model performance. Ý tưởng: trước khi đưa 1 data source vào mid-training mix, chạy thí nghiệm nhỏ để xem nó có thực sự giúp model tốt hơn không. OLMo-3 gọi đây là "microannealing" — train nhanh trên data nhỏ, evaluate, quyết định giữ/bỏ.

**Công thức:**
```
Lift(source) = AvgScore(model trained on web + source) - AvgScore(model trained on web only)
```

**Cách đo:**
1. Chuẩn bị baseline: anneal model checkpoint trên 10B tokens web data, evaluate
2. Với mỗi candidate source: anneal trên 5B web + 5B source, evaluate
3. Tính lift = score(web+source) - score(web_only) cho mỗi benchmark
4. Tính average lift và check regression

```python
# Pseudocode
baseline_scores = evaluate(anneal(model, web_10B))
for source in candidate_sources:
    mixed_scores = evaluate(anneal(model, web_5B + source_5B))
    lift = {bench: mixed_scores[bench] - baseline_scores[bench] for bench in benchmarks}
    avg_lift = mean(lift.values())
    max_regression = min(lift.values())
    if avg_lift > 0 and max_regression > -3.0:
        accept(source)
```

**Pipeline:**
```
Candidate source → Prepare 5B token sample → Mix with 5B web baseline → Anneal small model (~1B params) → Evaluate on benchmark suite → Compute lift → Accept if positive, reject if negative → Repeat for all sources → Integration test with all accepted sources
```

**KPI:**
- Average lift across benchmarks: > 0 (positive)
- Max regression trên bất kỳ single benchmark: > -3% (không quá tệ ở 1 domain)
- Integration test (all sources combined): average lift > +2%

**Edge cases:**
- Source tốt cho math nhưng tệ cho code: chấp nhận nếu average positive, nhưng ghi nhận tradeoff
- Source chỉ tốt ở scale lớn: microannealing 5B tokens có thể miss → chạy thêm 20B test cho borderline cases
- Diminishing returns: source A tốt một mình, source B tốt một mình, nhưng A+B không tốt hơn A → cần integration test

**Insight thực chiến:** Đây là chỉ tiêu tốn compute nhất nhưng cũng quan trọng nhất. OLMo-3 chạy 5 rounds integration tests. Nếu budget hạn chế: dùng model nhỏ (1B) làm proxy — kết quả correlate tốt với model lớn cho hầu hết benchmarks. Mỗi microannealing run ~vài giờ trên 8 GPUs, rẻ hơn nhiều so với train sai data rồi phải retrain.

**Sở cứ:** OLMo-3 [arXiv:2512.13961]: microannealing + 5 rounds integration tests. OLMo-2 [arXiv:2501.00656]: mid-training lift +10.6 avg points. RegMix [Liu et al., 2024, arXiv:2407.01492]: proxy experiments cho data mixing.

---

## M12. Synthetic Data Governance 🆕

**Bản chất:** Synthetic data là con dao hai lưỡi. Dùng đúng: bổ sung domain thiếu, tăng reasoning quality. Dùng sai: model collapse — model mất khả năng generate diverse output, "quên" tail distribution. Shumailov et al. (Nature 2024) chứng minh: train recursive trên synthetic data → defects không hồi phục. Ngay cả 1% recursive synthetic cũng gây vấn đề.

**Công thức:**
```
SyntheticRatio = |{docs with synthetic=true}| / |Total docs|
RecursiveCheck = source_model(doc) ∉ {target_model, weaker_same_family}
```

**Cách đo:**
```python
def check_synthetic_governance(doc: dict) -> dict:
    issues = []
    meta = doc.get("metadata", {})
    
    # Rule 1: Must be tagged
    if meta.get("synthetic") and not meta.get("source_model"):
        issues.append("missing_source_model")
    
    # Rule 2: Source must be stronger
    if meta.get("source_model") in WEAKER_MODELS:
        issues.append("recursive_risk")
    
    # Rule 3: Must be verified
    if meta.get("synthetic") and not meta.get("verification_method"):
        issues.append("unverified_synthetic")
    
    return {"pass": len(issues) == 0, "issues": issues}
```

**Pipeline:**
```
Synthetic batch → Tag metadata (source_model, date, method) → Verify (M10) → Dedup within batch → Check diversity (template distribution) → Compute batch synthetic ratio → If total > 40%: downsample → Output
```

**KPI:**

| Rule | KPI | Measurement |
|------|-----|-------------|
| Tổng synthetic ratio | ≤ 40% | Count tagged docs |
| Source model stronger than target | 100% compliance | Metadata check |
| Verification pass rate | 100% cho code/math | M10 pipeline |
| Template diversity | ≤ 10% từ cùng 1 template | Cluster analysis trên prompts |
| Metadata completeness | 100% có source_model + date + method | Schema validation |

**Edge cases:**
- "Synthetic" boundary: web text rewritten by LLM — synthetic hay natural? → tag as synthetic nếu LLM involved
- Distillation data: student model learns from teacher output — technically synthetic → phải tag
- Augmented data: original text + LLM-generated questions — partial synthetic → tag proportion

**Insight thực chiến:** Nhóm gốc cho phép 80-100% synthetic ở M10 (Verifiable) — OK vì đó là code/math có auto-verification. Nhưng cần cap tổng synthetic ratio ở 40% toàn dataset. Lý do: SmolLM2 chỉ dùng 4% synthetic, Hunyuan ~21%, OLMo-3 Dolmino ~30%. Không ai vượt 40%. Rule quan trọng nhất: **không bao giờ dùng output của model đang train làm training data** (recursive loop).

**Sở cứ:** Shumailov et al. [Nature 2024, doi:10.1038/s41586-024-07566-y]: model collapse. Dohmatob et al. [2024, arXiv:2404.01413]: accumulate vs replace. Dohmatob et al. [2024, arXiv:2410.04840]: strong model collapse ngay ở 1% recursive.

---

## M13. Distributional Continuity 🆕

**Bản chất:** Khi chuyển từ pretraining sang mid-training, nếu data distribution thay đổi quá đột ngột, model "quên" kiến thức đã học — catastrophic forgetting. Giải pháp: giữ lại phần lớn pretraining data trong mid-training mix, chỉ thêm dần data mới. Giống như người học: ôn bài cũ + học bài mới, không bỏ hẳn bài cũ.

**Công thức:**
```
ContinuityRatio = Tokens_from_pretraining_sources / Total_midtraining_tokens

KL_divergence = Σ p(domain) × log(p(domain) / q(domain))
  p = domain distribution của mid-training
  q = domain distribution của pretraining
```

**Cách đo:**
```python
from collections import Counter
import math

def kl_divergence(p_dist: dict, q_dist: dict) -> float:
    kl = 0.0
    for domain in p_dist:
        p = p_dist[domain]
        q = q_dist.get(domain, 1e-10)  # smoothing
        if p > 0:
            kl += p * math.log(p / q)
    return kl

# p_dist = {"web": 0.58, "code": 0.24, "math": 0.14, "synthetic": 0.04}
# q_dist = {"web": 0.76, "code": 0.07, "math": 0.025, ...}  # pretraining
```

**Pipeline:**
```
Pretraining domain distribution → Mid-training domain distribution → Compute KL divergence → If KL > 0.5: adjust mix (add more pretraining data) → Verify ContinuityRatio ≥ 50% → Output
```

**KPI:**
- ContinuityRatio: ≥ 50% (ít nhất nửa mid-training data từ pretraining distribution)
- KL divergence: < 0.5 (distribution shift không quá lớn)

**Edge cases:**
- Intentional domain shift: mid-training cố ý tăng code/math → KL sẽ cao → OK nếu ContinuityRatio vẫn ≥ 50%
- New domains: synthetic reasoning data không có trong pretraining → tính là "new", không tính vào continuity

**Insight thực chiến:** OpenCoder giữ 84% pretraining data — rất conservative. Zamba giữ 60%. OLMo-3 giữ web data trong Dolmino mix. Rule of thumb: bắt đầu ở 60% continuity, giảm dần nếu benchmark lift (M11) vẫn positive. Nếu thấy regression trên general benchmarks (MMLU, ARC) → tăng continuity ratio.

**Sở cứ:** OpenCoder [Huang et al., 2024, arXiv:2411.04905]: 84% continuity. Zamba [Glorioso et al., 2024]: 60% pretraining + 40% HQ. Mo et al. [2025, arXiv:2510.06826]: "maintaining distributional continuity prevents catastrophic forgetting".

---

## M14. Domain Mix Ratio 🆕

**Bản chất:** Tỷ lệ giữa các domain (web, code, math, instruction, synthetic) quyết định model giỏi gì. Quá nhiều code → model giỏi code nhưng kém general knowledge. Quá nhiều web → model biết nhiều nhưng reasoning yếu. Cần balance dựa trên mục tiêu model.

**Công thức:**
```
DomainRatio(d) = Tokens_in_domain_d / Total_tokens
Shannon_Entropy = -Σ DomainRatio(d) × log₂(DomainRatio(d))
```

**Cách đo:**
```python
from collections import Counter
import math

def domain_stats(docs: list) -> dict:
    domain_tokens = Counter()
    for doc in docs:
        domain = doc["metadata"].get("domain", "unknown")
        tokens = len(tokenizer.encode(doc["text"]))
        domain_tokens[domain] += tokens
    total = sum(domain_tokens.values())
    ratios = {d: c/total for d, c in domain_tokens.items()}
    entropy = -sum(r * math.log2(r) for r in ratios.values() if r > 0)
    return {"ratios": ratios, "entropy": entropy}
```

**Pipeline:**
```
All documents → Tag domain (auto-classifier or metadata) → Count tokens per domain → Compute ratios → Compare with target → Adjust sampling weights → Output
```

**KPI:**

| Domain | Target Range | Sở cứ |
|--------|-------------|-------|
| Web (HQ filtered) | 30-60% | SmolLM2: 58%, Llama 3: 50% |
| Code | 15-30% | SmolLM2: 24%, MiMo: ~35% |
| Math/STEM | 10-25% | SmolLM2: 14%, Llama 3: 25% |
| Instruction/QA | 5-20% | Pangu Pro: 20%, Granite: 10% |
| Synthetic (reasoning) | ≤ 15% | SmolLM2: 4%, Hunyuan: ~21% |
| Shannon Entropy | ≥ 1.5 | Đảm bảo không quá tập trung |

**Edge cases:**
- Model chuyên code (CodeLlama-style): code có thể lên 50-70% → KPI khác
- Model chuyên math: math có thể lên 35-70% (MiMo: ~70% code+math) → KPI khác
- General-purpose model: cần balance → dùng ranges trên

**Insight thực chiến:** Không có "golden ratio" — phụ thuộc mục tiêu model. OLMo-3 dùng swarm optimization để tìm ratio tối ưu. Nếu không có compute cho optimization: bắt đầu với SmolLM2 ratios (58/24/14/4) rồi adjust dựa trên M11 benchmark lift. Quan trọng: code+math nên chiếm ≥ 30% — đây là trend chung của mọi model 2024-2025.

**Sở cứ:** Mo et al. [2025, arXiv:2510.06826]: Table II tổng hợp data mix của 15+ models. SmolLM2 [Allal et al., 2025, arXiv:2502.02737]: ablation chi tiết. OLMo-3 [arXiv:2512.13961]: swarm optimization.

---

## M15. Decontamination 🆕

**Bản chất:** Nếu mid-training data chứa câu hỏi/đáp án từ benchmark test sets (MMLU, GSM8K, HumanEval...), model "nhớ" đáp án thay vì "hiểu" → benchmark score inflate, không phản ánh khả năng thực. OLMo-3 chứng minh: khi decontaminate đúng, RLVR với random rewards không còn hiệu quả → kết quả trước đó của Qwen-2.5 có thể do contamination.

**Công thức:**
```
Overlap(doc, eval) = |{8-grams in doc} ∩ {8-grams in eval}| / |{8-grams in eval}|
Contaminated if Overlap ≥ 0.8 (80% of eval 8-grams found in doc)
```

**Cách đo:**
```python
def ngrams(text: str, n: int = 8) -> set:
    words = text.lower().split()
    return {tuple(words[i:i+n]) for i in range(len(words)-n+1)}

def contamination_check(doc_text: str, eval_text: str, n: int = 8) -> float:
    doc_ngrams = ngrams(doc_text, n)
    eval_ngrams = ngrams(eval_text, n)
    if not eval_ngrams:
        return 0.0
    return len(doc_ngrams & eval_ngrams) / len(eval_ngrams)
```

**Pipeline:**
```
Collect all eval benchmarks (MMLU, GSM8K, HumanEval, ARC, MATH, BBH...) → Build 8-gram index → Scan every mid-training document → Flag if overlap ≥ 0.8 → Remove flagged docs → Manual review top 100 borderline cases → Output
```

**KPI:**
- 8-gram overlap rate: < 0.1% trên toàn dataset
- Top 20 benchmarks: 0% contamination (zero tolerance)
- Synthetic data: check đặc biệt kỹ (LLM có thể reproduce benchmark problems)

**Edge cases:**
- Common phrases: "the answer is" xuất hiện cả trong training và eval → không phải contamination → dùng 8-gram (đủ dài) thay vì 3-gram
- Math problems: cùng problem type nhưng khác số → không phải contamination → check exact match, không fuzzy
- Code: cùng algorithm nhưng khác variable names → borderline → manual review

**Insight thực chiến:** Đây là chỉ tiêu hoàn toàn thiếu trong bộ gốc — critical gap. Không có decontamination → mọi benchmark result đều nghi vấn. Chạy 1 lần trên toàn dataset, cost thấp (chỉ string matching). Đặc biệt quan trọng cho synthetic data: khi dùng GPT-4/R1 generate training data, chúng có thể reproduce benchmark problems từ training data của chính chúng.

**Sở cứ:** OLMo-3 [arXiv:2512.13961]: decontaminate toàn bộ, chứng minh random rewards fail. Llama 3 [arXiv:2407.21783]: 8-gram overlap filter. ConTAM [Dekoninck et al., 2024, arXiv:2411.03923]: framework đánh giá contamination.

---

## M16. Compression Quality (GZIP Filter) 🆕

**Bản chất:** Reasoning traces dài (1000+ tokens) có thể bị repetitive — lặp cùng pattern suy luận, cùng cụm từ. GZIP compression ratio phát hiện được: text repetitive nén rất tốt (ratio thấp), text random/noise nén kém (ratio cao), text tốt ở giữa. OLMo-3 dùng phương pháp này cho long-context data và thấy hiệu quả hơn perplexity-based methods.

**Công thức:**
```
CompressionRatio = len(gzip.compress(text.encode('utf-8'))) / len(text.encode('utf-8'))
```
- Ratio thấp (< 0.15): text cực kỳ repetitive (lặp đi lặp lại)
- Ratio cao (> 0.85): text gần random (noise, gibberish)
- Sweet spot (0.15-0.85): text có structure nhưng không lặp

**Cách đo:**
```python
import gzip

def compression_ratio(text: str) -> float:
    raw = text.encode('utf-8')
    compressed = gzip.compress(raw)
    return len(compressed) / len(raw)

# Ví dụ:
# "hello " * 1000  → ratio ≈ 0.01 (cực kỳ repetitive)
# random bytes     → ratio ≈ 1.0  (không nén được)
# Wikipedia article → ratio ≈ 0.35 (bình thường)
# Good reasoning   → ratio ≈ 0.25-0.45
```

**Pipeline:**
```
Document → Filter: chỉ áp dụng cho docs ≥ 2000 tokens → Compute GZIP ratio → Loại < 0.15 (repetitive) và > 0.85 (noise) → Output
```

**KPI:**
- Giữ: 0.15 < ratio < 0.85
- Chỉ áp dụng cho documents ≥ 2000 tokens (short docs GZIP unreliable)
- ~40% long docs bị loại (20% mỗi đuôi) — bình thường

**Edge cases:**
- Code: naturally repetitive (boilerplate, imports) → ratio thấp hơn prose → adjust threshold xuống 0.10 cho code
- Math với nhiều formulas: LaTeX notation repetitive → ratio thấp hơn → adjust
- Multilingual: compression ratio khác nhau per language (CJK nén kém hơn Latin) → calibrate per language

**Insight thực chiến:** GZIP filter là "poor man's quality check" — cực kỳ nhanh (microseconds per doc), không cần model, không cần GPU. Dùng như pre-filter trước khi chạy expensive classifiers (M09). OLMo-3 thấy GZIP filter hiệu quả hơn perplexity-based methods cho long documents vì PPL tính trên sliding window, miss được repetition ở scale lớn.

**Sở cứ:** OLMo-3 [arXiv:2512.13961]: GZIP heuristic cho long-context data. ZIP data selection [2024, arXiv:2407.06645]: compression ratio predicts data quality.

---

# Nhóm D-Logic — Đo cấu trúc lập luận (Data Logic / Reasoning Structure)

> Nhóm chỉ tiêu riêng đo chất lượng cấu trúc suy luận trong data. M01-M16 đo "data có sạch, đúng, đủ không". D-Logic đo "data có dạy model suy luận tốt không".
>
> **Gap mà nhóm này lấp:** Một reasoning trace có thể fluent (M09 pass), đáp án đúng (M10 pass), không repetitive (M16 pass), nhưng logic chain rời rạc, nhảy bước, hoặc chứa bước thừa → model học được "đáp án" nhưng không học được "cách suy luận".

---

## D17. Step Completeness — Tính đầy đủ bước suy luận

**Bản chất:** Reasoning trace tốt phải có chuỗi bước liên tục từ problem → conclusion, không nhảy bước. "Nhảy bước" = kết luận xuất hiện mà không có tiền đề dẫn tới. Orca (Microsoft) chứng minh: traces có đầy đủ intermediate steps giúp model nhỏ đạt performance gần model lớn. s1 (Muennighoff et al., 2025) cho thấy chỉ 1000 samples có reasoning budget đầy đủ đã đủ unlock reasoning.

**Công thức:**
```
# Option 1: LLM-Judge
StepScore = LLM_Judge(trace, rubric) → [1-5]

# Option 2: Rule-based marker density
MarkerDensity = count(reasoning_markers) / count(sentences)
```

**Cách đo:**
```python
import re

REASONING_MARKERS = [
    r'\b(therefore|thus|hence|so|consequently)\b',
    r'\b(because|since|as|given that)\b',
    r'\b(step \d+|first|second|then|next|finally)\b',
    r'\b(let\'s|we can|we need to|we have)\b',
    r'\b(it follows|this means|this implies)\b',
    # Vietnamese
    r'\b(vậy|do đó|suy ra|vì|bước \d+|ta có|từ đó)\b',
]

def marker_density(text: str) -> float:
    sentences = re.split(r'[.!?\n]+', text)
    sentences = [s.strip() for s in sentences if len(s.strip()) > 10]
    if not sentences:
        return 0.0
    marked = sum(
        1 for s in sentences
        if any(re.search(p, s, re.I) for p in REASONING_MARKERS)
    )
    return marked / len(sentences)

# LLM-Judge prompt (dùng cho GPT-4 / R1):
STEP_COMPLETENESS_RUBRIC = """
Rate the reasoning trace 1-5:
1 = Conclusion appears with no supporting steps
2 = Major steps missing, large logical jumps
3 = Most steps present, 1-2 minor gaps
4 = All steps present, clear chain
5 = Complete chain with explicit justification at every step
"""
```

**Pipeline:**
```
Reasoning trace → Split into steps → Count markers → Compute MarkerDensity → If borderline (0.2-0.4): run LLM-Judge → Score → Filter < 2 → Output
```

**KPI:**
- LLM-Judge score ≥ 3.5/5
- MarkerDensity ≥ 0.3 (ít nhất 30% câu có reasoning connector)
- Loại traces có score < 2 (nhảy bước nghiêm trọng)
- Áp dụng cho reasoning traces, math solutions, code explanations
- Bypass cho raw web text, QA ngắn (< 500 tokens)

**Edge cases:**
- Math proofs: có thể dùng ký hiệu thay vì từ ngữ ("⟹", "∴") → thêm vào marker list
- Code reasoning: "// step 1", "# first we..." → detect trong comments
- Implicit reasoning: text viết tốt có thể có logic chặt mà không dùng explicit markers → LLM-Judge bắt được, rule-based miss → dùng LLM-Judge cho borderline cases
- Backtracking: "Wait, that's wrong. Let me reconsider..." → đây là reasoning tốt, không phải nhảy bước → LLM-Judge cần handle

**Insight thực chiến:** Rule-based marker density là cheap pre-filter (microseconds per doc). LLM-Judge chính xác hơn nhưng đắt (~$0.01/trace với GPT-4). Strategy: dùng marker density loại bottom 20% (score < 0.15), dùng LLM-Judge cho top 30% borderline. Orca chứng minh: model 13B trained trên detailed traces đạt performance ngang GPT-3.5 — chất lượng reasoning trace quan trọng hơn số lượng.

**Sở cứ:** Orca [Mukherjee et al., 2023, arXiv:2306.02707]: detailed reasoning traces giúp model nhỏ. s1 [Muennighoff et al., 2025, arXiv:2501.19393]: 1000 samples đủ nếu reasoning budget đầy đủ. Qwen-2.5 [Yang et al., 2024]: step-by-step verification.

---

## D18. Logical Coherence — Tính nhất quán logic

**Bản chất:** Reasoning trace không được tự mâu thuẫn: bước sau không được phủ định bước trước (trừ khi có explicit backtracking). Contradiction trong trace → model học pattern "nói A rồi nói không-A" → hallucination. Lightman et al. (2023) chứng minh: process reward models phát hiện step-level errors hiệu quả hơn outcome-only verification.

**Công thức:**
```
# NLI-based
ContradictionRate = count(pairs with NLI_label="contradiction") / count(all_adjacent_pairs)

# LLM-Judge
CoherenceScore = LLM_Judge(trace, coherence_rubric) → [1-5]
```

**Cách đo:**
```python
from transformers import pipeline

# NLI-based contradiction detection
nli = pipeline("text-classification", model="cross-encoder/nli-deberta-v3-base")

def split_steps(trace: str) -> list:
    """Split reasoning trace into logical steps."""
    # Split by numbered steps, newlines, or reasoning markers
    steps = re.split(r'\n(?=\d+[.)]|\bStep\b|\bBước\b|Therefore|Vậy)', trace)
    return [s.strip() for s in steps if len(s.strip()) > 20]

def contradiction_rate(trace: str) -> float:
    steps = split_steps(trace)
    if len(steps) < 2:
        return 0.0
    contradictions = 0
    total_pairs = 0
    for i in range(len(steps) - 1):
        result = nli(f"{steps[i]} [SEP] {steps[i+1]}")
        if result[0]["label"] == "CONTRADICTION" and result[0]["score"] > 0.8:
            contradictions += 1
        total_pairs += 1
    return contradictions / total_pairs

# LLM-Judge prompt:
COHERENCE_RUBRIC = """
Rate logical coherence 1-5:
1 = Multiple contradictions, steps negate each other
2 = One clear contradiction, logic breaks down
3 = Minor inconsistency but overall direction correct
4 = Consistent logic, no contradictions
5 = Perfect logical flow, each step builds on previous
Note: Explicit backtracking ("Wait, let me reconsider...") is NOT a contradiction.
"""
```

**Pipeline:**
```
Reasoning trace → Split into steps → Run NLI on adjacent pairs → Flag contradictions → If ContradictionRate > 5%: run LLM-Judge for confirmation → Score → Filter → Output
```

**KPI:**
- ContradictionRate < 5% (cho phép backtracking có đánh dấu)
- LLM-Judge coherence score ≥ 4/5
- Loại traces có contradiction > 15%
- Vùng 5-15%: LLM-Judge review, giữ nếu contradictions là backtracking hợp lệ

**Edge cases:**
- Backtracking: "I initially thought X, but actually Y" → NLI sẽ flag contradiction → cần LLM-Judge phân biệt backtracking vs real contradiction
- Math sign errors: "x > 0" ở bước 3, "x < 0" ở bước 7 → real contradiction → loại
- Code debugging traces: "This approach fails because..." → negation of previous approach → hợp lệ nếu explicit
- Conditional reasoning: "If A then B. If not A then C." → không phải contradiction

**Insight thực chiến:** NLI model (DeBERTa-v3) chạy nhanh (~10ms per pair) nhưng false positive cao trên backtracking. Strategy: NLI làm pre-filter, LLM-Judge confirm. Lightman et al. chứng minh: process-level verification (check từng bước) hiệu quả hơn outcome-level (chỉ check đáp án cuối) — đây chính là lý do cần D18 bổ sung cho M10.

**Sở cứ:** Lightman et al. [2023, arXiv:2305.20050]: process reward models, step-level verification. Ling et al. [2024, arXiv:2406.06592]: self-contradiction patterns in LLM reasoning. Wang et al. [2023, arXiv:2305.11738]: self-consistency improves reasoning.

---

## D19. Reasoning Depth — Độ sâu suy luận

**Bản chất:** Không phải mọi reasoning trace đều có giá trị ngang nhau. Trace "shallow" (1-2 bước, chỉ lookup/recall) ít giá trị hơn trace "deep" (3+ bước, có decomposition, sub-problem solving, synthesis). Mid-training cần ưu tiên deep reasoning để model học problem decomposition. DeepSeek-R1 và MiMo đều ưu tiên long-chain reasoning data và thấy cải thiện đáng kể trên math/code benchmarks.

**Công thức:**
```
# Option 1: Step count
StepCount = count(reasoning_steps)

# Option 2: LLM-Judge depth
DepthScore = LLM_Judge(trace, depth_rubric) → [1-5]

# Option 3: Nesting depth (cho structured reasoning)
NestingDepth = max_depth(parse_tree(trace))
```

**Cách đo:**
```python
import re

def count_reasoning_steps(trace: str) -> int:
    """Count distinct reasoning steps in a trace."""
    # Numbered steps
    numbered = re.findall(r'(?:^|\n)\s*\d+[.)]\s', trace)
    if len(numbered) >= 2:
        return len(numbered)
    # Marker-based splitting
    markers = r'(?:Therefore|Thus|Hence|So|Next|Then|Finally|First|Second|'
    markers += r'Vậy|Do đó|Suy ra|Tiếp|Bước|Đầu tiên|Cuối cùng)'
    steps = re.split(f'(?={markers})', trace, flags=re.I)
    steps = [s.strip() for s in steps if len(s.strip()) > 30]
    return max(len(steps), 1)

def has_decomposition(trace: str) -> bool:
    """Check if trace decomposes problem into sub-problems."""
    decomp_markers = [
        r'break.*down', r'split.*into', r'sub-?problem',
        r'case \d+', r'part \d+', r'chia.*thành', r'trường hợp \d+',
    ]
    return any(re.search(p, trace, re.I) for p in decomp_markers)

# LLM-Judge depth rubric:
DEPTH_RUBRIC = """
Rate reasoning depth 1-5:
1 = Direct recall/lookup, no reasoning (e.g., "The answer is 42")
2 = Single-step inference (e.g., "Since A, therefore B")
3 = Multi-step reasoning, 3-5 logical steps
4 = Problem decomposition into sub-problems, each solved separately
5 = Deep synthesis: decomposition + sub-problem solving + meta-reasoning + verification
"""
```

**Pipeline:**
```
Reasoning trace → Count steps → If StepCount < 3: flag as shallow → If StepCount ≥ 3: check decomposition → LLM-Judge for borderline → Score → Tag depth tier → Output
```

**KPI:**
- Median StepCount ≥ 4 cho reasoning traces
- LLM-Judge depth ≥ 3/5 (multi-step trở lên) cho ≥ 60% traces
- Tỷ lệ traces depth = 1 (shallow recall): ≤ 15%
- Tỷ lệ traces có decomposition: ≥ 20%

**Edge cases:**
- Short but deep: "By Cauchy-Schwarz inequality, ... QED" — ít bước nhưng mỗi bước phức tạp → LLM-Judge catch, step count miss
- Long but shallow: lặp lại cùng pattern 10 lần với số khác nhau → step count cao nhưng depth thấp → kết hợp M16 GZIP
- Code: depth = number of logical decisions, không phải lines of code → cần domain-specific counting
- Math proof by induction: base case + inductive step = 2 steps nhưng depth cao → LLM-Judge handle

**Insight thực chiến:** Step count là proxy rẻ nhưng imperfect. DeepSeek-R1 cho thấy: traces dài hơn (nhiều steps hơn) correlate với performance tốt hơn trên hard problems, nhưng có diminishing returns sau ~20 steps. s1 paper: "thinking budget" — cho model nhiều tokens để suy luận → performance tăng. Implication: mid-training data cần có traces đủ dài để model học "suy nghĩ lâu hơn khi cần".

**Sở cứ:** DeepSeek-R1 [DeepSeek, 2025, arXiv:2501.12948]: long-chain reasoning improves math/code. MiMo [Xiaomi, 2025]: RL trên multi-step problems. s1 [Muennighoff et al., 2025, arXiv:2501.19393]: thinking budget scaling. Wei et al. [2022, arXiv:2201.11903]: chain-of-thought prompting.

---

## D20. Reasoning Type Diversity — Đa dạng kiểu suy luận

**Bản chất:** Model cần học nhiều kiểu suy luận khác nhau:
- **Deductive**: từ tiên đề → kết luận ("All A are B. X is A. Therefore X is B.")
- **Inductive**: từ ví dụ → quy luật ("1,3,5,7 → pattern: odd numbers")
- **Abductive**: từ quan sát → giải thích tốt nhất ("The grass is wet → it probably rained")
- **Analogical**: so sánh tương tự ("This is like... therefore...")
- **Causal**: nguyên nhân-kết quả ("X caused Y because...")
- **Counterfactual**: nếu...thì... ("If we had used method B instead...")

Dataset chỉ có 1 kiểu (ví dụ: chỉ deductive math proofs) → model yếu ở các kiểu khác. Huang et al. (2023) survey cho thấy LLMs yếu nhất ở abductive và counterfactual reasoning.

**Công thức:**
```
TypeEntropy = -Σ p(type) × log₂(p(type))
# Max entropy cho 6 types = log₂(6) ≈ 2.58
# Target: ≥ 1.5 (reasonable diversity)
```

**Cách đo:**
```python
import math
from collections import Counter

# Keyword heuristic classifier (fast, approximate)
TYPE_PATTERNS = {
    "deductive": [
        r'\b(therefore|thus|it follows|must be|necessarily)\b',
        r'\b(if .+ then|given that .+ we conclude)\b',
        r'\b(vậy|suy ra|tất yếu|nếu .+ thì)\b',
    ],
    "inductive": [
        r'\b(pattern|observe that|in general|for example .+ therefore)\b',
        r'\b(we notice|the trend|generalizing)\b',
        r'\b(quy luật|nhận thấy|tổng quát hóa)\b',
    ],
    "abductive": [
        r'\b(probably|likely|best explanation|suggests that)\b',
        r'\b(hypothesis|could be because|most plausible)\b',
        r'\b(có thể|giả thuyết|giải thích tốt nhất)\b',
    ],
    "analogical": [
        r'\b(similar to|analogous|just like|by analogy)\b',
        r'\b(comparable|reminds of|same way)\b',
        r'\b(tương tự|giống như|tương đồng)\b',
    ],
    "causal": [
        r'\b(caused by|leads to|results in|because of)\b',
        r'\b(effect of|consequence|due to)\b',
        r'\b(nguyên nhân|dẫn đến|hệ quả|do)\b',
    ],
    "counterfactual": [
        r'\b(if .+ had|would have|what if|alternatively)\b',
        r'\b(instead of|had we|suppose .+ were)\b',
        r'\b(nếu .+ đã|giả sử|thay vào đó)\b',
    ],
}

def classify_reasoning_type(trace: str) -> str:
    scores = {}
    for rtype, patterns in TYPE_PATTERNS.items():
        scores[rtype] = sum(
            len(re.findall(p, trace, re.I)) for p in patterns
        )
    if max(scores.values()) == 0:
        return "unknown"
    return max(scores, key=scores.get)

def type_entropy(traces: list) -> float:
    types = Counter(classify_reasoning_type(t) for t in traces)
    total = sum(types.values())
    probs = {t: c/total for t, c in types.items() if t != "unknown"}
    if not probs:
        return 0.0
    return -sum(p * math.log2(p) for p in probs.values())
```

**Pipeline:**
```
All reasoning traces → Classify type (keyword heuristic) → Count distribution → Compute TypeEntropy → If entropy < 1.5: identify missing types → Source targeted data for missing types → Recompute → Output
```

**KPI:**
- Ít nhất 4/6 reasoning types có mặt (> 1% mỗi type)
- Không type nào chiếm > 50% (tránh dominated)
- TypeEntropy ≥ 1.5
- Deductive + Inductive phải chiếm ≥ 40% (hai kiểu nền tảng)
- Đo ở mức dataset, không phải per-document

**Edge cases:**
- Một trace có thể chứa nhiều types (deductive + causal) → đếm primary type (highest score)
- Math data: dominated bởi deductive → cần bổ sung inductive (pattern recognition) và counterfactual (what if different approach)
- Code data: chủ yếu causal (debugging) và deductive (logic) → cần bổ sung analogical (design patterns)
- "Unknown" type > 20%: classifier cần improve hoặc data thực sự thiếu explicit reasoning

**Insight thực chiến:** Keyword heuristic là starting point — accuracy ~60-70%. Nếu cần chính xác hơn: train classifier trên ~5K human-annotated samples hoặc dùng LLM-Judge. Quan trọng hơn accuracy tuyệt đối là phát hiện imbalance: nếu 80% traces là deductive → cần action. Huang et al. survey cho thấy LLMs yếu nhất ở abductive và counterfactual → đây là 2 types cần ưu tiên bổ sung.

**Sở cứ:** Huang et al. [2023, arXiv:2212.10403]: survey reasoning in LLMs, phân loại reasoning types, LLMs yếu ở abductive/counterfactual. Xu et al. [2025, arXiv:2501.11223]: survey on LLM reasoning, diversity matters for generalization. Wei et al. [2022, arXiv:2201.11903]: chain-of-thought prompting enables multi-type reasoning.
