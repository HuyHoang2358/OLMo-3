# Lộ trình học LLM để hiểu OLMo-3

## 🧠 Tổng quan Model Flow

```mermaid
flowchart LR
    subgraph Pretraining["🔵 Pretraining"]
        A["DATA<br>(Dolma 3)"] --> B["Pretraining"]
        B --> C["Mid-training<br>(code/math)"]
        C --> D["Long-context<br>training"]
    end
    
    D --> E["Base Model<br>(7B, 32B)"]
    
    subgraph PostTraining["🟢 Post-training"]
        E --> F["Instruct<br>(chat)"]
        E --> G["Think<br>(reasoning)"]
        E --> H["RL-Zero<br>(RL research)"]
    end
    
    style A fill:#e1f5fe
    style B fill:#b3e5fc
    style C fill:#81d4fa
    style D fill:#4fc3f7
    style E fill:#fff9c4
    style F fill:#c8e6c9
    style G fill:#a5d6a7
    style H fill:#81c784
```

Pipeline chuẩn: SFT → DPO → RLVR

---

### 📖 Giải thích khái niệm 
#### 🔵 Pretraining Phase

| Khái niệm | Giải thích ngắn gọn |
|-----------|---------------------|
| **Pretraining** | Model học đoán từ tiếp theo từ hàng tỷ văn bản. Giống trẻ em đọc sách để học ngôn ngữ. |
| **Mid-training** | Tiếp tục train với data chất lượng cao hơn (code, math) để model giỏi hơn ở các lĩnh vực cụ thể. |
| **Long-context** | Train model đọc văn bản dài (65K+ tokens). Giống học đọc cả cuốn sách thay vì chỉ 1 trang. |
| **Base Model** | Model "thô" sau pretraining. Biết nhiều nhưng chưa biết cách trả lời người dùng. |

#### 🟢 Post-training Phase

| Khái niệm | Giải thích ngắn gọn |
|-----------|---------------------|
| **SFT** (Supervised Fine-Tuning) | Dạy model cách trả lời bằng ví dụ mẫu (prompt → response). Giống học qua bài tập có đáp án. |
| **DPO** (Direct Preference Optimization) | Dạy model chọn câu trả lời tốt hơn giữa 2 options. Giống học từ feedback "cái này hay hơn cái kia". |
| **RLHF** (RL from Human Feedback) | Dùng RL để tối ưu theo đánh giá của người. Phức tạp hơn DPO nhưng cùng mục tiêu. |
| **RLVR** (RL with Verifiable Rewards) | RL với reward có thể kiểm chứng (math đúng/sai, code chạy được/không). |

#### 🤖 Model Variants

| Variant | Mục đích | Khi nào dùng |
|---------|----------|--------------|
| **Instruct** | Chat, tool use, multi-turn | Chatbot, assistant, API |
| **Think** | Reasoning, suy luận phức tạp | Math, logic, coding khó |
| **RL-Zero** | Nghiên cứu RL | Thí nghiệm, ablation study |

#### 💡 Công thức nhớ nhanh

```
Base Model = "Biết nhiều, chưa biết cách nói"
+ SFT      = "Học cách trả lời"
+ DPO/RLHF = "Học trả lời HAY hơn"
+ RLVR     = "Học suy luận ĐÚNG hơn"
```

---

## Giai đoạn 1: Nền tảng LLM (1-2 tuần)

**Mục tiêu:** Hiểu `dataset → tokenizer → transformer → pretraining loss`

```mermaid
flowchart LR
    A["Dataset"] --> B["Tokenizer"]
    B --> C["Transformer"]
    C --> D["Pretraining<br>Loss"]
    
    style A fill:#ffcdd2
    style B fill:#f8bbd9
    style C fill:#e1bee7
    style D fill:#d1c4e9
```

### Kiến thức cần học
- [ ] Transformer architecture
- [ ] Tokenization
- [ ] Language modeling objective
- [ ] Scaling laws

### Tài liệu

| Paper | Link |
|-------|------|
| Attention Is All You Need (Vaswani et al., 2017) | https://arxiv.org/abs/1706.03762 |
| Scaling Laws for Neural Language Models (Kaplan et al., 2020) | https://arxiv.org/abs/2001.08361 |
| Language Models are Few-Shot Learners (Brown et al., 2020) | https://arxiv.org/abs/2005.14165 |
| Training Methods for LLMs (Karydas et al., 2026) | https://www.mdpi.com/2227-7080/14/2/133 |

---

## Giai đoạn 2: Pipeline huấn luyện LLM (2 tuần)

**Mục tiêu:** Hiểu SFT, RLHF, DPO, RLVR, Alignment

```mermaid
flowchart TB
    A["Pretraining"] --> B["SFT<br>(Supervised Finetuning)"]
    B --> C["Preference Optimization<br>(DPO / RLHF)"]
    C --> D["Reasoning /<br>Specialized Models"]
    
    style A fill:#bbdefb
    style B fill:#c5cae9
    style C fill:#d1c4e9
    style D fill:#e1bee7
```

### Tài liệu

| Paper | Link |
|-------|------|
| Post-Training of LLMs: A Comprehensive Survey (Chia et al., 2025) | https://papers.ssrn.com/sol3/papers.cfm?abstract_id=5979157 |
| A Survey on Post-Training of LLMs (Tie et al., 2025) | https://arxiv.org/abs/2503.06072 |
| The Role of RL in LLMs: A Survey (Liu, 2025) | https://www.techrxiv.org/doi/full/10.36227/techrxiv.176300471.10070244 |

