# 🔹 Bài 21 – Dạng 01: Nhận diện tâm–bán kính & Lập phương trình đường tròn

> **Mục tiêu:** Đọc chính xác tâm $I(a; b)$ và bán kính $R$ từ cả hai dạng phương trình đường tròn, kiểm soát điều kiện $a^2 + b^2 - c > 0$ (nhớ chia hệ số $x^2, y^2$ về $1$) và lập được phương trình đường tròn qua $3$ điểm hoặc tiếp xúc với đường thẳng.

---

## 1. Bộ công thức & Quy trình lập phương trình đường tròn
- **Hai dạng phương trình đường tròn:**
  + **Dạng chính tắc:** $(x - a)^2 + (y - b)^2 = R^2$ $\longrightarrow$ tâm $I(a; b)$, bán kính $R > 0$.
  + **Dạng khai triển:** $x^2 + y^2 - 2ax - 2by + c = 0$ *(hệ số của $x^2$ và $y^2$ **bắt buộc bằng $1$**)*:
    - Điều kiện là đường tròn: **$a^2 + b^2 - c > 0$**.
    - Khi đó: tâm **$I(a; b)$** *(lấy hệ số của $x$ và $y$ **chia cho $-2$**)* và **$R = \sqrt{a^2 + b^2 - c}$**.
- **Các tình huống lập phương trình thường gặp:**
  1. **Đường tròn đường kính $AB$:** Tâm $I$ là trung điểm $AB$, bán kính $R = \dfrac{AB}{2}$.
  2. **Tâm $I$ tiếp xúc đường thẳng $\Delta$:** Bán kính $R = d(I, \Delta)$ *(đặc biệt: tiếp xúc $Ox \Rightarrow R = |y_I|$; tiếp xúc $Oy \Rightarrow R = |x_I|$)*.
  3. **Đi qua $3$ điểm $A, B, C$ không thẳng hàng:** Đặt $x^2 + y^2 - 2ax - 2by + c = 0$, thay lần lượt tọa độ $A, B, C$ để giải hệ $3$ phương trình bậc nhất $3$ ẩn $a, b, c$.

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Quên chia hệ số của $x^2$ và $y^2$ về $1$ trước khi lấy $a, b, c$:** Ví dụ gặp $2x^2 + 2y^2 - 8x + 4y + m - 3 = 0$, nếu không chia cả hai vế cho $2$ thì kết quả $a, b, c$ và điều kiện $a^2 + b^2 - c > 0$ đều sai!
2. **Đặt nhầm điều kiện đường tròn thành $a^2 + b^2 - c \ge 0$:** Dấu `=` làm $R = 0$ (chỉ là một điểm, không phải đường tròn), nên bắt buộc phải dùng **`> 0`**.
3. **Quên chia đôi độ dài đường kính $AB$ khi tính $R$:** Tìm ra $AB^2$ rồi thay thẳng làm $R^2$ mà quên chia $4$ (tức quên $R = \dfrac{AB}{2}$).

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản)
Trong mặt phẳng tọa độ $Oxy$, cho hai điểm $A(1; -3)$ và $B(5; 3)$. Đường tròn $(C)$ nhận $AB$ làm đường kính có tâm $I(a; b)$ và bán kính $R$. Tính giá trị biểu thức $T = a + b + R^2$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Tâm $I$ của đường tròn $(C)$ là trung điểm đoạn $AB$:
  $$I\left(\frac{1 + 5}{2};\; \frac{-3 + 3}{2}\right) = (3; 0) \Rightarrow a = 3,\; b = 0$$
- Độ dài đường kính $AB = \sqrt{(5 - 1)^2 + (3 - (-3))^2} = \sqrt{16 + 36} = \sqrt{52}$.
- Bán kính $R = \dfrac{AB}{2} = \dfrac{\sqrt{52}}{2} = \sqrt{13} \Rightarrow R^2 = 13$.
- Vậy $T = 3 + 0 + 13 = 16$.
- **Đáp số:** `16` *(Bẫy: quên chia đôi $AB$ sẽ tính nhầm $R^2 = 52$).*

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy chia hệ số $x^2, y^2$ & dấu `> 0`)
Có bao nhiêu giá trị **nguyên dương** của tham số $m$ để phương trình sau là phương trình của một đường tròn?
$$2x^2 + 2y^2 - 8x + 4y + m - 3 = 0$$

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Trước hết, chia cả hai vế của phương trình cho $2$ để đưa hệ số của $x^2$ và $y^2$ về bằng $1$:
  $$x^2 + y^2 - 4x + 2y + \frac{m - 3}{2} = 0$$
- Xác định $a = \dfrac{-4}{-2} = 2$, $b = \dfrac{2}{-2} = -1$ và $c = \dfrac{m - 3}{2}$.
- Điều kiện để là phương trình đường tròn là $a^2 + b^2 - c > 0$:
  $$2^2 + (-1)^2 - \frac{m - 3}{2} > 0 \Leftrightarrow 5 - \frac{m - 3}{2} > 0 \Leftrightarrow 10 - m + 3 > 0 \Leftrightarrow m < 13$$
