# 🔹 Bài 1 (Lớp 12) – Dạng 03: Hàm chứa căn thức & Bài toán tham số $m$ đơn điệu

> **Mục tiêu:** Thành thạo xét chiều biến thiên hàm căn thức (`Bài 1.4a` SGK) và giải chuẩn xác bài toán tìm tham số $m$ để hàm bậc ba đơn điệu trên $\mathbb{R}$ (`Bài 1.5` SBT), hàm phân thức $1/1$ đơn điệu trên khoảng cho trước $(a; b)$ và điều kiện vị trí hai điểm cực trị.

---

## 1. Bảng điều kiện chuẩn Tham số $m$ đơn điệu

| Bài toán tìm $m$ | Điều kiện tương đương chuẩn xác | Bẫy chết người cần tránh |
|---|---|---|
| **$y = ax^3 + bx^2 + cx + d$ đồng biến trên $\mathbb{R}$** ($a > 0$) | $y' = 3ax^2 + 2bx + c \ge 0,\; \forall x \in \mathbb{R} \Leftrightarrow \mathbf{\Delta_{y'} \le 0}$ | **Phải có dấu `=`** ở $\Delta_{y'} \le 0$! Nếu $a$ chứa $m$, phải xét thêm $a = 0$. |
| **$y = \dfrac{ax + b}{cx + d}$ ($c \ne 0$) đồng biến trên khoảng $K$** | $\begin{cases} ad - bc \mathbf{>} 0\text{ (chặt!)} \\ \text{Tiệm cận đứng } x = -\dfrac{d}{c} \notin K \end{cases}$ | **1.** Không có dấu `=` ở $ad - bc > 0$.<br>**2.** Quên điều kiện tiệm cận đứng nằm ngoài $K$! |
| **Nghịch biến trên $K$** với $y = \dfrac{ax + b}{cx + d}$ | $\begin{cases} ad - bc \mathbf{<} 0 \\ -\dfrac{d}{c} \notin K \end{cases}$ | Nếu $K = (2; +\infty)$ thì $-\dfrac{d}{c} \notin (2; +\infty) \Leftrightarrow -\dfrac{d}{c} \mathbf{\le 2}$ (lấy cả dấu `= 2`!). |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Với hàm phân thức $1/1$, đặt $ad - bc \le 0$ (có dấu `=`):** Nếu tử số đạo hàm bằng $0$ thì $y$ biến thành hàm hằng (không tăng, không giảm), vi phạm tính đơn điệu!
2. **Với khoảng mở $K = (2; +\infty)$, đặt sai $m < 2$ thay vì $m \le 2$:** Nếu tiệm cận đứng $x = m = 2$, điểm $2$ vẫn không thuộc khoảng mở $(2; +\infty)$, nên $m = 2$ (nếu thỏa mãn tử $y'$) vẫn chấp nhận được!
3. **Với hàm căn thức $y = \sqrt{4 - x^2}$ (`Bài 1.4a` SGK):** Quên tìm tập xác định $D = [-2; 2]$ trước khi giải bất phương trình $y' > 0$, dẫn đến kết luận khoảng $(-\infty; 0)$!

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Hàm căn thức — Bài 1.4a SGK)
Cho hàm số $y = \sqrt{4 - x^2}$. Biết khoảng đồng biến lớn nhất của hàm số có dạng $(a; b)$. Tính độ dài khoảng đó (tức $b - a$).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Tập xác định: $4 - x^2 \ge 0 \Leftrightarrow -2 \le x \le 2 \Rightarrow D = [-2; 2]$.
- Với $x \in (-2; 2)$, đạo hàm là:
  $$y' = \frac{(4 - x^2)'}{2\sqrt{4 - x^2}} = \frac{-x}{\sqrt{4 - x^2}}$$
- Hàm số đồng biến khi $y' > 0 \Leftrightarrow -x > 0 \Leftrightarrow x < 0$.
- Kết hợp với khoảng $(-2; 2)$, hàm số đồng biến trên khoảng $(-2; 0)$, nên $a = -2,\; b = 0$.
- Độ dài khoảng đồng biến: $b - a = 0 - (-2) = 2$.
- **Đáp số:** `2` *(Bẫy: quên tập xác định $[-2; 2]$).*

</details>

---

