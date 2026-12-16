# 🔹 Bài 28 (Lớp 11) – Dạng 02: Biến cố xung khắc, Biến cố đối & Biến cố phức hợp

> **Mục tiêu:** Phân biệt rạch ròi giữa **hai biến cố xung khắc**, **hai biến cố đối nhau** và **hai biến cố độc lập**; biết chuyển đổi biến cố phức hợp như $A\bar{B},\; \bar{A}\bar{B}$ để đếm gián tiếp nhanh chóng.

---

## 1. Bảng so sánh chuẩn Xung khắc – Đối nhau – Độc lập

| Khái niệm | Điều kiện định nghĩa | Hệ quả & Mối liên hệ |
|---|---|---|
| **$A$ và $B$ xung khắc** | **$A \cap B = \emptyset$** *(không thể cùng xảy ra trong 1 phép thử)* | $P(AB) = 0$ và $n(A \cup B) = n(A) + n(B)$. |
| **$A$ và $B$ đối nhau** *($B = \bar{A}$)* | $\begin{cases} A \cap B = \emptyset \\ A \cup B = \Omega \end{cases}$ *(chính xác 1 trong 2 xảy ra)* | $P(A) + P(B) = 1$. **Đối nhau $\Rightarrow$ Xung khắc**, nhưng xung khắc **chưa chắc** đối nhau! |
| **Biến cố "Chỉ $A$, không $B$"** | **$A\bar{B}$** | $n(A\bar{B}) = n(A) - n(AB)$. |
| **Biến cố "Cả $A, B$ đều không xảy ra"** | **$\bar{A}\bar{B} = \overline{A \cup B}$** *(luật De Morgan)* | $n(\bar{A}\bar{B}) = n(\Omega) - n(A \cup B)$. |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Đánh đồng "Xung khắc" với "Đối nhau":** Ví dụ gieo xúc xắc, $C$: *"Ra mặt $\le 2$"* và $D$: *"Ra mặt $\ge 4$"* là **xung khắc** (không cùng xảy ra), nhưng **không đối nhau** (vì còn kết quả mặt $3$ chấm nằm ngoài cả hai!).
2. **Đánh đồng "Xung khắc" với "Độc lập":** Hoàn toàn trái ngược nhau! Nếu $P(A) > 0, P(B) > 0$ thì hai biến cố xung khắc **KHÔNG BAO GIỜ độc lập**, vì $P(AB) = 0 \ne P(A)\cdot P(B) > 0$.
3. **Diễn đạt sai biến cố $\bar{A}\bar{B}$ và $\overline{AB}$:**
   - *"Cả hai đều không xảy ra"* là $\bar{A}\bar{B} = \overline{A \cup B}$.
   - *"Không phải cả hai cùng xảy ra"* (tức ít nhất $1$ cái không xảy ra) mới là $\overline{AB} = \bar{A} \cup \bar{B}$.

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Nhận biết cặp biến cố xung khắc)
Gieo một con xúc xắc cân đối đồng chất $1$ lần. Xét $4$ cặp biến cố sau:
(1) $A$: *"Ra mặt chẵn"* và $B$: *"Ra mặt lẻ"*.
(2) $C$: *"Ra mặt có số chấm $\le 2$"* và $D$: *"Ra mặt có số chấm $\ge 4$"*.
(3) $E$: *"Ra mặt có số chấm là số nguyên tố"* ($\{2; 3; 5\}$) và $F$: *"Ra mặt có số chấm chẵn"*.
(4) $G$: *"Ra mặt $1$ chấm"* và $H$: *"Ra mặt có số chấm chia hết cho $3$"*.
Hỏi có bao nhiêu cặp biến cố **xung khắc** với nhau?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Kiểm tra phần giao từng cặp trên $\Omega = \{1; 2; 3; 4; 5; 6\}$:
  + (1) $A \cap B = \{2;4;6\} \cap \{1;3;5\} = \emptyset \Rightarrow$ **Xung khắc** (đồng thời đối nhau).
  + (2) $C \cap D = \{1;2\} \cap \{4;5;6\} = \emptyset \Rightarrow$ **Xung khắc** (nhưng không đối nhau).
  + (3) $E \cap F = \{2;3;5\} \cap \{2;4;6\} = \{2\} \ne \emptyset \Rightarrow$ Không xung khắc.
  + (4) $G \cap H = \{1\} \cap \{3;6\} = \emptyset \Rightarrow$ **Xung khắc**.
