# 🔹 Bài 4 (Lớp 12) – Dạng 01: Nhận diện đồ thị & Xác định dấu các hệ số $a, b, c, d$

> **Mục tiêu:** Đọc nhanh dấu của các hệ số $a, b, c, d$ trong $3$ hàm số cơ bản (bậc ba, phân thức $1/1$, phân thức $2/1$) từ hình dáng nhánh cuối, giao điểm với trục $Oy$, vị trí $2$ điểm cực trị và các đường tiệm cận (`Bài 1.23` SGK).

---

## 1. Bảng quy tắc đọc dấu hệ số từ Đồ thị

| Loại hàm số | Dấu $a$ / Nhánh cuối | Giao $Oy$ & Tiệm cận | Dấu các hệ số còn lại ($b, c$) |
|---|---|---|---|
| **Bậc ba:** $y = ax^3 + bx^2 + cx + d$ | • Nhánh phải **đi lên**: $a > 0$<br>• Nhánh phải **đi xuống**: $a < 0$ | Giao $Oy$ tại $(0; d)$:<br>• Trên $Ox \Rightarrow d > 0$<br>• Dưới $Ox \Rightarrow d < 0$ | Từ $2$ cực trị $x_1, x_2$ (nghiệm $3ax^2 + 2bx + c = 0$):<br>• $x_1 + x_2 = -\dfrac{2b}{3a}$<br>• $x_1 \cdot x_2 = \dfrac{c}{3a}$ |
| **Phân thức $1/1$:** $y = \dfrac{ax + b}{x + c}$ | TCĐ: $x = -c$<br>TCN: $y = a$ | Giao $Oy$: $\left(0; \dfrac{b}{c}\right)$<br>Giao $Ox$: $\left(-\dfrac{b}{a}; 0\right)$ | Đồng biến trên từng khoảng $\Leftrightarrow ac - b > 0$; nghịch biến $\Leftrightarrow ac - b < 0$. |
| **Phân thức $2/1$:** $y = \dfrac{ax^2 + bx + c}{mx + n}$ | Tách $y = px + q + \dfrac{r}{mx + n}$ | TCĐ: $x = -\dfrac{n}{m}$<br>TCX: $y = px + q$ | Thay tọa độ $1$ điểm thuộc đồ thị vào $y = px + q + \dfrac{r}{mx+n}$ để tìm hệ số dư $r$ cực nhanh! |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Quên chia dấu $a$ khi suy ra dấu của $b$ và $c$ ở hàm bậc ba:** Ví dụ khi $a < 0$ và $x_1 + x_2 = -\frac{2b}{3a} > 0$: vì mẫu $3a < 0$ và có dấu trừ phía trước nên $\frac{-2b}{3a} > 0 \Rightarrow b > 0$ (rất dễ nhầm dấu!).
2. **Đọc nhầm tiệm cận đứng của $y = \dfrac{ax + b}{x + c}$ là $x = c$:** Đúng phải là **$x = -c$**!
3. **Không nhận ra hàm bậc $3$ có $2$ cực trị tại $x_1, x_2$ suy ra ngay $y' = 3a(x - x_1)(x - x_2)$:** Dùng tích này sẽ tìm ra $b, c$ theo $a$ chỉ trong $1$ dòng thay vì lập hệ $4$ ẩn!

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Đọc dấu $a, b, c, d$ của hàm bậc ba — Bài 1.23 SGK)
Cho hàm số bậc ba $y = ax^3 + bx^2 + cx + d$ ($a \ne 0$) có đồ thị thỏa mãn: nhánh ngoài cùng bên phải đi xuống ($\lim_{x \to +\infty} y = -\infty$), đồ thị cắt trục tung $Oy$ tại điểm có tung độ dương, và hàm số có hai điểm cực trị đều dương ($0 < x_1 < x_2$). Hỏi trong $4$ hệ số $a, b, c, d$, có bao nhiêu hệ số mang dấu **dương** ($> 0$)?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Nhánh bên phải đi xuống ($\lim_{x \to +\infty} y = -\infty$) $\Rightarrow \mathbf{a < 0}$.
- Đồ thị cắt trục tung $Oy$ tại điểm $(0; d)$ có tung độ dương $\Rightarrow \mathbf{d > 0}$ ($1$ hệ số dương).
- Hàm số có $2$ điểm cực trị $0 < x_1 < x_2$ là hai nghiệm của $y' = 3ax^2 + 2bx + c = 0$. Áp dụng định lí Vi-ét:
  + $x_1 + x_2 = -\dfrac{2b}{3a} > 0$. Vì $a < 0$ nên $-3a > 0$, suy ra $2b > 0 \Rightarrow \mathbf{b > 0}$ ($2$ hệ số dương).
  + $x_1 \cdot x_2 = \dfrac{c}{3a} > 0$. Vì $a < 0$ nên $3a < 0$, suy ra $\mathbf{c < 0}$.
