```mermaid
flowchart TB

%% =========================
%% Layer 1 - NGUỒN DỮ LIỆU
%% =========================
subgraph A["Layer 1: Nguồn dữ liệu"]
direction TB
A1[Thu thập web]
A2[Tài liệu số<br/>PDF DOCX PPTX HTML EPUB]
A3[Tài liệu quét ảnh<br/>giấy ảnh chụp camera]
A4[Kho mã nguồn notebook]
A5[FAQ Kho tri thức Diễn đàn Hỏi-Đáp]
A6[Dữ liệu hướng dẫn ưu tiên vết suy luận]
end

%% =========================
%% Layer 2 - THU THẬP / TRÍCH XUẤT
%% =========================
subgraph B["Layer 2: Thu thập / Trích xuất"]
direction TB
B1[Trích xuất web<br/>phân tích HTML loại bỏ nội dung thừa]
B2[Phân tích tài liệu<br/>bố cục siêu dữ liệu]
B3[OCR hoặc VLM-OCR<br/>khôi phục thứ tự đọc]
B4[Trích xuất mã nguồn<br/>phân loại ngôn ngữ]
B5[Chuẩn hóa lược đồ]
B6[Nạp dữ liệu tác vụ]
end

A1 --> B1
A2 --> B2
A3 --> B3
A4 --> B4
A5 --> B5
A6 --> B6

%% =========================
%% Layer 3 - RAW DATA LAKE
%% =========================
subgraph CBOX["Layer 3: Raw Data Lake"]
direction TB
C[Hồ dữ liệu thô]
end

B1 --> C
B2 --> C
B3 --> C
B4 --> C
B5 --> C
B6 --> C

%% =========================
%% Layer 4 - DATA PROCESSING & FILTERING
%% =========================
subgraph DBOX["Layer 4: Data Processing & Filtering"]
direction TB
D[Lớp chuẩn hóa<br/>làm sạch Unicode phân đoạn mã định danh]
E[Lọc và làm giàu<br/>nhận diện ngôn ngữ điểm chất lượng độ tin cậy OCR<br/>an toàn PII giấy phép]
F[Khử trùng lặp<br/>chính xác gần đúng liên nguồn]
D --> E --> F
end

C --> D

%% =========================
%% Layer 5 - CURATED LAKEHOUSE
%% =========================
subgraph GBOX["Layer 5: Curated Lakehouse"]
direction TB
G[Curated Lakehouse]
end

F --> G

%% =========================
%% Layer 6 - TRAINING POOLS
%% =========================
subgraph HBOX["Layer 6: Training Pools"]
direction TB
H1[Pool A<br/>General Pretraining]
H2[Pool B<br/>High-quality Midtraining]
H3[Pool C<br/>Long-context]
H4[Pool D<br/>SFT Instruction]
H5[Pool E<br/>Preference DPO]
H6[Pool F<br/>RL RLVR Tool Use]
H7[Pool G<br/>Eval Holdout Decontam Guard]
end

G --> H1
G --> H2
G --> H3
G --> H4
G --> H5
G --> H6
G --> H7

%% =========================
%% Layer 7 - DATA MIXES
%% =========================
H1 --> I1[Pretraining Mix]
H2 --> I2[Midtraining Mix]
H3 --> I3[Long-context Mix]
H4 --> I4[SFT Mix]
H5 --> I5[DPO Mix]
H6 --> I6[RL / RLVR Mix]

%% =========================
%% Layer 8 - MODEL PIPELINE
%% =========================
I1 --> J[Base Model]
I2 --> J
I3 --> K[Long-context Base]
K --> L[SFT]
L --> M[DPO]
M --> N[RL / RLVR]

%% =========================
%% Layer 9 - SYNTHETIC LOOP
%% =========================
J --> O[Synthetic Data Generation]
K --> O
O --> P[Verification / Filtering / Decontamination]
P --> H4
P --> H5
P --> H6

%% =========================
%% MÀU SẮC
%% =========================
classDef source fill:#dbeafe,stroke:#2563eb,color:#111,stroke-width:2px;
classDef ingest fill:#dcfce7,stroke:#16a34a,color:#111,stroke-width:2px;
classDef storage fill:#fef3c7,stroke:#d97706,color:#111,stroke-width:2px;
classDef process fill:#fde68a,stroke:#ca8a04,color:#111,stroke-width:2px;
classDef curated fill:#fde2e4,stroke:#e11d48,color:#111,stroke-width:2px;
classDef pool fill:#e9d5ff,stroke:#9333ea,color:#111,stroke-width:2px;
classDef mix fill:#fbcfe8,stroke:#db2777,color:#111,stroke-width:2px;
classDef model fill:#fecaca,stroke:#dc2626,color:#111,stroke-width:2px;
classDef synth fill:#cffafe,stroke:#0891b2,color:#111,stroke-width:2px;

class A1,A2,A3,A4,A5,A6 source;
class B1,B2,B3,B4,B5,B6 ingest;
class C storage;
class D,E,F process;
class G curated;
class H1,H2,H3,H4,H5,H6,H7 pool;
class I1,I2,I3,I4,I5,I6 mix;
class J,K,L,M,N model;
class O,P synth;

style A fill:#eff6ff,stroke:#2563eb,stroke-width:2px;
style B fill:#ecfdf5,stroke:#16a34a,stroke-width:2px;
style CBOX fill:#fffbeb,stroke:#d97706,stroke-width:2px;
style DBOX fill:#fef3c7,stroke:#ca8a04,stroke-width:2px;
style GBOX fill:#ffe4e6,stroke:#e11d48,stroke-width:2px;
style HBOX fill:#f3e8ff,stroke:#9333ea,stroke-width:2px;
```