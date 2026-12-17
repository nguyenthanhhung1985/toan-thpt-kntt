# 🔹 Bài 15 (Lớp 12) – Dạng 03: Giao điểm $d \cap (P)$, Hình chiếu lên $d$ & Đường thẳng đặc biệt

> **Mục tiêu:** Thành thạo kỹ thuật **tham số hóa điểm theo $1$ ẩn $t$** trên đường thẳng $d$ để tìm giao điểm với mặt phẳng $(P)$, tìm **hình chiếu vuông góc** của điểm $M$ lên $d$, viết đường thẳng nằm trong $(P)$ vuông góc với $d$ và đường thẳng cắt đồng thời hai đường thẳng chéo nhau.

---

## 1. Bảng kỹ thuật chuẩn Tham số hóa điểm $H \in d$ theo $1$ ẩn $t$

| Bài toán | Tham số hóa & Phương trình giải $t$ | Lưu ý quan trọng |
|---|---|---|
| **Giao điểm $I = d \cap (P)$** | Đặt $I(x_0 + at;\; y_0 + bt;\; z_0 + ct)$, rồi thay vào phương trình $(P)$ tìm $t$. | Nếu PT bậc nhất ẩn $t$ có dạng $0\cdot t = c \ne 0 \Rightarrow d \parallel (P)$ (không có giao điểm). |
| **Hình chiếu vuông góc $H$ của $M$ lên $d$** | Đặt $H(x_0 + at;\; y_0 + bt;\; z_0 + ct) \in d$, giải **$\overrightarrow{MH} \cdot \vec{u}_d = 0$** | Từ $H$ suy ra ngay điểm đối xứng $M'$ của $M$ qua $d$: **$M' = 2H - M$**! |
| **$\Delta$ qua $M$, nằm trong $(P)$ và $\perp d$** | $\vec{u}_\Delta = \left[\vec{n}_P,\; \vec{u}_d\right]$ | Kiểm tra nhanh $\vec{u}_\Delta \cdot \vec{n}_P = 0$ và $\vec{u}_\Delta \cdot \vec{u}_d = 0$. |
| **$\Delta$ qua $A$, cắt cả $d_1$ và $d_2$** | Tham số hóa $B \in d_1$ (ẩn $t$) và $C \in d_2$ (ẩn $s$), giải điều kiện $A, B, C$ thẳng hàng ($\overrightarrow{AB} = k\overrightarrow{AC}$) | Hoặc viết PT mặt phẳng $(A, d_2)$ rồi tìm giao điểm $B = d_1 \cap (A, d_2)$! |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Khi tìm hình chiếu $H \in d$ của $M$:** Sau khi giải ra $t$, quên thay $t$ ngược lại vào phương trình tham số của $d$ để đọc ra $(x_H; y_H; z_H)$!
2. **Viết nhầm phương trình tham số từ phương trình chính tắc** để tham số hóa điểm (quên đổi dấu $y + 2$ thành $-2$).
3. **Khi tìm $\Delta$ cắt $d_1, d_2$ qua $A$:** Giải hệ $\overrightarrow{AB} = k\overrightarrow{AC}$ có $3$ ẩn $(t, s, k)$ bị rối, trong khi nếu tìm **mặt phẳng $(A, d_2)$** rồi lấy giao điểm $B = d_1 \cap (A, d_2)$ thì chỉ giải đúng $1$ phương trình bậc nhất!

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Tìm giao điểm của đường thẳng và mặt phẳng)
Trong không gian $Oxyz$, tìm tọa độ giao điểm $I(a; b; c)$ của đường thẳng $d: \dfrac{x - 1}{2} = \dfrac{y + 1}{-1} = \dfrac{z - 2}{3}$ và mặt phẳng $(P): x + 2y + z - 7 = 0$. Tính tổng $a + b + c$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Chuyển $d$ về dạng tham số: $I \in d \Rightarrow I(1 + 2t;\; -1 - t;\; 2 + 3t)$.
- Vì $I \in (P)$, thay tọa độ $I$ vào phương trình $(P)$:
  $$(1 + 2t) + 2(-1 - t) + (2 + 3t) - 7 = 0 \Leftrightarrow 3t - 6 = 0 \Leftrightarrow t = 2$$
- Thay $t = 2$ trở lại: $I(1 + 4;\; -1 - 2;\; 2 + 6) = (5; -3; 8)$.
- Vậy $a + b + c = 5 + (-3) + 8 = 10$.
- **Đáp số:** `10`

</details>

---

### 🟡 Câu 2 (Mức 2 — Tìm hình chiếu vuông góc $H$ của điểm $M$ lên đường thẳng $d$)
Trong không gian $Oxyz$, cho điểm $M(3; 5; 1)$ và đường thẳng $d: \dfrac{x - 1}{1} = \dfrac{y - 2}{2} = \dfrac{z + 1}{-1}$. Gọi $H(a; b; c)$ là hình chiếu vuông góc của $M$ lên đường thẳng $d$. Tính tổng $a + b + c$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Tham số hóa $H \in d$: $H(1 + t;\; 2 + 2t;\; -1 - t)$, với $\vec{u}_d = (1; 2; -1)$.
- Tính $\overrightarrow{MH} = (1 + t - 3;\; 2 + 2t - 5;\; -1 - t - 1) = (t - 2;\; 2t - 3;\; -t - 2)$.
- Do $MH \perp d \Leftrightarrow \overrightarrow{MH} \cdot \vec{u}_d = 0$:
  $$1(t - 2) + 2(2t - 3) + (-1)(-t - 2) = 0 \Leftrightarrow 6t - 6 = 0 \Leftrightarrow t = 1$$
