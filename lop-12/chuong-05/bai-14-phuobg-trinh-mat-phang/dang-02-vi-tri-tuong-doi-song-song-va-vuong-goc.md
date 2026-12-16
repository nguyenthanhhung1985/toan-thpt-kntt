# 🔹 Bài 14 (Lớp 12) – Dạng 02: Vị trí tương đối hai mặt phẳng (Song song, Trùng nhau & Vuông góc)

> **Mục tiêu:** Thành thạo điều kiện đại số nhận biết $(P) \parallel (Q)$, $(P) \equiv (Q)$, $(P) \perp (Q)$, biết viết nhanh phương trình mặt phẳng đi qua một điểm $M$ và song song với $(P)$ hoặc vuông góc đồng thời với hai mặt phẳng cắt nhau.

---

## 1. Bảng điều kiện chuẩn Vị trí tương đối của $(P)$ và $(Q)$

Cho $(P): A_1 x + B_1 y + C_1 z + D_1 = 0$ (VTPT $\vec{n}_1$) và $(Q): A_2 x + B_2 y + C_2 z + D_2 = 0$ (VTPT $\vec{n}_2$):

| Vị trí tương đối | Điều kiện đại số chuẩn | Cách viết nhanh PT mặt phẳng $(P)$ |
|---|---|---|
| **Song song:** $(P) \parallel (Q)$ | $\vec{n}_1 = k\vec{n}_2$ **VÀ $D_1 \ne kD_2$**<br>*(tỉ lệ $\frac{A_1}{A_2} = \frac{B_1}{B_2} = \frac{C_1}{C_2} \ne \frac{D_1}{D_2}$)* | $(P) \parallel (Q)$ thì giữ nguyên $(A; B; C)$:<br>$(P): A_2 x + B_2 y + C_2 z + D = 0$ ($D \ne D_2$). |
| **Trùng nhau:** $(P) \equiv (Q)$ | $\vec{n}_1 = k\vec{n}_2$ **VÀ $D_1 = kD_2$** | Phải kiểm tra $D_1 \ne kD_2$ kẻo bị lừa song song hóa ra trùng! |
| **Vuông góc:** $(P) \perp (Q)$ | **$\vec{n}_1 \cdot \vec{n}_2 = 0 \Leftrightarrow A_1 A_2 + B_1 B_2 + C_1 C_2 = 0$** | • Qua $A, B$ và $\perp (Q)$: $\vec{n}_P = \left[\overrightarrow{AB},\; \vec{n}_Q\right]$.<br>• Qua $M$ và $\perp (Q), (R)$: $\vec{n}_P = \left[\vec{n}_Q,\; \vec{n}_R\right]$. |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Khi xét $(P) \parallel (Q)$, quên kiểm tra điều kiện $D_1 \ne k D_2$:** Nếu $D_1 = k D_2$ thì hai mặt phẳng **trùng nhau**, không phải song song!
2. **Nhầm lẫn $2$ điều kiện vuông góc và song song:** Hai mặt phẳng vuông góc khi $\vec{n}_1 \cdot \vec{n}_2 = 0$ (tích vô hướng bằng $0$); song song khi hai VTPT cùng phương ($\vec{n}_1 = k\vec{n}_2$).
3. **Khi $(P)$ qua $A, B$ và $\perp (Q)$:** Quên rằng vừa có $\overrightarrow{AB}$ nằm trong $(P)$ (tức $\vec{n}_P \perp \overrightarrow{AB}$) vừa có $\vec{n}_P \perp \vec{n}_Q$, nên phải lấy **tích có hướng** $\left[\overrightarrow{AB},\; \vec{n}_Q\right]$.

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Mặt phẳng song song đi qua $1$ điểm)
Trong không gian $Oxyz$, cho hai mặt phẳng $(P): 2x - y + 3z - 4 = 0$ và $(Q): 4x + my + nz + k = 0$. Biết $(P)$ song song với $(Q)$ và mặt phẳng $(Q)$ đi qua điểm $M(1; 0; 2)$. Tính giá trị biểu thức $T = m + n + k$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Vì $(P) \parallel (Q)$ nên hai VTPT cùng phương:
  $$\frac{4}{2} = \frac{m}{-1} = \frac{n}{3} \Rightarrow \frac{m}{-1} = 2 \Rightarrow m = -2;\qquad \frac{n}{3} = 2 \Rightarrow n = 6$$
- Phương trình $(Q)$ trở thành $4x - 2y + 6z + k = 0$. Do $M(1; 0; 2) \in (Q)$:
  $$4\cdot 1 - 2\cdot 0 + 6\cdot 2 + k = 0 \Leftrightarrow 16 + k = 0 \Leftrightarrow k = -16$$
- Kiểm tra điều kiện không trùng: $\dfrac{k}{-4} = \dfrac{-16}{-4} = 4 \ne 2$ (thỏa mãn $(P) \parallel (Q)$).
- Vậy $T = m + n + k = -2 + 6 + (-16) = -12$.
- **Đáp số:** `-12`

</details>

---

