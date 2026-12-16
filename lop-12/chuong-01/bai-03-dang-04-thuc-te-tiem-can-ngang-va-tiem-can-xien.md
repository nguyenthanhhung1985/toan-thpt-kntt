# 🔹 Bài 3 (Lớp 12) – Dạng 04: Ý nghĩa thực tế của Tiệm cận & Tổng hợp hàm phức hợp

> **Mục tiêu:** Hiểu và tính đúng ý nghĩa thực tế của **tiệm cận ngang** (ngưỡng bão hòa lâu dài về nồng độ, số lượng cá thể) và **tiệm cận xiên** (xu hướng chi phí trung bình khi sản xuất quy mô lớn trong `Bài 1.18` SGK), đồng thời xử lý trọn vẹn bài toán đếm số tiệm cận hàm chứa cả đa thức và căn thức.

---

## 1. Bảng ý nghĩa Thực tế của Đường tiệm cận trong SGK KNTT

| Mô hình thực tế (SGK) | Loại tiệm cận | Ý nghĩa thực tế cần nắm |
|---|---|---|
| **Nồng độ muối / hóa chất** $C(t) = \dfrac{at + b}{ct + d}$ | **Tiệm cận ngang** $y = \dfrac{a}{c}$ | Khi bơm liên tục trong thời gian rất dài ($t \to +\infty$), nồng độ tiến sát tới ngưỡng bão hòa $\dfrac{a}{c}$ (không vượt qua được). |
| **Quần thể sinh vật (Logistic)** $P(t) = \dfrac{M}{1 + k e^{-rt}}$ | **Tiệm cận ngang** $y = M$ | Khi $t \to +\infty$, $e^{-rt} \to 0 \Rightarrow P(t) \to M$: gọi là **sức chứa tối đa** của môi trường. |
| **Chi phí trung bình** $\bar{C}(x) = \dfrac{C(x)}{x}$ (`Bài 1.18`) | **Tiệm cận xiên** $y = ax + b$ | Khi sản lượng $x$ rất lớn ($x \to +\infty$), phần chi phí cố định chia đầu sản phẩm $\frac{c}{x} \to 0$, nên chi phí trung bình bám sát đường thẳng $y = ax + b$. |

---

## 2. Ba "cái bẫy" hay mất điểm
1. **Ở hàm logistic $P(t) = \dfrac{6000}{1 + 5e^{-0{,}2t}}$:** Nhầm giá trị ban đầu $P(0) = 1000$ với giới hạn dài hạn $\lim_{t \to +\infty} P(t) = 6000$.
2. **Quên chia tổng chi phí $C(x)$ cho $x$** khi đề bài cho công thức *Tổng chi phí $C(x)$* nhưng lại hỏi tiệm cận xiên của *Chi phí trung bình $\bar{C}(x) = \dfrac{C(x)}{x}$*!
3. **Khi đếm số tiệm cận của hàm hỗn hợp $g(x) = \dfrac{x^2 - 1}{f(x)\sqrt{x + 2}}$:** Quên kiểm tra **biên của căn thức** $x = -2^+$ (dù $-2$ không phải nghiệm của $f(x)$, nhưng $\sqrt{x + 2} = 0$ tại $x = -2$ làm mẫu tiến tới $0$, tạo ra một TCĐ!).

---

## 3. Bộ 4 câu tự luyện (Từ Dễ đến Khó)

### 🟢 Câu 1 (Mức 1 — Thực tế / Ngưỡng bão hòa nồng độ muối)
Nồng độ muối $C(t)$ (gam/lít) trong một bể chứa nước theo thời gian $t$ phút ($t \ge 0$) được cho bởi công thức $C(t) = \dfrac{30t + 5}{2t + 1}$. Hỏi khi thời gian $t$ trôi qua rất dài ($t \to +\infty$), nồng độ muối trong bể tiến dần về ngưỡng ổn định bao nhiêu gam/lít?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 1</summary>

- Khi $t \to +\infty$, ta tính giới hạn (tức giá trị tiệm cận ngang của đồ thị $C(t)$):
  $$\lim_{t \to +\infty} \frac{30t + 5}{2t + 1} = \lim_{t \to +\infty} \frac{30 + \dfrac{5}{t}}{2 + \dfrac{1}{t}} = \frac{30}{2} = 15\text{ (gam/lít)}$$
- **Đáp số:** `15`

</details>

---

### 🟡 Câu 2 (Mức 2 — Thực tế / Tiệm cận xiên của Chi phí trung bình — Bài 1.18 SGK)
Một xưởng sản xuất nhận thấy tổng chi phí (đơn vị nghìn đồng) để sản xuất $x$ sản phẩm trong một tháng ($x \ge 1$) là $C(x) = 2000 + 50x + 0{,}2x^2$. Chi phí trung bình cho mỗi sản phẩm là $\bar{C}(x) = \dfrac{C(x)}{x}$. Biết đồ thị hàm số $\bar{C}(x)$ có đường tiệm cận xiên là đường thẳng $y = ax + b$. Tính giá trị biểu thức $10a + b$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 2</summary>

