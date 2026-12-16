# 🔹 Bài 4 (Lớp 12) – Dạng 03: Tương giao hai đồ thị & Biện luận số nghiệm phương trình

> **Mục tiêu:** Đọc chính xác số nghiệm của phương trình $f(x) = m$ từ bảng biến thiên (`Bài 1.24` SGK), biết biến đổi cô lập tham số $m$ về đúng hàm gốc và giải tốt bài toán tương giao giữa đường thẳng với đồ thị hàm phân thức $1/1$ và $2/1$.

---

## 1. Bảng quy tắc chuẩn Tương giao & Biện luận nghiệm

| Dạng bài toán | Cách giải chuẩn | Điều kiện hay gặp |
|---|---|---|
| **Biện luận số nghiệm $f(x) = m$** | Là số giao điểm của đồ thị $(C): y = f(x)$ và đường thẳng nằm ngang $d: y = m$. | Với bậc ba ($a > 0$):<br>• $y_{\text{CT}} < m < y_{\text{CĐ}} \Rightarrow 3$ nghiệm.<br>• $m = y_{\text{CT}}$ hoặc $m = y_{\text{CĐ}} \Rightarrow 2$ nghiệm. |
| **Biện luận với phân thức $2/1$** *(dạng $y = x + q + \frac{r}{x - x_0}$)* | Vẽ BBT hai nhánh tách biệt bởi tiệm cận đứng $x_0$: | **Vùng trống** ở giữa hai cực trị ($y_{\text{CĐ}} < m < y_{\text{CT}}$ khi $r > 0$) $\Rightarrow$ **vô nghiệm**! |
| **Đường thẳng $d$ cắt phân thức $(C)$ tại $2$ điểm $A, B$** | Lập phương trình hoành độ giao điểm, đưa về bậc hai $Ax^2 + Bx + C = 0$ ($x \ne x_{\text{TCĐ}}$). | Kiểm tra $2$ điều kiện: **$\Delta > 0$** VÀ **$x_{\text{TCĐ}}$ không là nghiệm**, rồi dùng Vi-ét tính $AB$! |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Lấy nhầm dấu `≤` cho $3$ nghiệm phân biệt của hàm bậc ba:** Nếu $m = y_{\text{CĐ}}$ hoặc $m = y_{\text{CT}}$ thì chỉ có **$2$ nghiệm** (chỉ $y_{\text{CT}} < m < y_{\text{CĐ}}$ mới có $3$ nghiệm!).
2. **Quên biến đổi phương trình về đúng hàm $f(x)$ đã cho trên đồ thị/BBT:** Ví dụ đề cho BBT của $y = x^3 - 6x^2 + 9x - 2$, nhưng phương trình hỏi là $x^3 - 6x^2 + 9x + m = 0$ $\rightarrow$ phải đưa về $x^3 - 6x^2 + 9x - 2 = \mathbf{-m - 2}$ chứ không phải $= -m$!
3. **Khi xét tương giao của đường thẳng và đồ thị phân thức:** Quên điều kiện $x \ne x_{\text{TCĐ}}$ (dù đa số trường hợp mẫu khác $0$ sẵn nhưng luôn phải thay thử vào kiểm tra!).

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Cơ bản / Biện luận số nghiệm hàm bậc ba — Bài 1.24 SGK)
Cho hàm số $y = x^3 - 3x + 1$. Có bao nhiêu giá trị **nguyên** của tham số $m$ để phương trình $x^3 - 3x + 1 = m$ có **$3$ nghiệm thực phân biệt**?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Xét hàm số $f(x) = x^3 - 3x + 1$ trên $\mathbb{R}$.
- Đạo hàm: $f'(x) = 3x^2 - 3 = 0 \Leftrightarrow x = -1$ hoặc $x = 1$.
- Tính hai cực trị:
  + $y_{\text{CĐ}} = f(-1) = (-1)^3 - 3(-1) + 1 = 3$.
  + $y_{\text{CT}} = f(1) = 1^3 - 3(1) + 1 = -1$.
- Từ bảng biến thiên, đường thẳng $y = m$ cắt đồ thị tại $3$ điểm phân biệt khi và chỉ khi:
  $$-1 < m < 3$$
- Các giá trị nguyên của $m$ là $m \in \{0; 1; 2\}$. Có $3$ giá trị nguyên.
- **Đáp số:** `3` *(Bẫy: lấy cả $-1$ và $3$ thành `5`).*

</details>

---

### 🟡 Câu 2 (Mức 2 — Cô lập tham số đưa về hàm cho sẵn BBT)
Biết hàm số $f(x) = x^3 - 6x^2 + 9x - 2$ có giá trị cực đại bằng $2$ và giá trị cực tiểu bằng $-2$. Tìm **tổng** tất cả các giá trị thực của tham số $m$ để phương trình $x^3 - 6x^2 + 9x + m = 0$ có **đúng $2$ nghiệm thực phân biệt**.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Biến đổi phương trình về dạng $f(x) = g(m)$ bằng cách trừ $2$ ở hai vế (hoặc chuyển $m$):
  $$x^3 - 6x^2 + 9x - 2 = -m - 2 \Leftrightarrow f(x) = -m - 2$$
