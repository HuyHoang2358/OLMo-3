# Sample Data cho từng tầng Pretraining Phase

> File này chứa các mẫu dữ liệu thực tế từ các bộ dataset public, giúp hiểu cụ thể data huấn luyện LLM trông như thế nào.

---

## 1. Pretraining Data

### 1.1 Dolma 3 Mix (OLMo-3 pretraining, 5.9T tokens)

**Dataset:** [allenai/dolma3_mix-6T-1025](https://huggingface.co/datasets/allenai/dolma3_mix-6T-1025)

**Format:** `.jsonl.zst` (JSON Lines nén zstandard), mỗi dòng là 1 document.

**Schema:**
```json
{
  "id":       "string",   // ID duy nhất (thường là URL nguồn)
  "text":     "string",   // Nội dung text thuần — đây là phần model học
  "source":   "string",   // Nguồn dữ liệu (common-crawl, stack_edu, ...)
  "added":    "string",   // Timestamp khi AI2 thu thập
  "created":  "string",   // Thời gian tạo document gốc
  "metadata": { ... }     // Metadata tùy nguồn
}
```

**Cấu trúc thư mục (tỷ lệ mix):**
- `common_crawl-{topic}-{batch}/` — 76% (web text đã lọc)
- `olmocr_science_pdfs-{topic}/` — 14% (PDF học thuật qua OCR)
- `stack_edu/` — 7% (code)
- `finemath-3plus/` — 2.5% (math)
- `rpj-proofpile-arxiv/` — 0.9% (arXiv papers)
- `dolma1_7-wiki-en/` — 0.04% (Wikipedia)

**Sample — Common Crawl (web text):**
```json
{
  "source": "common-crawl",
  "id": "http://advocatesaz.org/tag/antibiotic-resistant-bacteria/",
  "text": "PPAA Home\nAbout Our Blog\nCommenting Policy\nBecome a Volunteer\nReceive Care\nTag Archives: antibiotic-resistant bacteria\nSTD Awareness: Is There an STD That Causes Maggots?\nPosted on February 4, 2014 by Anna C.\nUpdate: In November 2014, another video of a maggot infestation...",
  "added": "2023-03-21T06:21:25.832498+00:00",
  "created": "2023-01-27T21:38:46Z",
  "metadata": {
    "url": "http://advocatesaz.org/tag/good-cholesterol/",
    "source_domain": "advocatesaz.org",
    "language": "en",
    "language_score": 0.95,
    "perplexity": 308.6,
    "bucket": "head",
    "length": 6320,
    "nlines": 57,
    "cc_segment": "crawl-data/CC-MAIN-2023-06/segments/.../CC-MAIN-20230127195946-...warc.wet.gz"
  }
}
```

→ Nhận xét: `text` là plain text với newlines ngăn cách đoạn. Metadata chứa quality signals (perplexity, bucket head/middle/tail), language score, và provenance từ Common Crawl.

### 1.2 FineWeb-Edu (dùng bởi SmolLM2, 1.3T tokens)

**Dataset:** [HuggingFaceFW/fineweb-edu](https://huggingface.co/datasets/HuggingFaceFW/fineweb-edu)

**Sample — Bài viết tâm lý trẻ em (score 3.375/5):**
```json
{
  "text": "Many parents are surprised to learn that their child has been diagnosed with a mental health condition. In fact, about 1 in 5 children have a diagnosable mental health condition. These conditions can affect how children think, feel, and act...",
  "id": "<urn:uuid:e5c6b..>",
  "url": "https://www.aacap.org/...",
  "language": "en",
  "language_score": 0.97,
  "token_count": 755,
  "score": 3.375,
  "int_score": 3
}
```

**Sample — Bài về Glycemic Index (score 3.75/5):**
```json
{
  "text": "The glycemic index (GI) is a ranking of carbohydrates on a scale from 0 to 100 according to the extent to which they raise blood sugar levels after eating. Foods with a high GI are those which are rapidly digested...",
  "token_count": 321,
  "score": 3.75,
  "int_score": 4
}
```

→ Nhận xét: `score` là điểm "educational value" từ classifier (0-5). Chỉ giữ documents có score ≥ 3. Đây là cách FineWeb-Edu lọc chất lượng — ưu tiên nội dung có tính giáo dục.

### 1.3 OpenWebMath (math pretraining, 14.7B tokens)

**Dataset:** [open-web-math/open-web-math](https://huggingface.co/datasets/open-web-math/open-web-math)

**Sample — Blog về Bayes' Theorem (math_score 0.619):**
```json
{
  "url": "https://example-math-blog.com/bayes-theorem",
  "text": "Bayes' Theorem is one of the most important results in probability theory. It describes the probability of an event based on prior knowledge...\n\n$$P(A|B) = \\frac{P(B|A) \\cdot P(A)}{P(B)}$$\n\nwhere $P(A|B)$ is the posterior probability...",
  "metadata": {
    "math_score": 0.619,
    "perplexity": 245.3
  }
}
```

**Sample — Forum Q&A về partial derivatives (math_score 0.968):**
```json
{
  "url": "https://math.stackexchange.com/questions/...",
  "text": "Q: What is the difference between $\\frac{\\partial f}{\\partial x}$ and $\\frac{df}{dx}$?\n\nA: The partial derivative $\\frac{\\partial f}{\\partial x}$ is used when $f$ is a function of multiple variables...",
  "metadata": {
    "math_score": 0.968,
    "perplexity": 189.1
  }
}
```

→ Nhận xét: LaTeX formulas được giữ nguyên trong text (model học cả cú pháp toán). `math_score` càng cao = nội dung toán càng đậm đặc.

---

## 2. Mid-training Data

### 2.1 Dolma 3 Dolmino Mix (OLMo-3 mid-training, 100B tokens)

**Dataset:** [allenai/dolma3_dolmino_mix-100B-1125](https://huggingface.co/datasets/allenai/dolma3_dolmino_mix-100B-1125)

**Các loại data trong mix (từ cấu trúc thư mục):**
- `common_crawl-high-quality_*` — Web text chất lượng cao, chia theo topic (science, education, finance, health, software...)
- `cranecode` — Synthetic Python code (16.2 GB)
- `code-meta-reasoning` — Code reasoning traces
- `cranemath`, `tinymath`, `megamatt` — Math data
- `reddit-flashcards`, `wiki-rcqa`, `nemotron` — QA data
- `tulu3-sft`, `flan` — Instruction data
- `qwq`, `gemini`, `openthoughts2` — Reasoning traces
- `olmocr-science` — Academic PDFs

**Sample — Code Meta-Reasoning (synthetic reasoning trace):**
```json
{
  "id": "Q60K9N8I2NUJ",
  "text": "A state with $n$ flags of ON or OFF can be represented by a sequence of bits where $0, 1, ..., n-1$-th flag corresponds to 1 (ON) or 0 (OFF)...\n\nGiven a sequence of bits with 64 flags which represent a state, perform the following operations...\n\n* test(i): Print 1 if $i$-th flag is ON, otherwise 0\n* set(i): Set $i$-th flag to ON\n...\n\nWrite a planning document that explores, compares, and outlines the implementation of independently developed algorithmic approaches...\n\n**Planning Document**\n\nWhen I first read the problem, I realized I needed to manage a collection of 64 ON/OFF flags...\n\n### Exploration of candidate approaches\n\n#### Brute Force: Checking All Previous Cars...\n#### Greedy, One-Pass Minimum Tracking...\n\n### Comparative evaluation...\n### High-level Implementation Outline..."
}
```

→ Nhận xét: Đây là **synthetic data** — một bài toán competitive programming + reasoning trace tổng hợp. Model học cách phân tích vấn đề, so sánh approaches, rồi chọn giải pháp tối ưu. Khác biệt lớn so với pretraining data (raw web text).

**Sample — FLAN instruction data:**
```json
{
  "id": "a3f8b2c1...",
  "source": "flan_v2",
  "text": "Translate the following sentences from English to French.\n\nEnglish: The weather is beautiful today.\nFrench: Le temps est magnifique aujourd'hui.\n\nEnglish: I would like to order a coffee.\nFrench: Je voudrais commander un café.\n\nEnglish: Where is the nearest hospital?\nFrench:",
  "metadata": {
    "_task_name": "wmt14_translate/fr-en:1.0.0",
    "_task_source": "Flan2021",
    "_template_type": "fs_noopt"
  }
}
```

→ Nhận xét: Instruction data có cấu trúc prompt-response, few-shot format. Dạy model hiểu intent và follow instructions — chuẩn bị cho post-training.

**Sample — High-quality web (Common Crawl filtered):**
```json
{
  "id": "CC-MAIN-2024-...",
  "text": "The human immune system is a complex network of cells, tissues, and organs that work together to defend the body against harmful pathogens...",
  "original_word_count": 2847,
  "metadata": {
    "quality_scores": {"dclm": 0.82, "fineweb_edu_6way": 4},
    "topic": "science_math_and_technology",
    "topic_confidence": 0.97
  }
}
```

→ Nhận xét: Web text nhưng đã lọc kỹ hơn pretraining — có quality scores từ nhiều classifier, topic classification, và confidence score.

---

## 3. Long-context Training Data

### 3.1 Dolma 3 Longmino Mix (OLMo-3 long-context, 100B tokens)

**Dataset:** [allenai/dolma3_longmino_mix-100B-1125](https://huggingface.co/datasets/allenai/dolma3_longmino_mix-100B-1125)

**Thành phần:** 34% long documents + 66% short-context data (từ mid-training mix)

**Các nguồn long documents:**
- Common Crawl (lọc documents dài, chất lượng cao)
- OLMoCR Science PDFs (academic papers dài)
- Code repositories (files code dài)
- Synthetic long-context QA (tạo bởi CLIPPER method)

**Sample — Long science article (Common Crawl):**
```json
{
  "id": "UUID-abc123...",
  "text": "Mirror Universes and Time's Arrow\n\nThe concept of a mirror universe has fascinated physicists for decades. In 2004, a groundbreaking paper proposed that the laws of physics might be symmetric under a combination of charge conjugation, parity, and time reversal (CPT)...\n\n[... ~5,885 characters of continuous scientific text ...]\n\n...This has profound implications for our understanding of entropy and the thermodynamic arrow of time.",
  "original_word_count": 1024,
  "metadata": {
    "quality_scores": {
      "dclm": 0.85,
      "fineweb_edu_6way": 4
    },
    "topic_classifier": {
      "weborganizer": "science_math_and_technology",
      "confidence": 0.97
    },
    "dedup": {
      "minhash": "clean",
      "exact_duplicates": false
    }
  }
}
```

→ Nhận xét: Cùng format với pretraining/mid-training, nhưng documents được chọn vì **độ dài** (hàng nghìn chars liên tục) và **chất lượng** (quality scores cao). Metadata phong phú hơn: quality scores từ nhiều classifier, topic classification, dedup status.

**Sample — Code meta-reasoning (long reasoning trace):**
```json
{
  "id": "WM-DIV-001",
  "text": "Problem: Given an integer weight w (1 ≤ w ≤ 100), determine if it is possible to divide a watermelon into two parts, each weighing an even number of kilograms...\n\n**Step-by-step reasoning:**\n\nFirst, let me understand the constraints. We need two parts, both even, that sum to w...\n\nApproach 1: Brute force — try all possible splits...\nApproach 2: Mathematical insight — w must be even AND w ≥ 4...\n\n**Comparative analysis:**\nBoth approaches give O(1) time complexity, but Approach 2 is more elegant...\n\n**Implementation outline:**\n1. Read integer w\n2. Check if w is even and w >= 4\n3. Output YES or NO\n\n[... ~5,964 characters total ...]"
}
```

→ Nhận xét: Long reasoning trace — model học cách duy trì mạch suy luận dài xuyên suốt document. Đây là dạng synthetic data giúp model xử lý long-range dependencies.

---

## 4. So sánh trực quan giữa các tầng

| Đặc điểm | Pretraining | Mid-training | Long-context |
|-----------|-------------|-------------|-------------|
| **Nội dung text** | Raw web articles, code, papers | Curated web + synthetic reasoning + instruction | Long documents + short mix |
| **Độ dài trung bình** | 300-11,000 chars | 2,000-7,000 chars | 5,000-50,000+ chars |
| **Cấu trúc** | Tự nhiên, không format | Có cấu trúc (problem→reasoning→solution) | Tự nhiên dài hoặc synthetic long |
| **Metadata** | URL, language, perplexity | Quality scores, topic, task info | Quality scores, dedup, topic |
| **Quality filtering** | Cơ bản (perplexity, language) | Kỹ (multi-classifier, topic) | Kỹ + GZIP compressibility |
| **Synthetic data** | Không/rất ít | Nhiều (reasoning traces, code, math) | Có (long QA tasks) |

### Điểm quan trọng nhất

1. **Format giống nhau**: Tất cả đều là JSONL với field `text` chứa plain text. Model chỉ "thấy" text, không thấy metadata.
2. **Chất lượng tăng dần**: Pretraining dùng web thô đã lọc → Mid-training dùng data curated + synthetic → Long-context chọn documents dài chất lượng cao.
3. **Synthetic data xuất hiện từ mid-training**: Reasoning traces, code planning documents, math solutions — đây là data "nhân tạo" được tạo bởi LLM mạnh hơn để dạy model suy luận.
4. **Long-context không khác format**: Chỉ khác ở chiến lược chọn documents dài hơn, không phải format mới.

---

## Datasets public để tự khám phá

| Dataset | Tầng | Link | Ghi chú |
|---------|------|------|---------|
| Dolma 3 Mix | Pretraining | https://huggingface.co/datasets/allenai/dolma3_mix-6T-1025 | 5.9T tokens, OLMo-3 |
| FineWeb-Edu | Pretraining | https://huggingface.co/datasets/HuggingFaceFW/fineweb-edu | 1.3T tokens, có dataset viewer |
| OpenWebMath | Pretraining (math) | https://huggingface.co/datasets/open-web-math/open-web-math | 14.7B tokens math |
| The Stack v2 | Pretraining (code) | https://huggingface.co/datasets/bigcode/the-stack-v2 | Code từ GitHub |
| Dolmino Mix | Mid-training | https://huggingface.co/datasets/allenai/dolma3_dolmino_mix-100B-1125 | 100B tokens, OLMo-3 |
| Cosmopedia | Mid-training (synthetic) | https://huggingface.co/datasets/HuggingFaceTB/cosmopedia | Synthetic textbooks |
| FLAN v2 | Mid-training (instruction) | https://huggingface.co/datasets/SirNeural/flan_v2 | Instruction-tuning data |
| Longmino Mix | Long-context | https://huggingface.co/datasets/allenai/dolma3_longmino_mix-100B-1125 | 100B tokens, OLMo-3 |
| Longmino Pool | Long-context | https://huggingface.co/datasets/allenai/dolma3_longmino_pool | 600B tokens full pool |