- Vậy có $2$ hệ số dương là $b$ và $d$.
- **Đáp số:** `2` *(Bẫy: quên để ý $a < 0$ khi xét dấu $b$ và $c$).*

</details>

---

### 🟡 Câu 2 (Mức 2 — Xác định hàm phân thức $1/1$ từ tiệm cận và giao điểm)
Cho hàm số $y = \dfrac{ax + b}{x + c}$ có đồ thị nhận đường thẳng $x = 2$ làm tiệm cận đứng, đường thẳng $y = -3$ làm tiệm cận ngang và đi qua điểm $A(0; 1)$. Tính tổng $a + b + c$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Tiệm cận đứng là $x = -c = 2 \Rightarrow c = -2$.
- Tiệm cận ngang là $y = \dfrac{a}{1} = a = -3 \Rightarrow a = -3$.
- Đồ thị đi qua $A(0; 1)$, thay $x = 0, y = 1$ vào hàm số:
  $$1 = \frac{a\cdot 0 + b}{0 + c} = \frac{b}{-2} \Rightarrow b = -2$$
- Kiểm tra lại $y = \dfrac{-3x - 2}{x - 2}$ có $ac - b = (-3)(-2) - (-2) = 8 \ne 0$ (thỏa mãn không suy biến).
- Vậy $a + b + c = -3 + (-2) + (-2) = -7$.
- **Đáp số:** `-7`

</details>

---

### 🟠 Câu 3 (Mức 3 — Xác định hàm phân thức $2/1$ từ tiệm cận xiên — Bài 1.22 SGK)
Cho hàm số $y = \dfrac{ax^2 + bx + c}{x - 1}$ có đường tiệm cận xiên là đường thẳng $y = 2x + 3$ và đồ thị đi qua điểm $M(2; 9)$. Tính giá trị biểu thức $a + b + c$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Vì đồ thị hàm số có tiệm cận xiên là $y = 2x + 3$ và tiệm cận đứng là $x = 1$, ta viết hàm số dưới dạng:
  $$y = 2x + 3 + \frac{r}{x - 1}\quad (r \ne 0)$$
- Do đồ thị đi qua điểm $M(2; 9)$, thay $x = 2,\; y = 9$:
  $$9 = 2\cdot 2 + 3 + \frac{r}{2 - 1} \Leftrightarrow 9 = 7 + r \Leftrightarrow r = 2$$
- Quy đồng mẫu số để đưa về dạng ban đầu:
  $$y = \frac{(2x + 3)(x - 1) + 2}{x - 1} = \frac{2x^2 + x - 3 + 2}{x - 1} = \frac{2x^2 + x - 1}{x - 1}$$
- Suy ra $a = 2,\; b = 1,\; c = -1 \Rightarrow a + b + c = 2 + 1 + (-1) = 2$.
- **Đáp số:** `2`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Tìm hàm bậc ba khi biết $2$ điểm cực trị)
Cho hàm số $y = ax^3 + bx^2 + cx + d$ ($a \ne 0$) có đồ thị đạt cực đại tại điểm $A(0; 4)$ và đạt cực tiểu tại điểm $B(2; 0)$. Tính giá trị biểu thức $P = a + 2b + 3c + 4d$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Ta có $y' = 3ax^2 + 2bx + c$.
- Vì đồ thị đạt cực trị tại $x = 0$ và $x = 2$ nên $y'(0) = 0$ và $y'(2) = 0$:
  + $y'(0) = c = 0$.
  + Hoặc viết nhanh: $y' = 3a \cdot x(x - 2) = 3ax^2 - 6ax \Rightarrow 2b = -6a \Leftrightarrow b = -3a$.
- Đồ thị đi qua $A(0; 4) \Rightarrow y(0) = d = 4$.
- Đồ thị đi qua $B(2; 0) \Rightarrow y(2) = 8a + 4b + 2c + d = 0$. Thay $b = -3a,\; c = 0,\; d = 4$:
  $$8a + 4(-3a) + 0 + 4 = 0 \Leftrightarrow -4a + 4 = 0 \Leftrightarrow a = 1 \Rightarrow b = -3$$
- Hàm số cần tìm là $y = x^3 - 3x^2 + 4$.
- Giá trị biểu thức: $P = 1 + 2(-3) + 3(0) + 4(4) = 1 - 6 + 0 + 16 = 11$.
- **Đáp số:** `11`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 01
```text
Bạn là gia sư Toán 12 hỗ trợ tôi tự ôn Bài 4 – Dạng 01: Nhận diện đồ thị & Dấu hệ số (Toán 12 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: ở Câu 1 tôi có chia đúng cho dấu của hệ số a < 0 khi dùng Vi-ét xét dấu b, c không, và ở Câu 3 có viết đúng dạng y = (2x+3) + r/(x-1) trước khi quy đồng không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: trong Câu 1, nếu đổi giả thiết thành "hàm số có hai điểm cực trị trái dấu nhau (x₁ < 0 < x₂)" và vẫn giữ a < 0 thì hệ số c mang dấu gì?
```
