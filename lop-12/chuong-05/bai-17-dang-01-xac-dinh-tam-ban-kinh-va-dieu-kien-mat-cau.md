# 🔹 Bài 17 (Lớp 12) – Dạng 01: Xác định Tâm, Bán kính & Điều kiện phương trình mặt cầu

> **Mục tiêu:** Đọc nhanh tọa độ tâm $I(a; b; c)$ và bán kính $R$ từ cả hai dạng phương trình mặt cầu (chính tắc và khai triển), luôn nhớ **chia hệ số bậc hai về $1$** trước khi đọc $a, b, c, d$, và giải chuẩn xác điều kiện $a^2 + b^2 + c^2 - d > 0$.

---

## 1. Bảng công thức chuẩn Phương trình Mặt cầu $(S)$

| Dạng phương trình | Tâm $I(a; b; c)$ & Điều kiện | Công thức Bán kính $R$ |
|---|---|---|
| **Chính tắc:** $(x - a)^2 + (y - b)^2 + (z - c)^2 = R^2$ | Tâm $I(a; b; c)$ *(đổi dấu số trong ngoặc)* | $R = \sqrt{\text{vế phải}}$ ($R > 0$) |
| **Khai triển:** $x^2 + y^2 + z^2 - 2ax - 2by - 2cz + d = 0$ | Chia hệ số của $x, y, z$ cho **$-2$** để lấy $a, b, c$.<br>Điều kiện mặt cầu: **$a^2 + b^2 + c^2 - d > 0$** *(chặt!)* | **$R = \sqrt{a^2 + b^2 + c^2 - d}$** |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Quên chia cả phương trình cho hệ số trước $x^2, y^2, z^2$ (khi hệ số bằng $2$ hoặc $3$):** Nếu phương trình là $2x^2 + 2y^2 + 2z^2 - \dots = 0$, bắt buộc phải chia cho $2$ trước khi xác định $a, b, c, d$!
2. **Đọc nhầm dấu của $d$** hoặc quên đổi dấu khi chia cho $-2$: ví dụ $-2cz$ khi hệ số là $+6z$ thì $c = \dfrac{6}{-2} = -3$.
3. **Ở điều kiện tồn tại mặt cầu, đặt dấu `≥ 0` thay vì `> 0`:** Nếu $a^2 + b^2 + c^2 - d = 0$ thì bán kính $R = 0$ — chỉ là $1$ **điểm**, không phải mặt cầu!

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Đọc Tâm và Bán kính dạng khai triển)
Trong không gian $Oxyz$, cho mặt cầu $(S): x^2 + y^2 + z^2 - 4x + 6y - 2z - 11 = 0$. Gọi $I(a; b; c)$ là tâm và $R$ là bán kính của mặt cầu $(S)$. Tính tổng $a + b + c + R$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Chia các hệ số của $x, y, z$ cho $-2$:
  $$a = \frac{-4}{-2} = 2,\qquad b = \frac{6}{-2} = -3,\qquad c = \frac{-2}{-2} = 1 \Rightarrow I(2; -3; 1)$$
- Hằng số tự do $d = -11$. Tính bán kính:
  $$R = \sqrt{a^2 + b^2 + c^2 - d} = \sqrt{2^2 + (-3)^2 + 1^2 - (-11)} = \sqrt{4 + 9 + 1 + 11} = \sqrt{25} = 5$$
- Vậy $a + b + c + R = 2 + (-3) + 1 + 5 = 5$.
- **Đáp số:** `5`

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy hệ số của $x^2, y^2, z^2$ khác $1$)
Trong không gian $Oxyz$, cho mặt cầu $(S): 2x^2 + 2y^2 + 2z^2 - 8x + 4y + 12z - 4 = 0$. Tính bán kính $R$ của mặt cầu $(S)$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Chia cả hai vế phương trình cho $2$ để đưa hệ số của $x^2, y^2, z^2$ về $1$:
  $$x^2 + y^2 + z^2 - 4x + 2y + 6z - 2 = 0$$
