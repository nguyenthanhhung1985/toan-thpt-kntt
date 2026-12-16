# 🔹 Bài 14 (Lớp 12) – Dạng 01: Vectơ pháp tuyến, Tích có hướng & Viết phương trình mặt phẳng

> **Mục tiêu:** Đọc nhanh vectơ pháp tuyến (VTPT) từ phương trình mặt phẳng, dùng thành thạo **tích có hướng** $[\vec{a}, \vec{b}]$ khi biết cặp vectơ chỉ phương, viết nhanh phương trình mặt phẳng **theo đoạn chắn** và **mặt phẳng trung trực** của đoạn thẳng.

---

## 1. Bảng công thức chuẩn Phương trình Mặt phẳng $(P)$

| Dạng bài toán | Công thức / Cách lập chuẩn | Lưu ý quan trọng |
|---|---|---|
| **Tổng quát qua $M_0(x_0; y_0; z_0)$** có VTPT $\vec{n} = (A; B; C)$ | $A(x - x_0) + B(y - y_0) + C(z - z_0) = 0$ | Khai triển đưa về $Ax + By + Cz + D = 0$. |
| **Tích có hướng $2$ vectơ chỉ phương** $\vec{a} = (a_1; a_2; a_3),\; \vec{b} = (b_1; b_2; b_3)$ | $\vec{n} = [\vec{a}, \vec{b}] = \Big(\begin{vmatrix}a_2&a_3\\b_2&b_3\end{vmatrix};\; \begin{vmatrix}a_3&a_1\\b_3&b_1\end{vmatrix};\; \begin{vmatrix}a_1&a_2\\b_1&b_2\end{vmatrix}\Big)$ | **Mẹo nhớ thành phần giữa:** Che cột $2$, lấy chéo ngược $(a_3 b_1 - a_1 b_3)$! |
| **Theo đoạn chắn** qua $A(a;0;0), B(0;b;0), C(0;0;c)$ ($abc \ne 0$) | $$\frac{x}{a} + \frac{y}{b} + \frac{z}{c} = 1$$ | Chỉ áp dụng khi $3$ điểm nằm đúng trên $3$ trục $Ox, Oy, Oz$! |
| **Mặt phẳng trung trực đoạn $AB$** | Đi qua **trung điểm $I$** của $AB$ và nhận **$\overrightarrow{AB}$** làm VTPT. | Có thể rút gọn VTPT $\overrightarrow{AB}$ cho $k$ trước khi viết phương trình. |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Nhầm dấu thành phần tung độ $y$ khi tính tích có hướng $[\vec{a}, \vec{b}]$:** Thành phần $y$ có công thức $a_3 b_1 - a_1 b_3$ (ngược thứ tự với hai thành phần đầu và cuối!). *(Mẹo kiểm tra: sau khi tính $\vec{n}$, thử lại $\vec{n}\cdot \vec{a} = 0$ và $\vec{n}\cdot \vec{b} = 0$).*
2. **Dùng công thức đoạn chắn $\dfrac{x}{a} + \dfrac{y}{b} + \dfrac{z}{c} = 1$ rồi quên chuyển $1$ sang vế trái** (viết thành $+1 = 0$ thay vì $-1 = 0$).
3. **Ở mặt phẳng trung trực của $AB$:** Lấy nhầm điểm đi qua là $A$ hoặc $B$ thay vì **trung điểm $I$** của $AB$!

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Đọc VTPT và kiểm tra điểm thuộc mặt phẳng)
Trong không gian $Oxyz$, cho mặt phẳng $(P): 2x - 3y + z - 5 = 0$. Gọi $\vec{n} = (2; b; c)$ là một vectơ pháp tuyến của $(P)$ và điểm $M(1; m; 6)$ thuộc mặt phẳng $(P)$. Tính giá trị biểu thức $T = b + c + m$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Từ phương trình $(P): 2x - 3y + 1z - 5 = 0$, ta đọc được một VTPT là $\vec{n} = (2; -3; 1)$, nên $b = -3$ và $c = 1$.
- Do $M(1; m; 6) \in (P)$, thay tọa độ $M$ vào phương trình $(P)$:
  $$2\cdot 1 - 3m + 6 - 5 = 0 \Leftrightarrow 3 - 3m = 0 \Leftrightarrow m = 1$$
- Vậy $T = b + c + m = -3 + 1 + 1 = -1$.
- **Đáp số:** `-1`

</details>

---