- Thiết lập hàm chi phí trung bình:
  $$\bar{C}(x) = \frac{2000 + 50x + 0{,}2x^2}{x} = 0{,}2x + 50 + \frac{2000}{x}$$
- Vì $\lim_{x \to +\infty} \dfrac{2000}{x} = 0$, đường tiệm cận xiên của đồ thị hàm số $\bar{C}(x)$ là $y = 0{,}2x + 50$.
- Suy ra $a = 0{,}2$ và $b = 50$, nên $10a + b = 10\cdot 0{,}2 + 50 = 52$.
- **Đáp số:** `52`

</details>

---

### 🟠 Câu 3 (Mức 3 — Thực tế / Sức chứa tối đa của quần thể cá hàm Logistic)
Số lượng một loài cá trong hồ theo thời gian $t$ tháng ($t \ge 0$) được mô hình hóa bởi công thức $P(t) = \dfrac{6000}{1 + 5e^{-0{,}2t}}$ (con). Hỏi trong dài hạn ($t \to +\infty$), sức chứa tối đa của hồ (giá trị tiệm cận ngang của đồ thị $P(t)$) là bao nhiêu con cá?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 3</summary>

- Khi $t \to +\infty$, ta có $-0{,}2t \to -\infty \Rightarrow e^{-0{,}2t} \to 0$.
- Do đó giới hạn tại $+\infty$ là:
  $$\lim_{t \to +\infty} \frac{6000}{1 + 5e^{-0{,}2t}} = \frac{6000}{1 + 5 \cdot 0} = 6000\text{ (con)}$$
- **Đáp số:** `6000` *(Bẫy: tính nhầm giá trị tại $t = 0$ ra $\dfrac{6000}{6} = 1000$).*

</details>

---

### 🔴 Câu 4 (Mức 4 — Vận dụng cao / Tổng hợp số tiệm cận hàm phân thức chứa căn)
Cho hàm số $f(x) = x^2 - 4x + 3$. Hỏi đồ thị hàm số $g(x) = \dfrac{x^2 - 1}{f(x)\cdot \sqrt{x + 2}}$ có tất cả bao nhiêu đường tiệm cận (gồm tiệm cận đứng và tiệm cận ngang)?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Câu 4</summary>

- Phân tích tử và mẫu:
  $$g(x) = \frac{(x - 1)(x + 1)}{(x - 1)(x - 3)\sqrt{x + 2}}$$
- Tập xác định: $\begin{cases} x + 2 > 0 \\ x \ne 1,\; x \ne 3 \end{cases} \Leftrightarrow D = (-2; +\infty) \setminus \{1; 3\}$.
- Rút gọn trên $D$: $g(x) = \dfrac{x + 1}{(x - 3)\sqrt{x + 2}}$.
- **Kiểm tra TCN:**
  + Không có giới hạn khi $x \to -\infty$ (vì $x > -2$).
  + Khi $x \to +\infty$: bậc tử là $1$, bậc mẫu là $1{,}5$ nên $\lim_{x \to +\infty} g(x) = 0 \Rightarrow y = 0$ là **1 TCN**.
- **Kiểm tra TCĐ** (tại các điểm biên/loại $-2,\; 1,\; 3$):
  + Tại $x = -2^+$: tử $\to -1 \ne 0$, mẫu $\to 0^- \Rightarrow \lim_{x \to -2^+} g(x) = +\infty \Rightarrow x = -2$ là **TCĐ thứ nhất**.
  + Tại $x = 1$: $\lim_{x \to 1} g(x) = \dfrac{2}{-2\sqrt{3}} = -\dfrac{1}{\sqrt{3}}$ (hữu hạn) $\Rightarrow x = 1$ **không** phải TCĐ.
  + Tại $x = 3$: tử $\to 4 \ne 0$, mẫu $\to 0 \Rightarrow \lim_{x \to 3^+} g(x) = +\infty \Rightarrow x = 3$ là **TCĐ thứ hai**.
- Tổng cộng đồ thị có $3$ đường tiệm cận ($y = 0$, $x = -2$, $x = 3$).
- **Đáp số:** `3` *(Bẫy: sót $x = -2$ hoặc đếm nhầm cả $x = 1$).*

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Dạng 04
```text
Bạn là gia sư Toán 12 hỗ trợ tôi tự ôn Bài 3 – Dạng 04: Thực tế tiệm cận & Hàm tổng hợp (Toán 12 KNTT).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi lời giải nháp của 1 trong 4 câu trên, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: ở Câu 2 tôi có nhớ chia C(x) cho x trước khi tìm tiệm cận xiên không, và ở Câu 4 có kiểm tra đủ cả giới hạn tại biên căn thức x → -2⁺ lẫn việc rút gọn nhân tử (x - 1) không. Chỉ ra lỗi đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi làm đúng hết, hãy hỏi thêm tôi: trong Câu 3, tại thời điểm ban đầu t = 0 thì số lượng cá trong hồ là bao nhiêu con, và hàm P(t) có nghịch biến ở thời điểm nào không?
```
