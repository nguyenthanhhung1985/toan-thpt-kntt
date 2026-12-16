# 🔹 Bài 21 (Lớp 11) – Dạng 01: Phương trình mũ (Cơ bản, Lôgarit hóa & Đặt ẩn phụ)

> **Mục tiêu:** Nhận diện nhanh phương pháp giải phương trình mũ theo từng cấu trúc (đưa về cùng cơ số, lôgarit hóa hai vế, đặt ẩn phụ $t = a^x$), kiểm soát chặt điều kiện $t > 0$ và xử lý bài toán tăng trưởng thực tế.

---

## 1. Bảng phương pháp giải chuẩn Phương trình mũ ($a > 0,\; a \ne 1$)

| Dạng phương trình | Điều kiện có nghiệm & Công thức giải | Ghi chú quan trọng |
|---|---|---|
| **Cơ bản:** $a^x = b$ | • Nếu $b \le 0$: **Vô nghiệm**<br>• Nếu $b > 0$: $x = \log_a b$ | Luôn nhớ $a^x > 0,\; \forall x \in \mathbb{R}$. |
| **Cùng cơ số:** $a^{f(x)} = a^{g(x)}$ | $\Leftrightarrow f(x) = g(x)$ | Kiểm tra thêm điều kiện xác định của $f(x), g(x)$ (nếu có căn/mẫu). |
| **Khác cơ số:** $a^{f(x)} = b^{g(x)}$ | Lấy $\log_a$ hai vế: $f(x) = g(x)\cdot \log_a b$ | Rất hay xuất hiện nhân tử chung $(x - x_0)$ sau khi lấy lôgarit. |
| **Đặt ẩn phụ:** $A\cdot a^{2x} + B\cdot a^x + C = 0$ | Đặt **$t = a^x > 0$** $\Rightarrow At^2 + Bt + C = 0$ | **Chỉ nhận nghiệm $t > 0$**, loại nghiệm $t \le 0$. |

**Quy tắc Vi-ét cho phương trình $A\cdot a^{2x} + B\cdot a^x + C = 0$:**
- Để phương trình có **2 nghiệm thực phân biệt** $x_1, x_2$, phương trình ẩn $t$ phải có **2 nghiệm dương phân biệt** ($0 < t_1 < t_2$):
  $$\Delta > 0,\quad S = -\frac{B}{A} > 0,\quad P = \frac{C}{A} > 0$$
- Khi đó $t_1 \cdot t_2 = a^{x_1}\cdot a^{x_2} = a^{x_1 + x_2} = P \Rightarrow x_1 + x_2 = \log_a P$.

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Quên điều kiện dương $t = a^x > 0$ khi đặt ẩn phụ:** Giải ra $t = -1$ vẫn thay $2^x = -1$, hoặc tìm tham số $m$ để phương trình có 2 nghiệm phân biệt chỉ đặt $\Delta > 0$ mà quên $S > 0, P > 0$.
2. **Nhầm $a^{x_1 + x_2}$ thành $t_1 + t_2$:** Tích hai nghiệm $t_1 \cdot t_2$ mới cho ta **tổng** $x_1 + x_2$, chứ không phải $t_1 + t_2$.
3. **Biến đổi nhầm $2^{x+2}$ thành $2\cdot 2^x$:** Đúng phải là $2^{x+2} = 2^2 \cdot 2^x = 4 \cdot 2^x$.

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Đưa về cùng cơ số)
Giải phương trình $2^{x^2 - 3x + 2} = 4$. Tính **tổng bình phương** các nghiệm của phương trình.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Đưa vế phải về cơ số $2$: $4 = 2^2$.
- Phương trình trở thành:
  $$2^{x^2 - 3x + 2} = 2^2 \Leftrightarrow x^2 - 3x + 2 = 2 \Leftrightarrow x^2 - 3x = 0 \Leftrightarrow \left[\begin{array}{l} x = 0 \\ x = 3 \end{array}\right.$$
- Tổng bình phương các nghiệm là: $0^2 + 3^2 = 9$.
- **Đáp số:** `9` *(Bẫy: vội cộng $0 + 3 = 3$ mà quên đọc chữ "tổng bình phương").*

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy lôgarit hóa hai vế khác cơ số)
Cho phương trình $3^{x^2 - 5x + 6} = 5^{x - 2}$. Biết tổng tất cả các nghiệm thực của phương trình viết được dưới dạng $S = a + \log_3 b$ (với $a, b$ là các số nguyên dương). Tính giá trị của $a + b$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Lấy lôgarit cơ số $3$ hai vế của phương trình:
  $$\log_3\left(3^{x^2 - 5x + 6}\right) = \log_3\left(5^{x - 2}\right) \Leftrightarrow x^2 - 5x + 6 = (x - 2)\log_3 5$$