- Thay $t = 1$ vào $H$: $H(2; 4; -2)$.
- Tổng $a + b + c = 2 + 4 + (-2) = 4$.
- **Đáp số:** `4`

</details>

---

### 🟠 Câu 3 (Mức 3 — Đường thẳng qua $M$, nằm trong $(P)$ và vuông góc với $d$)
Trong không gian $Oxyz$, cho điểm $M(1; -1; 2)$, mặt phẳng $(P): x + y - z + 2 = 0$ và đường thẳng $d: \dfrac{x}{2} = \dfrac{y - 1}{1} = \dfrac{z + 2}{1}$. Biết đường thẳng $\Delta$ đi qua $M$, nằm trong $(P)$ và vuông góc với $d$ có một vectơ chỉ phương là $\vec{u} = (a; b; -1)$. Tính tổng $a + b$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Kiểm tra $M(1; -1; 2) \in (P)$: $1 + (-1) - 2 + 2 = 0$ (đúng).
- Vì $\Delta \subset (P)$ nên VTCP $\vec{u}$ vuông góc với VTPT $\vec{n}_P = (1; 1; -1)$.
- Vì $\Delta \perp d$ nên $\vec{u}$ vuông góc với VTCP $\vec{u}_d = (2; 1; 1)$.
- Do đó $\vec{u}$ cùng phương với tích có hướng $\left[\vec{n}_P,\; \vec{u}_d\right]$:
  $$\left[\vec{n}_P,\; \vec{u}_d\right] = \big(1\cdot 1 - (-1)\cdot 1;\; (-1)\cdot 2 - 1\cdot 1;\; 1\cdot 1 - 1\cdot 2\big) = (2; -3; -1)$$
- Đối chiếu với $\vec{u} = (a; b; -1)$ (có cao độ bằng $-1$), suy ra $a = 2,\; b = -3$.
- Tổng $a + b = 2 + (-3) = -1$.
- **Đáp số:** `-1`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Đường thẳng qua $A$ cắt đồng thời $2$ đường thẳng chéo nhau $d_1, d_2$)
Trong không gian $Oxyz$, cho điểm $A(1; 0; 2)$ và hai đường thẳng chéo nhau:
$$d_1: \frac{x - 3}{1} = \frac{y - 4}{1} = \frac{z}{2},\qquad d_2: \frac{x}{2} = \frac{y + 2}{1} = \frac{z - 3}{1}$$
Đường thẳng $\Delta$ đi qua $A$, cắt cả $d_1$ và $d_2$ có một vectơ chỉ phương là $\vec{u} = (1; b; c)$. Tính tổng $b + c$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- **Cách nhanh nhất (Dùng mặt phẳng $(A, d_2)$):**
  + Đường thẳng $d_2$ đi qua điểm $C(0; -2; 3)$ và có VTCP $\vec{u}_2 = (2; 1; 1)$.
  + Ta có $\overrightarrow{CA} = (1; 2; -1)$. Mặt phẳng $(\alpha) = \text{mp}(A, d_2)$ có VTPT:
    $$\vec{n}_\alpha = \left[\overrightarrow{CA},\; \vec{u}_2\right] = \big(2 - (-1);\; -2 - 1;\; 1 - 4\big) = (3; -3; -3) \parallel (1; -1; -1)$$
  + Phương trình mặt phẳng $(\alpha)$ qua $A(1; 0; 2)$: $1(x - 1) - 1(y - 0) - 1(z - 2) = 0 \Leftrightarrow x - y - z + 1 = 0$.
- Vì $\Delta$ qua $A$ và cắt $d_2$ nên $\Delta \subset (\alpha)$. Do đó giao điểm $B = \Delta \cap d_1$ chính là giao điểm $d_1 \cap (\alpha)$!
- Tham số hóa $B \in d_1$: $B(3 + t;\; 4 + t;\; 2t)$. Thay vào phương trình $(\alpha)$:
  $$(3 + t) - (4 + t) - 2t + 1 = 0 \Leftrightarrow -2t = 0 \Leftrightarrow t = 0 \Rightarrow B(3; 4; 0)$$
- Khi đó VTCP của $\Delta$ là $\overrightarrow{AB} = (3 - 1;\; 4 - 0;\; 0 - 2) = (2; 4; -2) = 2(1; 2; -1)$.
- Đối chiếu với $\vec{u} = (1; b; c)$ suy ra $b = 2,\; c = -1 \Rightarrow b + c = 2 + (-1) = 1$.
- **Đáp số:** `1`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 03
```text
Bạn là gia sư Toán 12 hỗ trợ tôi tự ôn Bài 15 – Dạng 03: Giao điểm, Hình chiếu & Đường đặc biệt (Toán 12 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: ở Câu 2 tôi có thay đúng t = 1 lại vào d để tìm tọa độ H không, và ở Câu 4 có lập đúng mặt phẳng (A, d₂) rồi cắt với d₁ (hoặc giải hệ A, B, C thẳng hàng) không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: trong Câu 2, điểm đối xứng M' của M(3; 5; 1) qua đường thẳng d có tọa độ là bao nhiêu?
```
