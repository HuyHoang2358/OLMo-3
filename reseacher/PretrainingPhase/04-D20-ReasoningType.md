
## PHÂN TÍCH CHỈ TIÊU D20: REASONING TYPE DIVERSITY — BẢN MỞ RỘNG CHO TIẾNG VIỆT

### 1. Phân tích chỉ tiêu gốc D20
Theo các survey gần đây (Liu et al., 2025 — "Logical Reasoning in LLMs"; Ke et al., 2025 — "A Survey of Frontiers in LLM Reasoning") đưa ra các loại taxonomy: 
- Deductive (diễn dịch): từ luật → kết luận chắc chắn
- Inductive (quy nạp): từ ví dụ → quy luật
- Abductive (giả thuyết): tìm nguyên nhân tốt nhất
- Analogical (tương tự): suy luận theo sự tương đồng

Taxonomy về suy luận trong LLM bao gồm cả các dạng như: 
- suy luận theo lẽ thường (commonsense reasoning), 
- suy luận toán học (mathematical reasoning), 
- suy luận không gian (spatial reasoning), 
- suy luận thời gian (temporal reasoning),
- suy luận đạo đức/luân lý (moral/ethical reasoning).

### 2. Hệ thống phân loại mở rộng cho tiếng Việt — 12 CATEGORIES

12 kiểu suy luận, chia thành 3 nhóm lớn như bàng dưới đây:


#### NHÓM A: SUY LUẬN LOGIC HÌNH THỨC (Formal Logic Reasoning)

| # | Kiểu suy luận | Tên tiếng Việt | Mô tả | Ví dụ tiếng Việt | Keyword markers tiếng Việt |
|---|---|---|---|---|---|
| A1 | Deductive (Diễn dịch) | Suy luận diễn dịch | Từ tiên đề/quy tắc chung → kết luận cụ thể. Nếu tiền đề đúng và lập luận hợp lệ thì kết luận chắc chắn đúng. | "Mọi số chia hết cho 6 đều chia hết cho 3. Số 18 chia hết cho 6. Vậy 18 chia hết cho 3." | "vậy", "do đó", "suy ra", "kết luận", "nên", "tất cả...đều", "nếu...thì", "mọi" |
| A2 | Inductive (Quy nạp) | Suy luận quy nạp | Từ các trường hợp cụ thể → quy luật chung. Kết luận có tính xác suất, không chắc chắn tuyệt đối. | "Quan sát: 2, 4, 6, 8 đều là số chẵn chia hết cho 2. Vậy có thể mọi số chẵn đều chia hết cho 2." | "quan sát thấy", "từ các ví dụ", "có thể suy ra", "nhìn chung", "thường thì", "quy luật là" |
| A3 | Abductive (Suy diễn ngược) | Suy luận giải thích tốt nhất | Từ quan sát/kết quả → tìm nguyên nhân/giải thích hợp lý nhất. Kết luận là giả thuyết, không chắc chắn. | "Đường phố ướt. Giải thích hợp lý nhất là trời vừa mưa." | "có lẽ", "nhiều khả năng", "giải thích hợp lý nhất", "nguyên nhân có thể là", "suy đoán rằng" |
| A4 | Analogical (Loại suy) | Suy luận tương tự | So sánh hai đối tượng/tình huống có điểm tương đồng → suy ra tính chất chưa biết. | "Trái đất có nước và có sự sống. Sao Hỏa có dấu hiệu nước. Vậy Sao Hỏa có thể có sự sống." | "tương tự như", "giống như", "cũng giống", "so sánh với", "nếu...thì...cũng" |

---

#### NHÓM B: SUY LUẬN NHÂN QUẢ VÀ GIẢ ĐỊNH (Causal & Hypothetical Reasoning)

