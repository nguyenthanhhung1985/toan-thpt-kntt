# 🔹 Bài 17 (Lớp 12) – Dạng 02: Viết phương trình mặt cầu (Đường kính $AB$, Tiếp xúc $(P)$, Qua $4$ điểm)

> **Mục tiêu:** Thành thạo $4$ bài toán viết phương trình mặt cầu cơ bản và nâng cao: mặt cầu đường kính $AB$, mặt cầu tiếp xúc mặt phẳng $(P)$, mặt cầu ngoại tiếp tứ diện vuông $OABC$ và mặt cầu có tâm thuộc đường thẳng $d$ đi qua $2$ điểm cho trước.

---

## 1. Bảng cách lập Tâm $I$ và Bán kính $R$ cho từng dạng bài

| Giả thiết mặt cầu $(S)$ | Tâm $I(a; b; c)$ | Bán kính $R$ |
|---|---|---|
| **Đường kính $AB$** | Trung điểm $I\left(\dfrac{x_A+x_B}{2};\; \dfrac{y_A+y_B}{2};\; \dfrac{z_A+z_B}{2}\right)$ | $R = \dfrac{AB}{2} = IA$ |
| **Tâm $I$, tiếp xúc mặt phẳng $(P)$** | Đề bài cho sẵn $I$ | **$R = d\big(I, (P)\big)$** |
| **Qua $O(0;0;0)$ và $A(a_0;0;0), B(0;b_0;0), C(0;0;c_0)$** | **$I\left(\dfrac{a_0}{2};\; \dfrac{b_0}{2};\; \dfrac{c_0}{2}\right)$** | $R = OI = \dfrac{1}{2}\sqrt{a_0^2 + b_0^2 + c_0^2}$ |
| **Tâm $I \in d$ và qua $2$ điểm $A, B$** | Tham số hóa $I(x_0+ut; y_0+vt; z_0+wt) \in d$ | Giải phương trình **$IA^2 = IB^2$** để tìm $t \Rightarrow I$ và $R = IA$. |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Ở mặt cầu đường kính $AB$, quên chia $2$ khi tính bán kính $R$** (viết nhầm $R^2 = AB^2$ thay vì $R^2 = \left(\dfrac{AB}{2}\right)^2 = \dfrac{AB^2}{4}$!).
2. **Khi tìm hằng số $d$ của phương trình khai triển từ $I(a; b; c)$ và $R$:** Nhầm công thức $d = a^2 + b^2 + c^2 + R^2$ (đúng phải là **$d = a^2 + b^2 + c^2 - R^2$**!).
3. **Khi tham số hóa $I \in d$ để giải $IA^2 = IB^2$:** Khai triển sai hằng đẳng thức làm sót hạng tử bậc nhất của $t$.

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Mặt cầu đường kính $AB$)
Trong không gian $Oxyz$, cho hai điểm $A(1; -3; 2)$ và $B(5; 1; 6)$. Mặt cầu $(S)$ nhận $AB$ làm đường kính có phương trình chính tắc dạng $(x - a)^2 + (y - b)^2 + (z - c)^2 = R^2$. Tính giá trị biểu thức $T = a + b + c + R^2$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Tâm $I$ là trung điểm của đoạn thẳng $AB$:
  $$I\left(\frac{1 + 5}{2};\; \frac{-3 + 1}{2};\; \frac{2 + 6}{2}\right) = (3; -1; 4) \Rightarrow a = 3,\; b = -1,\; c = 4$$
- Tính đường kính $AB$: $\overrightarrow{AB} = (4; 4; 4) \Rightarrow AB = \sqrt{4^2 + 4^2 + 4^2} = 4\sqrt{3}$.
- Bán kính $R = \dfrac{AB}{2} = 2\sqrt{3} \Rightarrow R^2 = 12$.
- Vậy $T = 3 + (-1) + 4 + 12 = 18$.
- **Đáp số:** `18` *(Bẫy: lấy $R^2 = AB^2 = 48$).*

</details>

---

### 🟡 Câu 2 (Mức 2 — Mặt cầu tiếp xúc với mặt phẳng $(P)$)
Trong không gian $Oxyz$, mặt cầu $(S)$ có tâm $I(2; -1; 3)$ và **tiếp xúc** với mặt phẳng $(P): 2x - y + 2z - 2 = 0$. Biết $(S)$ có phương trình dạng khai triển là $x^2 + y^2 + z^2 - 4x + 2y - 6z + d = 0$. Tìm giá trị của $d$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Vì $(S)$ tiếp xúc với $(P)$ nên bán kính bằng khoảng cách từ tâm $I$ đến $(P)$:
  $$R = d\big(I, (P)\big) = \frac{|2\cdot 2 - 1\cdot (-1) + 2\cdot 3 - 2|}{\sqrt{2^2 + (-1)^2 + 2^2}} = \frac{|4 + 1 + 6 - 2|}{3} = \frac{9}{3} = 3$$
