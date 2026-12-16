# 🔹 Bài 29 (Lớp 11) – Dạng 01: Công thức cộng xác suất cho các biến cố xung khắc

> **Mục tiêu:** Nhận biết chính xác các trường hợp **xung khắc từng đôi** (không thể đồng thời xảy ra), áp dụng thành thạo công thức $P(A \cup B) = P(A) + P(B)$ (và mở rộng cho $3, 4$ biến cố xung khắc) để giải bài toán rút bi cùng màu, phân chia số dư và chọn tổ hợp.

---

## 1. Bảng công thức chuẩn Biến cố xung khắc

| Tình huống | Công thức chuẩn | Mô hình hay gặp |
|---|---|---|
| **$2$ biến cố $A, B$ xung khắc** *($AB = \emptyset$)* | $$P(A \cup B) = P(A) + P(B)$$ | • Rút $2$ bi cùng màu ($2$ màu: cùng đỏ hoặc cùng xanh).<br>• Gieo xúc xắc có tổng bằng $7$ hoặc bằng $10$. |
| **$k$ biến cố $A_1, A_2, \dots, A_k$ xung khắc từng đôi** | $$P(A_1 \cup \dots \cup A_k) = P(A_1) + \dots + P(A_k)$$ | • Chia số dư theo $3$ nhóm (dư $0$, dư $1$, dư $2$) để tổng $3$ thẻ chia hết cho $3$.<br>• *"Nhiều nhất $1$ nữ"* = *"0 nữ"* $\cup$ *"1 nữ"*. |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Áp dụng nhầm công thức cộng xung khắc khi $A, B$ có phần giao:** Phải kiểm tra chắc chắn $A \cap B = \emptyset$ mới được cộng thẳng không trừ giao!
2. **Đếm thiếu hoặc đếm trùng trường hợp khi chia số dư:** Với bài toán *"tổng $3$ số chia hết cho $3$"*, phải nhớ đủ **$4$ trường hợp xung khắc**: $(0+0+0)$, $(1+1+1)$, $(2+2+2)$ và $(0+1+2)$.
3. **Đếm sót cặp đối xứng $(4; 6)$ và $(6; 4)$ khi gieo $2$ con xúc xắc**, hoặc ngược lại lại đếm $(5; 5)$ thành $2$ lần!

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Rút $2$ viên bi cùng màu)
Một hộp chứa $6$ viên bi đỏ, $6$ viên bi xanh và $4$ viên bi vàng (các viên bi có kích thước và khối lượng giống nhau). Lấy ngẫu nhiên đồng thời $2$ viên bi từ hộp. Tính xác suất để lấy được $2$ viên bi **cùng màu** (viết kết quả dưới dạng số thập phân).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Số phần tử không gian mẫu: $n(\Omega) = C_{16}^2 = 120$.
- Gọi $A, B, C$ lần lượt là các biến cố lấy được $2$ bi cùng màu đỏ, cùng màu xanh, cùng màu vàng. Ba biến cố này **xung khắc từng đôi**:
  + $P(A) = \dfrac{C_6^2}{120} = \dfrac{15}{120}$.
  + $P(B) = \dfrac{C_6^2}{120} = \dfrac{15}{120}$.
  + $P(C) = \dfrac{C_4^2}{120} = \dfrac{6}{120}$.
- Xác suất lấy được $2$ viên bi cùng màu là:
  $$P(A \cup B \cup C) = \frac{15}{120} + \frac{15}{120} + \frac{6}{120} = \frac{36}{120} = 0{,}3$$
- **Đáp số:** `0,3`

</details>

---

### 🟡 Câu 2 (Mức 2 — Gieo 2 xúc xắc có tổng chấm rời rạc)
Gieo đồng thời hai con xúc xắc cân đối đồng chất. Tính xác suất để tổng số chấm xuất hiện trên hai con xúc xắc bằng **$7$ hoặc bằng $10$** (viết kết quả dưới dạng số thập phân).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Không gian mẫu có $n(\Omega) = 6 \cdot 6 = 36$ kết quả.
- Gọi $A$ là biến cố *"Tổng số chấm bằng $7$"*: $A = \{(1;6), (2;5), (3;4), (4;3), (5;2), (6;1)\} \Rightarrow P(A) = \dfrac{6}{36}$.
- Gọi $B$ là biến cố *"Tổng số chấm bằng $10$"*: $B = \{(4;6), (5;5), (6;4)\} \Rightarrow P(B) = \dfrac{3}{36}$.
- Vì tổng không thể vừa bằng $7$ vừa bằng $10$ nên $A$ và $B$ **xung khắc**:
  $$P(A \cup B) = P(A) + P(B) = \frac{6}{36} + \frac{3}{36} = \frac{9}{36} = 0{,}25$$
