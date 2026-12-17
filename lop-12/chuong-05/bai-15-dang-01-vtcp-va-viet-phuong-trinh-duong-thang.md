# 🔹 Bài 15 (Lớp 12) – Dạng 01: Vectơ chỉ phương & Viết phương trình tham số, chính tắc của đường thẳng

> **Mục tiêu:** Đọc chính xác điểm đi qua và vectơ chỉ phương (VTCP) từ phương trình tham số hoặc chính tắc (kể cả khi bị đảo dấu trên tử như $\dfrac{3 - y}{4}$), và viết chuẩn phương trình đường thẳng qua $2$ điểm, vuông góc với mặt phẳng hoặc là **giao tuyến của hai mặt phẳng**.

---

## 1. Bảng công thức chuẩn Phương trình Đường thẳng $d$

Đi qua điểm $M_0(x_0; y_0; z_0)$ và có VTCP $\vec{u} = (a; b; c) \ne \vec{0}$:

| Dạng phương trình / Cách lập | Công thức chuẩn | Lưu ý quan trọng |
|---|---|---|
| **Phương trình tham số** | $\begin{cases} x = x_0 + at \\ y = y_0 + bt \\ z = z_0 + ct \end{cases}\ (t \in \mathbb{R})$ | Cột hằng số tự do là điểm đi qua; cột hệ số của $t$ là VTCP! |
| **Phương trình chính tắc** *(khi $abc \ne 0$)* | $\dfrac{x - x_0}{a} = \dfrac{y - y_0}{b} = \dfrac{z - z_0}{c}$ | Nếu tử viết ngược $(x_0 - x)$ thì phải **đổi dấu cả mẫu** $\dfrac{x - x_0}{-a}$! |
| **Qua $A$ và $B$** | $\vec{u} = \overrightarrow{AB}$ | Lấy điểm đi qua là $A$ hoặc $B$. |
| **Qua $A$ và $\perp (P)$** | $\vec{u} = \vec{n}_P = (A; B; C)$ | VTPT của mặt phẳng chính là VTCP của đường thẳng vuông góc với nó! |
| **Là giao tuyến của $(P)$ và $(Q)$** | $\vec{u} = \left[\vec{n}_P,\; \vec{n}_Q\right]$ | Cho $x = x_0$ (hoặc $y = 0, z = 0$) thế vào hệ $2$ mặt phẳng để tìm $1$ điểm đi qua. |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Đọc nhầm VTCP khi tử bị đảo dấu:** Ví dụ $\dfrac{3 - y}{4}$ phải đổi thành $\dfrac{y - 3}{-4}$, nên tung độ của VTCP là **$-4$** (không phải $+4$!) và tung độ điểm đi qua là **$+3$** (không phải $-3$!).
2. **Viết phương trình chính tắc khi VTCP có một tọa độ bằng $0$:** Cấm tuyệt đối chia cho $0$! Khi đó bắt buộc viết ở dạng **tham số**.
3. **Khi tìm giao tuyến $(P) \cap (Q)$:** Lấy nhầm điểm $M$ không thỏa mãn đồng thời cả hai phương trình $(P)$ và $(Q)$.

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Gài bẫy đọc nhầm điểm & VTCP bị đảo dấu)
Trong không gian $Oxyz$, cho đường thẳng $d: \dfrac{x - 1}{2} = \dfrac{3 - y}{4} = \dfrac{z + 2}{-1}$. Gọi $\vec{u} = (2; b; c)$ là một vectơ chỉ phương của $d$ và $M(x_0; 3; z_0)$ là điểm thuộc $d$ làm cả ba tỉ số đều bằng $0$. Tính giá trị biểu thức $T = b + c + x_0 + z_0$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Đưa phương trình chính tắc về dạng chuẩn $(x - x_0),\; (y - y_0),\; (z - z_0)$ ở trên tử:
  $$\frac{x - 1}{2} = \frac{y - 3}{-4} = \frac{z - (-2)}{-1}$$
- Đọc chính xác VTCP và điểm đi qua:
  + $\vec{u} = (2; -4; -1) \Rightarrow b = -4,\; c = -1$.
  + $M(1; 3; -2) \Rightarrow x_0 = 1,\; z_0 = -2$.
- Vậy $T = -4 + (-1) + 1 + (-2) = -6$.
- **Đáp số:** `-6` *(Bẫy: quên đổi dấu mẫu của $\dfrac{3 - y}{4}$ thành $-4$).*

</details>

---

### 🟡 Câu 2 (Mức 2 — Đường thẳng qua $A$ vuông góc mặt phẳng $(P)$ cắt $(Oxy)$)
Trong không gian $Oxyz$, cho điểm $A(1; -2; 3)$ và mặt phẳng $(P): 2x - 3y + z - 7 = 0$. Đường thẳng $d$ đi qua $A$ và vuông góc với $(P)$ cắt mặt phẳng $(Oxy)$ tại điểm $B(a; b; 0)$. Tính tổng $a + b$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Vì $d \perp (P)$ nên $d$ nhận VTPT $\vec{n}_P = (2; -3; 1)$ của $(P)$ làm vectơ chỉ phương.
- Phương trình tham số của đường thẳng $d$ đi qua $A(1; -2; 3)$:
  $$\begin{cases} x = 1 + 2t \\ y = -2 - 3t \\ z = 3 + t \end{cases}$$
