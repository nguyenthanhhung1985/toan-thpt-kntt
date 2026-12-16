# 🔹 Bài 29 (Lớp 11) – Dạng 02: Công thức cộng tổng quát ($P(A \cup B) = P(A) + P(B) - P(AB)$)

> **Mục tiêu:** Sử dụng linh hoạt công thức cộng xác suất tổng quát theo cả **chiều xuôi** (tính $P(A \cup B)$ khi biết $P(AB)$), **chiều ngược** (tìm $P(AB)$ khi biết $P(A \cup B)$), và kết hợp với bài toán đếm tổ hợp nhiều đối tượng.

---

## 1. Bảng công thức Cộng tổng quát & Chuyển vế nhanh

| Cần tính | Công thức chuẩn | Lưu ý quan trọng |
|---|---|---|
| **Hợp $2$ biến cố bất kỳ** | $$P(A \cup B) = P(A) + P(B) - P(AB)$$ | Luôn nhớ trừ đi phần giao $P(AB)$ nếu $A, B$ không xung khắc! |
| **Giao $2$ biến cố** *(tìm ngược)* | $$P(AB) = P(A) + P(B) - P(A \cup B)$$ | Dùng rất nhiều trong bài toán khảo sát tỷ lệ hai môn / hai ngôn ngữ. |
| **Biến cố có điều kiện chia hết** | $n(A \cup B) = n(A) + n(B) - n(AB)$ | Nếu $A$ chia hết cho $a$, $B$ chia hết cho $b$ thì $AB$ chia hết cho **$\text{BCNN}(a, b)$**! |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Quên trừ $P(AB)$** khi thấy hai biến cố nghe có vẻ tách rời (như chia hết cho $3$ và chia hết cho $5$ — vẫn giao nhau ở các bội của $15$!).
2. **Tìm nhầm bội chung nhỏ nhất (BCNN) của $a$ và $b$:** Ví dụ chia hết cho $4$ và chia hết cho $6$ thì giao là chia hết cho $\text{BCNN}(4, 6) = \mathbf{12}$ (chứ không phải $4\cdot 6 = 24$!).
3. **Ở bài toán tìm ngược $P(AB)$:** Nhầm lẫn dấu trừ khiến ra kết quả lớn hơn $\min\{P(A), P(B)\}$ (vô lý về tập hợp!).

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Tính $P(A \cup B)$ trực tiếp)
Cho hai biến cố $A$ và $B$ thỏa mãn $P(A) = 0{,}5$, $P(B) = 0{,}4$ và $P(AB) = 0{,}15$. Tính $P(A \cup B)$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Áp dụng công thức cộng xác suất tổng quát:
  $$P(A \cup B) = P(A) + P(B) - P(AB) = 0{,}5 + 0{,}4 - 0{,}15 = 0{,}75$$
- **Đáp số:** `0,75`

</details>

---

### 🟡 Câu 2 (Mức 2 — Tìm ngược $P(AB)$ từ công thức cộng)
Chọn ngẫu nhiên một sinh viên trong trường để phỏng vấn. Biết xác suất để sinh viên đó biết tiếng Anh là $0{,}65$, biết tiếng Nhật là $0{,}35$, và biết ít nhất một trong hai ngoại ngữ trên là $0{,}8$. Tính xác suất để sinh viên được chọn biết **cả hai ngoại ngữ** tiếng Anh và tiếng Nhật.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Gọi $A$ là biến cố sinh viên biết tiếng Anh ($P(A) = 0{,}65$) và $B$ là biến cố sinh viên biết tiếng Nhật ($P(B) = 0{,}35$).
- Biến cố *"Biết ít nhất một trong hai ngoại ngữ"* là $A \cup B$, có $P(A \cup B) = 0{,}8$.
- Áp dụng công thức cộng theo chiều ngược:
  $$P(AB) = P(A) + P(B) - P(A \cup B) = 0{,}65 + 0{,}35 - 0{,}8 = 0{,}2$$
- **Đáp số:** `0,2`

</details>

---

### 🟠 Câu 3 (Mức 3 — Chọn số từ $1$ đến $100$ — Bài 8.8 SGK)
Chọn ngẫu nhiên một số tự nhiên từ $1$ đến $100$. Tính xác suất để số được chọn **chia hết cho $3$ hoặc chia hết cho $5$** (viết kết quả dưới dạng số thập phân).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Không gian mẫu có $n(\Omega) = 100$ số.
- Gọi $A$ là biến cố *"Số chia hết cho $3$"*: có $\lfloor 100 / 3 \rfloor = 33$ số $\Rightarrow P(A) = \dfrac{33}{100}$.
- Gọi $B$ là biến cố *"Số chia hết cho $5$"*: có $\lfloor 100 / 5 \rfloor = 20$ số $\Rightarrow P(B) = \dfrac{20}{100}$.
- Biến cố giao $AB$ (*"Chia hết cho cả $3$ và $5$, tức chia hết cho $15$"*): $AB = \{15; 30; 45; 60; 75; 90\}$, có $\lfloor 100 / 15 \rfloor = 6$ số $\Rightarrow P(AB) = \dfrac{6}{100}$.
- Áp dụng công thức cộng:
  $$P(A \cup B) = \frac{33}{100} + \frac{20}{100} - \frac{6}{100} = \frac{47}{100} = 0{,}47$$
- **Đáp số:** `0,47`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Kết hợp Công thức cộng và Tổ hợp chọn $2$ học sinh)
Một lớp học có $25$ học sinh, trong đó có $15$ bạn thích môn Toán, $12$ bạn thích môn Tiếng Anh và $4$ bạn **không thích cả hai môn**. Chọn ngẫu nhiên đồng thời $2$ học sinh của lớp. Tính xác suất để cả $2$ học sinh được chọn đều **chỉ thích đúng $1$ môn** (chỉ thích Toán hoặc chỉ thích Tiếng Anh).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- **Bước 1 — Dùng công thức cộng tìm số bạn thích đúng $1$ môn:**
  + Số học sinh thích ít nhất $1$ trong $2$ môn là: $n(A \cup B) = 25 - 4 = 21$.
  + Số học sinh thích **cả hai môn**: $n(AB) = n(A) + n(B) - n(A \cup B) = 15 + 12 - 21 = 6$.
  + Số học sinh **chỉ thích Toán**: $15 - 6 = 9$ bạn.
  + Số học sinh **chỉ thích Tiếng Anh**: $12 - 6 = 6$ bạn.
  + Tổng số học sinh **chỉ thích đúng $1$ môn** là $9 + 6 = 15$ bạn.
- **Bước 2 — Tính xác suất chọn $2$ học sinh:**
  + Không gian mẫu: $n(\Omega) = C_{25}^2 = 300$.
  + Số cách chọn $2$ học sinh từ $15$ bạn chỉ thích đúng $1$ môn là: $C_{15}^2 = 105$.
  + Xác suất cần tìm:
    $$P = \frac{105}{300} = 0{,}35$$
- **Đáp số:** `0,35`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 02
```text
Bạn là gia sư Toán 11 hỗ trợ tôi tự ôn Bài 29 – Dạng 02: Công thức cộng tổng quát (Toán 11 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: tôi có tìm đúng số phần tử giao P(AB) trước khi dùng công thức cộng không, và ở Câu 4 có tách đúng số bạn "chỉ thích 1 môn" thay vì nhầm sang "ít nhất 1 môn" không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: trong Câu 3, nếu đổi đề thành "chia hết cho 4 hoặc chia hết cho 6" trên tập {1..100} thì có bao nhiêu số thuộc biến cố giao?
```