- Phân tích $x^2 - 5x + 6 = (x - 2)(x - 3)$ và chuyển vế đặt nhân tử chung $(x - 2)$:
  $$(x - 2)(x - 3 - \log_3 5) = 0 \Leftrightarrow \left[\begin{array}{l} x = 2 \\ x = 3 + \log_3 5 \end{array}\right.$$
- Tổng hai nghiệm là: $S = 2 + (3 + \log_3 5) = 5 + \log_3 5$.
- Suy ra $a = 5$, $b = 5 \Rightarrow a + b = 10$.
- **Đáp số:** `10`

</details>

---

### 🟠 Câu 3 (Mức 3 — Thực tế / Tăng trưởng quần thể vi khuẩn)
Một quần thể vi khuẩn ban đầu có $400$ con, số lượng vi khuẩn sau $t$ giờ ($t \ge 0$) được mô hình hóa theo công thức:
$$N(t) = 400 \cdot 3^{\frac{t}{2}}$$
Hỏi sau bao nhiêu giờ kể từ thời điểm ban đầu thì số lượng vi khuẩn trong quần thể đạt đúng $32\,400$ con?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Theo đề bài, ta giải phương trình $N(t) = 32\,400$:
  $$400 \cdot 3^{\frac{t}{2}} = 32\,400 \Leftrightarrow 3^{\frac{t}{2}} = \frac{32\,400}{400} = 81 = 3^4$$
- Suy ra $\dfrac{t}{2} = 4 \Leftrightarrow t = 8$ (giờ).
- **Đáp số:** `8`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Đặt ẩn phụ chứa tham số $m$)
Có bao nhiêu giá trị **nguyên** của tham số $m \in [-10; 10]$ để phương trình:
$$4^x - 2^{x + 2} + m = 0$$
có hai nghiệm thực phân biệt?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Viết lại phương trình: $\left(2^x\right)^2 - 4 \cdot 2^x + m = 0$.
- Đặt $t = 2^x$ (**điều kiện $t > 0$**). Mỗi giá trị $t > 0$ cho đúng một nghiệm $x = \log_2 t$.
- Phương trình trở thành: $t^2 - 4t + m = 0$ $(*)$.
- Để phương trình ban đầu có $2$ nghiệm $x$ phân biệt thì $(*)$ phải có **$2$ nghiệm dương phân biệt** ($0 < t_1 < t_2$):
  $$\begin{cases} \Delta' = (-2)^2 - m > 0 \\ S = 4 > 0 \text{ (luôn đúng)} \\ P = m > 0 \end{cases} \Leftrightarrow \begin{cases} m < 4 \\ m > 0 \end{cases} \Leftrightarrow 0 < m < 4$$
- Vì $m \in \mathbb{Z}$ và $m \in [-10; 10]$ nên $m \in \{1; 2; 3\}$. Có $3$ giá trị thỏa mãn.
- **Đáp số:** `3` *(Bẫy: quên $P = m > 0$ sẽ lấy cả các số âm từ $-10$ đến $0$).*

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 01
```text
Bạn là gia sư Toán 11 hỗ trợ tôi tự ôn Bài 21 – Dạng 01: Phương trình mũ (Toán 11 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: tôi có biến đổi đúng $a^{x+k} = a^k \cdot a^x$ không, có đặt đủ điều kiện $t = a^x > 0$ khi giải ẩn phụ và tìm tham số không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy ra thêm 1 phương trình mũ có chứa (2 + √3)^x + (2 - √3)^x = 14 để tôi luyện kỹ năng đặt ẩn phụ nghịch đảo t + 1/t.
```