- **Đáp số:** `0,25` *(Bẫy: đếm $(5;5)$ thành $2$ cặp hoặc bỏ sót các cặp đảo vị trí).*

</details>

---

### 🟠 Câu 3 (Mức 3 — Chọn tổ trực nhật có nhiều nhất $1$ nữ)
Một nhóm học tập gồm $4$ học sinh nam và $2$ học sinh nữ. Giáo viên chọn ngẫu nhiên $3$ học sinh từ nhóm để làm trực nhật. Tính xác suất để trong $3$ học sinh được chọn có **nhiều nhất $1$ học sinh nữ** (viết kết quả dưới dạng số thập phân).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Số cách chọn $3$ học sinh bất kỳ: $n(\Omega) = C_6^3 = 20$.
- Biến cố *"Có nhiều nhất $1$ học sinh nữ"* là hợp của $2$ biến cố xung khắc:
  + $A$ (*"Không có học sinh nữ nào — cả $3$ đều là nam"*): $n(A) = C_4^3 = 4 \Rightarrow P(A) = \dfrac{4}{20}$.
  + $B$ (*"Có đúng $1$ học sinh nữ và $2$ học sinh nam"*): $n(B) = C_2^1 \cdot C_4^2 = 2 \cdot 6 = 12 \Rightarrow P(B) = \dfrac{12}{20}$.
- Áp dụng công thức cộng cho hai biến cố xung khắc:
  $$P(A \cup B) = \frac{4}{20} + \frac{12}{20} = \frac{16}{20} = 0{,}8$$
- **Đáp số:** `0,8`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Rút $3$ thẻ có tổng chia hết cho $3$)
Cho hộp chứa $10$ tấm thẻ được đánh số lần lượt từ $1$ đến $10$. Rút ngẫu nhiên đồng thời $3$ tấm thẻ từ hộp. Tính xác suất để **tổng các số ghi trên $3$ tấm thẻ chia hết cho $3$** (viết kết quả dưới dạng số thập phân).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Không gian mẫu: $n(\Omega) = C_{10}^3 = 120$.
- Chia $10$ số thành $3$ nhóm theo số dư khi chia cho $3$:
  + Nhóm dư $0$: $\{3; 6; 9\}$ ($3$ thẻ).
  + Nhóm dư $1$: $\{1; 4; 7; 10\}$ ($4$ thẻ).
  + Nhóm dư $2$: $\{2; 5; 8\}$ ($3$ thẻ).
- Để tổng $3$ số chia hết cho $3$, ta có **$4$ trường hợp xung khắc từng đôi**:
  1. $3$ thẻ đều dư $0$: $C_3^3 = 1$ cách.
  2. $3$ thẻ đều dư $1$: $C_4^3 = 4$ cách.
  3. $3$ thẻ đều dư $2$: $C_3^3 = 1$ cách.
  4. Mỗi nhóm lấy $1$ thẻ (dư $0 + 1 + 2 = 3 \;\vdots\; 3$): $C_3^1 \cdot C_4^1 \cdot C_3^1 = 3 \cdot 4 \cdot 3 = 36$ cách.
- Áp dụng công thức cộng xung khắc:
  $$P = \frac{1 + 4 + 1 + 36}{120} = \frac{42}{120} = 0{,}35$$
- **Đáp số:** `0,35` *(Bẫy: quên các trường hợp $3$ thẻ cùng dư $1$ hoặc $3$ thẻ cùng dư $2$).*

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 01
```text
Bạn là gia sư Toán 11 hỗ trợ tôi tự ôn Bài 29 – Dạng 01: Công thức cộng xung khắc (Toán 11 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: tôi có phân chia đầy đủ các trường hợp xung khắc và không để lọt trường hợp trùng lặp nào không, đặc biệt ở Câu 4 (đếm đủ 4 nhóm số dư chia 3). Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: trong Câu 1, nếu đổi đề thành "lấy được 2 viên bi khác màu" thì xác suất bằng bao nhiêu?
```