| # | Kiểu suy luận | Tên tiếng Việt | Mô tả | Ví dụ tiếng Việt | Keyword markers tiếng Việt |
|---|---|---|---|---|---|
| B1 | Causal (Nhân quả) | Suy luận nhân quả | Xác định mối quan hệ nguyên nhân-kết quả giữa các sự kiện. | "Việc phá rừng đầu nguồn dẫn đến lũ quét ở vùng hạ lưu vì mất lớp phủ thực vật giữ nước." | "dẫn đến", "gây ra", "bởi vì", "nguyên nhân là", "hệ quả", "do", "vì thế", "kết quả là" |
| B2 | Counterfactual (Phản thực) | Suy luận phản thực | Suy luận về điều gì sẽ xảy ra nếu một điều kiện trong quá khứ khác đi. | "Nếu Việt Nam không thực hiện Đổi Mới năm 1986, nền kinh tế có thể vẫn trong tình trạng bao cấp kéo dài." | "nếu...thì đã", "giả sử...thì", "nếu không...thì", "lẽ ra", "đáng lẽ" |
| B3 | Conditional (Điều kiện) | Suy luận điều kiện | Suy luận dựa trên các mệnh đề điều kiện if-then, bao gồm modus ponens, modus tollens, và các biến thể. | "Nếu nhiệt độ xuống dưới 0°C thì nước đóng băng. Nhiệt độ hiện tại là -5°C. Vậy nước sẽ đóng băng." | "nếu...thì", "khi...thì", "với điều kiện", "miễn là", "trừ khi" |


#### NHÓM C: SUY LUẬN THỰC TIỄN VÀ KIẾN THỨC (Practical & Knowledge Reasoning)

| # | Kiểu suy luận | Tên tiếng Việt | Mô tả | Ví dụ tiếng Việt | Keyword markers tiếng Việt |
|---|---|---|---|---|---|
| C1 | Commonsense (Tri thức thường thức) | Suy luận thường thức | Sử dụng kiến thức phổ thông, hiểu biết xã hội, văn hóa để suy luận. Đặc biệt quan trọng cho tiếng Việt vì nhiều tri thức gắn với văn hóa Việt. | "Anh ấy mang ô khi ra ngoài → Anh ấy nghĩ trời sắp mưa." / "Tết Nguyên Đán người Việt thường về quê → Giao thông sẽ đông đúc trước Tết." | "ai cũng biết", "thông thường", "theo lẽ thường", "hiển nhiên", "đương nhiên" |
| C2 | Mathematical (Toán học) | Suy luận toán học | Suy luận qua các bước tính toán, chứng minh, biến đổi đại số, hình học, xác suất. | "Tam giác ABC có AB=3, BC=4, góc B=90°. Theo định lý Pythagore: AC = √(9+16) = 5." | "tính được", "theo công thức", "chứng minh", "biến đổi", "thay vào", "ta có" |
| C3 | Temporal (Thời gian) | Suy luận thời gian | Suy luận về trình tự, thời điểm, khoảng thời gian, quan hệ trước-sau giữa các sự kiện. | "Chiến thắng Điện Biên Phủ (1954) diễn ra trước Hiệp định Genève. Vậy Hiệp định Genève là hệ quả trực tiếp." | "trước  khi", "sau khi", "trong khi", "đồng thời", "kể từ", "cho đến khi" |
| C4 | Spatial (Không gian) | Suy luận không gian | Suy luận về vị trí, hướng, khoảng cách, quan hệ không gian giữa các đối tượng. | "Hà Nội nằm phía Bắc Huế. Huế nằm phía Bắc TP.HCM. Vậy Hà Nội nằm phía Bắc TP.HCM." | "phía trên", "bên trái", "cách...km", "nằm  giữa", "tiếp giáp", "phía Bắc/Nam" |
| C5 | Moral/Ethical (Đạo đức) | Suy luận đạo đức | Suy luận về đúng-sai, nên-không nên dựa trên nguyên tắc đạo đức, pháp luật, chuẩn mực xã hội. Đặc biệt quan trọng cho tiếng Việt vì ảnh hưởng Nho giáo và hệ giá trị Việt Nam. | "Bác sĩ có nghĩa vụ bảo mật thông tin bệnh nhân. Việc tiết lộ bệnh án cho báo chí là vi phạm y đức, trừ khi có sự đồng ý của bệnh nhân." | "nên", "không nên", "đúng đắn", "vi phạm", "có nghĩa vụ", "trách nhiệm", "công bằng" |



### 3. KHÔNG GIAN MẪU ĐẦY ĐỦ CHO TIẾNG VIỆT

Dưới đây là mẫu reasoning trace cho từng danh mục:


#### A1. Deductive — Suy luận diễn dịch

Câu hỏi: Theo Luật Giao thông đường bộ Việt Nam, người điều khiển xe máy phải đội mũ bảo hiểm. 
Anh Minh đang đi xe máy trên đường Nguyễn Trãi. Hỏi anh Minh có phải đội mũ bảo hiểm không?

