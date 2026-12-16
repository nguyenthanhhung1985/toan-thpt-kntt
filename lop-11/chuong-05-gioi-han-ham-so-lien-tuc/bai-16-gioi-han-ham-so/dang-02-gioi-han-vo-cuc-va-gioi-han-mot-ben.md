# 🔹 Bài 16 (Lớp 11) – Dạng 02: Giới hạn vô cực, Giới hạn một bên & Bẫy $x \to -\infty$

> **Mục tiêu:** Không bao giờ sai dấu khi rút $\sqrt{x^2} = -x$ lúc $x \to -\infty$ hay phá dấu giá trị tuyệt đối $|x - x_0|$ khi $x \to x_0^-$, biết điều kiện tồn tại giới hạn qua hai giới hạn một bên và giải đúng bài toán tham số dạng $\infty - \infty$ khi $x \to -\infty$.

---

## 1. Quy tắc xét dấu chuẩn khi $x \to -\infty$ và $x \to x_0^\pm$
- **Khi $x \to -\infty$ (tức $x < 0$):**
  + Luôn nhớ: **$\sqrt{x^2} = |x| = -x$**!
  + Do đó khi chia cả tử và mẫu cho $x < 0$ để đưa $x$ vào trong căn bậc hai:
    $$\frac{\sqrt{ax^2 + bx + c}}{x} = \frac{|x|\sqrt{a + \dfrac{b}{x} + \dfrac{c}{x^2}}}{x} = -\sqrt{a + \frac{b}{x} + \frac{c}{x^2}} \quad (\text{có dấu TRỪ ở trước căn!})$$
- **Khi xét giới hạn một bên ($x \to x_0^+$ hoặc $x \to x_0^-$):**
  + $x \to x_0^+$ nghĩa là $x > x_0 \Rightarrow x - x_0 > 0 \Rightarrow |x - x_0| = +(x - x_0)$.
  + $x \to x_0^-$ nghĩa là $x < x_0 \Rightarrow x - x_0 < 0 \Rightarrow |x - x_0| = -(x - x_0)$.
- **Điều kiện tồn tại $\lim_{x \to x_0} f(x)$:**
  $$\lim_{x \to x_0} f(x) = L \quad \Longleftrightarrow \quad \lim_{x \to x_0^+} f(x) = \lim_{x \to x_0^-} f(x) = L$$

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Quên dấu trừ khi rút $\sqrt{x^2}$ lúc $x \to -\infty$:** Đây là lỗi sai phổ biến nhất của toàn Chương V! Với $x \to -\infty$, $\sqrt{9x^2} = -3x$ (chứ không phải $+3x$!).
2. **Phá sai dấu trị tuyệt đối khi $x \to x_0^-$:** Thấy $|x - 2|$ liền bỏ luôn dấu trị tuyệt đối thành $(x - 2)$, quên rằng $x \to 2^-$ tức là $x < 2 \Rightarrow |x - 2| = 2 - x$!
3. **Làm ngược dấu tham số $b$ trong $\lim_{x \to -\infty} (\sqrt{4x^2 + ax + 1} + bx) = L$:** Vì khi $x \to -\infty$ thì $\sqrt{4x^2 + \dots} \approx -2x$ (dương!), nên muốn triệt tiêu vô cực với $+bx$ thì phải có **$-2 + b = 0 \Leftrightarrow b = +2$** (chứ không phải $b = -2$ như khi $n \to +\infty$!).

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Giới hạn $x \to -\infty$)
Tính giá trị giới hạn:
$$A = \lim_{x \to -\infty} \frac{\sqrt{9x^2 - 2x + 1} + 2x}{x - 3}$$

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Khi $x \to -\infty$ ($x < 0$), rút $|x| = -x$ ra khỏi căn bậc hai:
  $$\sqrt{9x^2 - 2x + 1} = |x|\sqrt{9 - \frac{2}{x} + \frac{1}{x^2}} = -x\sqrt{9 - \frac{2}{x} + \frac{1}{x^2}}$$
- Chia cả tử và mẫu cho $x \ne 0$:
  $$A = \lim_{x \to -\infty} \frac{-\sqrt{9 - \dfrac{2}{x} + \dfrac{1}{x^2}} + 2}{1 - \dfrac{3}{x}} = \frac{-\sqrt{9} + 2}{1} = \frac{-3 + 2}{1} = -1$$
- **Đáp số:** `-1` *(Bẫy: quên dấu âm khi rút $\sqrt{x^2} = -x$ sẽ tính sai thành $\dfrac{3 + 2}{1} = 5$).*

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy trị tuyệt đối khi $x \to x_0^-$)
Tính giá trị tổng hai giới hạn một bên sau:
$$B = \lim_{x \to 2^-} \frac{x^2 - 5x + 6}{|x - 2|} + \lim_{x \to 1^+} \frac{2x^2 - 2}{x - 1}$$

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Ở giới hạn thứ nhất, khi $x \to 2^-$ thì $x < 2 \Rightarrow x - 2 < 0$, nên $|x - 2| = -(x - 2)$:
  $$\lim_{x \to 2^-} \frac{(x - 2)(x - 3)}{-(x - 2)} = \lim_{x \to 2^-} [-(x - 3)] = -(2 - 3) = 1$$
