# 🔹 Bài 8 (Lớp 12) – Dạng 01: Biểu thức tọa độ cộng, trừ, nhân số, Trung điểm, Trọng tâm & Thẳng hàng

> **Mục tiêu:** Thành thạo tính toán tọa độ tổ hợp tuyến tính $k\vec{a} + l\vec{b}$, công thức trung điểm đoạn thẳng, trọng tâm tam giác, **trọng tâm tứ diện** và điều kiện $3$ điểm thẳng hàng trong không gian $Oxyz$.

---

## 1. Bảng công thức Tọa độ chuẩn

Cho $\vec{a} = (x_1; y_1; z_1)$, $\vec{b} = (x_2; y_2; z_2)$ và các điểm $A, B, C, D$:

| Phép toán / Đối tượng | Công thức tọa độ chuẩn | Lưu ý quan trọng |
|---|---|---|
| **Tổng, hiệu & nhân số** | $k\vec{a} \pm l\vec{b} = (kx_1 \pm lx_2;\; ky_1 \pm ly_2;\; kz_1 \pm lz_2)$ | Luôn nhân hệ số $k, l$ vào cả $3$ thành phần trước khi cộng trừ! |
| **Trung điểm $M$ của $AB$** | $M\left(\dfrac{x_A + x_B}{2};\; \dfrac{y_A + y_B}{2};\; \dfrac{z_A + z_B}{2}\right)$ | Tìm $B$ khi biết $A, M$: **$B = 2M - A$**. |
| **Trọng tâm $G$ của $\triangle ABC$** | $G\left(\dfrac{x_A + x_B + x_C}{3};\; \dfrac{y_A + y_B + y_C}{3};\; \dfrac{z_A + z_B + z_C}{3}\right)$ | Tìm $C$ khi biết $A, B, G$: **$C = 3G - A - B$**. |
| **Trọng tâm $G$ của tứ diện $ABCD$** | $G\left(\dfrac{x_A + x_B + x_C + x_D}{4};\; \dots;\; \dots\right)$ | Chia cho **$4$** (không phải $3$!). |
| **$A, B, C$ thẳng hàng** | $\overrightarrow{AC} = k\overrightarrow{AB} \Leftrightarrow \dfrac{x_C - x_A}{x_B - x_A} = \dfrac{y_C - y_A}{y_B - y_A} = \dfrac{z_C - z_A}{z_B - z_A}$ | Nếu một thành phần mẫu bằng $0$ thì tử tương ứng cũng phải bằng $0$! |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Tìm tọa độ đỉnh $C$ từ trọng tâm $G$ lại dùng $\frac{A + B + G}{3}$:** Sai! Phải là $C = 3G - A - B$.
2. **Quên chia $4$ khi tính trọng tâm tứ diện $ABCD$:** Rất nhiều học sinh quen tay chia cho $3$ như tam giác.
3. **Khi kiểm tra $3$ điểm thẳng hàng bằng tỉ lệ $\dfrac{x_2}{x_1} = \dfrac{y_2}{y_1} = \dfrac{z_2}{z_1}$:** Bị chia cho $0$ nếu có tọa độ bằng $0$ (an toàn nhất là đặt $\overrightarrow{AC} = k\overrightarrow{AB}$ rồi giải từng thành phần!).

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Tổ hợp các phép toán vectơ)
Trong không gian $Oxyz$, cho ba vectơ $\vec{a} = (1; -2; 3)$, $\vec{b} = (2; 0; -1)$ và $\vec{c} = (-3; 4; 2)$. Biết vectơ $\vec{u} = 2\vec{a} - 3\vec{b} + \vec{c}$ có tọa độ là $(x; y; z)$. Tính giá trị biểu thức $x + 2y - z$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Tính tọa độ từng vectơ thành phần:
  + $2\vec{a} = (2; -4; 6)$
  + $-3\vec{b} = (-6; 0; 3)$
  + $\vec{c} = (-3; 4; 2)$
- Cộng lại theo từng tọa độ:
  $$\vec{u} = (2 - 6 - 3;\; -4 + 0 + 4;\; 6 + 3 + 2) = (-7; 0; 11)$$
- Suy ra $x = -7,\; y = 0,\; z = 11 \Rightarrow x + 2y - z = -7 + 0 - 11 = -18$.
- **Đáp số:** `-18`