Suy luận:
Bước 1: Xác định tiền đề chung — Luật quy định: Mọi người điều khiển xe máy phải đội mũ bảo hiểm.
Bước 2: Xác định trường hợp cụ thể — Anh Minh đang điều khiển xe máy.
Bước 3: Áp dụng quy tắc — Vì anh Minh thuộc tập "người điều khiển xe máy", nên quy tắc áp dụng cho anh.
Bước 4: Kết luận — Anh Minh phải đội mũ bảo hiểm. Nếu không, anh vi phạm luật giao thông.


#### A2. Inductive — Suy luận quy nạp

Câu hỏi: Dựa trên dữ liệu thời tiết 10 năm qua, dự đoán xu hướng mưa ở miền Trung Việt Nam.

Suy luận:
Bước 1: Thu thập dữ liệu — Từ 2014-2024, miền Trung có mưa lớn tập trung vào tháng 9-11 hàng năm.
Bước 2: Nhận diện pattern — 9/10 năm, lượng mưa tháng 10 vượt 500mm. Năm duy nhất thấp hơn (2019) có hiện tượng El Niño mạnh.
Bước 3: Kiểm tra tính nhất quán — Pattern này phù hợp với cơ chế gió mùa Đông Bắc kết hợp dải hội tụ nhiệt đới.
Bước 4: Quy nạp — Có thể kết luận rằng miền Trung Việt Nam thường có mưa lớn vào tháng 9-11, trừ khi có El Niño mạnh.
Lưu ý: Đây là kết luận xác suất, không tuyệt đối.


#### A3. Abductive — Suy luận giải thích tốt nhất

Câu hỏi: Một bệnh nhân 45 tuổi đến khám với triệu chứng: sốt nhẹ, ho khan kéo dài 3 tuần, 
mệt mỏi, sụt cân. Bệnh nhân sống ở vùng có tỷ lệ lao phổi cao. Chẩn đoán sơ bộ?

Suy luận:
Bước 1: Liệt kê quan sát — Sốt nhẹ + ho khan kéo dài + mệt mỏi + sụt cân + vùng dịch tễ lao cao.
Bước 2: Đưa ra các giả thuyết — (a) Lao phổi, (b) Viêm phổi mạn, (c) Ung thư phổi, (d) Nhiễm trùng đường hô hấp.
Bước 3: Đánh giá từng giả thuyết — Lao phổi phù hợp nhất: ho khan kéo dài + sốt nhẹ + sụt cân + yếu tố dịch tễ. Viêm phổi thường sốt cao hơn. Ung thư cần thêm bằng chứng.
Bước 4: Kết luận — Giải thích hợp lý nhất là lao phổi. Cần xét nghiệm AFB đờm và chụp X-quang phổi để xác nhận.


#### A4. Analogical — Suy luận tương tự

Câu hỏi: So sánh quá trình công nghiệp hóa của Hàn Quốc với Việt Nam để rút ra bài học.

Suy luận:
Bước 1: Xác định điểm tương đồng — Cả hai đều là nước châu Á, từng trải qua chiến tranh, 
xuất phát điểm kinh tế thấp, có chính sách mở cửa kinh tế.
Bước 2: Phân tích mô hình Hàn Quốc — Hàn Quốc tập trung vào chaebol (tập đoàn lớn), 
đầu tư mạnh vào giáo dục và R&D, chuyển từ công nghiệp nhẹ sang công nghệ cao trong 30 năm.
Bước 3: Áp dụng tương tự — Tương tự Hàn Quốc, Việt Nam có thể đẩy mạnh đầu tư R&D 
và phát triển doanh nghiệp nội địa lớn.
Bước 4: Nhận diện giới hạn — Tuy nhiên, bối cảnh khác: Việt Nam có dân số lớn hơn, 
hệ thống chính trị khác, và bắt đầu muộn hơn 30 năm. Không thể sao chép hoàn toàn.


#### B1. Causal — Suy luận nhân quả

Câu hỏi: Phân tích nguyên nhân và hệ quả của việc đô thị hóa nhanh ở TP.HCM.