- Từ phương trình $(x - 2)^2 + (y + 1)^2 + (z - 3)^2 = 3^2$, khai triển (hoặc dùng $d = a^2 + b^2 + c^2 - R^2$):
  $$d = 2^2 + (-1)^2 + 3^2 - 3^2 = 4 + 1 + 9 - 9 = 5$$
- **Đáp số:** `5`

</details>

---

### 🟠 Câu 3 (Mức 3 — Mặt cầu đi qua gốc $O$ và $3$ điểm trên $3$ trục tọa độ)
Trong không gian $Oxyz$, mặt cầu $(S)$ đi qua bốn điểm $O(0; 0; 0)$, $A(4; 0; 0)$, $B(0; -6; 0)$ và $C(0; 0; 12)$. Tính bán kính $R$ của mặt cầu $(S)$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Gọi phương trình mặt cầu $(S): x^2 + y^2 + z^2 - 2ax - 2by - 2cz + d = 0$.
- Lần lượt thay tọa độ $4$ điểm vào phương trình $(S)$:
  + Qua $O(0;0;0) \Rightarrow d = 0$.
  + Qua $A(4;0;0) \Rightarrow 16 - 8a = 0 \Rightarrow a = 2$.
  + Qua $B(0;-6;0) \Rightarrow 36 + 12b = 0 \Rightarrow b = -3$.
  + Qua $C(0;0;12) \Rightarrow 144 - 24c = 0 \Rightarrow c = 6$.
- Suy ra tâm $I(2; -3; 6)$ và bán kính:
  $$R = \sqrt{a^2 + b^2 + c^2 - d} = \sqrt{2^2 + (-3)^2 + 6^2 - 0} = \sqrt{4 + 9 + 36} = 7$$
- **Đáp số:** `7`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Tâm $I$ nằm trên đường thẳng $d$ và qua $2$ điểm $A, B$)
Trong không gian $Oxyz$, cho hai điểm $A(0; 3; 2)$, $B(4; -1; 0)$ và đường thẳng $d: \dfrac{x - 1}{1} = \dfrac{y + 1}{2} = \dfrac{z}{1}$. Biết mặt cầu $(S)$ có tâm $I(a; b; c)$ nằm trên đường thẳng $d$ và đi qua cả hai điểm $A, B$. Tính tổng $a + b + c$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Tham số hóa tọa độ tâm $I \in d$: $I(1 + t;\; -1 + 2t;\; t)$.
- Vì $(S)$ đi qua $A$ và $B$ nên $IA = IB \Leftrightarrow IA^2 = IB^2$:
  $$(1 + t - 0)^2 + (-1 + 2t - 3)^2 + (t - 2)^2 = (1 + t - 4)^2 + (-1 + 2t + 1)^2 + (t - 0)^2$$
  $$\Leftrightarrow (t + 1)^2 + (2t - 4)^2 + (t - 2)^2 = (t - 3)^2 + (2t)^2 + t^2$$
- Khai triển hai vế ($6t^2$ ở cả hai vế tự triệt tiêu!):
  $$(t^2 + 2t + 1) + (4t^2 - 16t + 16) + (t^2 - 4t + 4) = (t^2 - 6t + 9) + 4t^2 + t^2$$
  $$\Leftrightarrow 6t^2 - 18t + 21 = 6t^2 - 6t + 9 \Leftrightarrow 12t = 12 \Leftrightarrow t = 1$$
- Thay $t = 1$ vào $I$: $I(2; 1; 1) \Rightarrow a + b + c = 2 + 1 + 1 = 4$.
- **Đáp số:** `4`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 02
```text
Bạn là gia sư Toán 12 hỗ trợ tôi tự ôn Bài 17 – Dạng 02: Viết phương trình mặt cầu (Toán 12 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: ở Câu 1 tôi có chia đôi đường kính AB trước khi bình phương không, ở Câu 2 có trừ R² trong công thức d = a² + b² + c² - R² không, và ở Câu 4 có thiết lập đúng phương trình IA² = IB² theo 1 ẩn t không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: bán kính R của mặt cầu ở Câu 4 bằng bao nhiêu?
```
