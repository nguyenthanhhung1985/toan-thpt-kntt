# 🔹 Bài 17 (Lớp 12) – Dạng 03: Giao tuyến Mặt cầu – Mặt phẳng & Mặt cầu – Đường thẳng

> **Mục tiêu:** Sử dụng thành thạo công thức Pytago không gian **$R^2 = r^2 + d^2$** cho đường tròn giao tuyến của mặt phẳng $(P)$ cắt mặt cầu $(S)$, tìm chính xác tâm $H$ của đường tròn giao tuyến (là hình chiếu của tâm $I$ lên $(P)$), và tính độ dài dây cung khi đường thẳng $d$ cắt mặt cầu $(S)$.

---

## 1. Bảng công thức chuẩn Tương giao Mặt cầu $(S)$ (tâm $I$, bán kính $R$)

| Tương giao với $(S)$ | Điều kiện cắt nhau | Công thức Pytago không gian |
|---|---|---|
| **Mặt phẳng $(P)$ cắt $(S)$** theo đường tròn $(C)$ ($d = d(I, (P))$) | $d < R$ | • Bán kính đường tròn giao tuyến: **$r = \sqrt{R^2 - d^2}$**<br>• Tâm $H$ của $(C)$: là **hình chiếu vuông góc của $I$ lên $(P)$**! |
| **Đường thẳng $\Delta$ cắt $(S)$** tại $2$ điểm $A, B$ ($h = d(I, \Delta)$) | $h < R$ | • Độ dài dây cung: **$AB = 2\sqrt{R^2 - h^2}$**! |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Lộn $R$ (bán kính mặt cầu) và $r$ (bán kính đường tròn giao tuyến) khi dùng Pytago:** $R$ luôn là **cạnh huyền** (lớn hơn $r$ và lớn hơn $d$!), tức $r = \sqrt{R^2 - d^2}$ (chứ không phải $\sqrt{R^2 + d^2}$!).
2. **Khi tìm độ dài dây cung $AB = d \cap (S)$:** Quên nhân **$2$** ở ngoài $\sqrt{R^2 - h^2}$ (vì $\sqrt{R^2 - h^2}$ mới là một nửa đoạn $AB$!).
3. **Khi đề cho chu vi đường tròn giao tuyến là $6\pi$:** Nhớ công thức chu vi $C = 2\pi r = 6\pi \Rightarrow r = 3$ (đừng nhầm sang diện tích $\pi r^2$!).

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Bán kính đường tròn giao tuyến)
Trong không gian $Oxyz$, cho mặt cầu $(S): (x - 1)^2 + (y + 2)^2 + (z - 3)^2 = 25$ và mặt phẳng $(P): 2x + 2y - z - 4 = 0$. Biết $(P)$ cắt $(S)$ theo giao tuyến là một đường tròn $(C)$. Tính bán kính $r$ của đường tròn $(C)$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Mặt cầu $(S)$ có tâm $I(1; -2; 3)$ và bán kính $R = \sqrt{25} = 5$.
- Tính khoảng cách từ tâm $I$ đến mặt phẳng $(P)$:
  $$d = d\big(I, (P)\big) = \frac{|2\cdot 1 + 2\cdot (-2) - 1\cdot 3 - 4|}{\sqrt{2^2 + 2^2 + (-1)^2}} = \frac{|2 - 4 - 3 - 4|}{3} = \frac{9}{3} = 3$$
- Vì $d = 3 < R = 5$, bán kính đường tròn giao tuyến là:
  $$r = \sqrt{R^2 - d^2} = \sqrt{5^2 - 3^2} = 4$$
- **Đáp số:** `4`

</details>

---

### 🟡 Câu 2 (Mức 2 — Tìm tâm $H$ của đường tròn giao tuyến $(S) \cap (P)$)
Trong không gian $Oxyz$, cho mặt cầu $(S): x^2 + y^2 + z^2 - 2x + 4y - 6z - 11 = 0$ và mặt phẳng $(P): 2x - y + 2z - 19 = 0$. Gọi $H(a; b; c)$ là tâm của đường tròn giao tuyến giữa $(S)$ và $(P)$. Tính tổng $a + b + c$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Mặt cầu $(S)$ có tâm $I(1; -2; 3)$ (và $R = 5$).
- Tâm $H$ của đường tròn giao tuyến chính là **hình chiếu vuông góc của $I$ lên $(P)$**.
- Đường thẳng $IH$ đi qua $I(1; -2; 3)$ và nhận $\vec{n}_P = (2; -1; 2)$ làm VTCP nên có dạng tham số:
  $$H(1 + 2t;\; -2 - t;\; 3 + 2t)$$