Suy luận:
Bước 1: Xác định nguyên nhân gốc — Tăng trưởng kinh tế nhanh → thu hút lao động nhập cư từ nông thôn.
Bước 2: Chuỗi nhân quả bậc 1 — Dân số tăng nhanh → nhu cầu nhà ở tăng → xây dựng tràn lan.
Bước 3: Chuỗi nhân quả bậc 2 — Xây dựng tràn lan → bê tông hóa bề mặt → giảm khả năng thoát nước → ngập úng.
Bước 4: Chuỗi nhân quả bậc 3 — Ngập úng → thiệt hại kinh tế → chi phí sinh hoạt tăng → bất bình đẳng xã hội.
Bước 5: Kết luận — Đô thị hóa nhanh tạo chuỗi nhân quả phức tạp, cần giải pháp đồng bộ từ quy hoạch đến hạ tầng.


#### B2. Counterfactual — Suy luận phản thực

Câu hỏi: Nếu Việt Nam không gia nhập WTO năm 2007, nền kinh tế sẽ ra sao?

Suy luận:
Bước 1: Xác định sự kiện thực tế — Việt Nam gia nhập WTO 11/01/2007, FDI tăng mạnh, 
xuất khẩu tăng trưởng 20-30%/năm giai đoạn 2007-2010.
Bước 2: Xây dựng kịch bản phản thực — Nếu không gia nhập WTO:
  - Thuế quan vào thị trường EU, Mỹ vẫn cao → xuất khẩu dệt may, thủy sản bị hạn chế.
  - FDI có thể thấp hơn 30-40% do thiếu cam kết mở cửa thị trường.
Bước 3: Đánh giá hệ quả — GDP tăng trưởng có thể chỉ 5-6% thay vì 7-8%. 
Quá trình hội nhập chuỗi cung ứng toàn cầu chậm hơn 5-10 năm.
Bước 4: Kết luận — Gia nhập WTO là bước ngoặt quan trọng, nhưng cũng tạo áp lực cạnh tranh 
lên doanh nghiệp nội địa chưa sẵn sàng.


#### B3. Conditional — Suy luận điều kiện

Câu hỏi: Xác định kết luận logic từ các mệnh đề sau:
(1) Nếu học sinh đạt điểm trung bình ≥ 8.0 thì được xếp loại Giỏi.
(2) Nếu được xếp loại Giỏi thì được miễn học phí.
(3) Bạn Lan có điểm trung bình 8.5.

Suy luận:
Bước 1: Áp dụng modus ponens cho mệnh đề (1) — Lan có ĐTB 8.5 ≥ 8.0 → Lan được xếp loại Giỏi.
Bước 2: Áp dụng modus ponens cho mệnh đề (2) — Lan xếp loại Giỏi → Lan được miễn học phí.
Bước 3: Chuỗi suy luận (hypothetical syllogism) — Từ (1) và (2): 
Nếu ĐTB ≥ 8.0 → Giỏi → Miễn học phí. Vậy ĐTB ≥ 8.0 → Miễn học phí.
Bước 4: Kết luận — Bạn Lan được miễn học phí.


#### C1. Commonsense — Suy luận thường thức (đặc thù Việt Nam)

Câu hỏi: Tại sao giá vé máy bay nội địa Việt Nam thường tăng mạnh vào dịp 30/4 - 1/5?

Suy luận:
Bước 1: Tri thức nền — 30/4 và 1/5 là ngày lễ lớn ở Việt Nam, người lao động được nghỉ liên tục 
(thường 4-5 ngày nếu ghép cuối tuần).
Bước 2: Suy luận thường thức — Kỳ nghỉ dài → nhu cầu du lịch tăng đột biến → 
nhiều người đặt vé máy bay đến các điểm du lịch (Đà Nẵng, Phú Quốc, Nha Trang).
Bước 3: Áp dụng quy luật cung-cầu — Cầu tăng mạnh + cung (số chuyến bay) không đổi → giá tăng.
Bước 4: Kết luận — Giá vé tăng là hệ quả tự nhiên của nhu cầu du lịch dịp lễ, 
kết hợp với chiến lược dynamic pricing của các hãng hàng không.


#### C2. Mathematical — Suy luận toán học

Câu hỏi: Một mảnh đất hình thang có đáy lớn 30m, đáy nhỏ 20m, chiều cao 15m. 
Nếu giá đất là 50 triệu/m², tính tổng giá trị mảnh đất.

Suy luận:
Bước 1: Xác định công thức — Diện tích hình thang S = (a + b) × h / 2
Bước 2: Thay số — S = (30 + 20) × 15 / 2 = 50 × 15 / 2 = 375 m²
Bước 3: Tính giá trị — Tổng giá = 375 × 50,000,000 = 18,750,000,000 đồng
Bước 4: Kết luận — Mảnh đất có diện tích 375m² và giá trị 18 tỷ 750 triệu đồng.


