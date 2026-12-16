# 🔹 Bài 3 (Lớp 12) – Dạng 03: Tham số $m$ tìm tiệm cận & Tính chất hình học của tiệm cận

> **Mục tiêu:** Giải chuẩn xác bài toán chứa tham số $m$ liên quan đến số đường tiệm cận đứng (khử nghiệm tử – mẫu và điều kiện miền căn thức), đồng thời vận dụng tốt tính chất tâm đối xứng và khoảng cách từ $M \in (C)$ đến $2$ đường tiệm cận.

---

## 1. Bảng điều kiện chuẩn Tham số $m$ & Khoảng cách tiệm cận

| Bài toán | Điều kiện / Công thức chuẩn | Lưu ý bắt buộc |
|---|---|---|
| **Phân thức $\dfrac{x - m}{g(x)}$ có đúng $1$ TCĐ** *(khi $g(x) = 0$ có $2$ nghiệm $x_1 \ne x_2$)* | Tử phải triệt tiêu được đúng $1$ nghiệm của mẫu:<br>$$m = x_1 \quad \text{hoặc} \quad m = x_2$$ | Nếu nghiệm $x_1$ của mẫu là **nghiệm bội $2$** thì tử bậc $1$ vẫn không triệt tiêu hết được! |
| **$\dfrac{\sqrt{x - 1}}{x^2 - 8x + m}$ có đúng $2$ TCĐ** | Mẫu $x^2 - 8x + m = 0$ có $2$ nghiệm phân biệt $x_1 < x_2$ thỏa **$x_1 \ge 1$**! | **Cẩn thận điểm biên $x_1 = 1$:** $\dfrac{\sqrt{x - 1}}{(x - 1)(x - x_2)} = \dfrac{1}{\sqrt{x-1}(x-x_2)} \to \infty$ khi $x \to 1^+$ $\Rightarrow$ **VẪN LÀ TCĐ!** |
| **Tích khoảng cách từ $M \in (C)$** của $y = \dfrac{ax+b}{cx+d}$ tới $2$ tiệm cận | Đưa về $y = y_0 + \dfrac{k}{x - x_0}$ $\Rightarrow$ **$d_1 \cdot d_2 = |k|$** | $d_1 + d_2 \ge 2\sqrt{|k|}$ và $d_1^2 + d_2^2 \ge 2|k|$ (Cô-si!). |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Ở hàm chứa $\sqrt{x - 1}$ trên tử, bỏ quên giá trị biên $m = 7$** (khi $x_1 = 1$): Tưởng $\sqrt{x - 1}$ triệt tiêu hết $(x - 1)$ ở mẫu, nhưng thực tế bậc mẫu là $1$ lớn hơn bậc căn $\frac{1}{2}$, nên $\lim_{x \to 1^+} y = \pm\infty$ vẫn là tiệm cận đứng!
2. **Với $y = \dfrac{mx - 3}{x - m}$, quên kiểm tra điều kiện $ad - bc \ne 0$:** Nếu $m^2 - 3 = 0$ thì hàm suy biến thành hàm hằng không có tiệm cận đứng!
3. **Tính sai khoảng cách từ điểm $M(x_0; y_0)$ đến đường tiệm cận đứng/ngang:** Phải là $|x_0 - x_{\text{TCĐ}}|$ và $|y_0 - y_{\text{TCN}}|$.

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Giao điểm $2$ tiệm cận nằm trên đường thẳng)
Cho hàm số $y = \dfrac{mx - 3}{x - m}$ ($m^2 \ne 3$). Tìm giá trị của tham số $m$ để giao điểm $I$ của hai đường tiệm cận của đồ thị hàm số nằm trên đường thẳng $2x + y - 9 = 0$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Vì $m^2 \ne 3$ nên tử và mẫu không có nghiệm chung.
- Đồ thị hàm số có:
  + Tiệm cận đứng: $x = m$.
  + Tiệm cận ngang: $y = m$.
- Giao điểm của hai đường tiệm cận là $I(m; m)$.
- Để $I$ thuộc đường thẳng $2x + y - 9 = 0$ thì:
  $$2m + m - 9 = 0 \Leftrightarrow 3m = 9 \Leftrightarrow m = 3$$
- Kiểm tra lại $3^2 = 9 \ne 3$ (thỏa mãn).
- **Đáp số:** `3`

</details>

---

### 🟡 Câu 2 (Mức 2 — Tìm $m$ để đồ thị hàm phân thức có đúng $1$ tiệm cận đứng)
Tìm tổng tất cả các giá trị thực của tham số $m$ để đồ thị hàm số $y = \dfrac{x - m}{x^2 - 5x + 4}$ có **đúng $1$** đường tiệm cận đứng.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Mẫu thức $x^2 - 5x + 4 = (x - 1)(x - 4) = 0 \Leftrightarrow x = 1$ hoặc $x = 4$.
- Để đồ thị có **đúng $1$** tiệm cận đứng (thay vì $2$), thì đúng $1$ trong $2$ nghiệm của mẫu phải là nghiệm của tử số $x - m = 0$ (để rút gọn nhân tử chung làm giới hạn tại điểm đó hữu hạn):
  + Nếu $m = 1$: $y = \dfrac{1}{x - 4}$ ($x \ne 1$) $\Rightarrow$ chỉ có $1$ TCĐ là $x = 4$.
  + Nếu $m = 4$: $y = \dfrac{1}{x - 1}$ ($x \ne 4$) $\Rightarrow$ chỉ có $1$ TCĐ là $x = 1$.
