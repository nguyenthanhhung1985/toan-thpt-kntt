# 🔹 Bài 12 (Lớp 12) – Dạng 03: Tìm tham số từ phương trình tích phân & Tích phân hàm ẩn

> **Mục tiêu:** Giải thành thạo các bài toán tìm tham số $m$, tìm cận $b$ từ một giá trị tích phân cho trước, tách mẫu biểu diễn tích phân về dạng $a + b\ln 2$, và dùng quy tắc đạo hàm tích $(x\cdot f(x))' = x f'(x) + f(x)$ để giải nhanh tích phân hàm ẩn.

---

## 1. Bảng kỹ năng xử lý Tham số & Hàm ẩn tích phân

| Dạng bài toán | Cách làm chuẩn | Lưu ý quan trọng |
|---|---|---|
| **Tìm $m$ hoặc cận $b$** từ $\int_a^b f(x)\,dx = k$ | Tính trực tiếp vế trái ra biểu thức theo $m$ (hoặc $b$), rồi giải phương trình $= k$. | Nếu đề cho điều kiện cận ($b > 0$ hoặc $b > a$) nhớ loại nghiệm không phù hợp! |
| **Đưa tích phân về dạng $a + b\ln 2$** | Chia đa thức tử cho mẫu, tách $\int_1^2 \left(Ax + B + \dfrac{r}{x}\right)\,dx$. | Lưu ý đồng nhất đúng các hệ số $a, b \in \mathbb{Z}$ (hoặc $\mathbb{Q}$). |
| **Tích phân hàm ẩn $x f'(x) + f(x)$** | Nhận diện đạo hàm tích: **$\big[x\cdot f(x)\big]' = x\cdot f'(x) + f(x)$** | $\Rightarrow \displaystyle\int_a^b \big[x f'(x) + f(x)\big]\,dx = \Big.\big[x\cdot f(x)\big]\Big|_a^b = b f(b) - a f(a)$! |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Khi tìm cận trên $b$ ($b > 0$) từ phương trình bậc hai:** Quên đối chiếu điều kiện $b > 0$ (ví dụ nhận nhầm cả $b = -1$).
2. **Thấy tích phân $\int_1^2 \dfrac{2x^2 + 3x + 4}{x}\,dx$ liền tách sai thành $\int (2x^2+3x+4) \cdot \int \frac{1}{x}$:** Tích phân **KHÔNG** có tính chất tích bằng tích hai tích phân! Bắt buộc phải chia từng hạng tử cho $x$.
3. **Ở Câu 4 hàm ẩn:** Không nhận ra $x f'(x) + f(x) = (x f(x))'$, dẫn đến bế tắc vì không biết công thức tường minh của $f(x)$.

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Tìm tham số $m$ từ phương trình tích phân)
Tìm giá trị thực của tham số $m$ thỏa mãn đẳng thức $\displaystyle\int_0^2 (3x^2 + 2mx - 1)\,dx = 14$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Tính tích phân vế trái theo tham số $m$:
  $$\int_0^2 (3x^2 + 2mx - 1)\,dx = \Big.\left(x^3 + mx^2 - x\right)\Big|_0^2 = (8 + 4m - 2) - 0 = 6 + 4m$$
- Theo đề bài:
  $$6 + 4m = 14 \Leftrightarrow 4m = 8 \Leftrightarrow m = 2$$
- **Đáp số:** `2`

</details>

---

### 🟡 Câu 2 (Mức 2 — Tìm cận trên $b > 0$ thỏa mãn tích phân)
Tìm số thực dương $b > 0$ sao cho $\displaystyle\int_0^b (2x - 4)\,dx = 5$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Tính tích phân vế trái theo cận $b$:
  $$\int_0^b (2x - 4)\,dx = \Big.\left(x^2 - 4x\right)\Big|_0^b = b^2 - 4b$$
- Giải phương trình $b^2 - 4b = 5$:
  $$b^2 - 4b - 5 = 0 \Leftrightarrow \left[\begin{array}{l} b = 5\text{ (nhận vì } > 0\text{)} \\ b = -1\text{ (loại vì } b > 0\text{)} \end{array}\right.$$
- **Đáp số:** `5`

</details>

---

### 🟠 Câu 3 (Mức 3 — Biểu diễn tích phân phân thức dạng $a + b\ln 2$)
Biết tích phân $I = \displaystyle\int_1^2 \frac{2x^2 + 3x + 4}{x}\,dx$ viết được dưới dạng $a + b\ln 2$ (với $a, b$ là các số nguyên). Tính tổng $a + b$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Chia từng hạng tử trên tử cho $x$ (trên $[1; 2]$ có $x > 0$):
  $$I = \int_1^2 \left(2x + 3 + \frac{4}{x}\right)\,dx = \Big.\left(x^2 + 3x + 4\ln x\right)\Big|_1^2$$
- Thế cận $x = 2$ và $x = 1$:
  $$I = (2^2 + 3\cdot 2 + 4\ln 2) - (1^2 + 3\cdot 1 + 4\ln 1) = (10 + 4\ln 2) - 4 = 6 + 4\ln 2$$
- Suy ra $a = 6$ và $b = 4$, nên $a + b = 6 + 4 = 10$.
- **Đáp số:** `10`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Tích phân hàm ẩn qua đạo hàm của tích $x\cdot f(x)$)
Cho hàm số $y = f(x)$ có đạo hàm liên tục trên đoạn $[1; 4]$, thỏa mãn $f(1) = 3$ và $f(4) = 7$. Tính giá trị của tích phân:
$$I = \int_1^4 \Big[x\cdot f'(x) + f(x) + 2x\Big]\,dx$$

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Nhận xét: Theo quy tắc đạo hàm của một tích $(u\cdot v)' = u'v + uv'$, ta có:
  $$\big(x \cdot f(x)\big)' = 1\cdot f(x) + x\cdot f'(x) = x\cdot f'(x) + f(x)$$
- Do đó $x\cdot f(x)$ chính là một nguyên hàm của $x\cdot f'(x) + f(x)$, còn $x^2$ là nguyên hàm của $2x$!
- Áp dụng công thức Newton–Leibniz:
  $$I = \Big.\big[x\cdot f(x) + x^2\big]\Big|_1^4 = \big(4\cdot f(4) + 4^2\big) - \big(1\cdot f(1) + 1^2\big)$$
- Thay $f(4) = 7$ và $f(1) = 3$:
  $$I = (4\cdot 7 + 16) - (1\cdot 3 + 1) = (28 + 16) - 4 = 44 - 4 = 40$$
- **Đáp số:** `40`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 03
```text
Bạn là gia sư Toán 12 hỗ trợ tôi tự ôn Bài 12 – Dạng 03: Tham số & Tích phân hàm ẩn (Toán 12 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: ở Câu 2 tôi có loại nghiệm âm b = -1 không, và ở Câu 4 có nhận ra biểu thức x·f'(x) + f(x) chính là đạo hàm của tích x·f(x) không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: bằng cách tương tự Câu 4, làm thế nào để tính ∫₁² [x²·f'(x) + 2x·f(x)]dx nếu biết f(1) = 5 và f(2) = 3?
```