### 🟡 Câu 2 (Mức 2 — Tham số $m$ hàm bậc ba đồng biến trên $\mathbb{R}$ — Bài 1.5 SBT)
Có bao nhiêu giá trị **nguyên** của tham số $m$ để hàm số $y = x^3 + mx^2 + 3x + 2$ đồng biến trên $\mathbb{R}$?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Tập xác định: $D = \mathbb{R}$. Đạo hàm: $y' = 3x^2 + 2mx + 3$.
- Hàm số đồng biến trên $\mathbb{R}$ khi và chỉ khi $y' \ge 0,\; \forall x \in \mathbb{R}$ (và $y' = 0$ chỉ tại hữu hạn điểm).
- Vì hệ số $a = 3 > 0$, điều kiện tương đương là:
  $$\Delta' = m^2 - 3 \cdot 3 \le 0 \Leftrightarrow m^2 \le 9 \Leftrightarrow -3 \le m \le 3$$
- Các giá trị nguyên của $m$ là $\{-3; -2; -1; 0; 1; 2; 3\}$. Có $7$ giá trị.
- **Đáp số:** `7` *(Bẫy: quên dấu `=` ở $\Delta' \le 0$ chỉ lấy từ $-2$ đến $2$ ra `5`).*

</details>

---

### 🟠 Câu 3 (Mức 3 — Gài bẫy Tham số $m$ hàm phân thức trên khoảng $(2; +\infty)$)
Có bao nhiêu giá trị **nguyên** của tham số $m \in [-10; 10]$ để hàm số $y = \dfrac{mx - 4}{x - m}$ **nghịch biến trên khoảng $(2; +\infty)$**?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Tập xác định: $D = \mathbb{R} \setminus \{m\}$. Đạo hàm:
  $$y' = \frac{m(-m) - (-4)\cdot 1}{(x - m)^2} = \frac{-m^2 + 4}{(x - m)^2}$$
- Hàm số nghịch biến trên khoảng $(2; +\infty)$ khi và chỉ khi đồng thời thỏa $2$ điều kiện:
  $$\begin{cases} -m^2 + 4 < 0 \\ m \notin (2; +\infty) \end{cases} \Leftrightarrow \begin{cases} m < -2 \text{ hoặc } m > 2 \\ m \le 2 \end{cases} \Leftrightarrow m < -2$$
- Trong đoạn $[-10; 10]$, các giá trị nguyên thỏa $m < -2$ là $m \in \{-10; -9; -8; -7; -6; -5; -4; -3\}$. Có $8$ giá trị nguyên.
- **Đáp số:** `8` *(Bẫy: quên điều kiện tiệm cận đứng $m \le 2$ sẽ lấy thêm $m \in \{3; \dots; 10\}$).*

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Vị trí hai điểm cực trị hàm bậc ba chứa tham số $m$)
Có bao nhiêu giá trị **nguyên** của tham số $m$ để hàm số $y = \dfrac{1}{3}x^3 - mx^2 + (m^2 - 4)x + 1$ có hai điểm cực trị đều nằm trong khoảng $(-3; 5)$?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Đạo hàm: $y' = x^2 - 2mx + m^2 - 4 = (x - m)^2 - 4$.
- Cho $y' = 0 \Leftrightarrow (x - m)^2 = 4 \Leftrightarrow x - m = \pm 2 \Leftrightarrow x_1 = m - 2$ và $x_2 = m + 2$.
- Vì $x_1 < x_2$ với mọi $m$, hàm số luôn có đúng $2$ điểm cực trị $x_1 = m - 2$ và $x_2 = m + 2$.
- Yêu cầu hai điểm cực trị đều thuộc khoảng $(-3; 5)$:
  $$-3 < m - 2 < m + 2 < 5 \Leftrightarrow \begin{cases} m - 2 > -3 \\ m + 2 < 5 \end{cases} \Leftrightarrow \begin{cases} m > -1 \\ m < 3 \end{cases} \Leftrightarrow -1 < m < 3$$
- Các giá trị nguyên của $m$ thỏa mãn là $m \in \{0; 1; 2\}$. Có $3$ giá trị nguyên.
- **Đáp số:** `3`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 03
```text
Bạn là gia sư Toán 12 hỗ trợ tôi tự ôn Bài 1 – Dạng 03: Hàm căn & Tham số m (Toán 12 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: ở Câu 2 tôi có lấy đủ dấu "=" cho Δ' ≤ 0 không, và ở Câu 3 có kiểm tra cả 2 điều kiện (tử đạo hàm < 0 VÀ tiệm cận đứng nằm ngoài khoảng (2; +∞)) không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: trong Câu 3, nếu đổi điều kiện thành "nghịch biến trên khoảng (-∞; 2)" với m ∈ [-10; 10] thì có bao nhiêu giá trị nguyên của m thỏa mãn?
```