- Đọc $a, b, c, d$: $a = 2,\; b = -1,\; c = -3,\; d = -2$.
- Bán kính mặt cầu là:
  $$R = \sqrt{2^2 + (-1)^2 + (-3)^2 - (-2)} = \sqrt{4 + 1 + 9 + 2} = \sqrt{16} = 4$$
- **Đáp số:** `4` *(Bẫy: quên chia cho $2$ ra $R = \sqrt{60}$).*

</details>

---

### 🟠 Câu 3 (Mức 3 — Điều kiện chứa tham số $m$ là phương trình mặt cầu)
Có bao nhiêu giá trị **nguyên** của tham số $m$ để phương trình:
$$x^2 + y^2 + z^2 - 2mx + 4y - 2(m - 1)z + 3m^2 - 3 = 0$$
là phương trình của một mặt cầu?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Xác định $a, b, c, d$: $a = m,\; b = -2,\; c = m - 1,\; d = 3m^2 - 3$.
- Điều kiện để phương trình là mặt cầu là $a^2 + b^2 + c^2 - d > 0$ (dấu lớn hơn chặt!):
  $$m^2 + (-2)^2 + (m - 1)^2 - (3m^2 - 3) > 0$$
  $$\Leftrightarrow m^2 + 4 + m^2 - 2m + 1 - 3m^2 + 3 > 0 \Leftrightarrow -m^2 - 2m + 8 > 0$$
  $$\Leftrightarrow m^2 + 2m - 8 < 0 \Leftrightarrow -4 < m < 2$$
- Các giá trị nguyên của $m$ thỏa mãn là $\{-3; -2; -1; 0; 1\}$. Có $5$ giá trị nguyên.
- **Đáp số:** `5` *(Bẫy: lấy dấu $\ge 0$ nên đếm thêm $-4$ và $2$ thành `7`).*

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Tìm bán kính nhỏ nhất của họ mặt cầu $(S_m)$)
Trong không gian $Oxyz$, cho họ mặt cầu $(S_m): x^2 + y^2 + z^2 - 2mx + 2(m - 2)y - 2(m - 1)z + 2m^2 - 2m - 8 = 0$ ($m \in \mathbb{R}$). Tính giá trị nhỏ nhất của bán kính mặt cầu $(S_m)$ khi $m$ thay đổi.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Xác định các hệ số: $a = m$, $b = -(m - 2)$, $c = m - 1$, $d = 2m^2 - 2m - 8$.
- Tính bình phương bán kính $R^2$ theo $m$:
  $$R^2 = a^2 + b^2 + c^2 - d = m^2 + (m - 2)^2 + (m - 1)^2 - (2m^2 - 2m - 8)$$
  $$= \left(m^2 + m^2 - 4m + 4 + m^2 - 2m + 1\right) - 2m^2 + 2m + 8 = m^2 - 4m + 13$$
- Đưa tam thức bậc hai về dạng bình phương:
  $$R^2 = (m - 2)^2 + 9 \ge 9,\quad \forall m \in \mathbb{R}$$
- Do đó $R = \sqrt{(m - 2)^2 + 9} \ge \sqrt{9} = 3$, dấu bằng đạt được khi $m = 2$.
- Vậy bán kính nhỏ nhất của $(S_m)$ là $R_{\min} = 3$.
- **Đáp số:** `3`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 01
```text
Bạn là gia sư Toán 12 hỗ trợ tôi tự ôn Bài 17 – Dạng 01: Tâm, Bán kính & Điều kiện mặt cầu (Toán 12 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: ở Câu 2 tôi có chia toàn bộ phương trình cho 2 trước khi tìm a, b, c, d không, và ở Câu 3 có đặt đúng bất đẳng thức chặt > 0 (không lấy dấu =) không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: trong Câu 4, khi bán kính đạt giá trị nhỏ nhất R = 3 (tại m = 2) thì tâm của mặt cầu đó có tọa độ là gì?
```
