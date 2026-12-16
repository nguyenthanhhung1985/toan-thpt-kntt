# 🔹 Bài 8 (Lớp 12) – Dạng 02: Tích vô hướng, Độ dài, Góc hai vectơ & Điều kiện vuông góc

> **Mục tiêu:** Thành thạo các công thức tọa độ của tích vô hướng, độ dài vectơ/đoạn thẳng, góc giữa hai vectơ (cũng như góc trong tam giác $\widehat{ABC}$), và điều kiện vuông góc $\vec{u}\cdot\vec{v} = 0$ trong không gian $Oxyz$.

---

## 1. Bảng công thức Tích vô hướng & Độ dài trong $Oxyz$

Cho $\vec{a} = (x_1; y_1; z_1)$ và $\vec{b} = (x_2; y_2; z_2)$:

| Đại lượng | Công thức tọa độ chuẩn | Lưu ý chống nhầm lẫn |
|---|---|---|
| **Tích vô hướng** | $\vec{a} \cdot \vec{b} = x_1 x_2 + y_1 y_2 + z_1 z_2$ | Kết quả là **1 con số**, không phải vectơ! |
| **Độ dài vectơ / Đoạn thẳng** | $|\vec{a}| = \sqrt{x_1^2 + y_1^2 + z_1^2}$ | $AB = \sqrt{(x_B-x_A)^2 + (y_B-y_A)^2 + (z_B-z_A)^2}$. |
| **Góc $(\vec{a}, \vec{b})$** | $\cos(\vec{a}, \vec{b}) = \dfrac{x_1 x_2 + y_1 y_2 + z_1 z_2}{\sqrt{x_1^2+y_1^2+z_1^2}\cdot \sqrt{x_2^2+y_2^2+z_2^2}}$ | • **KHÔNG** lấy trị tuyệt đối ở tử số khi tính góc giữa $2$ vectơ hay góc $\widehat{ABC}$!<br>• Góc $\widehat{ABC} = (\overrightarrow{BA}, \overrightarrow{BC})$ (cùng điểm đầu $B$!). |
| **Điều kiện vuông góc** | $\vec{a} \perp \vec{b} \Leftrightarrow x_1 x_2 + y_1 y_2 + z_1 z_2 = 0$ | $\triangle ABC$ vuông tại $B \Leftrightarrow \overrightarrow{BA} \cdot \overrightarrow{BC} = 0$. |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Tính góc $\widehat{ABC}$ nhưng lại dùng $\overrightarrow{AB}$ và $\overrightarrow{BC}$:** Phải đưa về **cùng điểm đầu $B$** là $\overrightarrow{BA}$ và $\overrightarrow{BC}$! Nếu dùng $\overrightarrow{AB}$ sẽ bị ra góc bù ($60^\circ$ thay vì $120^\circ$).
2. **Khi giải phương trình $\cos(\vec{u}, \vec{v}) = \dfrac{1}{2}$ (tức góc $60^\circ$) có chứa $m$ ở tử:** Bình phương hai vế mà **quên điều kiện tử số dương** ($\vec{u}\cdot\vec{v} > 0$), dẫn đến nhận nhầm nghiệm làm góc bằng $120^\circ$!
3. **Tính $BC^2$ lại quên bỏ dấu căn hoặc bấm nhầm dấu trừ bình phương** (như $(-4)^2 = -16$ là sai, đúng là $+16$).

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Tích vô hướng & Độ dài đoạn thẳng)
Trong không gian $Oxyz$, cho ba điểm $A(1; 2; -1)$, $B(3; -1; 5)$ và $C(2; 4; 1)$. Tính giá trị biểu thức $T = \overrightarrow{AB} \cdot \overrightarrow{AC} + BC^2$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Tính tọa độ các vectơ:
  + $\overrightarrow{AB} = (3 - 1;\; -1 - 2;\; 5 - (-1)) = (2; -3; 6)$.
  + $\overrightarrow{AC} = (2 - 1;\; 4 - 2;\; 1 - (-1)) = (1; 2; 2)$.
  + $\overrightarrow{BC} = (2 - 3;\; 4 - (-1);\; 1 - 5) = (-1; 5; -4)$.
- Tính từng phần:
  + $\overrightarrow{AB} \cdot \overrightarrow{AC} = 2\cdot 1 + (-3)\cdot 2 + 6\cdot 2 = 2 - 6 + 12 = 8$.
  + $BC^2 = |\overrightarrow{BC}|^2 = (-1)^2 + 5^2 + (-4)^2 = 1 + 25 + 16 = 42$.
- Vậy $T = 8 + 42 = 50$.
- **Đáp số:** `50`

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy tính góc tam giác $\widehat{ABC}$ bằng tọa độ)
Trong không gian $Oxyz$, cho tam giác $ABC$ có $A(2; 2; 1)$, $B(1; 1; 1)$ và $C(0; 1; 2)$. Tính số đo góc $\widehat{ABC}$ của tam giác (đơn vị độ).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Góc $\widehat{ABC}$ chính là góc tạo bởi hai vectơ xuất phát từ đỉnh $B$: $\overrightarrow{BA}$ và $\overrightarrow{BC}$.
- Tính tọa độ:
  + $\overrightarrow{BA} = (2 - 1;\; 2 - 1;\; 1 - 1) = (1; 1; 0) \Rightarrow |\overrightarrow{BA}| = \sqrt{1^2 + 1^2 + 0^2} = \sqrt{2}$.
  + $\overrightarrow{BC} = (0 - 1;\; 1 - 1;\; 2 - 1) = (-1; 0; 1) \Rightarrow |\overrightarrow{BC}| = \sqrt{(-1)^2 + 0^2 + 1^2} = \sqrt{2}$.