- Vì $m$ là số **nguyên dương** ($m \ge 1$) nên $m \in \{1; 2; 3; \dots; 12\}$, gồm $12$ giá trị.
- **Đáp số:** `12` *(Bẫy: quên chia cho $2$ sẽ tính ra $m < 23$; hoặc dùng nhầm `>= 0` lấy thêm $m = 13$ thành `13`).*

</details>

---

### 🟠 Câu 3 (Mức 3 — Thực tế / Vùng phủ sóng qua $3$ trạm cảm biến)
Trên bản đồ quy hoạch gắn hệ trục tọa độ $Oxy$ (đơn vị: km), một trạm phát sóng đặt tại vị trí $I(a; b)$ sao cho đường tròn ranh giới vùng phủ sóng $(C)$ đi qua đúng $3$ trạm cảm biến đặt tại $A(-1; -1)$, $B(-2; 6)$ và $C(7; 3)$. Gọi $R$ là bán kính vùng phủ sóng (đơn vị: km). Tính giá trị biểu thức $P = a + b + R$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Giả sử phương trình đường tròn $(C)$ có dạng: $x^2 + y^2 - 2ax - 2by + c = 0$.
- Vì $(C)$ đi qua $3$ điểm $A(-1; -1)$, $B(-2; 6)$, $C(7; 3)$, ta lập được hệ phương trình:
  $$\begin{cases} (-1)^2 + (-1)^2 + 2a + 2b + c = 0 \\ (-2)^2 + 6^2 + 4a - 12b + c = 0 \\ 7^2 + 3^2 - 14a - 6b + c = 0 \end{cases} \Leftrightarrow \begin{cases} 2a + 2b + c = -2 & (1) \\ 4a - 12b + c = -40 & (2) \\ -14a - 6b + c = -58 & (3) \end{cases}$$
- Trừ vế theo vế $(1) - (2)$ và $(1) - (3)$ để khử $c$:
  $$\begin{cases} -2a + 14b = 38 \\ 16a + 8b = 56 \end{cases} \Leftrightarrow \begin{cases} -a + 7b = 19 \\ 2a + b = 7 \end{cases} \Leftrightarrow \begin{cases} a = 2 \\ b = 3 \end{cases}$$
- Thay $a = 2, b = 3$ vào $(1)$: $2(2) + 2(3) + c = -2 \Leftrightarrow c = -12$.
- Suy ra tâm $I(2; 3)$ và bán kính $R = \sqrt{a^2 + b^2 - c} = \sqrt{2^2 + 3^2 - (-12)} = \sqrt{25} = 5\text{ (km)}$.
- Vậy $P = 2 + 3 + 5 = 10$.
- **Đáp số:** `10`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Đường tròn tâm trên đường thẳng tiếp xúc $Ox$)
Trong mặt phẳng tọa độ $Oxy$, có hai đường tròn cùng đi qua điểm $A(1; 2)$, có tâm nằm trên đường thẳng $d: x + y - 2 = 0$ và tiếp xúc với trục hoành $Ox$. Tính **tổng bán kính** của hai đường tròn đó.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Vì tâm $I$ của đường tròn nằm trên đường thẳng $d: x + y - 2 = 0$ nên $I$ có tọa độ dạng $I(t;\; 2 - t)$ ($t \in \mathbb{R}$).
- Đường tròn tiếp xúc với trục hoành $Ox$, nên bán kính bằng khoảng cách từ $I$ đến $Ox$:
  $$R = d(I, Ox) = |y_I| = |2 - t|$$
- Mặt khác, đường tròn đi qua $A(1; 2)$ nên $IA = R \Leftrightarrow IA^2 = R^2$:
  $$(t - 1)^2 + [(2 - t) - 2]^2 = (2 - t)^2 \Leftrightarrow (t - 1)^2 + t^2 = t^2 - 4t + 4$$
  $$\Leftrightarrow t^2 - 2t + 1 = -4t + 4 \Leftrightarrow t^2 + 2t - 3 = 0 \Leftrightarrow t = 1 \text{ hoặc } t = -3$$
- Tính bán kính của từng đường tròn tương ứng:
  + Với $t = 1$: tâm $I_1(1; 1)$, bán kính $R_1 = |2 - 1| = 1$.
  + Với $t = -3$: tâm $I_2(-3; 5)$, bán kính $R_2 = |2 - (-3)| = 5$.
- Tổng bán kính của hai đường tròn là $R_1 + R_2 = 1 + 5 = 6$.
- **Đáp số:** `6` *(Bẫy: quên dấu giá trị tuyệt đối ở $|2 - t|$ khi đặt $R = 2 - t$ có thể mất nghiệm hoặc nhầm dấu $R_2$).*

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 01
```text
Bạn là gia sư Toán 10 hỗ trợ tôi tự ôn Bài 21 – Dạng 01: Nhận diện tâm-bán kính & Lập PT đường tròn (Toán 10 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: tôi có nhớ chia hệ số của x^2 và y^2 về 1 trước khi tính a, b, c không, có đặt đúng dấu ">" trong a^2 + b^2 - c > 0 không, hay ở Câu 4 có nhớ khoảng cách từ tâm I đến trục Ox bằng |y_I| không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy ra thêm 1 bài toán viết phương trình đường tròn có tâm thuộc đường thẳng d và đi qua 2 điểm A, B cho trước để tôi luyện tiếp.
```