### 🟡 Câu 2 (Mức 2 — Điều kiện hai mặt phẳng vuông góc chứa tham số $m$)
Trong không gian $Oxyz$, cho hai mặt phẳng $(P): (m - 1)x + 2y - z + 3 = 0$ và $(Q): 2x + my + 6z - 1 = 0$. Tìm giá trị của tham số $m$ để hai mặt phẳng $(P)$ và $(Q)$ **vuông góc** với nhau.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Hai mặt phẳng có VTPT lần lượt là $\vec{n}_P = (m - 1;\; 2;\; -1)$ và $\vec{n}_Q = (2;\; m;\; 6)$.
- Điều kiện $(P) \perp (Q) \Leftrightarrow \vec{n}_P \cdot \vec{n}_Q = 0$:
  $$2(m - 1) + 2\cdot m + (-1)\cdot 6 = 0 \Leftrightarrow 2m - 2 + 2m - 6 = 0 \Leftrightarrow 4m = 8 \Leftrightarrow m = 2$$
- **Đáp số:** `2`

</details>

---

### 🟠 Câu 3 (Mức 3 — Mặt phẳng qua $2$ điểm $A, B$ và vuông góc mặt phẳng $(Q)$)
Trong không gian $Oxyz$, cho hai điểm $A(1; 0; 2)$, $B(2; 1; 0)$ và mặt phẳng $(Q): x + 2y + z - 5 = 0$. Mặt phẳng $(P)$ đi qua hai điểm $A, B$ và vuông góc với $(Q)$ có phương trình tổng quát dạng $ax + by + cz - 7 = 0$. Tính tổng $a + b + c$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Mặt phẳng $(P)$ chứa $\overrightarrow{AB} = (1; 1; -2)$ và vuông góc với $(Q)$ (có $\vec{n}_Q = (1; 2; 1)$), nên $(P)$ có cặp vectơ chỉ phương là $\overrightarrow{AB}$ và $\vec{n}_Q$.
- VTPT của $(P)$ là tích có hướng $\vec{n}_P = \left[\overrightarrow{AB},\; \vec{n}_Q\right]$:
  + Hoành độ: $1\cdot 1 - (-2)\cdot 2 = 5$.
  + Tung độ: $(-2)\cdot 1 - 1\cdot 1 = -3$.
  + Cao độ: $1\cdot 2 - 1\cdot 1 = 1$.
  $\Rightarrow \vec{n}_P = (5; -3; 1)$.
- Phương trình $(P)$ đi qua $A(1; 0; 2)$:
  $$5(x - 1) - 3(y - 0) + 1(z - 2) = 0 \Leftrightarrow 5x - 3y + z - 7 = 0$$
- Suy ra $a = 5,\; b = -3,\; c = 1 \Rightarrow a + b + c = 5 - 3 + 1 = 3$.
- **Đáp số:** `3`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Mặt phẳng đi qua $M$ và vuông góc đồng thời với hai mặt phẳng)
Trong không gian $Oxyz$, mặt phẳng $(P)$ đi qua điểm $M(1; -2; 3)$ và vuông góc với cả hai mặt phẳng $(Q): 2x + y - z + 1 = 0$ và $(R): x - y + 2z - 4 = 0$ có phương trình dạng $x + by + cz + d = 0$. Tính giá trị biểu thức $T = b + c + d$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Hai mặt phẳng $(Q)$ và $(R)$ có VTPT lần lượt là $\vec{n}_Q = (2; 1; -1)$ và $\vec{n}_R = (1; -1; 2)$.
- Vì $(P) \perp (Q)$ và $(P) \perp (R)$ nên $\vec{n}_P \perp \vec{n}_Q$ và $\vec{n}_P \perp \vec{n}_R$, do đó:
  $$\vec{n}_P = \left[\vec{n}_Q,\; \vec{n}_R\right] = \big(1\cdot 2 - (-1)(-1);\; (-1)\cdot 1 - 2\cdot 2;\; 2(-1) - 1\cdot 1\big) = (1; -5; -3)$$
- Viết phương trình $(P)$ đi qua $M(1; -2; 3)$ với $\vec{n}_P = (1; -5; -3)$:
  $$1(x - 1) - 5(y + 2) - 3(z - 3) = 0 \Leftrightarrow x - 5y - 3z - 2 = 0$$
- Suy ra $b = -5,\; c = -3,\; d = -2 \Rightarrow T = -5 + (-3) + (-2) = -10$.
- **Đáp số:** `-10`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 02
```text
Bạn là gia sư Toán 12 hỗ trợ tôi tự ôn Bài 14 – Dạng 02: Vị trí tương đối hai mặt phẳng (Toán 12 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: ở Câu 1 tôi có kiểm tra điều kiện D₁ ≠ k·D₂ để loại trường hợp trùng nhau không, và ở Câu 3, 4 có tính đúng tích có hướng để tìm VTPT của (P) không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: trong Câu 3, nếu biết điểm M(1; 0; 2) và muốn viết phương trình mặt phẳng song song với (Oxy) đi qua M thì phương trình là gì và VTPT của nó bằng bao nhiêu?
```
