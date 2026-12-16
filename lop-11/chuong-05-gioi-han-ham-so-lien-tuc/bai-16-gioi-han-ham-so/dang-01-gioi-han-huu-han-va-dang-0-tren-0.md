# 🔹 Bài 16 (Lớp 11) – Dạng 01: Giới hạn hữu hạn & Dạng vô định $\dfrac{0}{0}$

> **Mục tiêu:** Nhận diện đúng dạng vô định $\dfrac{0}{0}$ khi thay $x = x_0$, thành thạo $3$ kỹ thuật khử nhân tử $(x - x_0)$ (*phân tích nhân tử, nhân liên hợp bậc hai/bậc ba, thêm–bớt hằng số*) và giải chuẩn bài toán tìm tham số để hàm số có giới hạn hữu hạn.

---

## 1. Quy trình khử dạng vô định $\dfrac{0}{0}$ khi $x \to x_0$
Khi thay $x = x_0$ vào phân thức $\dfrac{f(x)}{g(x)}$ mà được cả tử và mẫu đều bằng $0$, ta phải làm xuất hiện và rút gọn nhân tử chung **$(x - x_0)$**:
- **Kỹ thuật 1 — Tử và mẫu là đa thức:** Phân tích nhân tử bằng nghiệm hoặc sơ đồ Horner:
  $$ax^2 + bx + c = a(x - x_1)(x - x_2) \qquad (\text{luôn nhớ giữ hệ số } a!)$$
- **Kỹ thuật 2 — Có chứa căn thức ($\sqrt{A} - B$ hoặc $\sqrt[3]{A} - B$):** Nhân cả tử và mẫu với biểu thức liên hợp tương ứng:
  + Bậc hai: $\sqrt{A} - B = \dfrac{A - B^2}{\sqrt{A} + B}$
  + Bậc ba: $\sqrt[3]{A} - B = \dfrac{A - B^3}{(\sqrt[3]{A})^2 + B\sqrt[3]{A} + B^2}$
- **Kỹ thuật 3 — Kết hợp hai căn khác bậc ($\sqrt{A} - \sqrt[3]{B}$):** Tính giá trị tại $x_0$ của một căn (giả sử bằng hằng số $c$), rồi **thêm và bớt $c$** trên tử số để tách thành $2$ phân thức riêng: $(\sqrt{A} - c) - (\sqrt[3]{B} - c)$!
- **Với bài toán tìm tham số để $\lim_{x \to x_0} \dfrac{f(x)}{x - x_0} = L$ (hữu hạn):** Vì mẫu tiến tới $0$, điều kiện bắt buộc đầu tiên là **$f(x_0) = 0$** (tức $x_0$ phải là nghiệm của tử số!), sau đó mới rút gọn $(x - x_0)$ rồi cho giới hạn bằng $L$.

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Quên giữ hệ số $a$ khi phân tích tam thức bậc hai:** Ví dụ $2x^2 - 5x + 2$ có nghiệm $2$ và $\dfrac{1}{2}$, nếu viết nhầm thành $(x - 2)\left(x - \dfrac{1}{2}\right)$ là thiếu mất hệ số $a = 2$ (đúng phải là $(x - 2)(2x - 1)$!).
2. **Ngộ nhận $\lim_{x \to x_0} f(x)$ luôn bằng $f(x_0)$:** Giá trị $\lim_{x \to x_0} f(x)$ **không phụ thuộc** vào việc hàm số nhận giá trị bao nhiêu tại đúng $x = x_0$ (điều này chỉ dùng khi đề cho thêm chữ *"liên tục"* ở Bài 17!).
3. **Nhân liên hợp sai dấu hoặc quên đổi mẫu thành $(A^2 + AB + B^2)$ ở căn bậc ba.**

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Phân tích nhân tử)
Tính giá trị giới hạn sau (viết kết quả dưới dạng số thập phân):
$$L = \lim_{x \to 2} \frac{2x^2 - 5x + 2}{x^2 - 4}$$

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Khi $x \to 2$, tử số và mẫu số cùng tiến tới $0$ (dạng $\dfrac{0}{0}$).
- Phân tích tử và mẫu thành nhân tử để khử $(x - 2)$:
  $$L = \lim_{x \to 2} \frac{(x - 2)(2x - 1)}{(x - 2)(x + 2)} = \lim_{x \to 2} \frac{2x - 1}{x + 2} = \frac{2\cdot 2 - 1}{2 + 2} = \frac{3}{4} = 0{,}75$$
- **Đáp số:** `0,75` *(Bẫy: quên hệ số $2$ khi phân tích $2x^2 - 5x + 2$ sẽ tính sai thành $\dfrac{1,5}{4}$).*

</details>

---

### 🟡 Câu 2 (Mức 2 — Gài bẫy nhân liên hợp)
Tính giá trị giới hạn sau (viết kết quả dưới dạng số thập phân):
$$I = \lim_{x \to 3} \frac{\sqrt{x + 1} - 2}{x^2 - 4x + 3}$$

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Khi $x \to 3$, tử số bằng $\sqrt{4} - 2 = 0$, mẫu số bằng $3^2 - 4\cdot 3 + 3 = 0$ (dạng $\dfrac{0}{0}$).
- Phân tích mẫu $x^2 - 4x + 3 = (x - 3)(x - 1)$ và nhân liên hợp tử số với $(\sqrt{x + 1} + 2)$:
  $$I = \lim_{x \to 3} \frac{(x + 1) - 4}{(x - 3)(x - 1)\left(\sqrt{x + 1} + 2\right)} = \lim_{x \to 3} \frac{x - 3}{(x - 3)(x - 1)\left(\sqrt{x + 1} + 2\right)}$$