- Có $3$ cặp biến cố xung khắc là (1), (2), (4).
- **Đáp số:** `3` *(Bẫy: tưởng xung khắc phải hợp lại đủ 6 mặt nên bỏ sót (2) và (4)).*

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy lý thuyết Xung khắc – Đối nhau – Độc lập)
Cho hai biến cố $A$ và $B$ có $P(A) = 0{,}4$ và $P(B) = 0{,}5$. Xét $4$ khẳng định sau:
(1) Nếu $A$ và $B$ xung khắc thì $A \cap B = \emptyset$.
(2) Nếu $A$ và $B$ xung khắc thì $B$ chính là biến cố đối $\bar{A}$.
(3) Nếu $A$ và $B$ xung khắc thì $A$ và $B$ cũng độc lập với nhau.
(4) Nếu $A$ và $B$ đối nhau thì $A$ và $B$ chắc chắn xung khắc.
Hỏi có bao nhiêu khẳng định **đúng**?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- (1) **Đúng** — Theo đúng định nghĩa hai biến cố xung khắc.
- (2) **Sai** — Vì $P(A) + P(B) = 0{,}4 + 0{,}5 = 0{,}9 \ne 1$, nên $B$ không thể là biến cố đối của $A$.
- (3) **Sai** — Nếu $A, B$ xung khắc thì $P(AB) = 0$, còn $P(A)\cdot P(B) = 0{,}4 \cdot 0{,}5 = 0{,}2 \ne 0$, nên $A$ và $B$ không độc lập.
- (4) **Đúng** — Hai biến cố đối nhau bắt buộc phải thỏa $A \cap B = \emptyset$ (xung khắc) và $A \cup B = \Omega$.
- Có $2$ khẳng định đúng là (1) và (4).
- **Đáp số:** `2`

</details>

---

### 🟠 Câu 3 (Mức 3 — Biểu diễn biến cố $\bar{A}B$ và $\bar{A}\bar{B}$ — Bài 8.4 SGK)
Một lớp học có $40$ học sinh, trong đó có $25$ học sinh thích môn Toán, $20$ học sinh thích môn Ngữ văn và $10$ học sinh thích cả hai môn Toán và Ngữ văn. Chọn ngẫu nhiên $1$ học sinh của lớp. Gọi $A$ là biến cố *"Học sinh được chọn thích môn Toán"* và $B$ là biến cố *"Học sinh được chọn thích môn Ngữ văn"*. Tính tổng số phần tử của hai biến cố $\bar{A}B$ (*"Chỉ thích Ngữ văn, không thích Toán"*) và $\bar{A}\bar{B}$ (*"Không thích cả hai môn"*).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Số học sinh thích ít nhất $1$ trong $2$ môn là:
  $$n(A \cup B) = n(A) + n(B) - n(AB) = 25 + 20 - 10 = 35$$
- Số phần tử của $\bar{A}B$ (thích Ngữ văn nhưng không thích Toán):
  $$n(\bar{A}B) = n(B) - n(AB) = 20 - 10 = 10$$
- Số phần tử của $\bar{A}\bar{B}$ (không thích môn nào):
  $$n(\bar{A}\bar{B}) = 40 - n(A \cup B) = 40 - 35 = 5$$
- Tổng số phần tử của $\bar{A}B$ và $\bar{A}\bar{B}$ là $10 + 5 = 15$ *(chính bằng $n(\bar{A}) = 40 - 25 = 15$ do $\bar{A}B \cup \bar{A}\bar{B} = \bar{A}$)*.
- **Đáp số:** `15`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Đếm biến cố giao qua hai biến cố đối xung khắc)
Một hộp có $5$ viên bi đỏ và $4$ viên bi xanh. Lấy ngẫu nhiên đồng thời $3$ viên bi. Gọi $A$ là biến cố *"Lấy được ít nhất $1$ viên bi đỏ"* và $B$ là biến cố *"Lấy được ít nhất $1$ viên bi xanh"*. Tính số phần tử của biến cố giao $AB$ (*"Lấy được đủ cả hai màu đỏ và xanh"*).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Tổng số cách lấy $3$ viên bi bất kỳ: $n(\Omega) = C_9^3 = 84$.
- **Cách 1 (Dùng biến cố đối & xung khắc):**
  + Biến cố đối của $AB$ là $\overline{AB} = \bar{A} \cup \bar{B}$:
    - $\bar{A}$ (*"Không có bi đỏ — cả $3$ viên đều xanh"*): $n(\bar{A}) = C_4^3 = 4$.
    - $\bar{B}$ (*"Không có bi xanh — cả $3$ viên đều đỏ"*): $n(\bar{B}) = C_5^3 = 10$.
  + Vì không thể lấy $3$ viên vừa toàn xanh vừa toàn đỏ nên $\bar{A}$ và $\bar{B}$ **xung khắc nhau**, suy ra $n(\bar{A} \cup \bar{B}) = 4 + 10 = 14$.
  + Do đó $n(AB) = n(\Omega) - n(\bar{A} \cup \bar{B}) = 84 - 14 = 70$.
- **Cách 2 (Chia trường hợp trực tiếp):** $C_5^2\cdot C_4^1 + C_5^1\cdot C_4^2 = 10\cdot 4 + 5\cdot 6 = 70$.
- **Đáp số:** `70`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 02
```text
Bạn là gia sư Toán 11 hỗ trợ tôi tự ôn Bài 28 – Dạng 02: Biến cố xung khắc & Biến cố đối (Toán 11 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: tôi có phân biệt được "xung khắc" với "đối nhau" và "độc lập" không, và ở Câu 3 có giải thích được vì sao n(A̅B) + n(A̅B̅) lại bằng đúng n(A̅) không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: nếu có 2 biến cố A, B bất kỳ thì biến cố A̅ ∪ B̅ được phát biểu bằng lời như thế nào và khác gì với biến cố A̅B̅?
```
