# 🔹 Bài 4 (Lớp 12) – Dạng 02: Tâm đối xứng của đồ thị & Tính chất tiếp tuyến tại tâm

> **Mục tiêu:** Tìm nhanh và chính xác **tâm đối xứng $I(x_0; y_0)$** của cả $3$ loại đồ thị (bậc ba, phân thức $1/1$, phân thức $2/1$), hiểu ý nghĩa tiếp tuyến tại điểm uốn và vận dụng tính chất đối xứng tâm tính tổng giá trị hàm số.

---

## 1. Bảng công thức chuẩn Tâm đối xứng $I(x_0; y_0)$

| Loại đồ thị hàm số | Cách tìm Tâm đối xứng $I(x_0; y_0)$ | Tính chất vàng hay ra thi |
|---|---|---|
| **Hàm bậc ba:** $y = ax^3 + bx^2 + cx + d$ | Là **điểm uốn**: giải **$y'' = 0$** $\Rightarrow x_0 = -\dfrac{b}{3a}$, rồi tính $y_0 = y(x_0)$. | • $I$ là trung điểm của $2$ điểm cực trị (nếu có).<br>• Tiếp tuyến tại $I$ có hệ số góc cực trị ($\min$ nếu $a > 0$, $\max$ nếu $a < 0$). |
| **Phân thức $1/1$:** $y = \dfrac{ax + b}{cx + d}$ | Là **giao điểm của TCĐ và TCN**: $I\left(-\dfrac{d}{c};\; \dfrac{a}{c}\right)$. | Đồ thị cũng nhận $2$ đường phân giác của góc tạo bởi TCĐ và TCN làm trục đối xứng! |
| **Phân thức $2/1$:** $y = px + q + \dfrac{r}{mx + n}$ | Là **giao điểm của TCĐ và TCX**: $x_0 = -\dfrac{n}{m}$, thay $x_0$ vào TCX tìm **$y_0 = p x_0 + q$**! | $I$ cũng là trung điểm đoạn nối $2$ điểm cực trị của đồ thị phân thức $2/1$. |

**Công thức đối xứng tâm $I(x_0; y_0)$:** Nếu $a + b = 2x_0$ thì **$f(a) + f(b) = 2y_0$**!

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Ở hàm phân thức $2/1$, lấy nhầm tung độ $y_0 = q$ (hệ số tự do của TCX):** Sai! Phải thay $x_0$ của tiệm cận đứng vào phương trình TCX $y = px + q$ mới ra $y_0$.
2. **Với hàm bậc ba, nhầm hoành độ tâm đối xứng thành nghiệm của $y' = 0$:** Phải giải đạo hàm cấp hai **$y'' = 0$** (tức $x_0 = -\dfrac{b}{3a}$, không phải $-\dfrac{b}{2a}$!).
3. **Tính nhầm $f(x_1) + f(x_2) = y_0$** khi áp dụng đối xứng tâm (đúng phải là **$2y_0$**, vì trung điểm của $A(x_1; y_1)$ và $B(x_2; y_2)$ là $I$ nên $\frac{y_1+y_2}{2} = y_0 \Rightarrow y_1+y_2 = 2y_0$!).

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Tâm đối xứng của hàm bậc ba)
Gọi $I(x_0; y_0)$ là tâm đối xứng của đồ thị hàm số $y = x^3 - 6x^2 + 9x + 1$. Tính tổng $x_0 + y_0$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Tính đạo hàm cấp một và cấp hai:
  + $y' = 3x^2 - 12x + 9$
  + $y'' = 6x - 12$
- Hoành độ tâm đối xứng (điểm uốn) là nghiệm của $y'' = 0$: $6x - 12 = 0 \Leftrightarrow x_0 = 2$.
- Thay $x_0 = 2$ vào hàm số tìm tung độ: $y_0 = 2^3 - 6\cdot 2^2 + 9\cdot 2 + 1 = 8 - 24 + 18 + 1 = 3$.
- Vậy $I(2; 3)$, suy ra $x_0 + y_0 = 2 + 3 = 5$.
- **Đáp số:** `5`

</details>

---

