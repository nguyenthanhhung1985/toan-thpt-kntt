# 🔹 Bài 18 (Lớp 12) – Dạng 04: Sơ đồ hình cây & Ứng dụng thực tế (`Bài 6.4 – 6.6` SGK)

> **Mục tiêu:** Thành thạo vẽ và đọc **sơ đồ hình cây $2$ tầng** để tính xác suất các biến cố thực tế nhiều nhánh trong SGK Kết nối tri thức (`Bài 6.4 – 6.6`): **dự báo thời tiết**, **xét nghiệm y khoa** (dương tính giả / âm tính giả), **kiểm tra chất lượng sản phẩm $2$ công đoạn** và bài toán tính ngược điều kiện từ sơ đồ cây.

---

## 1. Bảng quy tắc đọc Sơ đồ hình cây $2$ tầng

| Quy tắc trên Sơ đồ hình cây | Cách tính chuẩn | Mẹo tự kiểm tra không sai sót |
|---|---|---|
| **Tổng nhánh cùng $1$ nút** | Luôn có tổng xác suất bằng **$1$** | $P(A) + P(\bar{A}) = 1$;\quad $P(B \mid A) + P(\bar{B} \mid A) = 1$. |
| **Xác suất của $1$ đường đi (từ gốc đến lá)** | **Nhân** các xác suất dọc theo nhánh đó | Ví dụ nhánh $A \rightarrow \bar{B}$: $P(A\bar{B}) = P(A)\cdot P(\bar{B} \mid A)$. |
| **Biến cố gồm nhiều lá cuối** | **Cộng** xác suất các đường đi dẫn tới các lá đó | Tổng tất cả $4$ lá cuối cùng ($AB, A\bar{B}, \bar{A}B, \bar{A}\bar{B}$) phải luôn bằng **$1$**! |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Nhầm xác suất có điều kiện ở tầng $2$ thành xác suất không điều kiện:** Trên sơ đồ hình cây, các con số ghi ở nhánh tầng $2$ luôn là $P(B \mid A)$ và $P(B \mid \bar{A})$, không phải $P(B)$.
2. **Đọc nhầm cụm từ y khoa "âm tính giả" ($B \cap \bar{D}$) và "dương tính giả" ($\bar{B} \cap D$):**
   - *Âm tính giả:* **Có bệnh ($B$)** nhưng kết quả xét nghiệm là **âm tính ($\bar{D}$)**.
   - *Dương tính giả:* **Không bệnh ($\bar{B}$)** nhưng kết quả xét nghiệm là **dương tính ($D$)**.
3. **Tính thiếu $1$ nhánh trên sơ đồ cây** khi đề hỏi biến cố xảy ra ở tầng $2$ (phải cộng cả nhánh đi qua $A$ và nhánh đi qua $\bar{A}$!).

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Thực tế / Dự báo thời tiết $2$ ngày bằng sơ đồ cây — Bài 6.4 SGK)
Theo thống kê thời tiết của một địa phương: nếu hôm nay trời mưa ($M_1$) thì xác suất ngày mai trời mưa là $0{,}7$; còn nếu hôm nay trời không mưa ($\bar{M}_1$) thì xác suất ngày mai trời mưa là $0{,}2$. Biết xác suất hôm nay trời mưa là $0{,}4$. Tính xác suất để **cả hai ngày (hôm nay và ngày mai) đều KHÔNG mưa**.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Vẽ hai nhánh tầng $1$ (hôm nay): $P(M_1) = 0{,}4 \Rightarrow P(\bar{M}_1) = 1 - 0{,}4 = 0{,}6$.
- Từ nhánh $\bar{M}_1$ (hôm nay không mưa), xác suất ngày mai không mưa là:
  $$P(\bar{M}_2 \mid \bar{M}_1) = 1 - P(M_2 \mid \bar{M}_1) = 1 - 0{,}2 = 0{,}8$$
- Xác suất đi theo nhánh cả hai ngày đều không mưa ($\bar{M}_1 \cap \bar{M}_2$):
  $$P(\bar{M}_1\bar{M}_2) = 0{,}6 \cdot 0{,}8 = 0{,}48$$
- **Đáp số:** `0,48`

</details>

---

### 🟡 Câu 2 (Mức 2 — Thực tế Y học / Xác suất âm tính giả — Bài 6.5 SGK)
Một xét nghiệm tầm soát bệnh $X$ được thực hiện trên một nhóm người, trong đó có $5\%$ người thực sự mắc bệnh ($B$) và $95\%$ người không mắc bệnh ($\bar{B}$). Biết rằng nếu người mắc bệnh thì xét nghiệm cho kết quả dương tính ($D$) với xác suất $0{,}96$; nếu người không mắc bệnh thì xét nghiệm cho kết quả dương tính giả với xác suất $0{,}04$. Chọn ngẫu nhiên $1$ người trong nhóm. Tính xác suất để người đó **mắc bệnh VÀ có kết quả xét nghiệm âm tính** (tức bị âm tính giả $P(B\bar{D})$).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Tỷ lệ thực sự mắc bệnh ở tầng $1$: $P(B) = 5\% = 0{,}05$.
- Trong số người mắc bệnh, xác suất xét nghiệm cho kết quả **âm tính** ($\bar{D}$) là:
  $$P(\bar{D} \mid B) = 1 - P(D \mid B) = 1 - 0{,}96 = 0{,}04$$
