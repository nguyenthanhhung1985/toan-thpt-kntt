# 🔹 Bài 16 – Dạng 02: Xác định Parabol $(P): y = ax^2 + bx + c$ qua dữ kiện

> **Mục tiêu:** Thiết lập nhanh phương trình parabol bằng hệ 3 phương trình hoặc dạng đỉnh $y = a(x - x_I)^2 + y_I$, xử lý gọn bài toán xác định quỹ đạo parabol thực tế và kết hợp điều kiện tương giao.

---

## 1. Hai cách thiết lập phương trình Parabol tối ưu
- **Cách 1 (Dạng tổng quát $y = ax^2 + bx + c$ — dùng khi biết $3$ điểm đi qua hoặc trục đối xứng):**
  + $(P)$ đi qua $M(x_0; y_0)$ $\Longrightarrow a x_0^2 + b x_0 + c = y_0$.
  + $(P)$ cắt trục tung tại tung độ $y_0$ (tức qua $(0; y_0)$) $\Longrightarrow c = y_0$.
  + $(P)$ có trục đối xứng $x = x_I$ $\Longrightarrow -\dfrac{b}{2a} = x_I \Leftrightarrow b = -2a x_I$.
- **Cách 2 (Dạng đỉnh $y = a(x - x_I)^2 + y_I$ — SIÊU NHANH khi đề cho trước đỉnh $I(x_I; y_I)$):**
  + Chỉ còn duy nhất $1$ ẩn là $a$! Thay tọa độ $1$ điểm đi qua nữa là giải ra ngay $a$, rồi khai triển hằng đẳng thức để tìm $b, c$ (nếu đề hỏi).

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Dùng phương trình đỉnh $I(x_I; y_I)$ bị thiếu điều kiện hoặc sai dấu:** Viết nhầm thành $y = a(x + x_I)^2 + y_I$ hoặc quên kiểm tra điều kiện $a \ne 0$ (hay $a > 0$, $a < 0$ theo đề).
2. **Đảo nhầm $x$ và $y$ khi giải hệ phương trình từ điểm đi qua:** Thay nhầm $a y_0^2 + b y_0 + c = x_0$ khi vội.
3. **Quên dấu trừ ở phương trình trục đối xứng $-\dfrac{b}{2a} = x_I$:** Hay viết nhầm thành $\dfrac{b}{2a} = x_I$.

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản)
Biết parabol $(P): y = ax^2 + bx + 2$ đi qua hai điểm $A(1; 0)$ và $B(3; 2)$. Tính giá trị biểu thức $S = a + 2b$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Vì $(P)$ đi qua $A(1; 0)$ và $B(3; 2)$, ta thay lần lượt tọa độ hai điểm vào phương trình $(P)$:
  $$\begin{cases} a\cdot 1^2 + b\cdot 1 + 2 = 0 \\ a\cdot 3^2 + b\cdot 3 + 2 = 2 \end{cases} \Leftrightarrow \begin{cases} a + b = -2 \\ 9a + 3b = 0 \end{cases} \Leftrightarrow \begin{cases} a + b = -2 \\ 3a + b = 0 \end{cases}$$
- Trừ vế theo vế phương trình dưới cho phương trình trên: $2a = 2 \Leftrightarrow a = 1$, suy ra $b = -3$.
- Vậy $S = a + 2b = 1 + 2\cdot (-3) = -5$.
- **Đáp số:** `-5`

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy dạng đỉnh & dấu hệ số $b$)
Biết parabol $(P): y = ax^2 + bx + c$ ($a \ne 0$) có đỉnh là $I(2; -1)$ và cắt trục tung tại điểm có tung độ bằng $3$. Tính tích $P = a \cdot b \cdot c$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Vì $(P)$ có đỉnh là $I(2; -1)$ nên phương trình $(P)$ có dạng:
  $$y = a(x - 2)^2 - 1$$
- Do $(P)$ cắt trục tung $Oy$ tại điểm có tung độ $3$ (tức đi qua điểm $(0; 3)$), thay $x = 0, y = 3$ vào:
  $$a(0 - 2)^2 - 1 = 3 \Leftrightarrow 4a = 4 \Leftrightarrow a = 1$$
- Khai triển phương trình parabol:
  $$y = (x - 2)^2 - 1 = x^2 - 4x + 3$$
- Suy ra $a = 1$, $b = -4$, $c = 3$. Vậy $P = 1 \cdot (-4) \cdot 3 = -12$.
- **Đáp số:** `-12` *(Bẫy: viết nhầm phương trình đỉnh thành $y = a(x + 2)^2 - 1$ sẽ ra sai $b = +4$ và $P = +12$).*

</details>

---