- Rút gọn $(x - 3)$ ở tử và mẫu:
  $$I = \lim_{x \to 3} \frac{1}{(x - 1)\left(\sqrt{x + 1} + 2\right)} = \frac{1}{(3 - 1)(\sqrt{3 + 1} + 2)} = \frac{1}{2 \cdot (2 + 2)} = \frac{1}{8} = 0{,}125$$
- **Đáp số:** `0,125`

</details>

---

### 🟠 Câu 3 (Mức 3 — Vận dụng / Tìm tham số từ giới hạn $\frac{0}{0}$ & bẫy $f(x_0)$)
Cho hàm số $f(x) = \begin{cases} \dfrac{x^2 - ax + b}{x - 2} & \text{khi } x \ne 2 \\ 5 & \text{khi } x = 2 \end{cases}$. Biết rằng $\lim_{x \to 2} f(x) = 3$. Tính giá trị biểu thức $T = a + b$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Khi $x \to 2$ ($x \ne 2$), ta xét $\lim_{x \to 2} \dfrac{x^2 - ax + b}{x - 2} = 3$ *(lưu ý giá trị $f(2) = 5$ không tham gia vào giới hạn này!)*.
- Vì mẫu số $(x - 2) \to 0$ khi $x \to 2$, để giới hạn hữu hạn bằng $3$, tử số bắt buộc phải bằng $0$ tại $x = 2$:
  $$2^2 - 2a + b = 0 \Leftrightarrow b = 2a - 4$$
- Thay $b = 2a - 4$ trở lại vào tử số để phân tích nhân tử:
  $$x^2 - ax + 2a - 4 = (x^2 - 4) - a(x - 2) = (x - 2)(x + 2 - a)$$
- Rút gọn $(x - 2)$ rồi lấy giới hạn:
  $$\lim_{x \to 2} \frac{(x - 2)(x + 2 - a)}{x - 2} = \lim_{x \to 2} (x + 2 - a) = 4 - a$$
- Cho $4 - a = 3 \Leftrightarrow a = 1$, suy ra $b = 2\cdot 1 - 4 = -2$.
- Vậy $T = a + b = 1 + (-2) = -1$.
- **Đáp số:** `-1` *(Bẫy: ngộ nhận $\lim_{x \to 2} f(x) = f(2) = 5$ sẽ giải sai thành $a = -1, b = -6$).*

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Thêm–bớt hằng số với căn bậc hai & căn bậc ba)
Tính giá trị biểu thức:
$$K = 12 \cdot \lim_{x \to 1} \frac{\sqrt{x + 3} - \sqrt[3]{x + 7}}{x - 1}$$

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Khi $x = 1$: $\sqrt{1 + 3} = 2$ và $\sqrt[3]{1 + 7} = 2$, nên tử bằng $0$, mẫu bằng $0$ (dạng $\dfrac{0}{0}$).
- **Thêm và bớt hằng số $2$** vào tử số để tách thành $2$ giới hạn riêng:
  $$\frac{\sqrt{x + 3} - \sqrt[3]{x + 7}}{x - 1} = \frac{\sqrt{x + 3} - 2}{x - 1} - \frac{\sqrt[3]{x + 7} - 2}{x - 1}$$
- Tính từng giới hạn bằng liên hợp bậc hai và bậc ba:
  + $\lim_{x \to 1} \dfrac{\sqrt{x + 3} - 2}{x - 1} = \lim_{x \to 1} \dfrac{(x + 3) - 4}{(x - 1)(\sqrt{x + 3} + 2)} = \lim_{x \to 1} \dfrac{1}{\sqrt{x + 3} + 2} = \dfrac{1}{2 + 2} = \dfrac{1}{4}$.
  + $\lim_{x \to 1} \dfrac{\sqrt[3]{x + 7} - 2}{x - 1} = \lim_{x \to 1} \dfrac{(x + 7) - 8}{(x - 1)\left[(\sqrt[3]{x + 7})^2 + 2\sqrt[3]{x + 7} + 4\right]} = \dfrac{1}{4 + 4 + 4} = \dfrac{1}{12}$.
- Hiệu hai giới hạn là $\dfrac{1}{4} - \dfrac{1}{12} = \dfrac{1}{6}$.
- Do đó $K = 12 \cdot \dfrac{1}{6} = 2$.
- **Đáp số:** `2`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 01
```text
Bạn là gia sư Toán 11 hỗ trợ tôi tự ôn Bài 16 – Dạng 01: Giới hạn hữu hạn & Dạng 0/0 (Toán 11 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: tôi có giữ đúng hệ số đầu a khi phân tích đa thức thành nhân tử không, có nhớ f(x0) không quyết định lim f(x) ở Câu 3 không, hay ở Câu 4 có thêm–bớt đúng hằng số 2 và dùng đúng công thức liên hợp bậc ba không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy ra thêm 1 bài toán khử 0/0 bậc ba trên tử hoặc tìm a, b từ lim_{x->1} (√(ax+b) - 2)/(x-1) = 3/4 để tôi luyện tiếp.
```