- Tổng các giá trị thỏa mãn của $m$ là $1 + 4 = 5$.
- **Đáp số:** `5`

</details>

---

### 🟠 Câu 3 (Mức 3 — Gài bẫy Tham số $m$ hàm chứa căn có $2$ tiệm cận đứng)
Có bao nhiêu giá trị **nguyên** của tham số $m$ để đồ thị hàm số $y = \dfrac{\sqrt{x - 1}}{x^2 - 8x + m}$ có **đúng $2$** đường tiệm cận đứng?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Tập xác định đòi hỏi $x \ge 1$ và $x^2 - 8x + m \ne 0$.
- Để đồ thị có đúng $2$ đường tiệm cận đứng thì phương trình $g(x) = x^2 - 8x + m = 0$ phải có **$2$ nghiệm phân biệt** $x_1 < x_2$ sao cho cả hai đều có lân cận trong miền $x \ge 1$, tức là **$1 \le x_1 < x_2$**:
  + Điều kiện $2$ nghiệm phân biệt: $\Delta' = 16 - m > 0 \Leftrightarrow m < 16$.
  + Do hoành độ đỉnh parabol là $\dfrac{S}{2} = 4 > 1$ sẵn rồi, nên để $1 \le x_1 < x_2$ ta chỉ cần $g(1) \ge 0 \Leftrightarrow 1 - 8 + m \ge 0 \Leftrightarrow m \ge 7$.
  + *(Kiểm tra riêng tại $m = 7$: mẫu thành $(x - 1)(x - 7)$, khi đó $y = \dfrac{1}{\sqrt{x - 1}(x - 7)}$ vẫn có $\lim_{x \to 1^+} y = -\infty$ và $\lim_{x \to 7^\pm} y = \pm\infty$, nên vẫn có **đúng $2$** TCĐ!)*
- Vậy $7 \le m < 16$. Các giá trị nguyên là $m \in \{7; 8; 9; 10; 11; 12; 13; 14; 15\}$. Có $9$ giá trị.
- **Đáp số:** `9` *(Bẫy: quên xét $m = 7$ chỉ lấy $8 \le m \le 15$ ra `8`).*

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Cực trị khoảng cách từ điểm $M \in (C)$ đến $2$ tiệm cận)
Cho hàm số $y = \dfrac{2x + 1}{x - 1}$ có đồ thị $(C)$. Lấy một điểm $M$ bất kỳ thuộc $(C)$, gọi $d_1$ và $d_2$ lần lượt là khoảng cách từ $M$ đến tiệm cận đứng và tiệm cận ngang của $(C)$. Tìm giá trị nhỏ nhất của biểu thức $T = d_1^2 + d_2^2$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Đồ thị $(C)$ có tiệm cận đứng là $x = 1$ (hay $x - 1 = 0$) và tiệm cận ngang là $y = 2$ (hay $y - 2 = 0$).
- Chia tử cho mẫu: $y = 2 + \dfrac{3}{x - 1}$. Gọi điểm $M\left(x_0;\; 2 + \dfrac{3}{x_0 - 1}\right) \in (C)$ với $x_0 \ne 1$.
- Tính khoảng cách từ $M$ đến hai đường tiệm cận:
  + $d_1 = |x_0 - 1|$.
  + $d_2 = |y_0 - 2| = \left|\dfrac{3}{x_0 - 1}\right|$.
- Suy ra tích $d_1 \cdot d_2 = |x_0 - 1| \cdot \dfrac{3}{|x_0 - 1|} = 3$ (không đổi!).
- Áp dụng bất đẳng thức Cô-si cho $2$ số dương $d_1^2, d_2^2$:
  $$T = d_1^2 + d_2^2 \ge 2\sqrt{d_1^2 \cdot d_2^2} = 2 \cdot (d_1 d_2) = 2 \cdot 3 = 6$$
- Dấu bằng đạt được khi $d_1 = d_2 = \sqrt{3}$ (tức $x_0 = 1 \pm \sqrt{3}$).
- **Đáp số:** `6`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 03
```text
Bạn là gia sư Toán 12 hỗ trợ tôi tự ôn Bài 3 – Dạng 03: Tham số m & Khoảng cách tiệm cận (Toán 12 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: ở Câu 3 tôi có giải thích được vì sao m = 7 (làm mẫu có nghiệm x = 1) vẫn cho ra 2 tiệm cận đứng không, và ở Câu 4 có thiết lập đúng tích không đổi d₁·d₂ = 3 trước khi dùng Cô-si không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: trong Câu 4, chu vi hình chữ nhật tạo bởi điểm M và hai đường tiệm cận đạt giá trị nhỏ nhất bằng bao nhiêu?
```