- Vì $H \in (P)$, thay tọa độ $H$ vào phương trình $(P)$:
  $$2(1 + 2t) - (-2 - t) + 2(3 + 2t) - 19 = 0 \Leftrightarrow 9t - 9 = 0 \Leftrightarrow t = 1$$
- Thay $t = 1$ vào $H$: $H(3; -3; 5)$.
- Vậy $a + b + c = 3 + (-3) + 5 = 5$.
- **Đáp số:** `5`

</details>

---

### 🟠 Câu 3 (Mức 3 — Tham số $m$ khi đường tròn giao tuyến có chu vi cho trước)
Trong không gian $Oxyz$, cho mặt cầu $(S): x^2 + y^2 + z^2 - 4x + 2y - 2z - 19 = 0$ và mặt phẳng $(P): x - 2y + 2z + m = 0$. Biết $(P)$ cắt $(S)$ theo giao tuyến là một đường tròn có chu vi bằng $6\pi$. Tính **tổng** tất cả các giá trị thực của tham số $m$ thỏa mãn điều kiện trên.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Mặt cầu $(S)$ có tâm $I(2; -1; 1)$ và bán kính $R = \sqrt{2^2 + (-1)^2 + 1^2 - (-19)} = \sqrt{25} = 5$.
- Chu vi đường tròn giao tuyến là $2\pi r = 6\pi \Rightarrow r = 3$.
- Suy ra khoảng cách từ tâm $I$ đến $(P)$ phải bằng:
  $$d\big(I, (P)\big) = \sqrt{R^2 - r^2} = \sqrt{5^2 - 3^2} = 4$$
- Thiết lập phương trình khoảng cách:
  $$\frac{|2 - 2(-1) + 2\cdot 1 + m|}{\sqrt{1^2 + (-2)^2 + 2^2}} = 4 \Leftrightarrow \frac{|m + 6|}{3} = 4 \Leftrightarrow |m + 6| = 12 \Leftrightarrow \left[\begin{array}{l} m = 6 \\ m = -18 \end{array}\right.$$
- Tổng các giá trị của $m$ là $6 + (-18) = -12$.
- **Đáp số:** `-12`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Độ dài dây cung khi đường thẳng $d$ cắt mặt cầu $(S)$)
Trong không gian $Oxyz$, cho mặt cầu $(S): (x - 1)^2 + (y - 2)^2 + (z + 1)^2 = 25$ và đường thẳng $d: \dfrac{x - 7}{2} = \dfrac{y - 2}{1} = \dfrac{z - 2}{2}$. Biết $d$ cắt $(S)$ tại hai điểm phân biệt $A$ và $B$. Tính độ dài đoạn thẳng $AB$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Mặt cầu $(S)$ có tâm $I(1; 2; -1)$ và bán kính $R = 5$.
- Đường thẳng $d$ đi qua $M_0(7; 2; 2)$ và có VTCP $\vec{u} = (2; 1; 2)$ ($|\vec{u}| = 3$).
- Tính khoảng cách $h = d(I, d)$:
  + $\overrightarrow{M_0 I} = (-6; 0; -3)$ (hoặc $\overrightarrow{I M_0} = (6; 0; 3)$).
  + $\left[\overrightarrow{I M_0},\; \vec{u}\right] = (0 - 3;\; 6 - 12;\; 6 - 0) = (-3; -6; 6)$, độ dài bằng $\sqrt{9 + 36 + 36} = 9$.
  + $h = d(I, d) = \dfrac{9}{3} = 3 < R = 5$.
- Áp dụng công thức độ dài dây cung cắt mặt cầu:
  $$AB = 2\sqrt{R^2 - h^2} = 2\sqrt{5^2 - 3^2} = 2 \cdot 4 = 8$$
- **Đáp số:** `8` *(Bẫy: quên nhân $2$ ra kết quả `4`).*

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 03
```text
Bạn là gia sư Toán 12 hỗ trợ tôi tự ôn Bài 17 – Dạng 03: Giao tuyến Mặt cầu (Toán 12 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: ở Câu 1, 3 tôi có đặt đúng R là cạnh huyền trong R² = r² + d² không, và ở Câu 4 có nhân 2 cho độ dài dây cung AB = 2√(R² - h²) không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: trong Câu 4, nếu muốn viết phương trình tham số để tìm trực tiếp tọa độ hai giao điểm A, B rồi tính độ dài AB thì làm theo các bước nào?
```