### 🟡 Câu 2 (Mức 2 — Tâm đối xứng của hàm phân thức $2/1$)
Đồ thị hàm số $y = \dfrac{x^2 - 2x + 5}{x + 1}$ có tâm đối xứng là điểm $I(x_0; y_0)$. Tính tổng $x_0 + y_0$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Chia đa thức $(x^2 - 2x + 5)$ cho $(x + 1)$:
  $$x^2 - 2x + 5 = (x + 1)(x - 3) + 8 \Rightarrow y = x - 3 + \frac{8}{x + 1}$$
- Đồ thị có tiệm cận đứng là $x = -1$ và tiệm cận xiên là $y = x - 3$.
- Tâm đối xứng $I$ là giao điểm của hai đường tiệm cận này:
  + $x_0 = -1$.
  + Thay $x_0 = -1$ vào phương trình tiệm cận xiên: $y_0 = -1 - 3 = -4$.
- Vậy $I(-1; -4)$, suy ra $x_0 + y_0 = -1 + (-4) = -5$.
- **Đáp số:** `-5` *(Bẫy: vội lấy $y_0 = -3$).*

</details>

---

### 🟠 Câu 3 (Mức 3 — Tiếp tuyến tại tâm đối xứng của đồ thị hàm bậc ba)
Cho hàm số $y = x^3 - 3x^2 + 5x + 2$ có đồ thị $(C)$. Viết phương trình tiếp tuyến của $(C)$ tại tâm đối xứng $I$ của đồ thị, biết phương trình tiếp tuyến có dạng $y = kx + m$. Tính tổng $k + m$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Tìm tâm đối xứng $I(x_0; y_0)$:
  + $y' = 3x^2 - 6x + 5$;\qquad $y'' = 6x - 6 = 0 \Leftrightarrow x_0 = 1$.
  + $y_0 = y(1) = 1 - 3 + 5 + 2 = 5 \Rightarrow I(1; 5)$.
- Hệ số góc tiếp tuyến của $(C)$ tại $I(1; 5)$ là:
  $$k = y'(1) = 3\cdot 1^2 - 6\cdot 1 + 5 = 2$$
- Phương trình tiếp tuyến tại $I(1; 5)$:
  $$y = 2(x - 1) + 5 \Leftrightarrow y = 2x + 3$$
- Suy ra $k = 2$ và $m = 3$, nên $k + m = 2 + 3 = 5$.
- **Đáp số:** `5`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Dùng tâm đối xứng tính $f(a) + f(b)$)
Cho hàm số $y = f(x) = x^3 - 3x^2 + 6x - 1$. Biết hai số thực $a, b$ thỏa mãn điều kiện $a + b = 2$. Tính giá trị biểu thức $S = f(a) + f(b)$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Tìm tâm đối xứng $I(x_0; y_0)$ của đồ thị hàm số $f(x)$:
  + $f'(x) = 3x^2 - 6x + 6$;\qquad $f''(x) = 6x - 6 = 0 \Leftrightarrow x_0 = 1$.
  + $y_0 = f(1) = 1 - 3 + 6 - 1 = 3 \Rightarrow I(1; 3)$.
- Vì đồ thị đối xứng qua tâm $I(1; 3)$ và $a + b = 2 = 2x_0$, hai điểm $A(a; f(a))$ và $B(b; f(b))$ trên đồ thị nhận $I$ làm trung điểm!
- Do đó $\dfrac{f(a) + f(b)}{2} = y_0 = 3 \Rightarrow S = f(a) + f(b) = 2 \cdot 3 = 6$.
- *(Kiểm chứng nhanh bằng cách thay đại $a = 0,\; b = 2$: $f(0) + f(2) = (-1) + (8 - 12 + 12 - 1) = -1 + 7 = 6$!)*
- **Đáp số:** `6`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 02
```text
Bạn là gia sư Toán 12 hỗ trợ tôi tự ôn Bài 4 – Dạng 02: Tâm đối xứng của đồ thị (Toán 12 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: ở Câu 2 tôi có thay đúng x₀ vào đường tiệm cận xiên để tìm y₀ không, và ở Câu 4 có nhớ nhân đôi tung độ tâm đối xứng (2y₀) khi tính f(a) + f(b) không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: trong Câu 3, tiếp tuyến tại tâm đối xứng I có hệ số góc k = 2 mang tính chất đặc biệt gì so với mọi tiếp tuyến khác của đồ thị (C)?
```