- Ở giới hạn thứ hai, rút gọn $(x - 1)$:
  $$\lim_{x \to 1^+} \frac{2(x - 1)(x + 1)}{x - 1} = \lim_{x \to 1^+} 2(x + 1) = 2(1 + 1) = 4$$
- Vậy $B = 1 + 4 = 5$.
- **Đáp số:** `5` *(Bẫy: phá nhầm $|x - 2| = x - 2$ khi $x \to 2^-$ sẽ ra $-1 + 4 = 3$).*

</details>

---

### 🟠 Câu 3 (Mức 3 — Vận dụng / Điều kiện tồn tại giới hạn hàm hai nhánh)
Cho hàm số $f(x) = \begin{cases} \dfrac{x^2 - 9}{x - 3} & \text{khi } x > 3 \\ x^2 - m & \text{khi } x < 3 \end{cases}$. Tìm giá trị của tham số $m$ sao cho tồn tại giới hạn hữu hạn $\lim_{x \to 3} f(x)$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Tính giới hạn bên phải tại $x = 3$:
  $$\lim_{x \to 3^+} f(x) = \lim_{x \to 3^+} \frac{(x - 3)(x + 3)}{x - 3} = \lim_{x \to 3^+} (x + 3) = 6$$
- Tính giới hạn bên trái tại $x = 3$:
  $$\lim_{x \to 3^-} f(x) = \lim_{x \to 3^-} (x^2 - m) = 3^2 - m = 9 - m$$
- Hàm số tồn tại giới hạn hữu hạn tại $x = 3$ khi và chỉ khi hai giới hạn một bên bằng nhau:
  $$\lim_{x \to 3^+} f(x) = \lim_{x \to 3^-} f(x) \Leftrightarrow 9 - m = 6 \Leftrightarrow m = 3$$
- **Đáp số:** `3`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Tham số $a, b$ dạng $\infty - \infty$ khi $x \to -\infty$)
Biết rằng $\lim_{x \to -\infty} \left(\sqrt{4x^2 + ax + 1} + bx\right) = 3$ (với $a, b$ là các số thực). Tính giá trị biểu thức $P = a + 5b$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Vì $x \to -\infty$ ($x < 0$), ta rút $|x| = -x$ ra khỏi căn thức:
  $$\sqrt{4x^2 + ax + 1} + bx = -x\sqrt{4 + \frac{a}{x} + \frac{1}{x^2}} + bx = x\left(-\sqrt{4 + \frac{a}{x} + \frac{1}{x^2}} + b\right)$$
- Khi $x \to -\infty$, biểu thức trong ngoặc tiến tới $(-2 + b)$. Để giới hạn không tiến ra $\pm\infty$ (mà hữu hạn bằng $3$), bắt buộc phải có:
  $$-2 + b = 0 \Leftrightarrow b = 2$$
- Thay $b = 2$ vào rồi nhân lượng liên hợp (lưu ý đây mới chính là dạng $\infty - \infty$ khi $x \to -\infty$ vì $2x \to -\infty$):
  $$\lim_{x \to -\infty} \left(\sqrt{4x^2 + ax + 1} + 2x\right) = \lim_{x \to -\infty} \frac{(4x^2 + ax + 1) - 4x^2}{\sqrt{4x^2 + ax + 1} - 2x} = \lim_{x \to -\infty} \frac{ax + 1}{\sqrt{4x^2 + ax + 1} - 2x}$$
- Chia cả tử và mẫu cho $x < 0$ (nhớ $\dfrac{\sqrt{4x^2 + ax + 1}}{x} = -\sqrt{4 + \dfrac{a}{x} + \dfrac{1}{x^2}}$):
  $$= \lim_{x \to -\infty} \frac{a + \dfrac{1}{x}}{-\sqrt{4 + \dfrac{a}{x} + \dfrac{1}{x^2}} - 2} = \frac{a}{-2 - 2} = -\frac{a}{4}$$
- Theo giả thiết $-\dfrac{a}{4} = 3 \Leftrightarrow a = -12$.
- Vậy $P = a + 5b = -12 + 5\cdot 2 = -2$.
- **Đáp số:** `-2` *(Bẫy: chọn nhầm $b = -2$ theo thói quen của $x \to +\infty$).*

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 02
```text
Bạn là gia sư Toán 11 hỗ trợ tôi tự ôn Bài 16 – Dạng 02: Giới hạn vô cực & Giới hạn một bên (Toán 11 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: khi x → -∞ tôi có đổi đúng √(x^2) = -x không, khi x → 2^- tôi có phá đúng |x - 2| = -(x - 2) không, hay ở Câu 4 tôi có tìm đúng dấu b = +2 trước khi nhân liên hợp không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy ra thêm 1 bài toán tính giới hạn một bên dạng phân thức L/0 khi x → 2^+ và x → 2^- để tôi luyện phản xạ xét dấu vô cực.
```