- Từ dáng điệu hàm bậc ba có $y_{\text{CĐ}} = 2,\; y_{\text{CT}} = -2$, phương trình $f(x) = k$ có **đúng $2$ nghiệm phân biệt** khi $k = y_{\text{CĐ}}$ hoặc $k = y_{\text{CT}}$:
  + $-m - 2 = 2 \Leftrightarrow m = -4$.
  + $-m - 2 = -2 \Leftrightarrow m = 0$.
- Tổng các giá trị của $m$ là $-4 + 0 = -4$.
- **Đáp số:** `-4`

</details>

---

### 🟠 Câu 3 (Mức 3 — Độ dài dây cung $AB$ khi đường thẳng cắt đồ thị phân thức $1/1$)
Cho hàm số $y = \dfrac{2x + 1}{x - 1}$ có đồ thị $(C)$ và đường thẳng $d: y = x + 3$. Biết $d$ cắt $(C)$ tại hai điểm phân biệt $A$ và $B$. Tính bình phương độ dài đoạn thẳng $AB$ (tức $AB^2$).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Phương trình hoành độ giao điểm của $d$ và $(C)$ (điều kiện $x \ne 1$):
  $$\frac{2x + 1}{x - 1} = x + 3 \Leftrightarrow 2x + 1 = (x + 3)(x - 1) \Leftrightarrow 2x + 1 = x^2 + 2x - 3$$
  $$\Leftrightarrow x^2 = 4 \Leftrightarrow \left[\begin{array}{l} x = -2 \\ x = 2 \end{array}\right.\quad (\text{đều thỏa } x \ne 1)$$
- Tìm tung độ hai giao điểm (thay vào đường thẳng $y = x + 3$ cho nhanh):
  + $x = -2 \Rightarrow y = 1 \Rightarrow A(-2; 1)$.
  + $x = 2 \Rightarrow y = 5 \Rightarrow B(2; 5)$.
- Tính $AB^2$:
  $$AB^2 = (2 - (-2))^2 + (5 - 1)^2 = 4^2 + 4^2 = 32$$
- **Đáp số:** `32`

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Biện luận nghiệm cho hàm phân thức $2/1$)
Có bao nhiêu giá trị **nguyên** của tham số $m$ để phương trình $\dfrac{x^2 + 2x + 5}{x + 1} = m$ **vô nghiệm**?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Xét hàm số $f(x) = \dfrac{x^2 + 2x + 5}{x + 1} = x + 1 + \dfrac{4}{x + 1}$ trên $D = \mathbb{R} \setminus \{-1\}$.
- Đạo hàm:
  $$f'(x) = 1 - \frac{4}{(x + 1)^2} = 0 \Leftrightarrow (x + 1)^2 = 4 \Leftrightarrow \left[\begin{array}{l} x = 1 \\ x = -3 \end{array}\right.$$
- Lập bảng biến thiên trên hai khoảng $(-\infty; -1)$ và $(-1; +\infty)$:
  + Trên nhánh trái $(-\infty; -1)$: $\lim_{x\to -\infty} f = -\infty$, tăng lên cực đại $f(-3) = -4$, rồi giảm xuống $\lim_{x\to -1^-} f = -\infty$.
  + Trên nhánh phải $(-1; +\infty)$: giảm từ $\lim_{x\to -1^+} f = +\infty$ xuống cực tiểu $f(1) = 4$, rồi tăng lên $+\infty$.
- Như vậy đồ thị hoàn toàn **trống** trong khoảng tung độ $(-4; 4)$, nên phương trình $f(x) = m$ vô nghiệm khi và chỉ khi:
  $$-4 < m < 4$$
- Các giá trị nguyên của $m$ là $\{-3; -2; -1; 0; 1; 2; 3\}$. Có $7$ giá trị nguyên.
- **Đáp số:** `7` *(Bẫy: lấy dấu $\le$ ở $-4$ và $4$ thành `9`, quên rằng tại $m = \pm 4$ phương trình vẫn có $1$ nghiệm kép!).*

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 03
```text
Bạn là gia sư Toán 12 hỗ trợ tôi tự ôn Bài 4 – Dạng 03: Tương giao đồ thị (Toán 12 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: ở Câu 2 tôi có tách đúng hàm gốc f(x) = x³ - 6x² + 9x - 2 trước khi cho bằng hằng số không, và ở Câu 4 có lập đủ 2 nhánh của bảng biến thiên hàm 2/1 để thấy khoảng (-4; 4) là vùng trống không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: trong Câu 3, nếu đổi đường thẳng thành d: y = x + m thì có tồn tại giá trị nào của m để d không cắt đồ thị (C) không và vì sao?
```