### 🟠 Câu 3 (Mức 3 — Thực tế / Tìm parabol quỹ đạo tia nước)
Một kỹ sư ghi lại quỹ đạo của một tia nước phun ra từ vòi là một parabol $h(x) = ax^2 + bx + c$, trong đó $h$ (mét) là độ cao của tia nước so với mặt đất tại vị trí cách đầu vòi $x$ (mét) theo phương ngang ($x \ge 0$). Biết đầu vòi đặt ở độ cao $3\text{ m}$ (tại $x = 0$ thì $h = 3$) và tia nước đạt độ cao tối đa là $4\text{ m}$ tại vị trí cách đầu vòi $2\text{ m}$. Hỏi tia nước rơi chạm mặt đất ($h = 0$) tại vị trí cách đầu vòi bao nhiêu mét theo phương ngang?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Theo giả thiết, parabol $h(x)$ có đỉnh là $I(2; 4)$ nên có dạng:
  $$h(x) = a(x - 2)^2 + 4$$
- Tại $x = 0$, $h(0) = 3$, suy ra:
  $$a(0 - 2)^2 + 4 = 3 \Leftrightarrow 4a = -1 \Leftrightarrow a = -\frac{1}{4}$$
- Do đó phương trình quỹ đạo tia nước là $h(x) = -\dfrac{1}{4}(x - 2)^2 + 4$.
- Tia nước chạm mặt đất khi $h(x) = 0$:
  $$-\frac{1}{4}(x - 2)^2 + 4 = 0 \Leftrightarrow (x - 2)^2 = 16 \Leftrightarrow x - 2 = 4 \text{ hoặc } x - 2 = -4$$
- Vì $x > 0$ nên $x = 6\text{ (m)}$.
- **Đáp số:** `6`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Kết hợp Parabol và Tương giao Vi-ét)
Cho parabol $(P): y = ax^2 + bx + c$ ($a > 0$) nhận đường thẳng $x = 1$ làm trục đối xứng, có giá trị nhỏ nhất bằng $-2$ và cắt đường thẳng $d: y = 2x + 4$ tại hai điểm $A, B$ có hoành độ $x_A, x_B$ thỏa mãn $x_A^2 + x_B^2 = 26$. Tính giá trị $y(4)$ của parabol $(P)$ tại $x = 4$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Vì $a > 0$, $(P)$ đạt GTNN bằng $-2$ tại trục đối xứng $x = 1$, nên đỉnh parabol là $I(1; -2)$. Phương trình $(P)$ có dạng:
  $$y = a(x - 1)^2 - 2 = ax^2 - 2ax + a - 2 \quad (a > 0)$$
- Phương trình hoành độ giao điểm của $(P)$ và $d: y = 2x + 4$ là:
  $$ax^2 - 2ax + a - 2 = 2x + 4 \Leftrightarrow ax^2 - (2a + 2)x + a - 6 = 0$$
  *(Kiểm tra: $\Delta' = (a + 1)^2 - a(a - 6) = 8a + 1 > 0$ luôn đúng với mọi $a > 0$ nên luôn có hai nghiệm phân biệt $x_A, x_B$).*
- Theo định lí Vi-ét: $x_A + x_B = \dfrac{2a + 2}{a}$ và $x_A x_B = \dfrac{a - 6}{a}$.
- Thay vào giả thiết $x_A^2 + x_B^2 = (x_A + x_B)^2 - 2x_A x_B = 26$:
  $$\left(\frac{2a + 2}{a}\right)^2 - 2\cdot \frac{a - 6}{a} = 26 \Leftrightarrow \frac{4a^2 + 8a + 4 - 2a^2 + 12a}{a^2} = 26$$
  $$\Leftrightarrow 2a^2 + 20a + 4 = 26a^2 \Leftrightarrow 24a^2 - 20a - 4 = 0 \Leftrightarrow 6a^2 - 5a - 1 = 0 \Leftrightarrow a = 1 \text{ hoặc } a = -\frac{1}{6}$$
- Vì $a > 0$ nên chọn $a = 1$. Khi đó $(P): y = (x - 1)^2 - 2$.
- Giá trị cần tìm là $y(4) = (4 - 1)^2 - 2 = 9 - 2 = 7$.
- **Đáp số:** `7`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 02
```text
Bạn là gia sư Toán 10 hỗ trợ tôi tự ôn Bài 16 – Dạng 02: Xác định Parabol qua dữ kiện (Toán 10 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: tôi có biết dùng dạng đỉnh y = a(x - x_I)^2 + y_I để rút gọn ẩn không, có viết nhầm dấu trong (x - x_I) không, hay ở Câu 4 có biến đổi đúng hệ thức Vi-ét x_A^2 + x_B^2 không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy ra thêm 1 bài toán xác định parabol đi qua 3 điểm hoặc biết đỉnh và điểm đi qua để tôi luyện tiếp.
```