---

## Giai đoạn 3: Reasoning Models (2 tuần)

**Mục tiêu:** Hiểu flow từ Base model đến Thinking model

```mermaid
flowchart TB
    A["Base Model"] --> B["Reasoning SFT"]
    B --> C["Reasoning DPO"]
    C --> D["RL Reasoning"]
    D --> E["Thinking Model"]
    
    style A fill:#fff9c4
    style B fill:#ffe082
    style C fill:#ffca28
    style D fill:#ffa726
    style E fill:#ff7043
```

### Hướng nghiên cứu
- [ ] Chain of Thought
- [ ] Self-consistency
- [ ] RL for reasoning

### Tài liệu

| Paper | Link |
|-------|------|
| Survey on LLMs for Mathematical Reasoning (Wang et al., 2026) | https://dl.acm.org/doi/10.1145/3786333 |
| Review of RL for LLMs (Li et al., 2025) | http://www.liziniu.org/docs/RL4LLM_Survey.pdf |
| Large Reasoning Models: Techniques & Challenges (Li et al., 2025) | https://papers.ssrn.com/sol3/papers.cfm?abstract_id=5624089 |

---

## Giai đoạn 4: Hiểu OLMo-3 (1 tuần)

### Model Flow chi tiết

```mermaid
flowchart TB
    subgraph Data["📦 Data Layer"]
        D1["Dolma 3<br>(~9T tokens)"]
        D2["Dolma 3 Mix<br>(5.9T tokens)"]
        D3["Dolmino<br>(100B tokens)"]
        D4["Longmino<br>(~50B tokens)"]
        D5["Dolci<br>(post-training)"]
    end
    
    subgraph Training["🔧 Training Pipeline"]
        T1["Pretraining"]
        T2["Mid-training<br>(code/math)"]
        T3["Long-context<br>training"]
    end
    
    subgraph Models["🤖 Models"]
        M1["Base Model<br>(7B, 32B)"]
        M2["Instruct<br>(chat, tool use)"]
        M3["Think<br>(reasoning)"]
        M4["RL-Zero<br>(RL research)"]
    end
    
    D1 --> T1
    D2 --> T1
    D3 --> T2
    D4 --> T3
    T1 --> T2 --> T3 --> M1
    D5 --> M2
    D5 --> M3
    D5 --> M4
    M1 --> M2
    M1 --> M3
    M1 --> M4
    
    style D1 fill:#e3f2fd
    style D2 fill:#e3f2fd
    style D3 fill:#e3f2fd
    style D4 fill:#e3f2fd
    style D5 fill:#e3f2fd
    style T1 fill:#fff3e0
    style T2 fill:#ffe0b2
    style T3 fill:#ffcc80
    style M1 fill:#e8f5e9
    style M2 fill:#c8e6c9
    style M3 fill:#a5d6a7
    style M4 fill:#81c784
```

### Datasets
| Dataset | Mô tả |
|---------|-------|
| Dolma 3 | ~9.3T tokens (web, PDF, code, math) |
| Dolma 3 Mix | 5.9T tokens cho pretraining |
| Dolmino | 100B tokens cho mid-training |
| Longmino | ~50B tokens cho long-context |
| Dolci | Post-training data suite |

### Tooling
| Tool | Mục đích |
|------|----------|
| [OLMo-core](https://github.com/allenai/OLMo-core) | Distributed training |
| [Open-Instruct](https://github.com/allenai/open-instruct) | Post-training pipeline |
| [datamap-rs](https://github.com/allenai/datamap-rs) | Data cleaning |
| [duplodocus](https://github.com/allenai/duplodocus) | Deduplication |
| [OLMES](https://github.com/allenai/olmes) | Evaluation |

### Tài nguyên OLMo-3
| Loại | Link |
|------|------|
| Blog | https://allenai.org/blog/olmo3 |
| Tech Report | https://allenai.org/papers/olmo3 |
| Models | https://huggingface.co/collections/allenai/olmo-3 |
| Demo | https://playground.allenai.org |

---

## 📊 Lộ trình 30 ngày

```mermaid
gantt
    title Lộ trình học 30 ngày
    dateFormat  YYYY-MM-DD
    section Tuần 1
    Transformer & Pretraining    :a1, 2026-03-14, 7d
    section Tuần 2
    SFT, RLHF, DPO              :a2, after a1, 7d
    section Tuần 3
    Reasoning & CoT             :a3, after a2, 7d
    section Tuần 4
    OLMo-3, DeepSeek, Qwen      :a4, after a3, 7d
```

| Tuần | Nội dung |
|------|----------|
| 1 | Transformer, Pretraining |
| 2 | SFT, RLHF, DPO |
| 3 | Reasoning models, Chain-of-Thought |
| 4 | OLMo-3, DeepSeek R1, Qwen reasoning |

---

## 💡 Điểm đặc biệt của OLMo-3

> OLMo-3 = OpenAI pipeline nhưng **hoàn toàn open source**

- ✅ Open weights
- ✅ Open datasets
- ✅ Open training code
- ✅ Open checkpoints
- ✅ OlmoTrace - tracing output về training data