</details>

---

### 🟡 Câu 2 (Mức 2 — Tìm ngược đỉnh $C$ từ trọng tâm $G$ của tam giác)
Trong không gian $Oxyz$, cho tam giác $ABC$ có $A(1; -2; 4)$, $B(3; 5; -1)$ và trọng tâm $G(2; 1; 3)$. Gọi tọa độ đỉnh $C$ là $(x_C; y_C; z_C)$. Tính tổng $x_C + y_C + z_C$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Áp dụng công thức trọng tâm $G = \dfrac{A + B + C}{3} \Rightarrow C = 3G - A - B$:
  $$\begin{cases} x_C = 3\cdot 2 - 1 - 3 = 2 \\ y_C = 3\cdot 1 - (-2) - 5 = 0 \\ z_C = 3\cdot 3 - 4 - (-1) = 6 \end{cases} \Rightarrow C(2; 0; 6)$$
- Tổng các tọa độ của $C$: $x_C + y_C + z_C = 2 + 0 + 6 = 8$.
- **Đáp số:** `8`

</details>

---

### 🟠 Câu 3 (Mức 3 — Điều kiện $3$ điểm thẳng hàng trong $Oxyz$)
Trong không gian $Oxyz$, cho ba điểm $A(1; 2; -1)$, $B(3; 5; 1)$ và $C(7; m; n)$. Tìm giá trị biểu thức $m + n$ để ba điểm $A, B, C$ thẳng hàng.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Tính tọa độ hai vectơ:
  + $\overrightarrow{AB} = (3 - 1;\; 5 - 2;\; 1 - (-1)) = (2; 3; 2)$.
  + $\overrightarrow{AC} = (7 - 1;\; m - 2;\; n + 1) = (6;\; m - 2;\; n + 1)$.
- Ba điểm $A, B, C$ thẳng hàng $\Leftrightarrow \overrightarrow{AC} = k\overrightarrow{AB}$:
  $$\begin{cases} 6 = 2k \Rightarrow k = 3 \\ m - 2 = 3k = 9 \Rightarrow m = 11 \\ n + 1 = 2k = 6 \Rightarrow n = 5 \end{cases}$$
- Vậy $m + n = 11 + 5 = 16$.
- **Đáp số:** `16`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Tọa độ trọng tâm tứ diện $ABCD$)
Trong không gian $Oxyz$, cho tứ diện $ABCD$ có $A(1; 0; 2)$, $B(3; -2; 4)$, $C(0; 5; -1)$ và $D(4; 1; 7)$. Gọi $G(a; b; c)$ là trọng tâm của tứ diện $ABCD$ (trung điểm đoạn nối trung điểm $AB$ và trung điểm $CD$). Tính tổng $a + b + c$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- **Cách 1 (Công thức trọng tâm tứ diện):** $G = \dfrac{A + B + C + D}{4}$:
  $$\begin{cases} a = \dfrac{1 + 3 + 0 + 4}{4} = \dfrac{8}{4} = 2 \\ b = \dfrac{0 + (-2) + 5 + 1}{4} = \dfrac{4}{4} = 1 \\ c = \dfrac{2 + 4 + (-1) + 7}{4} = \dfrac{12}{4} = 3 \end{cases} \Rightarrow G(2; 1; 3)$$
- **Cách 2 (Tính qua $2$ trung điểm):** Trung điểm $AB$ là $M(2; -1; 3)$, trung điểm $CD$ là $N(2; 3; 3)$, trung điểm $MN$ là $G(2; 1; 3)$.
- Vậy $a + b + c = 2 + 1 + 3 = 6$.
- **Đáp số:** `6`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 01
```text
Bạn là gia sư Toán 12 hỗ trợ tôi tự ôn Bài 8 – Dạng 01: Biểu thức tọa độ cộng trừ & Trọng tâm (Toán 12 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: ở Câu 2 tôi có tính đúng C = 3G - A - B không, và ở Câu 4 có nhớ chia cho 4 (thay vì 3) khi tìm trọng tâm tứ diện không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: nếu điểm A(1; 2; -1), B(1; 5; 1) và C(1; m; n) có cùng hoành độ bằng 1 thì khi kiểm tra thẳng hàng bằng tỉ lệ phân số sẽ gặp vướng mắc gì và xử lý ra sao?
```