### 🟡 Câu 2 (Mức 2 — Phương trình mặt phẳng theo đoạn chắn)
Trong không gian $Oxyz$, mặt phẳng $(P)$ đi qua ba điểm $A(3; 0; 0)$, $B(0; -2; 0)$ và $C(0; 0; 6)$ có phương trình tổng quát dạng $ax + by + cz - 6 = 0$. Tính giá trị biểu thức $a - b + c$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Vì $A, B, C$ lần lượt nằm trên $3$ trục $Ox, Oy, Oz$, phương trình đoạn chắn của $(P)$ là:
  $$\frac{x}{3} + \frac{y}{-2} + \frac{z}{6} = 1$$
- Quy đồng mẫu chung $6$ (nhân cả hai vế với $6$ và chuyển $6$ sang vế trái):
  $$2x - 3y + z - 6 = 0$$
- Đối chiếu với $ax + by + cz - 6 = 0$, ta được $a = 2,\; b = -3,\; c = 1$.
- Vậy $a - b + c = 2 - (-3) + 1 = 6$.
- **Đáp số:** `6`

</details>

---

### 🟠 Câu 3 (Mức 3 — Tích có hướng viết phương trình mặt phẳng qua $3$ điểm bất kỳ)
Trong không gian $Oxyz$, mặt phẳng $(ABC)$ đi qua ba điểm $A(1; 2; 0)$, $B(2; 3; -1)$ và $C(0; 4; 2)$ có phương trình tổng quát dạng $ax + by + cz - 2 = 0$. Tính tổng $a + b + c$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Tính cặp vectơ chỉ phương của $(ABC)$:
  + $\overrightarrow{AB} = (2 - 1;\; 3 - 2;\; -1 - 0) = (1; 1; -1)$.
  + $\overrightarrow{AC} = (0 - 1;\; 4 - 2;\; 2 - 0) = (-1; 2; 2)$.
- Tính tích có hướng tìm VTPT $\vec{n} = \left[\overrightarrow{AB},\; \overrightarrow{AC}\right]$:
  + Hoành độ: $1\cdot 2 - (-1)\cdot 2 = 4$.
  + Tung độ: $(-1)(-1) - 1\cdot 2 = 1 - 2 = -1$.
  + Cao độ: $1\cdot 2 - 1(-1) = 3$.
  $\Rightarrow \vec{n} = (4; -1; 3)$. *(Kiểm tra: $4 - 1 - 3 = 0$ và $-4 - 2 + 6 = 0$, chuẩn!)*.
- Phương trình $(ABC)$ đi qua $A(1; 2; 0)$:
  $$4(x - 1) - 1(y - 2) + 3(z - 0) = 0 \Leftrightarrow 4x - y + 3z - 2 = 0$$
- Suy ra $a = 4,\; b = -1,\; c = 3 \Rightarrow a + b + c = 4 - 1 + 3 = 6$.
- **Đáp số:** `6`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Mặt phẳng trung trực của đoạn thẳng $AB$)
Trong không gian $Oxyz$, cho hai điểm $A(1; -2; 3)$ và $B(5; 4; -1)$. Mặt phẳng trung trực $(P)$ của đoạn thẳng $AB$ có phương trình dạng $2x + by + cz + d = 0$. Tính tổng $b + c + d$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Tìm trung điểm $I$ của $AB$: $I\left(\dfrac{1 + 5}{2};\; \dfrac{-2 + 4}{2};\; \dfrac{3 - 1}{2}\right) = (3; 1; 1)$.
- Tính vectơ pháp tuyến: $\overrightarrow{AB} = (4; 6; -4) = 2(2; 3; -2) \Rightarrow$ chọn VTPT gọn $\vec{n} = (2; 3; -2)$.
- Viết phương trình $(P)$ đi qua $I(3; 1; 1)$ với $\vec{n} = (2; 3; -2)$:
  $$2(x - 3) + 3(y - 1) - 2(z - 1) = 0 \Leftrightarrow 2x + 3y - 2z - 7 = 0$$
- Suy ra $b = 3,\; c = -2,\; d = -7$, nên $b + c + d = 3 + (-2) + (-7) = -6$.
- **Đáp số:** `-6`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 01
```text
Bạn là gia sư Toán 12 hỗ trợ tôi tự ôn Bài 14 – Dạng 01: VTPT & Phương trình mặt phẳng (Toán 12 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: ở Câu 3 tôi có tính đúng dấu thành phần tung độ của tích có hướng [AB, AC] và thử nhân vô hướng lại bằng 0 không, và ở Câu 4 có cho mặt phẳng trung trực đi qua trung điểm I thay vì đầu mút A, B không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: một mặt phẳng (P) có phương trình 2x - 3z + 6 = 0 (khuyết ẩn y) thì song song hoặc chứa trục tọa độ nào trong không gian Oxyz?
```