- Tính côsin góc $\widehat{ABC}$ (giữ nguyên dấu của tích vô hướng!):
  $$\cos\widehat{ABC} = \frac{\overrightarrow{BA}\cdot \overrightarrow{BC}}{|\overrightarrow{BA}|\cdot |\overrightarrow{BC}|} = \frac{1\cdot (-1) + 1\cdot 0 + 0\cdot 1}{\sqrt{2}\cdot \sqrt{2}} = -\frac{1}{2}$$
- Suy ra $\widehat{ABC} = 120^\circ$.
- **Đáp số:** `120` *(Bẫy: dùng nhầm $\overrightarrow{AB}$ và $\overrightarrow{BC}$ ra `60`).*

</details>

---

### 🟠 Câu 3 (Mức 3 — Điều kiện tam giác $ABC$ vuông tại $B$)
Trong không gian $Oxyz$, cho ba điểm $A(1; 2; 1)$, $B(3; m; 2)$ và $C(2; 5; 4)$. Tính **tổng** tất cả các giá trị thực của tham số $m$ để tam giác $ABC$ **vuông tại $B$**.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Tính hai vectơ cạnh góc vuông tại $B$:
  + $\overrightarrow{BA} = (1 - 3;\; 2 - m;\; 1 - 2) = (-2;\; 2 - m;\; -1)$.
  + $\overrightarrow{BC} = (2 - 3;\; 5 - m;\; 4 - 2) = (-1;\; 5 - m;\; 2)$.
- Hai vectơ $\overrightarrow{BA}$ và $\overrightarrow{BC}$ đều khác $\vec{0}$ với mọi $m$, nên $\triangle ABC$ vuông tại $B \Leftrightarrow \overrightarrow{BA}\cdot \overrightarrow{BC} = 0$:
  $$(-2)(-1) + (2 - m)(5 - m) + (-1)\cdot 2 = 0 \Leftrightarrow 2 + (2 - m)(5 - m) - 2 = 0$$
  $$\Leftrightarrow (2 - m)(5 - m) = 0 \Leftrightarrow \left[\begin{array}{l} m = 2 \\ m = 5 \end{array}\right.$$
- Tổng các giá trị của $m$ là $2 + 5 = 7$.
- **Đáp số:** `7`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Tìm $m$ để góc giữa hai vectơ bằng $60^\circ$)
Trong không gian $Oxyz$, cho hai vectơ $\vec{u} = (1; 1; 0)$ và $\vec{v} = (1; m; 1)$ ($m \in \mathbb{R}$). Tìm giá trị của tham số $m$ để góc giữa hai vectơ $\vec{u}$ và $\vec{v}$ bằng $60^\circ$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Áp dụng công thức $\cos(\vec{u}, \vec{v}) = \cos 60^\circ = \dfrac{1}{2}$:
  $$\frac{1\cdot 1 + 1\cdot m + 0\cdot 1}{\sqrt{1^2 + 1^2 + 0^2}\cdot \sqrt{1^2 + m^2 + 1^2}} = \frac{1}{2} \Leftrightarrow \frac{1 + m}{\sqrt{2}\cdot \sqrt{m^2 + 2}} = \frac{1}{2}$$
- **Điều kiện cần trước khi bình phương:** Vì vế phải dương ($> 0$) và mẫu số dương, nên tử số phải dương: **$1 + m > 0 \Leftrightarrow m > -1$**.
- Bình phương hai vế (hay nhân chéo $2(1 + m) = \sqrt{2(m^2 + 2)}$ rồi bình phương):
  $$4(m + 1)^2 = 2(m^2 + 2) \Leftrightarrow 2(m^2 + 2m + 1) = m^2 + 2 \Leftrightarrow m^2 + 4m = 0 \Leftrightarrow \left[\begin{array}{l} m = 0\text{ (nhận vì } > -1\text{)} \\ m = -4\text{ (loại vì } -4 \not> -1\text{)} \end{array}\right.$$
- *(Kiểm tra: khi $m = -4$ thì $\cos(\vec{u}, \vec{v}) = -\dfrac{1}{2}$, ứng với góc $120^\circ$ chứ không phải $60^\circ$!).*
- Vậy $m = 0$.
- **Đáp số:** `0` *(Bẫy: nhận cả $m = -4$ do bình phương quên điều kiện tử dương).*

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 02
```text
Bạn là gia sư Toán 12 hỗ trợ tôi tự ôn Bài 8 – Dạng 02: Tích vô hướng & Góc Oxyz (Toán 12 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: ở Câu 2 tôi có lấy đúng cặp vectơ BA và BC (cùng điểm đầu B) không, và ở Câu 4 có đặt điều kiện tử số dương trước khi bình phương để loại m = -4 không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: trong Câu 3, kiểm tra xem ba điểm A, B, C với m = 2 và m = 5 có thể thẳng hàng được không và tại sao?
```