#### C3. Temporal — Suy luận thời gian

Câu hỏi: Sắp xếp các sự kiện lịch sử Việt Nam theo trình tự và xác định mối liên hệ:
(a) Cách mạng tháng Tám, (b) Chiến thắng Điện Biên Phủ, (c) Hiệp định Genève, (d) Thống nhất đất nước.

Suy luận:
Bước 1: Xác định thời điểm — (a) 8/1945, (b) 5/1954, (c) 7/1954, (d) 4/1975.
Bước 2: Sắp xếp — a → b → c → d (cách nhau 9 năm, 2 tháng, 21 năm).
Bước 3: Phân tích quan hệ thời gian — (b) diễn ra ngay trước (c) → Chiến thắng Điện Biên Phủ 
là điều kiện trực tiếp dẫn đến Hiệp định Genève. Khoảng cách (c)→(d) là 21 năm → 
cho thấy Genève không giải quyết triệt để vấn đề thống nhất.
Bước 4: Kết luận — Chuỗi sự kiện cho thấy quá trình giành độc lập và thống nhất kéo dài 30 năm (1945-1975).


#### C4. Spatial — Suy luận không gian

Câu hỏi: Một du khách ở Hà Nội muốn đi Sapa. Phân tích các tuyến đường.

Suy luận:
Bước 1: Xác định vị trí — Hà Nội ở đồng bằng sông Hồng, Sapa ở vùng núi Tây Bắc (Lào Cai), 
cách khoảng 320km theo đường bộ.
Bước 2: Phân tích tuyến đường — Tuyến cao tốc Hà Nội - Lào Cai (Nội Bài - Lào Cai) 
dài ~265km, sau đó đi tiếp ~38km từ TP Lào Cai lên Sapa.
Bước 3: Suy luận không gian — Sapa nằm ở độ cao ~1500m so với mực nước biển → 
đường từ Lào Cai lên Sapa là đường đèo, nhiều khúc cua → thời gian di chuyển đoạn này 
lâu hơn tỷ lệ khoảng cách.
Bước 4: Kết luận — Tổng thời gian ~5-6 giờ ô tô. Nên đi sáng sớm để tránh sương mù buổi chiều trên đèo.


#### C5. Moral/Ethical — Suy luận đạo đức

Câu hỏi: Một giáo viên phát hiện học sinh giỏi nhất lớp gian lận trong kỳ thi. 
Nên xử lý thế nào?

Suy luận:
Bước 1: Xác định nguyên tắc đạo đức — Công bằng trong giáo dục: mọi học sinh phải được 
đánh giá bình đẳng. Gian lận là vi phạm quy chế thi.
Bước 2: Cân nhắc các giá trị xung đột — (a) Công bằng: phải xử lý như mọi trường hợp khác. 
(b) Nhân ái: học sinh có thể chịu áp lực lớn. (c) Trách nhiệm giáo dục: cần giúp học sinh 
hiểu sai lầm, không chỉ trừng phạt.
Bước 3: Áp dụng nguyên tắc — Theo quy chế: hủy bài thi. Theo đạo đức giáo dục: 
cần tìm hiểu nguyên nhân và hỗ trợ tâm lý.
Bước 4: Kết luận — Xử lý theo quy chế (hủy bài thi) nhưng kết hợp tư vấn tâm lý, 
trao đổi với phụ huynh, và tạo cơ hội sửa sai. Không nên bỏ qua vì sẽ tạo tiền lệ xấu.


---


### 4. KPI MỞ RỘNG CHO TIẾNG VIỆT

| Hạng mục | KPI gốc (6 types) | KPI mở rộng (12 types) |
|---|---|---|
| Số types tối thiểu | ≥ 4/6 | ≥ 8/12 |
| Không type nào dominated | Không > 50% | Không > 30% |
| TypeEntropy | ≥ 1.5 (max 2.58) | ≥ 2.5 (max log₂(12) ≈ 3.58) |
| Nhóm A (Logic hình thức) | Deductive+Inductive ≥ 40% | Nhóm A ≥ 25% |
| Nhóm B (Nhân quả & Giả định) | — | Nhóm B ≥ 15% |
| Nhóm C (Thực tiễn) | — | Nhóm C ≥ 20% |
| Commonsense Việt Nam | Không có | ≥ 5% (đảm bảo tri thức văn hóa Việt) |
| Moral/Ethical 