- Điểm $B(a; b; 0) = d \cap (Oxy)$ ứng với $z = 0 \Leftrightarrow 3 + t = 0 \Leftrightarrow t = -3$.
- Thay $t = -3$ vào tìm $a, b$:
  + $a = 1 + 2(-3) = -5$.
  + $b = -2 - 3(-3) = 7$.
- Tổng $a + b = -5 + 7 = 2$.
- **Đáp số:** `2`

</details>

---

### 🟠 Câu 3 (Mức 3 — Đường thẳng là giao tuyến của hai mặt phẳng)
Trong không gian $Oxyz$, cho hai mặt phẳng $(P): x + y - z - 2 = 0$ và $(Q): 2x - y + 3z - 1 = 0$. Biết đường thẳng giao tuyến $\Delta$ của $(P)$ và $(Q)$ đi qua điểm $M(1; m; n)$ và có một vectơ chỉ phương là $\vec{u} = (2; b; c)$. Tính giá trị biểu thức $T = m + n + b + c$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- **Tìm điểm $M(1; m; n) \in (P) \cap (Q)$:** Thay $x = 1$ vào hệ phương trình hai mặt phẳng:
  $$\begin{cases} 1 + m - n - 2 = 0 \\ 2\cdot 1 - m + 3n - 1 = 0 \end{cases} \Leftrightarrow \begin{cases} m - n = 1 \\ -m + 3n = -1 \end{cases} \Leftrightarrow \begin{cases} 2n = 0 \Rightarrow n = 0 \\ m = 1 \end{cases}$$
- **Tìm VTCP $\vec{u}$ của giao tuyến:** $\vec{u} = \left[\vec{n}_P,\; \vec{n}_Q\right]$ với $\vec{n}_P = (1; 1; -1)$ và $\vec{n}_Q = (2; -1; 3)$:
  $$\vec{u} = \big(1\cdot 3 - (-1)(-1);\; (-1)\cdot 2 - 1\cdot 3;\; 1(-1) - 1\cdot 2\big) = (2; -5; -3)$$
- Suy ra $b = -5,\; c = -3 \Rightarrow T = 1 + 0 + (-5) + (-3) = -7$.
- **Đáp số:** `-7`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Đường thẳng qua trọng tâm $G$ và vuông góc mặt phẳng $(ABC)$)
Trong không gian $Oxyz$, cho tam giác $ABC$ có $A(1; 2; 0)$, $B(2; 1; 2)$ và $C(3; 3; 1)$. Đường thẳng $d$ đi qua trọng tâm $G(x_0; y_0; z_0)$ của tam giác $ABC$ và vuông góc với mặt phẳng $(ABC)$ có phương trình chính tắc dạng $\dfrac{x - x_0}{a} = \dfrac{y - y_0}{b} = \dfrac{z - z_0}{1}$. Tính tổng $a + b + x_0 + y_0 + z_0$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Tìm trọng tâm $G$ của $\triangle ABC$:
  $$G\left(\frac{1 + 2 + 3}{3};\; \frac{2 + 1 + 3}{3};\; \frac{0 + 2 + 1}{3}\right) = (2; 2; 1) \Rightarrow x_0 = 2,\; y_0 = 2,\; z_0 = 1$$
- Tìm VTPT của $(ABC)$ (cũng chính là VTCP của đường thẳng $d \perp (ABC)$):
  + $\overrightarrow{AB} = (1; -1; 2)$,\qquad $\overrightarrow{AC} = (2; 1; 1)$.
  + $\left[\overrightarrow{AB}, \overrightarrow{AC}\right] = (-1 - 2;\; 4 - 1;\; 1 + 2) = (-3; 3; 3) = 3(-1; 1; 1)$.
- Để cao độ VTCP bằng $1$, ta chọn $\vec{u} = (-1; 1; 1) \Rightarrow a = -1,\; b = 1$.
- Vậy $a + b + x_0 + y_0 + z_0 = -1 + 1 + 2 + 2 + 1 = 5$.
- **Đáp số:** `5`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 01
```text
Bạn là gia sư Toán 12 hỗ trợ tôi tự ôn Bài 15 – Dạng 01: VTCP & Phương trình đường thẳng (Toán 12 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: ở Câu 1 tôi có đổi đúng dấu tử và mẫu của phân số (3 - y)/4 không, và ở Câu 3 có giải đúng tọa độ giao điểm M thuộc cả (P) và (Q) lẫn tích có hướng [n_P, n_Q] không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: đường thẳng đi qua hai điểm A(1; 2; 3) và B(1; 2; -5) có viết được dưới dạng phương trình chính tắc không và viết phương trình tham số của nó như thế nào?
```