- Theo quy tắc nhân trên nhánh $B \rightarrow \bar{D}$ của sơ đồ cây:
  $$P(B\bar{D}) = P(B) \cdot P(\bar{D} \mid B) = 0{,}05 \cdot 0{,}04 = 0{,}002$$
- **Đáp số:** `0,002`

</details>

---

### 🟠 Câu 3 (Mức 3 — Thực tế Sản xuất / Sơ đồ cây $2$ khâu kiểm tra chất lượng)
Một sản phẩm muốn xuất xưởng phải trải qua $2$ khâu kiểm tra chất lượng (Khâu $1$ và Khâu $2$). Xác suất sản phẩm đạt ngay Khâu $1$ là $0{,}9$. Nếu đã đạt Khâu $1$ thì xác suất đạt tiếp Khâu $2$ là $0{,}95$; còn nếu chưa đạt Khâu $1$ thì sản phẩm được hiệu chỉnh lại rồi mới kiểm tra Khâu $2$ với xác suất đạt Khâu $2$ là $0{,}6$. Tính xác suất để một sản phẩm bất kỳ **đạt Khâu $2$**.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Gọi $K_1, K_2$ lần lượt là biến cố sản phẩm đạt Khâu $1$ và đạt Khâu $2$.
- Trên sơ đồ hình cây có **$2$ nhánh** dẫn tới kết quả $K_2$ (xung khắc nhau):
  + **Nhánh 1 (Đạt K1 rồi đạt K2):** $P(K_1 K_2) = P(K_1) \cdot P(K_2 \mid K_1) = 0{,}9 \cdot 0{,}95 = 0{,}855$.
  + **Nhánh 2 (Trượt K1 rồi đạt K2):** $P(\bar{K}_1 K_2) = P(\bar{K}_1) \cdot P(K_2 \mid \bar{K}_1) = (1 - 0{,}9) \cdot 0{,}6 = 0{,}1 \cdot 0{,}6 = 0{,}06$.
- Cộng xác suất $2$ nhánh lại:
  $$P(K_2) = 0{,}855 + 0{,}06 = 0{,}915$$
- **Đáp số:** `0,915`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Xác suất có điều kiện ngược từ $2$ nhánh sơ đồ cây)
Sử dụng lại dữ kiện sút phạt đền phụ thuộc tâm lý ở Dạng 03: cầu thủ sút $2$ quả liên tiếp với xác suất thành công quả $1$ là $P(A_1) = 0{,}8$; nếu quả $1$ thành công thì xác suất thành công quả $2$ là $P(A_2 \mid A_1) = 0{,}9$; nếu quả $1$ trượt thì xác suất thành công quả $2$ là $P(A_2 \mid \bar{A}_1) = 0{,}6$.
Biết rằng kết quả chung cuộc cầu thủ **chỉ sút thành công đúng $1$ quả** trong $2$ quả (biến cố $E$). Tính xác suất để quả thành công đó là **quả thứ nhất** (tức tính $P(A_1 \mid E)$).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Lập sơ đồ cây để tính xác suất biến cố $E$ (*"Chỉ sút thành công đúng $1$ quả"*):
  + Nhánh $A_1 \bar{A}_2$ (quả $1$ vào, quả $2$ trượt): $P(A_1 \bar{A}_2) = 0{,}8 \cdot (1 - 0{,}9) = 0{,}8 \cdot 0{,}1 = 0{,}08$.
  + Nhánh $\bar{A}_1 A_2$ (quả $1$ trượt, quả $2$ vào): $P(\bar{A}_1 A_2) = (1 - 0{,}8) \cdot 0{,}6 = 0{,}2 \cdot 0{,}6 = 0{,}12$.
  $\Rightarrow P(E) = 0{,}08 + 0{,}12 = 0{,}20$.
- Biến cố giao $A_1 \cap E$ (*"Quả $1$ thành công và tổng cộng đúng $1$ quả thành công"*) chính là nhánh $A_1 \bar{A}_2$, có xác suất $0{,}08$.
- Áp dụng công thức xác suất có điều kiện:
  $$P(A_1 \mid E) = \frac{P(A_1 \cap E)}{P(E)} = \frac{0{,}08}{0{,}20} = 0{,}4$$
- **Đáp số:** `0,4`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 04
```text
Bạn là gia sư Toán 12 hỗ trợ tôi tự ôn Bài 18 – Dạng 04: Sơ đồ hình cây & Thực tế (Toán 12 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: ở Câu 3 tôi có cộng đủ cả hai nhánh dẫn đến K₂ (qua K₁ và qua K̅₁) không, và ở Câu 4 có xác định đúng phần tử giao A₁ ∩ E chính là nhánh A₁Ā₂ không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: trong Câu 2 (xét nghiệm y khoa), tổng xác suất người bất kỳ trong nhóm nhận kết quả DƯƠNG TÍNH (cả dương tính thật và dương tính giả) bằng bao nhiêu?
```
